# 🩸 Blood Bank Management System

A web-based **Blood Bank Management System** developed using PHP and MySQL to manage blood donor information and support donor registration, donor listing, and blood donor searches.

The system provides a centralized platform for maintaining donor records and making donor information easier to manage.

## 📌 Project Overview

The Blood Bank Management System is designed to simplify the management of blood donor information through a web-based application.

It includes user-facing pages for donor registration, login, donor listing, blood search requests, and profile management, along with an administrative section.

The project uses PHP for server-side development and MySQL for database management.

## 🎯 Objectives

- Develop a centralized system for managing blood donor information.
- Simplify donor registration and information management.
- Provide functionality to search and view donor records.
- Organize blood bank operations through a web-based interface.
- Maintain donor information using a MySQL database.

## ✨ Key Features

- **Donor Registration:** Allows users to register as blood donors.
- **User Login:** Provides user authentication functionality.
- **Donor Listing:** Displays available donor records.
- **Search Donors:** Provides donor search functionality.
- **Blood Request:** Includes functionality for blood-related requests.
- **User Profile:** Allows users to access their profile.
- **Password Management:** Includes a password change feature.
- **Admin Panel:** Provides a separate administrative section.
- **Contact Page:** Provides a contact interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend functionality |
| PDO | PHP database connectivity |
| XAMPP | Local development environment |

## 📂 Project Structure

```text
blood-bank-management-system/
│
├── admin/                  # Admin module
├── css/                    # Stylesheets
├── images/                 # Image assets
├── includes/               # Shared PHP files
│   ├── config.php          # Local database configuration
│   ├── header.php
│   ├── footer.php
│   └── slider.php
│
├── js/                     # JavaScript files
├── webfonts/               # Font assets
│
├── about.php
├── change-password.php
├── contact.php
├── contact-blood.php
├── donor-list.php
├── index.php
├── login.php
├── logout.php
├── profile.php
├── request-received.php
├── search-donor.php
└── sign-up.php
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

- XAMPP
- PHP
- MySQL
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/shivamyelnare/blood-bank-management-system.git
```

### Step 2: Move the Project

Copy the project folder into the XAMPP `htdocs` directory.

```text
C:/xampp/htdocs/blood-bank-management-system/
```

Ensure the PHP application files and folders retain their original structure.

### Step 3: Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Create the Database

1. Open `http://localhost/phpmyadmin/`.
2. Create a database named `bbdms`.
3. Import the sanitized SQL database provided in the repository under the `database/` directory.

### Step 5: Configure Database Connection

Create `includes/config.php` using the example configuration provided in the repository.

Update the database settings according to your local MySQL configuration.

### Step 6: Run the Application

Open the following URL in your browser:

```text
http://localhost/blood-bank-management-system/
```

The application should now be accessible locally.

## 🗄️ Database

The application uses MySQL to store and manage its data.

Database name: `bbdms`

The database SQL file will be provided in the `database/` directory.

## 🔐 Security Notes

- Database credentials are not included in the public repository.
- Use sanitized sample data for database demonstrations.
- Never publish real donor information or personal records.
- Configure your own local database credentials before running the application.

## 🚀 Future Improvements

- Implement OTP-based authentication.
- Add email and SMS notifications.
- Introduce blood stock availability management.
- Add advanced donor filtering and search.
- Improve the administrative dashboard.
- Develop a responsive mobile-friendly interface.
- Add improved security and data validation.

## 👨‍💻 Developer

**Shivam Yelnare**

B.Tech – Computer Science and Engineering

**Technical Interests:** Data Science, Data Analytics, Python, SQL, Web Development and Machine Learning.

- GitHub: https://github.com/shivamyelnare
- Project Repository: https://github.com/shivamyelnare/blood-bank-management-system

## 📄 License

This project is intended for educational and portfolio purposes. Check the original source-code license and retain the required attribution before redistributing or modifying it.
