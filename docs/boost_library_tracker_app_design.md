# Boost Library Tracker - Technical Design Document

## Overview

Boost Library Tracker is an application designed to monitor and track Boost library repositories on GitHub. The app collects and maintains comprehensive data about Boost libraries, including repository information, GitHub account details, commits, pull requests, issues, library metadata, versions, dependencies, and headers. This enables tracking of Boost library evolution, dependencies, and community activity over time.

## How It Works

This app is executed by a separate daily trigger app that runs it every day at a certain time. The trigger app initiates this app's data collection and update process. When executed, this app performs the following updates:

**Daily Updates (executed daily by trigger app):**
- Repository info (metadata, languages, licenses)
- GitHub account information
- Commits and file changes
- Issues and pull requests
- Boost dependency change log
- Check for new Boost versions

**Version-Based Updates (when new Boost versions are detected):**
- Library information (descriptions, C++ version requirements)
- Dependencies
- Boost headers
- Maintainers, authors, and categories

## Technology Stack

The application is built using the following technologies:

- **Programming Language:** Python
- **GitHub Integration:** GitHub REST API with authentication token
- **Database:** Google Cloud SQL (PostgreSQL)
- **ORM:** SQLAlchemy for database operations and schema management

## Data Flow

The application follows a straightforward data collection and storage workflow. This app is executed by an external daily trigger app, which runs it at a scheduled time each day:

1. **Execution:** The app is invoked by the external daily trigger app at a predetermined time each day.

2. **Daily Data Fetching:** The app uses the GitHub REST API to fetch daily repository activity data from Boost library repositories. API requests are authenticated using a GitHub personal access token.

3. **Data Processing:** Retrieved data is processed and transformed to match the database schema structure.

4. **Data Storage:** Processed data is inserted into Google Cloud SQL using SQLAlchemy ORM, which handles database connections, transactions, and data persistence.

5. **Version Check:** The app checks for new Boost versions. If a new version is detected, it triggers the library metadata update process.

6. **Library Metadata Update (conditional):** If a new Boost version was detected, the app runs the library metadata update function to fetch and store version-specific information (library descriptions, dependencies, headers, maintainers, authors, and categories).

The external trigger app ensures this app runs daily to keep the database up to date with the latest repository activity. The app itself handles both daily updates and version-based updates when new Boost versions are detected.

## Security Considerations

- **GitHub Token Management:** The GitHub API token is stored in a `.env` file and loaded as an environment variable. The `.env` file should be excluded from version control (added to `.gitignore`) to prevent accidental exposure of credentials.

- **Database Credentials:** Database connection credentials should also be stored in the `.env` file and never committed to the repository.

- **API Rate Limiting:** The application should implement rate limiting handling to respect GitHub API rate limits and avoid service interruptions.

## Database Schema

The database schema is a unified design that tracks GitHub accounts, repositories, commits, issues, pull requests, and Boost library information.

The schema uses foreign keys to maintain referential integrity and composite unique constraints to ensure data consistency. All status and state fields use PostgreSQL enum types for type safety.

For detailed schema documentation including entity relationship diagrams and table descriptions, see Appendix A below.

---

## Appendix A: Database Schema

### Entity Relationship Diagram

**Legend:** PK = Primary Key, FK = Foreign Key, UK = Unique Key, IX = Index

### Part 1: GitHub Account and Repository

```mermaid
erDiagram
    GitHubAccount ||--o{ Email : "has"
    GitHubAccount ||--o{ BoostLibraryRepository : "owns"
    BoostLibraryRepository ||--o{ RepoLanguage : "has"
    BoostLibraryRepository ||--o{ RepoLicense : "has"
    Language ||--o{ RepoLanguage : "used_in"
    License ||--o{ RepoLicense : "used_in"

    GitHubAccount {
        int account_id PK
        string email "IX"
        bigint github_account_id "IX"
        string username "IX"
        string display_name "IX"
        string avatar_url
        datetime created_at
        datetime updated_at
    }

    Email {
        int id PK
        int account_id FK
        string email "IX"
        boolean is_active
        datetime deactivated_at
        datetime created_at
    }

    BoostLibraryRepository {
        int id PK
        int owner_account_id FK
        string repo_name "IX"
        int stars
        int forks
        text description
        datetime repo_pushed_at "IX"
        datetime repo_created_at "IX"
        datetime repo_updated_at "IX"
        datetime created_at
        datetime updated_at
    }

    Language {
        int id PK
        string name UK "IX"
        datetime created_at
    }

    License {
        int id PK
        string name UK "IX"
        string spdx_id "IX"
        string url
        datetime created_at
    }

    RepoLanguage {
        int id PK
        int repo_id FK
        int language_id FK
        int line_count
        datetime created_at
        datetime updated_at
    }

    RepoLicense {
        int id PK
        int repo_id FK
        int license_id FK
        datetime created_at
    }
```

**Note:** Composite unique constraints should be applied on: (`owner_account_id`, `repo_name`) in BoostLibraryRepository, (`repo_id`, `language_id`) in RepoLanguage, (`repo_id`, `license_id`) in RepoLicense.

### Part 2: Git Commit and Issues

```mermaid
erDiagram
    GitHubAccount ||--o{ GitCommit : "committer"
    GitHubAccount ||--o{ Issue : "creator"
    GitHubAccount ||--o{ IssueComment : "author"
    GitHubAccount ||--o{ IssueAssignee : "assignee"
    BoostLibraryRepository ||--o{ GitCommit : "contains"
    BoostLibraryRepository ||--o{ Issue : "contains"
    GitCommit ||--o{ GitCommitFileChange : "has"
    Issue ||--o{ IssueComment : "has"
    Issue ||--o{ IssueAssignee : "has"
    Issue ||--o{ IssueLabel : "has"

    GitCommit {
        bigint id PK
        int repo_id FK
        int account_id FK
        string commit_hash UK "IX"
        text comment
        datetime commit_at "IX"
    }

    GitCommitFileChange {
        int id PK
        bigint commit_id FK
        string file_name "IX"
        enum status "IX"
        int additions
        int deletions
        text patch
        datetime created_at
    }

    Issue {
        int id PK
        int repo_id FK
        int account_id FK
        int issue_number "IX"
        bigint issue_id UK "IX"
        text title
        text body
        enum state "IX"
        enum state_reason
        datetime issue_created_at "IX"
        datetime issue_updated_at "IX"
        datetime issue_closed_at "IX"
    }

    IssueComment {
        int id PK
        int issue_id FK
        int account_id FK
        bigint issue_comment_id UK "IX"
        text body
        datetime issue_comment_created_at
        datetime issue_comment_updated_at
    }

    IssueAssignee {
        int id PK
        int issue_id FK
        int account_id FK
        datetime created_at
    }

    IssueLabel {
        int id PK
        int issue_id FK
        string label_name "IX"
        datetime created_at
    }
```

**Note:** Enum types:
- `GitCommitFileChange.status`: `file_change_status` enum with values: `added`, `modified`, `removed`, `renamed`, `copied`, `changed`
- `Issue.state`: `issue_state` enum with values: `open`, `closed`
- `Issue.state_reason`: `issue_state_reason` enum with values: `completed`, `not_planned`, `reopened`, `null`

**Note:** Composite unique constraints should be applied on: (`repo_id`, `commit_hash`) in GitCommit, (`commit_id`, `file_name`) in GitCommitFileChange, (`repo_id`, `issue_number`) in Issue, (`issue_id`, `account_id`) in IssueAssignee, (`issue_id`, `label_name`) in IssueLabel.

### Part 3: Pull Requests

```mermaid
erDiagram
    GitHubAccount ||--o{ PullRequest : "creator"
    GitHubAccount ||--o{ PullRequestReview : "reviewer"
    GitHubAccount ||--o{ PullRequestComment : "author"
    GitHubAccount ||--o{ PullRequestAssignee : "assignee"
    BoostLibraryRepository ||--o{ PullRequest : "contains"
    PullRequest ||--o{ PullRequestReview : "has"
    PullRequest ||--o{ PullRequestComment : "has"
    PullRequest ||--o{ PullRequestAssignee : "has"
    PullRequest ||--o{ PullRequestLabel : "has"

    PullRequest {
        int id PK
        int repo_id FK
        int account_id FK
        int pr_number "IX"
        bigint pr_id UK "IX"
        text title
        text body
        enum state "IX"
        datetime pr_created_at "IX"
        datetime pr_updated_at "IX"
        datetime pr_merged_at "IX"
        datetime pr_closed_at "IX"
    }

    PullRequestReview {
        int id PK
        int pr_id FK
        int account_id FK
        bigint pr_review_id UK "IX"
        text body
        bigint in_reply_to_id
        datetime pr_review_created_at "IX"
        datetime pr_review_updated_at "IX"
    }

    PullRequestComment {
        int id PK
        int pr_id FK
        int account_id FK
        bigint pr_comment_id UK "IX"
        text body
        datetime pr_comment_created_at "IX"
        datetime pr_comment_updated_at "IX"
    }

    PullRequestAssignee {
        int id PK
        int pr_id FK
        int account_id FK
        datetime created_at
    }

    PullRequestLabel {
        int id PK
        int pr_id FK
        string label_name "IX"
        datetime created_at
    }
```

**Note:** Enum types:
- `PullRequest.state`: `pull_request_state` enum with values: `open`, `closed`, `merged`

**Note:** Composite unique constraints should be applied on: (`repo_id`, `pr_number`) in PullRequest, (`pr_id`, `account_id`) in PullRequestAssignee, (`pr_id`, `label_name`) in PullRequestLabel.

### Part 4: Boost Library, Headers, and Dependencies

```mermaid
erDiagram
    BoostLibraryRepository ||--o{ BoostLibrary : "has"
    BoostLibrary ||--o{ BoostHeader : "has"
    BoostLibrary ||--o{ BoostDependency : "client_library"
    BoostLibrary ||--o{ BoostDependency : "dep_library"
    BoostLibrary ||--o{ BoostLibraryVersion : "has"
    BoostLibrary ||--o{ DependencyChangeLog : "client_library"
    BoostLibrary ||--o{ DependencyChangeLog : "dep_library"
    BoostVersion ||--o{ BoostDependency : "version"
    BoostVersion ||--o{ BoostLibraryVersion : "version"

    BoostLibrary {
        int id PK
        int repo_id FK
        string name "IX"
    }

    BoostHeader {
        int id PK
        int library_id FK
        string header_name "IX"
        string full_header_name "IX"
        datetime last_commit_date "IX"
        datetime created_at
        datetime updated_at
    }

    BoostVersion {
        int id PK
        string version UK "IX"
        datetime version_created_at
    }

    BoostLibraryVersion {
        int id PK
        int client_library_id FK
        int version_id FK
        string cpp_version
        text description
        datetime created_at
        datetime updated_at
    }

    BoostDependency {
        int id PK
        int client_library_id FK
        int version_id FK
        int dep_library_id FK
        datetime created_at
    }

    DependencyChangeLog {
        int id PK
        int client_library_id FK
        int dep_library_id FK
        boolean is_add
        date created_at "IX"
    }
```

**Note:** Composite unique constraints should be applied on: (`client_library_id`, `version_id`) in BoostLibraryVersion, (`client_library_id`, `version_id`, `dep_library_id`) in BoostDependency, (`client_library_id`, `dep_library_id`, `created_at`) in DependencyChangeLog.

### Part 5: Boost Library Versions, Maintainers, Authors, and Categories

```mermaid
erDiagram
    GitHubAccount ||--o{ BoostLibraryMaintainerRelationship : "maintainer"
    GitHubAccount ||--o{ BoostLibraryAuthorRelationship : "author"
    BoostLibraryVersion ||--o{ BoostLibraryMaintainerRelationship : "has"
    BoostLibraryVersion ||--o{ BoostLibraryAuthorRelationship : "has"
    BoostLibraryVersion ||--o{ BoostLibraryCategoryRelationship : "has"
    BoostLibraryCategory ||--o{ BoostLibraryCategoryRelationship : "category"

    BoostLibraryMaintainerRelationship {
        int id PK
        int library_version_id FK
        int account_id FK
        datetime created_at
        datetime updated_at
    }

    BoostLibraryAuthorRelationship {
        int id PK
        int library_version_id FK
        int account_id FK
        datetime created_at
        datetime updated_at
    }

    BoostLibraryCategory {
        int id PK
        string name UK "IX"
        datetime created_at
        datetime updated_at
    }

    BoostLibraryCategoryRelationship {
        int id PK
        int library_version_id FK
        int category_id FK
        datetime created_at
        datetime updated_at
    }
```

**Note:** Composite unique constraints should be applied on: (`library_version_id`, `account_id`) in BoostLibraryMaintainerRelationship, (`library_version_id`, `account_id`) in BoostLibraryAuthorRelationship, (`library_version_id`, `category_id`) in BoostLibraryCategoryRelationship.

### Table Descriptions

#### GitHub Account Tables

##### `github_account`

Base account table for this app. Contains email, GitHub account information, and timestamps.

**Key Fields:**
- `account_id`: Primary key (internal account ID)
- `email`: Primary email address for the account
- `github_account_id`: GitHub account ID (numeric, from GitHub API)
- `username`: GitHub username
- `display_name`: Display name on GitHub
- `avatar_url`: URL to the GitHub avatar image

##### `email`

Stores email addresses linked to accounts. One account can have multiple emails.

**Key Fields:**
- `account_id`: Foreign key linking to the GitHubAccount table (references `account_id`)
- `email`: Email address
- `is_active`: Whether this email is currently active
- `deactivated_at`: When the email was deactivated (nullable; should be NULL when `is_active` is true, and have a value when `is_active` is false)
- `created_at`: When the email record was created

#### GitHub Tables

##### `boost_library_repository`

Stores GitHub repository information for Boost-related repositories.

**Key Fields:**
- `owner_account_id`: Foreign key linking to GitHubAccount (identifies the repository owner)
- `repo_name`: Repository name
- `stars`: Number of stars
- `forks`: Number of forks
- `description`: Repository description

##### `language`

Stores programming language information. Used for tracking which languages are used in repositories.

**Key Fields:**
- `name`: Language name (unique constraint)

##### `license`

Stores software license information. Used for tracking which licenses are used in repositories.

**Key Fields:**
- `name`: License name (unique constraint)
- `spdx_id`: SPDX license identifier (e.g., "MIT", "Apache-2.0", "GPL-3.0")
- `url`: URL to the license text

##### `repo_language`

Junction table establishing the many-to-many relationship between repositories and programming languages. One repository can use multiple languages, and one language can be used in multiple repositories.

**Key Fields:**
- `repo_id`: Foreign key linking to the BoostLibraryRepository table
- `language_id`: Foreign key linking to the Language table
- `line_count`: Number of lines of code in this language for the repository

##### `repo_license`

Junction table establishing the many-to-many relationship between repositories and licenses. One repository can have multiple licenses, and one license can be used in multiple repositories.

**Key Fields:**
- `repo_id`: Foreign key linking to the BoostLibraryRepository table
- `license_id`: Foreign key linking to the License table

##### `github_commit`

Stores Git commit information for Boost repositories.

**Key Fields:**
- `repo_id`: Foreign key linking to BoostLibraryRepository
- `account_id`: Foreign key linking to GitHubAccount (identifies the committer)
- `commit_hash`: Unique commit hash
- `comment`: Commit message
- `commit_at`: When the commit was made

##### `git_commit_file_change`

Stores individual file changes for each Git commit. One commit can have multiple file changes.

**Key Fields:**
- `commit_id`: Foreign key linking to GitCommit
- `file_name`: Name/path of the file that was changed
- `status`: Enum type `file_change_status` with values: `added`, `modified`, `removed`, `renamed`, `copied`, `changed`
- `additions`: Number of lines added in this file
- `deletions`: Number of lines deleted in this file
- `patch`: The actual patch/diff content for this file change

##### `github_issue`

Stores GitHub issue information for Boost repositories.

**Key Fields:**
- `repo_id`: Foreign key linking to BoostLibraryRepository
- `account_id`: Foreign key linking to GitHubAccount (identifies the issue creator)
- `issue_number`: Issue number within the repository
- `issue_id`: Unique GitHub issue ID
- `title`: Issue title
- `body`: Issue body
- `state`: Enum type `issue_state` with values: `open`, `closed`
- `state_reason`: Enum type `issue_state_reason` with values: `completed`, `not_planned`, `reopened`, `null` (nullable)

##### `issue_comment`

Stores comments on GitHub issues.

**Key Fields:**
- `issue_id`: Foreign key linking to Issue
- `account_id`: Foreign key linking to GitHubAccount (identifies the comment author)
- `issue_comment_id`: Unique GitHub comment ID
- `body`: Comment body/content

##### `issue_assignee`

Junction table linking issues to their assignees. One issue can have multiple assignees.

**Key Fields:**
- `issue_id`: Foreign key linking to Issue
- `account_id`: Foreign key linking to GitHubAccount (identifies the assignee)

##### `issue_label`

Junction table linking issues to their labels. One issue can have multiple labels.

**Key Fields:**
- `issue_id`: Foreign key linking to Issue
- `label_name`: Label name

##### `github_pull_request`

Stores GitHub pull request information for Boost repositories.

**Key Fields:**
- `repo_id`: Foreign key linking to BoostLibraryRepository
- `account_id`: Foreign key linking to GitHubAccount (identifies the PR creator)
- `pr_number`: Pull request number within the repository
- `pr_id`: Unique GitHub PR ID
- `title`: PR title
- `body`: PR body
- `state`: Enum type `pull_request_state` with values: `open`, `closed`, `merged`

##### `pull_request_review`

Stores review comments on pull requests.

**Key Fields:**
- `pr_id`: Foreign key linking to PullRequest
- `account_id`: Foreign key linking to GitHubAccount (identifies the reviewer)
- `pr_review_id`: Unique GitHub review ID
- `body`: Review body/content
- `in_reply_to_id`: ID of the review this is replying to (if applicable)

##### `pull_request_comment`

Stores comments on pull requests (not reviews).

**Key Fields:**
- `pr_id`: Foreign key linking to PullRequest
- `account_id`: Foreign key linking to GitHubAccount (identifies the comment author)
- `pr_comment_id`: Unique GitHub comment ID
- `body`: Comment body/content

##### `pull_request_assignee`

Junction table linking pull requests to their assignees. One PR can have multiple assignees.

**Key Fields:**
- `pr_id`: Foreign key linking to PullRequest
- `account_id`: Foreign key linking to GitHubAccount (identifies the assignee)

##### `pull_request_label`

Junction table linking pull requests to their labels. One PR can have multiple labels.

**Key Fields:**
- `pr_id`: Foreign key linking to PullRequest
- `label_name`: Label name

#### Boost Library Tables

##### `boost_library`

Stores Boost library information. Multiple libraries can belong to one repository.

**Key Fields:**
- `repo_id`: Foreign key linking to BoostLibraryRepository
- `name`: Boost library name

##### `boost_library_version`

Stores version-specific information for Boost libraries. One library can have different C++ version requirements and descriptions across different Boost versions.

**Key Fields:**
- `client_library_id`: Foreign key linking to BoostLibrary
- `version_id`: Foreign key linking to BoostVersion
- `cpp_version`: C++ version requirement for this library in this Boost version
- `description`: Library description for this Boost version

##### `boost_header`

Stores header file information for Boost libraries.

**Key Fields:**
- `library_id`: Foreign key linking to BoostLibrary
- `header_name`: Short header name
- `full_header_name`: Full header path
- `last_commit_date`: Timestamp of last commit that modified this header

##### `boost_version`

Stores Boost release version information.

**Key Fields:**
- `version`: Boost version string (e.g., "1.84.0")

##### `boost_dependency`

Stores dependency relationships between Boost libraries for specific versions.

**Key Fields:**
- `client_library_id`: Foreign key linking to BoostLibrary (library that has the dependency)
- `version_id`: Foreign key linking to BoostVersion (Boost version)
- `dep_library_id`: Foreign key linking to BoostLibrary (library being depended upon)

##### `boost_library_maintainer_relationship`

Junction table linking Boost library versions to their maintainers. Maintainers are tracked per version of the library.

**Key Fields:**
- `library_version_id`: Foreign key linking to BoostLibraryVersion
- `account_id`: Foreign key linking to GitHubAccount (identifies the maintainer)

##### `boost_library_author_relationship`

Junction table linking Boost library versions to their authors. Authors are tracked per version of the library.

**Key Fields:**
- `library_version_id`: Foreign key linking to BoostLibraryVersion
- `account_id`: Foreign key linking to GitHubAccount (identifies the author)

##### `boost_library_category`

Stores category information for Boost libraries.

**Key Fields:**
- `name`: Category name (unique)

##### `boost_library_category_relationship`

Junction table linking Boost library versions to categories. Categories are tracked per version of the library.

**Key Fields:**
- `library_version_id`: Foreign key linking to BoostLibraryVersion
- `category_id`: Foreign key linking to BoostLibraryCategory

##### `dependency_change_log`

Tracks dependency change history between Boost libraries.

**Key Fields:**
- `client_library_id`: Foreign key linking to BoostLibrary (library that has the dependency)
- `dep_library_id`: Foreign key linking to BoostLibrary (library being depended upon)
- `is_add`: Whether dependency was added (true) or removed (false)
- `created_at`: When the change was recorded

### Schema Notes

- All `account_id` fields are foreign keys referencing `GitHubAccount.account_id`
- This app only handles Boost-related GitHub repositories and activities
- GitHubAccount and Email tables are specific to this app and not shared with other apps
