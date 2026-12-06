# BookWave — Library Management System

BookWave is a full-stack library management web application built with Node.js, Express.js, MySQL and EJS. It provides dedicated interfaces for library administrators and readers to manage books, user accounts, borrowing transactions, reviews, fines and notifications.

The project demonstrates relational database integration, server-side rendering, modular routing, asynchronous JavaScript and a layered MVC-style architecture with a separate service layer.

## Features

### Reader interface

- Register and sign in to the application.
- Browse a responsive, cover-based book catalog.
- Search by book title, author name, genre, publication year or publisher.
- View book information, availability, ratings and reviews.
- Borrow and return books, subject to the implemented availability checks.
- View active borrowing records and personal reminder notifications.
- Submit book reviews and ratings from 1 to 5.

### Administrative interface

The administrative dashboard provides access to eight management areas:

| Module | Functionality |
| --- | --- |
| Users | Create, view, update and delete user accounts. |
| Books | Browse the administrative catalog, add books with cover images and delete books. |
| Genres | Create, view, update and delete genres. |
| Authors | Create, view, update and delete author records. |
| Borrowing transactions | Create borrowing records and record returns. |
| Fines | Create transaction-linked fines and mark them as paid. |
| Comments | View, create, update and delete book reviews. |
| Notifications | View and delete notification records; transaction-based reminder creation is implemented in the service layer. |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML5, CSS3, Bootstrap 4/5, Bootstrap Icons, JavaScript |
| Templates | EJS (Embedded JavaScript), reusable partials |
| Backend | Node.js, Express.js |
| Database | MySQL, mysql2 (Promise API) |
| Validation | express-validator, native HTML validation |
| File uploads | Multer, FormData, FileReader API |
| HTTP requests | Fetch API |
| Date handling | Moment.js |
| Desktop feedback | node-notifier |
| Configuration | dotenv |

## Architecture

BookWave separates request handling, business logic, data mapping and presentation into dedicated modules.

```mermaid
flowchart TD
    A[Browser] --> B[Express application]
    B --> C[Routes]
    C --> D[Validation and upload middleware where configured]
    D --> E[Controllers]
    E --> F[Services]
    F --> G[(MySQL database)]
    F --> H[Model classes]
    H --> E
    E --> I[EJS views or JSON responses]
    I --> A
```

- **Routes:** Define HTTP endpoints and connect requests to controllers.
- **Controllers:** Process requests, coordinate services and render views or return JSON.
- **Services:** Implement business rules and parameterized SQL queries.
- **Models:** Map database rows to JavaScript objects.
- **Validators:** Define request validation middleware for selected endpoints.
- **Views:** Render dynamic pages and reusable interface components.

## Project Structure

```text
BookWave/
├── config/              # MySQL connection pool configuration
├── controllers/         # HTTP request handlers
├── middlewares/         # Image upload middleware
├── modules/             # Entity models and row mapping
├── routes/              # Express routers
├── services/            # Business logic and SQL operations
├── validators/          # Request validation middleware
├── views/
│   ├── AuthorViews/
│   ├── CommentViews/
│   ├── FineViews/
│   ├── GenreViews/
│   ├── NotificationViews/
│   ├── TransactionViews/
│   ├── UserViews/
│   ├── adminPartial/
│   ├── addBook.ejs
│   ├── bookDetails.ejs
│   ├── bookInfo.ejs
│   ├── books.ejs
│   ├── footer.ejs
│   ├── homepage.ejs
│   ├── index.ejs
│   └── notificationsForUser.ejs
├── .env                # Local configuration (do not commit)
└── index.js            # Application entry point
```

## Database Design

The application uses a relational MySQL database named `weblibrary`. The reviewed SQL operations reference the following logical tables:

| Table | Responsibility |
| --- | --- |
| `user` | User accounts and roles |
| `author` | Author information |
| `book` | Book metadata and inventory |
| `genre` | Genre definitions |
| `bookgenres` | Many-to-many book–genre associations |
| `images` | Book image data and media types |
| `borrowing_transaction` | Borrowing, due and return dates |
| `comment` | Book reviews and ratings |
| `fine` | Transaction-linked fines and payment status |
| `notification` | User notifications and reminder dates |

The service layer uses SQL joins, aggregations, parameterized queries and application-level existence and duplicate checks. Exact database constraints and triggers depend on the original database schema.

## Getting Started

### Prerequisites

- Node.js and npm
- A running MySQL server
- The project's original MySQL schema and any required seed data

### 1. Obtain the project

Clone or download this repository, then open a terminal in its root directory.

### 2. Install dependencies

If the repository includes a `package.json`, install its declared dependencies:

```bash
npm install
```

If no dependency manifest is available, the packages referenced by the reviewed source can be installed with:

```bash
npm init -y
npm install express ejs mysql2 dotenv express-validator multer moment node-notifier
```

The original dependency versions have not been verified; use the repository's lockfile when available.

### 3. Configure MySQL

Create the `weblibrary` database and import the original schema before running the application. Creating an empty database alone is not sufficient.

Create a local `.env` file in the project root:

```dotenv
DB_HOST=localhost
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=weblibrary
DB_PORT=3307
PORT=3004
```

Adjust the database port to match your MySQL installation. Use a dedicated database account rather than a root account where possible, and keep `.env` out of version control.

### 4. Start the application

```bash
node index.js
```

Open [http://localhost:3004](http://localhost:3004) in your browser. The server falls back to port `3000` if `PORT` is not configured.

These instructions are based on the source code; a clean installation has not been independently tested.

## Application Routes

| Base route | Module |
| --- | --- |
| `/` | Public homepage, sign-in and registration |
| `/api/users` | User account management |
| `/api/books` | Book catalog, search and borrowing |
| `/api/authors` | Author management |
| `/api/genres` | Genre management |
| `/api/bookGenres` | Book–genre associations |
| `/api/transactions` | Borrowing transaction management |
| `/api/comments` | Reviews and ratings |
| `/api/fines` | Fine management |
| `/api/notifications` | Reminder records and personal notifications |
| `/api/images` | Image management |

The application combines server-rendered pages and JSON endpoints. Not every endpoint follows REST conventions.

## Implemented Business Rules

- Borrowing records are assigned a due date one calendar month after creation.
- The transaction service checks book and user existence, available quantity and duplicate active loans.
- Transaction-based reminder records are generated with a reminder date 14 days after the issue date.
- Manually created fines have an initial amount of 40 (currency unspecified) and an unpaid status.
- Marking a fine as paid records its payment date; this is status tracking, not an online payment integration.
- Author and genre deletion services check for existing book associations.
- The book upload interface previews images locally and checks JPEG, PNG and GIF MIME types and a 5 MiB file-size limit in the browser.

## Current Limitations and Future Improvements

BookWave is a learning and portfolio project, not a production-ready library platform. The current implementation demonstrates the core workflows, with the following areas requiring further development:

- Add secure password hashing, remove credential exposure from responses and templates, and implement session-based authentication and server-side role authorization.
- Strengthen request validation, CSRF protection, upload limits and file-content verification.
- Make borrowing, returning and inventory updates atomic and consistent across administrative and reader workflows.
- Resolve image MIME-type and model-mapping inconsistencies, and connect genre assignment to book creation.
- Align the manual notification form with the transaction-based reminder service and improve date handling.
- Add automated tests, pagination, accessible interface feedback and consistent Bootstrap dependencies.
- Provide a reproducible database setup and deployment configuration.

Reminder records are stored in the application; automated email, SMS or push delivery is not established. The original source has been reviewed statically, but the application has not been independently executed or tested as part of this documentation.

## Author

**Maya Halabi**  
[GitHub — mayahalabi](https://github.com/mayahalabi)

---

Developed as a full-stack software project demonstrating web development, relational database design, backend architecture and library management workflows.
