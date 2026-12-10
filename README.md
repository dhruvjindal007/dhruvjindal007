<a id="blogging-platform"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:172554,55:1D4ED8,100:0EA5E9&height=205&section=header&text=Blogging%20Platform&fontSize=47&fontColor=FFFFFF&fontAlignY=37&desc=Write.%20Edit.%20Manage.&descAlignY=62&descSize=19" alt="Blogging Platform — Write. Edit. Manage." width="100%" />

### A lightweight, database-backed blog management system

Create, organize and maintain rich-text blog content through a straightforward<br />
server-rendered interface built with core PHP and MySQL.

[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.6-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![CKEditor](https://img.shields.io/badge/CKEditor-5-0287D0?style=for-the-badge&logo=ckeditor4&logoColor=white)](https://ckeditor.com/ckeditor-5/)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![MySQLi](https://img.shields.io/badge/Database_API-MySQLi-334155?style=flat-square)](https://www.php.net/manual/en/book.mysqli.php)
[![Architecture](https://img.shields.io/badge/Architecture-Server_Rendered-0F766E?style=flat-square)](#system-architecture)

[Overview](#overview) · [Features](#features) · [Architecture](#system-architecture) · [Setup](#getting-started) · [Roadmap](#development-roadmap)

</div>

---

## Overview

**Blogging Platform** is a compact blog administration application that implements the complete create, read, update and delete (CRUD) lifecycle without a full-stack framework. It brings together a browser-based rich-text editor, reusable database connectivity and direct PHP request handling.

The project demonstrates the fundamentals behind content management systems: form submissions, relational persistence, parameterized queries, server-side HTML rendering and confirmation-based destructive operations.

<div align="center">

| **4** | **1** | **5** |
| :---: | :---: | :---: |
| CRUD operations | Core database table | PHP application files |

</div>

## Features

| Capability | Description |
| :--- | :--- |
| **Blog directory** | Tabular overview of blog titles, URL slugs, record IDs and creation dates. |
| **Rich-text authoring** | CKEditor 5 turns the content textarea into a visual editing interface. |
| **Blog creation** | Save a title and formatted content into MySQL. |
| **Blog editing** | Load an existing entry by ID, update its content and regenerate its slug. |
| **Automatic slugs** | Convert titles into lowercase, hyphen-separated strings. |
| **Confirmed deletion** | Retrieve the entry, show a confirmation form and delete on POST. |
| **Parameterized SQL** | Use MySQLi prepared statements for operations that accept record IDs or content. |
| **Output escaping** | Escape displayed titles, slugs and form values with `htmlspecialchars`. |
| **Responsive interface** | Bootstrap navigation, cards, tables and form controls. |

> [!NOTE]
> This is a blog **management demo**, not a complete public publishing service. Authentication, public article pages, comments and user roles are not implemented in the inspected application files.

## Technology stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Presentation | HTML, Bootstrap 5.3.6, Bootstrap Icons | Layout and UI components |
| Content editor | CKEditor 5 Classic 39.0.1 | Rich-text authoring in create/edit forms |
| Application | Core PHP | Form processing, routing by script and server rendering |
| Data access | MySQLi | Connection, prepared statements and result handling |
| Persistence | MySQL | Store blog entries and timestamps |
| Assets | Local vendor assets and CDNs | Styles, scripts and editor dependencies |

## System architecture

The application uses a direct, page-oriented architecture: each PHP page handles its corresponding request and renders its own HTML. A shared connection script provides database access. There is no separate REST API, SPA frontend or MVC framework.

```mermaid
flowchart TD
    B[Browser] --> I[Blog directory / index.php]
    I --> C[Create / create.php]
    I --> E[Edit / edit.php]
    I --> D[Delete / delete.php]
    C --- K[CKEditor 5]
    E --- K
    I --> P[Shared MySQLi connection]
    C --> P
    E --> P
    D --> P
    P --> M[(MySQL / blogs)]
    classDef ui fill:#1d4ed8,color:#fff,stroke:#60a5fa
    classDef logic fill:#0f766e,color:#fff,stroke:#5eead4
    classDef data fill:#854d0e,color:#fff,stroke:#facc15
    class B,I,K ui
    class C,E,D,P logic
    class M data
```

### Content management lifecycle

```mermaid
flowchart LR
    A[Open directory] --> B{Choose action}
    B -->|Create| C[Write title and content]
    B -->|Edit| D[Load and revise entry]
    B -->|Delete| E[Confirm selected entry]
    C --> F[Generate slug and insert]
    D --> G[Regenerate slug and update]
    E --> H[POST deletion]
    F --> I[(MySQL)]
    G --> I
    H --> I
    I --> J[Return to directory]
```

### Request flow: creating or updating a blog

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser / CKEditor
    participant P as PHP page
    participant M as MySQL
    U->>B: Enter or revise article
    B->>P: Submit form via POST
    P->>P: Trim fields and derive slug
    P->>M: Execute parameterized INSERT or UPDATE
    M-->>P: Execution result
    alt Successful write
        P-->>B: Redirect to index.php
        B->>P: GET index.php
        P->>M: Select blog records
        P-->>B: Render updated directory
    else Execution failure
        P-->>B: Report error
    end
```

## Repository structure

```text
Blogging-platform/
├── assets/                 # Static and vendor resources
│   ├── images/             # Logo referenced by page templates
│   └── vendors/            # Referenced UI and editor libraries
├── connection.php          # Shared MySQL connection
├── index.php               # Blog listing and action links
├── create.php              # New blog form and INSERT operation
├── edit.php                # Record lookup and UPDATE operation
├── delete.php              # Confirmation and DELETE operation
└── README.md               # Project documentation
```

Asset subpaths are based on references in the PHP templates; the full vendor directory was not independently enumerated.

## Database design

The application queries the `blogms` database and a `blogs` table. The following logical model is inferred from the columns used in the PHP files.

```mermaid
erDiagram
    BLOGS {
        int id PK
        varchar blog_name
        text blog_content
        varchar blog_url
        datetime blog_added_on
    }
```

| Field | Purpose |
| :--- | :--- |
| `id` | Record identifier used by edit/delete operations |
| `blog_name` | Article title |
| `blog_content` | Rich-text HTML content |
| `blog_url` | Title-derived slug |
| `blog_added_on` | Creation timestamp displayed in the directory |

### Slug generation

The current algorithm trims the title, lowercases it and replaces spaces with hyphens. For example:

```text
Getting Started with PHP  →  getting-started-with-php
```

The slug is stored as metadata. It is not currently used to serve a public article route. Duplicate slugs and punctuation normalization are not handled explicitly.

## Getting started

### Prerequisites

- PHP 8.x with `mysqli` and mysqlnd support (PHP 8+ is required by the named-argument syntax in the existing connection file).
- MySQL server, or a compatible MariaDB installation.
- Git and a modern browser.
- Internet access for the Bootstrap and CKEditor CDN resources referenced by the pages.

An integrated environment such as XAMPP is convenient on Windows. A separate PHP installation and MySQL server also work; no Composer or npm installation is required by the inspected root files.

### 1. Clone the repository

```bash
git clone https://github.com/dhruvjindal007/Blogging-platform.git
cd Blogging-platform
```

### 2. Initialize the database

No database schema dump is visible in the repository root. The following is a **suggested starter schema**, derived from the SQL queries, not an existing migration. Run it using phpMyAdmin or the MySQL command line with an account authorized to create databases and tables.

```sql
CREATE DATABASE IF NOT EXISTS blogms
    CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE blogms;

CREATE TABLE IF NOT EXISTS blogs (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    blog_name VARCHAR(255) NOT NULL,
    blog_content LONGTEXT NOT NULL,
    blog_url VARCHAR(255) NOT NULL,
    blog_added_on DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

The default timestamp matters because the create operation does not explicitly supply `blog_added_on`.

### 3. Configure the connection

The current `connection.php` calls `mysqli_connect` directly, rather than consuming the constants declared above it. Update the actual connection configuration to match your local database.

> [!IMPORTANT]
> Remove any hard-coded credentials from the tracked source. Rotate any previously exposed password if it is real or reused. Use a dedicated, least-privileged database account for normal application operations.

For a safer local configuration, **replace** the existing connection script with the following example. It preserves the `$link` variable expected by the page scripts; environment-variable support is a recommended change, not part of the original implementation.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

$link = mysqli_connect(
    getenv('DB_HOST') ?: 'localhost',
    getenv('DB_USER') ?: 'blog_app',
    getenv('DB_PASSWORD') ?: '',
    getenv('DB_NAME') ?: 'blogms'
);
mysqli_set_charset($link, 'utf8mb4');
```

Set the environment variables to match a database account you have provisioned. For example, on Windows Command Prompt (replace the password placeholder locally):

```cmd
set "DB_HOST=localhost"
set "DB_USER=blog_app"
set "DB_PASSWORD=your-local-password"
set "DB_NAME=blogms"
```

Do not commit real passwords. If using Apache/XAMPP, configure the environment in the server process instead, or use a private local configuration file outside the document root.

### 4. Fix the create-form field mismatch

In `create.php`, the handler reads `$_POST["blog_url"]` even though the create form does not include that field. The slug is generated from `blog_name` immediately afterward, so remove the unnecessary read:

```diff
- $blog_url = trim($_POST["blog_url"]);
```

This avoids an undefined-key warning and potential redirect problems when error display is enabled.

### 5. Start the application

<details open>
<summary><strong>Option A — PHP development server</strong></summary>

From the repository root:

```bash
php -S 127.0.0.1:8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

The PHP built-in server is intended for local development, not public deployment.

</details>

<details>
<summary><strong>Option B — XAMPP on Windows</strong></summary>

1. Place the repository in `C:\xampp\htdocs\Blogging-platform` (adjust for your XAMPP installation).
2. Start Apache and MySQL from the XAMPP control panel.
3. Create the database using the starter schema above.
4. Configure the application's database connection.
5. Visit `http://localhost/Blogging-platform/`.

</details>

## Page reference

These are server-rendered pages and form actions, not JSON REST endpoints.

| Method | Page | Operation |
| :--- | :--- | :--- |
| `GET` | `index.php` | Display all blog entries |
| `GET` | `create.php` | Display creation form |
| `POST` | `create.php` | Insert title, content and generated slug |
| `GET` | `edit.php?id=1` | Retrieve entry and display edit form |
| `POST` | `edit.php` | Update entry using submitted ID |
| `GET` | `delete.php?id=1` | Display deletion confirmation |
| `POST` | `delete.php` | Delete selected entry and redirect |

## Engineering notes

- **Prepared statements:** The create, update, ID-based lookup and delete operations bind user-supplied parameters rather than interpolating them into SQL.
- **Post/redirect/get:** Successful mutations redirect to the directory, avoiding a normal refresh resubmitting the completed form.
- **Rich-text persistence:** CKEditor produces HTML stored in the content field. Existing form values are escaped when rendered back into the editor textarea.
- **Deletion semantics:** GET retrieves the record name for confirmation; POST performs the database deletion. A browser confirmation is a usability safeguard, not an authorization or CSRF defense.

## Testing & verification

No automated test suite is visible in the repository root. Use these local smoke checks after configuring the database.

| Test | Expected result |
| :--- | :--- |
| Open empty directory | An empty-state message appears |
| Create an article | New title and slug appear in the directory |
| Edit the article | Updated title, content and slug are saved |
| Cancel deletion | Article remains in the database |
| Confirm deletion | Article is removed from the directory |
| Restart PHP server | Records remain persisted in MySQL |
| Open an unknown edit ID | An invalid-record message appears |

Optional syntax checks (run from repository root):

```bash
php -l connection.php
php -l index.php
php -l create.php
php -l edit.php
php -l delete.php
```

These commands check syntax only and do not verify application behavior.

## Development roadmap

The project is intentionally small. The following are proposed improvements, not implemented features:

- [ ] Add authentication and role-based access control.
- [ ] Introduce CSRF tokens for every state-changing form.
- [ ] Strengthen server-side title, ID and content validation.
- [ ] Sanitize rich-text HTML before serving it to public readers.
- [ ] Add unique, URL-safe slugs and public article routes.
- [ ] Introduce pagination, search, categories and draft/published states.
- [ ] Move secrets out of source control and improve error handling.
- [ ] Add reproducible database migrations and automated CRUD tests.
- [ ] Add responsive table handling and application screenshots.

> [!WARNING]
> The current application has no authentication or CSRF protection in its inspected pages, and raw database errors can be exposed. Keep it in a local development environment until access controls, secret management and production error handling are implemented.

## Author

**Dhruv Jindal** · [GitHub](https://github.com/dhruvjindal007)

Built to explore the foundations of PHP web development, relational persistence and content management workflows.

No root-level project license was visible during review. Consult the repository owner before redistributing the project; third-party assets may have separate licenses.

<div align="center">

---

**Core PHP · Relational Data · Rich-text Content · CRUD**

[Back to top](#blogging-platform)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:172554,55:1D4ED8,100:0EA5E9&height=100&section=footer" width="100%" alt="" />

</div>
