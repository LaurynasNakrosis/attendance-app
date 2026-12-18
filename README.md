# AttendEase: backend API

The backend for **AttendEase**, a student attendance monitoring system I built as my final-year Computer Science project at Kingston University.

**Frontend:** [attendance-frontend](https://github.com/LaurynasNakrosis/attendance-frontend) (React)

## What it does

A REST API that the React frontend uses to record and look up attendance: students, lecturers, modules, classes, rooms and who attended which lecture.

## Tech stack

Node.js · Express · MySQL (mysql2) · Moment.js

## API

All endpoints are under `/api`:

| Route | Data |
| --- | --- |
| `/api/users` | Students and lecturers |
| `/api/userType` | User roles |
| `/api/modules` | Course modules |
| `/api/usersmodules` | Which users are enrolled on which modules |
| `/api/class` | Scheduled classes (lectures) |
| `/api/classTypes` | Class types |
| `/api/room` | Rooms |
| `/api/attendance` | Attendance records |

## Running it locally

You need a MySQL database called `attendance`.

```bash
npm install
DB_HOST=localhost DB_USER=root DB_PSWD=yourpassword npm start
```

The server starts on port 5003 (or `PORT` if set). Then start the [frontend](https://github.com/LaurynasNakrosis/attendance-frontend).
