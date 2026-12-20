# 🎓 AIU Alumni Portal

A full-stack web portal that connects **Albukhary International University (AIU)** alumni with the university and with each other. Alumni can find jobs, register for events and read announcements; administrators manage all content from a dashboard.

![AIU Alumni Portal home page](screenshots/home.png)

| Login | About |
|---|---|
| ![Login page](screenshots/login.png) | ![About page](screenshots/about.png) |

Group project for **CCC2133, CCC2143 and CDE2223** (Project-Based Learning), demonstrated at a university exhibition. Team repository: [NAYPAINGOO/Project-based-Learning-Project](https://github.com/NAYPAINGOO/Project-based-Learning-Project).

## Features

### Alumni (user) area
- **Register and log in**; new accounts need admin approval before first login
- **Dashboard** with a personal overview
- **Job opportunities**: browse jobs posted by partner companies and apply
- **My Applications**: track the status of job applications
- **Events**: view and register for alumni events
- **Announcements** from the university
- **Profile**: update personal details
- **Feedback** form to the alumni office

### Admin area
- **Admin dashboard** with portal statistics
- Manage **alumni accounts** (approve or reject registrations)
- Manage **jobs**, **companies**, **events**, **announcements** and **academic programs**
- Manage **event and announcement categories**
- Review **feedback** from alumni

## Tech Used
- **Backend:** PHP (procedural, MySQLi with prepared statements)
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Auth:** PHP sessions with user and admin roles

## Database
The app uses a MySQL database named `aiu_alumni_portal` with these tables:

`ALUMNI` · `ACCOUNT` · `PROGRAM` · `COMPANY` · `JOB` · `JOB_APPLICATION` · `EVENT` · `EVENT_CATEGORY` · `EVENT_REGISTRATION` · `ANNOUNCEMENT` · `ANNOUNCEMENT_CATEGORY` · `FEEDBACK`

## Project Structure
```
├── index.php, about.php, contact.php      # public pages
├── login.php, register.php, logout.php    # authentication
├── config/
│   ├── db.php        # database connection + role helpers
│   └── auth.php      # login / registration logic
├── includes/         # shared header and footer
├── user/             # alumni dashboard, jobs, applications, events, profile, feedback
├── admin/            # admin dashboard and management pages
├── assets/           # styles.css, script.js
└── uploads/          # profile photos, resumes, documents
```

## How to Run Locally
1. Install PHP 8+ and MySQL (for example via [XAMPP](https://www.apachefriends.org/)).
2. Start **MySQL**, then in phpMyAdmin create a database called `aiu_alumni_portal` with the tables listed above.
3. Check the connection settings in `config/db.php` (default: `root` with no password on `localhost`).
4. From the project folder, start PHP's built-in server:
   ```bash
   php -S localhost:8000
   ```
5. Open `http://localhost:8000/` in your browser.

> Pages link to each other with `../` paths, so the site must be served from the web root (as above), not from a subfolder of `htdocs`.

> **Demo login:** for exhibition demos, any approved account can also log in with the password `demo123` (see `config/auth.php`). The account named `admin` gets the admin role. Remove the `demo123` shortcut before any real deployment.

## Team
Built by a student team at Albukhary International University.
Team member: **Khin Pwint Yati Maung**
