# 🎓 Online Learning System  
## *Empowering Education Through Technology*

![Project Status](https://img.shields.io/badge/status-Operational-brightgreen?style=for-the-badge)
![PHP Version](https://img.shields.io/badge/PHP-8.x-blue?style=for-the-badge&logo=php)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-orange?style=for-the-badge&logo=mysql)
![License](https://img.shields.io/badge/license-MIT-purple?style=for-the-badge)

<div align="center">
  <img src="https://media.tenor.com/4YQkH1JjvYAAAAAd/online-learning.gif" width="400" alt="Online Learning Animation">
  <p><em>"Education is the most powerful weapon which you can use to change the world."</em> — Nelson Mandela</p>
</div>

---

## 📋 Table of Contents
- [✨ Overview](#-overview)
- [🚀 Features](#-features)
- [⚙️ Technologies](#️-technologies)
- [🔧 Prerequisites](#-prerequisites)
- [🚀 Quick Start](#-quick-start)
- [👥 User Roles](#-user-roles)
- [📸 Screenshots](#-screenshots)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)
- [💬 Support](#-support)

---

## ✨ Overview

This project is a comprehensive **Online Learning System** built using **PHP** and **MySQL**. It provides a complete educational platform where users with different roles (students, instructors, and administrators) can interact with course content, track progress, and manage learning resources. The system is designed with a focus on usability, accessibility, and educational effectiveness.

---

## 🚀 Features

### 👤 User Management
- **Secure Registration & Login System**
- **Password Recovery**
- **Profile Management**
- **Role-Based Access Control**

### 📚 Course Management
- **Course Creation & Categorization**
- **Content Upload (Text, Images, Videos)**
- **Course Enrollment Tracking**
- **Progress Monitoring**
- **Certificate Generation**

### 🔒 Role-Based Access Control
| Role | Permissions | Key Features |
|------|-------------|--------------|
| **Administrator** | Full system access | User management, course approval, system configuration, analytics dashboard |
| **Instructor** | Course-specific access | Create/edit courses, manage enrolled students, grade assignments, track progress |
| **Student** | Learning-focused access | Browse/enroll in courses, track progress, submit assignments, receive certificates |

### 🎨 User Experience
- **Fully Responsive Design** (works on mobile, tablet, and desktop)
- **Intuitive Navigation System**
- **Dark/Light Mode Toggle**
- **Accessibility Features**
- **Notification System**

---

## ⚙️ Technologies

<div align="center">
  
| Category | Technologies |
|----------|--------------|
| **Frontend** | HTML5, CSS3, Bootstrap 5, JavaScript, jQuery |
| **Backend** | PHP 8.x, MySQL 8.0+ |
| **Server** | Apache (XAMPP), Nginx |
| **Tools** | phpMyAdmin, Git, VS Code |
| **Security** | Prepared Statements, Password Hashing, Session Management |

</div>

---

## 🔧 Prerequisites

Before setting up the Online Learning System, ensure you have the following installed:

- **XAMPP** (or similar PHP/MySQL environment)
- **Git** (for cloning the repository)
- **Web Browser** (Chrome, Firefox, or Edge recommended)
- **Basic understanding** of PHP, HTML, and SQL concepts

> **Note**: This system is designed to run on PHP 7.4+ and MySQL 5.7+, but is optimized for PHP 8.x and MySQL 8.0+.

---

## 🚀 Quick Start

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ethcocoder/php-online-education-system.git
   cd php-online-education-system
   ```

2. **Set up the database:**
   - Start XAMPP and ensure Apache and MySQL services are running
   - Open phpMyAdmin (http://localhost/phpmyadmin)
   - Create a new database named `online_learning_system`
   - Import the SQL file from the `/database` directory

3. **Configure environment:**
   - Rename `config.example.php` to `config.php` in the `/config` directory
   - Update the database credentials in `config.php`:
     ```php
     <?php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'root');
     define('DB_PASS', '');
     define('DB_NAME', 'online_learning_system');
     ?>
     ```

4. **Run the application:**
   ```bash
   # Using built-in PHP server
   php -S localhost:8000
   
   # Or copy the project folder to XAMPP's htdocs directory
   # and access via http://localhost/php-online-education-system
   ```

### Default Login Credentials

| Role | Username | Password |
|------|----------|----------|
| **Administrator** | `admin` | `Test@pass1` |
| **Instructor** | `instructor` | `instructor123` |
| **Student** | `student` | `student123` |

> **Security Note**: Please change the default passwords after the first login.

---

## 👥 User Roles

### 👨‍💼 Administrator
The administrator has complete control over the system:
- Manage all users (create, edit, delete accounts)
- Approve/reject instructor course submissions
- Configure system settings
- View comprehensive analytics and reports
- Manage categories and system-wide content

### 👨‍🏫 Instructor
Instructors can create and manage their educational content:
- Create, edit, and delete their own courses
- Upload course materials (videos, documents, quizzes)
- Manage enrolled students
- Grade assignments and track student progress
- Communicate with students through the messaging system

### 👨‍🎓 Student
Students can explore and engage with educational content:
- Browse and search courses by category
- Enroll in courses
- Track learning progress
- Complete assignments and quizzes
- Download course materials
- Receive course completion certificates

---

## 📸 Screenshots

<div align="center">
  
| Dashboard | Course View | User Management |
|-----------|-------------|-----------------|
| ![Dashboard](https://via.placeholder.com/400x250?text=Admin+Dashboard) | ![Course](https://via.placeholder.com/400x250?text=Course+Interface) | ![Users](https://via.placeholder.com/400x250?text=User+Management) |

| Student View | Course Creation | Progress Tracking |
|--------------|-----------------|-------------------|
| ![Student](https://via.placeholder.com/400x250?text=Student+Dashboard) | ![Creation](https://via.placeholder.com/400x250?text=Course+Creation) | ![Progress](https://via.placeholder.com/400x250?text=Progress+Tracking) |

</div>

---

## 🛡️ Security Features

- **Password Hashing**: All passwords are hashed using PHP's `password_hash()` function
- **SQL Injection Prevention**: Prepared statements used throughout the application
- **CSRF Protection**: Form tokens to prevent cross-site request forgery
- **Input Validation**: Server-side validation for all user inputs
- **Session Security**: Regenerated session IDs and secure cookie settings
- **Role Authorization**: Strict permission checks before allowing sensitive actions

---

## 🤝 Contributing

We welcome contributions to the Online Learning System! To contribute:

1. **Fork** the repository
2. Create a new **feature branch** (`git checkout -b feature/your-feature`)
3. **Commit** your changes (`git commit -am 'Add some feature'`)
4. **Push** to the branch (`git push origin feature/your-feature`)
5. Create a **Pull Request**

Please ensure your code follows PSR-12 coding standards and includes appropriate documentation.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Ethco Coders

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 💬 Support

For support, bug reports, or feature requests:

- **Create an issue** on the [GitHub repository](https://github.com/ethcocoder/php-online-education-system/issues)
- **Email** the development team: support@ethcocoder.com
- **Join our Discord** community: [![Discord](https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord)](https://discord.gg/ethcocoder)

---

<div align="center">
  
## 🌐 Connect with Ethco Coders
  
[![GitHub](https://img.shields.io/badge/GitHub-ethcocoder-181717?style=for-the-badge&logo=github)](https://github.com/ethcocoder)
[![Twitter](https://img.shields.io/badge/Twitter-@ethcocoder-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/ethcocoder)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ethco_Coders-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/company/ethco-coders)

</div>

---

<div align="center">
  
### 🙏 Acknowledgments
Special thanks to all contributors, educators, and students who have provided valuable feedback to improve this system.

<br/>

<p><b>Education is not the filling of a pail, but the lighting of a fire.</b> — William Butler Yeats</p>

<br/>

<p><em>Powered by Ethco Coders • Building Educational Technology for a Better Tomorrow • 2025</em></p>

</div>
