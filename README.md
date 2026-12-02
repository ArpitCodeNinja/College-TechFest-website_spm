
# 🎓 College TechFest Website

<p align="center">
  <b>A Central Digital Platform for Our College Technical Fest</b>
  <br>
  Discover events, explore schedules, register for competitions, and stay updated!
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Project-Team%20Project-blue?style=for-the-badge" alt="Project">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Domain-Web%20Development-purple?style=for-the-badge" alt="Domain">
  <img src="https://img.shields.io/badge/Database-MySQL-blue?style=for-the-badge" alt="Database">
</p>


---

## 📌 About The Project

**College TechFest Website** is a team-based web development project designed to create an online platform for our college's annual technical festival.

The website provides a single platform where students and visitors can explore technical and non-technical events, view schedules, register for competitions, and receive important announcements.

It also helps organisers manage event details and participant registrations efficiently.

## 🎯 Project Objectives

- Develop an attractive and responsive college fest website.
- Provide complete information about technical and cultural events.
- Allow students to register for different competitions.
- Display event schedules, dates, timings, and venues.
- Provide announcements and important updates.
- Maintain participant and event information in a database.
- Improve teamwork and project management skills.

## ✨ Main Features

| Feature | Description |
|---|---|
| 🏠 Home Page | Introduction, fest highlights and banners |
| 📖 About Us | Information about the college fest |
| 🎯 Events | Technical and non-technical events |
| 📝 Registration | Online participant registration |
| 📅 Schedule | Event dates, timings and venues |
| 🖼️ Gallery | Fest photographs and memories |
| 📢 Announcements | Important notifications |
| 📞 Contact Us | Contact information |
| 🔐 Admin Panel | Manage events and registrations |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Interactive functionality |
| Bootstrap | Responsive design |
| PHP | Backend development |
| MySQL | Database management |
| Git & GitHub | Version control and collaboration |
| VS Code | Code editor |

---

## 🏗️ Project Structure

```text
college-techfest-website/
│
├── index.html
├── about.html
├── events.html
├── schedule.html
├── gallery.html
├── contact.html
│
├── assets/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│
├── admin/
│   ├── dashboard.php
│   ├── manage_events.php
│   └── registrations.php
│
├── backend/
│   ├── db_connection.php
│   ├── register.php
│   └── login.php
│
├── database/
│   └── schema.sql
│
├── docs/
│   ├── requirements.md
│   ├── project-plan.md
│   └── diagrams/
│
└── README.md
```

---

## 🧩 Five Main Project Structures / Modules

### 1. Project Planning and Requirement Analysis
- Define project objectives and scope.
- Identify target users.
- Collect functional and non-functional requirements.
- Prepare Work Breakdown Structure (WBS).
- Assign responsibilities to team members.

### 2. UI/UX Design
- Create website wireframes.
- Design homepage and navigation bar.
- Select colours, fonts, and layouts.
- Create responsive page designs.
- Prepare the website prototype.

### 3. Frontend Development
- Develop homepage.
- Create About Us and Events pages.
- Develop Registration and Schedule pages.
- Create Gallery and Contact pages.
- Implement responsive layouts.

### 4. Backend and Database Development
- Create MySQL database.
- Design database tables.
- Implement participant registration.
- Connect frontend with backend.
- Develop admin functionality.

### 5. Testing and Deployment
- Perform functionality testing.
- Test registration forms.
- Check database connectivity.
- Fix bugs and errors.
- Deploy the website.
- Prepare final documentation.

---

## 📅 Project Planning – Tasks and Activities

| Task ID | Main Task | Activities | Duration |
|---|---|---|---|
| 1 | Project Initiation | Project idea, objectives, scope and team formation | 2 Days |
| 2 | Requirement Analysis | Requirement collection and analysis | 3 Days |
| 3 | Project Planning | WBS, timeline and task allocation | 2 Days |
| 4 | UI/UX Design | Wireframes, layouts and prototypes | 4 Days |
| 5 | Database Design | ER diagram, tables and relationships | 3 Days |
| 6 | Frontend Development | HTML, CSS and JavaScript development | 6 Days |
| 7 | Backend Development | PHP and server-side functionality | 6 Days |
| 8 | Database Integration | Connect website with MySQL | 3 Days |
| 9 | Testing | Functional testing and bug fixing | 4 Days |
| 10 | Deployment | Hosting and website configuration | 2 Days |
| 11 | Documentation | README and final project report | 2 Days |
| 12 | Final Review | Project demonstration and submission | 1 Day |

### 📍 Project Milestones

- M1 – Project requirements completed.
- M2 – UI/UX design completed.
- M3 – Database design completed.
- M4 – Frontend development completed.
- M5 – Backend integration completed.
- M6 – Testing and deployment completed.
- M7 – Final project submission.

---

## 🗄️ Database Design – MySQL

### Database Name

`college_techfest`

### 1. Create Database

```sql
CREATE DATABASE college_techfest;

USE college_techfest;
```

### 2. Users Table

Stores participant information.

```sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    phone VARCHAR(20),
    college_name VARCHAR(150),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Events Table

Stores information about technical and non-technical events.

```sql
CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    event_name VARCHAR(150) NOT NULL,
    category VARCHAR(60) NOT NULL,
    description TEXT,
    event_date DATE,
    start_time TIME,
    end_time TIME,
    venue VARCHAR(150),
    registration_fee DECIMAL(10,2) DEFAULT 0.00,
    max_participants INT
);
```

### 4. Registrations Table

Stores participant registrations for different events.

```sql
CREATE TABLE registrations (
    registration_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    registration_status ENUM(
        'Pending',
        'Confirmed',
        'Cancelled'
    ) DEFAULT 'Pending',

    FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE,

    FOREIGN KEY (event_id)
        REFERENCES events(event_id)
        ON DELETE CASCADE,

    UNIQUE (user_id, event_id)
);
```

### 5. Announcements Table

Stores important fest announcements.

```sql
CREATE TABLE announcements (
    announcement_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(180) NOT NULL,
    message TEXT NOT NULL,
    published_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

### Insert Sample Events

```sql
INSERT INTO events
(event_name, category, description, event_date,
 start_time, end_time, venue, registration_fee,
 max_participants)
VALUES
('Code Sprint', 'Technical',
 'Programming competition',
 '2027-02-10', '10:00:00', '13:00:00',
 'Computer Lab 1', 0, 100),

('Robo Race', 'Technical',
 'Robotics racing competition',
 '2027-02-10', '14:00:00', '16:00:00',
 'Main Ground', 50, 40),

('Tech Quiz', 'Technical',
 'Technology based quiz competition',
 '2027-02-11', '11:00:00', '12:30:00',
 'Seminar Hall', 0, 80);
```

### Display All Events

```sql
SELECT * FROM events;
```

### Display Participant Registrations

```sql
SELECT
    users.full_name,
    users.email,
    events.event_name,
    registrations.registration_status
FROM registrations
JOIN users
ON registrations.user_id = users.user_id
JOIN events
ON registrations.event_id = events.event_id;
```

### Count Participants Per Event

```sql
SELECT
    events.event_name,
    COUNT(registrations.registration_id)
    AS total_participants
FROM events
LEFT JOIN registrations
ON events.event_id = registrations.event_id
GROUP BY events.event_id, events.event_name;
```

---

## ⚙️ How To Run The Project

1. Install **XAMPP** on your computer.
2. Clone the GitHub repository.

```bash
git clone https://github.com/ArpitCodeNinja/college-techfest-website.git
```

3. Move the project folder into the XAMPP `htdocs` directory.
4. Start Apache and MySQL from XAMPP.
5. Open phpMyAdmin.
6. Create the `college_techfest` database.
7. Import the `database/schema.sql` file.
8. Configure the database connection in `backend/db_connection.php`.
9. Open your browser.

```text
http://localhost/college-techfest-website/
```

---

## 👥 Team Responsibilities

| Team Role | Responsibilities |
|---|---|
| Project Manager | Planning, scheduling and coordination |
| UI/UX Designer | Website layout and interface design |
| Frontend Developer | HTML, CSS and JavaScript |
| Backend Developer | PHP and server-side logic |
| Database & Testing | MySQL, database integration and testing |

---

## 🧪 Testing Checklist

- [ ] Homepage loads correctly.
- [ ] Navigation links work properly.
- [ ] Events display correctly.
- [ ] Registration form accepts valid details.
- [ ] Duplicate registrations are prevented.
- [ ] Database connection works.
- [ ] Website is responsive.
- [ ] Admin panel is protected.
- [ ] Website works after deployment.

---

## 🚀 Future Enhancements

- Online payment integration.
- Email confirmation for registration.
- QR code-based entry system.
- Digital participation certificates.
- Admin dashboard and analytics.
- Event search and category filters.
- Team-based event registration.

---

## 🤝 Team Collaboration

We use GitHub for collaborative development and version control.

Team members should:

1. Create separate branches for their assigned tasks.
2. Commit changes regularly.
3. Use meaningful commit messages.
4. Test their code before pushing.
5. Create pull requests for reviewing changes.

---

## 📜 Project Information

| Detail | Information |
|---|---|
| Repository Name | college-techfest-website |
| Project Type | Team Project |
| Project Domain | Web Development |
| Database | MySQL |
| Purpose | College Technical Festival Management |
| Development Status | In Progress |

---

<p align="center">
  <b>🎉 College TechFest Website</b>
  <br>
  Built with ❤️ by Our Project Team
  <br><br>
  <i>Innovate • Collaborate • Celebrate</i>
</p>
