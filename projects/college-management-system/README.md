<div align="center">

# College Management System

**Full-stack student records: React front end, Flask REST API, MySQL database.**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-D63AFF?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

## The problem
Student records kept by hand are slow to search and easy to get wrong.

## Highlights
- **Create, read, update, delete and search** student records
- **Admin login** with bcrypt password hashing and tokens that expire after 4 hours
- **Parameterized SQL queries**
- **Layered backend:** routes, models and database connection kept separate

## How it works
```mermaid
flowchart LR
  U["React app"] -- "REST + JSON" --> API["Flask API"] --> M["Models"] --> DB[("MySQL")]
  U -- "username and password" --> API
  API -- "signed token" --> U
```

## API
| Method | Path | Purpose |
|---|---|---|
| POST | `/admin/login` | Sign in and receive a token |
| GET | `/search` | Search by name or stream |
| GET, POST | `/students` | List or add students |
| GET, PUT, DELETE | `/students/<id>` | View, edit or remove a student |

## Run it
1. Run `db/init.sql` in MySQL.
2. Backend:
   ```powershell
   cd backend
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   $env:DB_PASSWORD = "your MySQL password"
   $env:JWT_SECRET = "a long random value"
   python scripts/create_admin.py
   python app.py
   ```
3. Frontend:
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

## Known limitation
The student routes do not check the login token on the server yet, so anyone who can reach the API can change records. Do not deploy it as it is.
**Next step:** protect those routes with the existing `jwt_required` decorator.

---

[Back to all projects](../../README.md) · Built by [Asmita Mukherjee](https://github.com/AsmitaM17) · [LinkedIn](https://linkedin.com/in/asmita-mukherjee-job)
