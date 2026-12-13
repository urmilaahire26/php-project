🌐 PHP Web Form Submission & Database Integration
A dynamic signup application built with the LEMP stack and deployed on an AWS EC2 Linux server. Users submit their details through an HTML form; PHP processes the form and stores the information in a MariaDB database.
📌 Project Overview
This project demonstrates how a web form, PHP backend, database, and web server work together. Nginx serves the application, PHP-FPM executes PHP scripts, and MariaDB stores submitted records.
🛠️ Technology Stack
- Linux (Amazon Linux 2023): Server operating system
- Nginx: Web server
- PHP / PHP-FPM: Server-side form processing
- MariaDB: Database
- PHP MySQL Native Driver (mysqlnd): PHP-to-database connectivity
- HTML: Signup form interface
- Git & GitHub: Source code management
- AWS EC2: Cloud hosting
🔄 Application Flow
1. A user opens signup.html in a browser.
2. The user enters their name, email, website, comment, and gender.
3. The form sends the information to submit.php.
4. PHP processes the submitted data and communicates with MariaDB.
5. The record is stored in the users table in the FCT database.
6. The application displays a submission result.
📸 Screenshots
📝 Signup Form

✅ Successful Form Submission

☁️ AWS EC2 Server Setup
The terminal history below shows the package installation, service setup, and cloning of the project repository.

🔌 PHP MySQL Connector Installation
The screenshot shows the successful installation of the PHP MySQL Native Driver package on Amazon Linux.

🚀 Deployment Summary
The application was deployed on an AWS EC2 instance using these main steps:
1. Updated the Linux package repositories and installed Nginx, MariaDB, PHP, and Git.
2. Started and enabled the Nginx, MariaDB, and PHP-FPM services.
3. Cloned the project repository into /usr/share/nginx/html.
4. Created the FCT database and the users table in MariaDB.
5. Installed the PHP MySQL Native Driver package (php8.5-mysqlnd) to enable PHP database connectivity.
6. Opened the signup page through the EC2 instance's public IP address.
Application directory: /usr/share/nginx/html/php-project

Signup page path: /php-project/signup.html
To access your own deployment, use http://<EC2-PUBLIC-IP>/php-project/signup.html and replace the placeholder with your instance's current public IP. The screenshots show the deployment as it appeared when they were captured.

🗄️ Database Structure
Database: FCT
Table: users
Column	Description
id	Auto-incremented record identifier
name	User's name
email	User's email address
website	Website URL
comment	User's comment
gender	Selected gender


🎓 Learning Outcomes
- Configuring a Linux-based EC2 server
- Installing and managing Nginx, MariaDB, and PHP-FPM
- Deploying application code from GitHub
- Creating a database and table in MariaDB
- Connecting PHP with a MySQL-compatible database using mysqlnd
- Testing form submission and checking stored records
🔮 Possible Improvements
- Add stronger server-side input validation and error handling.
- Use prepared statements for database queries.
- Add duplicate-email checks and record update/delete features.
- Improve the form styling and configure HTTPS.
Project category: Web Development & Database Integration
Architecture: LEMP (Linux, Nginx, MariaDB, PHP)
Deployment platform: AWS EC2
