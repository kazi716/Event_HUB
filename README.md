# 📘 Event HUB – Event Management System

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat&logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat)

Event HUB is a complete event management platform built using PHP and MySQL.
It allows admins to create and manage events, while users can register, view details, and track participation.
This project is ideal for event organizations, clubs, colleges, seminars, and workshops.

---

## 🌐 Live Demo

🔗 **[event-hub-wvnt.vercel.app](https://event-hub-wvnt.vercel.app/)**

📹 **[Watch Demo Video](https://screenapp.io/app/v/cs2qhILKs8)**

---

## 🚀 Project Overview

Event HUB provides an easy-to-use system to organize events efficiently.
It includes complete event listings, attendee registrations, admin dashboard, and a responsive frontend UI.

---

## ⭐ Key Features

- ✔ Add, edit, update, and delete events
- ✔ User event registration
- ✔ Event categories & details
- ✔ Admin dashboard
- ✔ Responsive Bootstrap UI
- ✔ Secure PHP & MySQL backend
- ✔ Clean folder structure

---

## 🛠 Technologies Used

| Part      | Technology                        |
|-----------|-----------------------------------|
| Frontend  | HTML, CSS, JavaScript, Bootstrap  |
| Backend   | PHP (Core PHP)                    |
| Database  | MySQL                             |
| Server    | Apache (XAMPP)                    |

---

## 📁 Folder Structure
Event_HUB/
├── Frontend/          ← HTML, CSS, JS files
├── Backend/           ← PHP files and API logic
├── database/          ← SQL dump file (event_hub.sql)
├── config.php         ← Database configuration
└── README.md
---

## ⚙️ Installation & Setup

### 1️⃣ Install Required Software

Install **XAMPP**: [https://www.apachefriends.org/](https://www.apachefriends.org/)

It includes Apache Server, PHP, and MySQL.

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/amitpaul2004/Event_HUB.git
```

Move the folder to:
C:\xampp\htdocs\Event_HUB
### 3️⃣ Import the Database

1. Open XAMPP → Start **Apache** and **MySQL**
2. Visit: [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
3. Create a database: `event_hub`
4. Click **Import** → Choose `database/event_hub.sql`
5. Click **Go**

### 4️⃣ Configure Database

Open `config.php` and set:

```php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "event_hub";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
?>
```

### 5️⃣ Run the Project

Open your browser and visit:
http://localhost/Event_HUB/
---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feat/your-feature`)
3. Commit your changes (`git commit -m "feat: add your feature"`)
4. Push to your branch (`git push origin feat/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

Made with ❤️ by [amitpaul2004](https://github.com/amitpaul2004)