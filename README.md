# 🎓 AIU Student & Alumni Portal

A web portal that connects **Albukhary International University (AIU)** students and alumni through events, career opportunities, news and resources.

Group project for the courses **CCC2133, CCC2143 and CDE2223** (Project-Based Learning), showcased at a university exhibition. Forked from the team repository [NAYPAINGOO/Project-based-Learning-Project](https://github.com/NAYPAINGOO/Project-based-Learning-Project).

## Features
- **Home** with highlights of upcoming events, jobs and news
- **Register and login** for students and alumni
- **My Profile** page
- **Events**: upcoming alumni and university events
- **Careers**: job and internship listings
- **News & Stories** from the AIU community
- **Resources** for students and alumni
- **About** and **Contact / Feedback** pages

## Tech Used
- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP (REST-style endpoints)
- **Database:** MySQL

## Project Structure
```
├── index.html, about.html, events.html, jobs.html, news.html,
│   resources.html, contact.html, login.html, register.html, profile.html
├── css/style.css
├── js/          # page scripts (main, auth, events, jobs, home)
├── images/
└── api/
    ├── db.php                 # database connection
    ├── module1/               # authentication: register.php, login.php
    ├── module2/               # events: getevents.php
    ├── module3/               # careers: getjobs.php
    └── module4/               # news & feedback: getnews.php, send_feedback.php
```

## How to Run
1. Install [XAMPP](https://www.apachefriends.org/) (Apache + PHP + MySQL).
2. Copy the project folder into `htdocs/`.
3. Start Apache and MySQL, then create the database in phpMyAdmin.
4. Open `http://localhost/AIU-STUDENT-ALUMNI-PORTAL/` in your browser.

> The full backend implementation is in the [team repository](https://github.com/NAYPAINGOO/Project-based-Learning-Project).

## Team
Developed as a group project at Albukhary International University.
Team member: **Khin Pwint Yati Maung**
