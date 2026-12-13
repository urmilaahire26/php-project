# 🌐 PHP Web Form Submission & Database Integration

A dynamic web application developed using the **LEMP Stack (Linux, Nginx, MariaDB, PHP)** and deployed on an AWS EC2 Linux server.

This project allows users to submit their information through a signup form. PHP processes the submitted information and stores it in a MariaDB database.

---

## 📌 Project Overview

The main purpose of this project is to understand how frontend forms, backend processing, database connectivity, and web servers work together to build a dynamic web application.

## 🛠️ Technologies Used

- 🐧 **Linux (Amazon Linux 2023)** – Operating system
- 🌐 **Nginx** – Web server
- 🐘 **PHP** – Backend programming
- 🗄️ **MariaDB** – Database management
- 🔌 **PHP MySQL Native Driver (mysqlnd)** – Database connectivity
- 🎨 **HTML** – Frontend development
- ☁️ **AWS EC2** – Cloud hosting
- 📂 **Git & GitHub** – Version control

## 📝 Application Features

- User-friendly signup form.
- Collects Name, Email, Website, Comment, and Gender.
- PHP-based form submission and processing.
- Stores submitted information in MariaDB.
- Displays a successful submission message.
- Database record verification.

## 🔄 How the Application Works

1. The user opens the signup form in a web browser.
2. The user enters the required information.
3. The form sends the data to the PHP backend (`submit.php`).
4. PHP processes the submitted information.
5. PHP communicates with MariaDB using the MySQL Native Driver.
6. The information is stored in the `users` table.
7. The application displays the submission result.

## 🏗️ LEMP Stack Architecture

**LEMP stands for:**

- **L** – Linux
- **E** – Nginx
- **M** – MariaDB
- **P** – PHP

These components work together to host and run the dynamic web application on an AWS EC2 instance.

## 📸 Project Screenshots

### 1️⃣ Signup Form

The signup page allows users to enter their personal information, including name, email, website, comment, and gender.

![Signup Form](screenshots/signup-form.png)

### 2️⃣ Successful Form Submission

After submitting the form, PHP processes the information and displays a success message along with the submitted details.

![Successful Submission](screenshots/submission-success.png)

### 3️⃣ AWS EC2 Server Configuration

The screenshot shows the Linux terminal commands used to update the server, install the required packages, start services, and clone the GitHub repository.

![AWS EC2 Setup](screenshots/ec2-setup-history.png)

### 4️⃣ PHP MySQL Connector Installation

The PHP MySQL Native Driver (`mysqlnd`) is installed to enable communication between PHP and the MariaDB database.

![PHP MySQL Connector](screenshots/php-mysql-connector.png)

## 🗄️ Database Information

| Details | Description |
|---|---|
| Database Name | `FCT` |
| Table Name | `users` |
| Primary Key | `id` |
| Storage | MariaDB |

**Database Fields:**

- `id` – Unique record ID
- `name` – User's name
- `email` – Email address
- `website` – Website URL
- `comment` – User comment
- `gender` – Selected gender

## ☁️ AWS Deployment

The application was deployed on an AWS EC2 Linux instance.

**Application directory:**

`/usr/share/nginx/html/php-project`

**Application URL format:**

`http://YOUR-EC2-PUBLIC-IP/php-project/signup.html`

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Linux server administration.
- Installing and configuring Nginx, PHP, and MariaDB.
- Working with PHP and HTML forms.
- Database creation and management.
- PHP and MariaDB connectivity.
- Deploying web applications on AWS EC2.
- Using Git and GitHub for project management.

## 🔮 Future Enhancements

- Improve the signup form using CSS.
- Add input validation and error handling.
- Implement secure database queries using prepared statements.
- Add update and delete functionality.
- Configure HTTPS for secure communication.

## ✅ Conclusion

This project demonstrates the successful implementation of a PHP-based dynamic web application using the LEMP stack.

It helped me understand the integration of frontend development, backend programming, database management, Linux server configuration, and AWS cloud deployment.

---

### 👩‍💻 Project Information

- **Project Category:** Web Development & Database Integration
- **Architecture:** LEMP Stack
- **Backend:** PHP
- **Frontend:** HTML
- **Database:** MariaDB
- **Web Server:** Nginx
- **Cloud Platform:** AWS EC2
