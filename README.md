# 🛠️ Field Service Management System

A **Field Service Management (FSM)** web application built with **Laravel 11** and **Tailwind CSS** to efficiently manage field operations. The system helps businesses handle service requests, assign technicians, schedule jobs, track work orders, and manage customers from a centralized platform.

🔗 **Repository URL:**
[https://github.com/anuragkatenga-web/Field-Service-Management](https://github.com/anuragkatenga-web/Field-Service-Management)

---

## 📌 Project Overview

Field Service Management is designed for organizations that provide on-site services such as maintenance, repairs, and installations. This application improves operational efficiency by automating job assignments, tracking service progress, and maintaining customer and technician records.

---

## ✨ Key Features

* 📋 **Service Request Management**

  * Create and manage service requests
  * Track job status (Pending, In Progress, Completed)

* 👨‍🔧 **Technician Management**

  * Add and manage field technicians
  * Assign jobs to technicians efficiently

* 🗓️ **Job Scheduling**

  * Schedule and reschedule service jobs
  * Avoid conflicts and missed appointments

* 📍 **Work Order Tracking**

  * Monitor job progress in real time
  * Update work order details and completion status

* 👥 **Customer Management**

  * Maintain customer profiles
  * View service history and job records

* 📊 **Dashboard**

  * Overview of jobs, technicians, and service status
  * Better visibility into daily operations

---

## 🧱 Tech Stack

* **Backend:** Laravel 11
* **Frontend:** Blade Templates
* **Styling:** Tailwind CSS
* **Database:** MySQL
* **Authentication:** Laravel Authentication
* **Version Control:** Git & GitHub

---

## 🚀 Getting Started

Follow these steps to set up the project locally.

---

### ✅ Prerequisites

Make sure you have the following installed:

* PHP >= 8.2
* Composer
* Node.js & npm
* MySQL
* Git

---

### 📥 Installation

```bash
# Clone the repository
git clone https://github.com/anuragkatenga-web/Field-Service-Management.git

# Navigate to the project directory
cd Field-Service-Management
```

---

### 📦 Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node dependencies
npm install
```

---

### ⚙️ Environment Configuration

Create a `.env` file by copying the example file:

```bash
cp .env.example .env
```

Update the database configuration in `.env`:

```env
DB_DATABASE=your_database_name
DB_USERNAME=your_database_user
DB_PASSWORD=your_database_password
```

Generate the application key:

```bash
php artisan key:generate
```

---

### 🗄️ Database Setup

Run migrations to create database tables:

```bash
php artisan migrate
```

(Optional) Seed the database:

```bash
php artisan db:seed
```

---

### ▶️ Run the Application

```bash
# Start Laravel development server
php artisan serve

# Compile frontend assets
npm run dev
```

Visit the application at:

```
http://127.0.0.1:8000
```

---

## 📁 Project Structure

```bash
Field-Service-Management/
│
├── app/
├── database/
├── public/
├── resources/
│   ├── views/
│   └── css/
├── routes/
├── tests/
├── .env.example
├── composer.json
├── package.json
└── README.md
```

---

## 🎨 UI & Styling

* Built using **Tailwind CSS**
* Responsive design for desktop and mobile
* Clean and modern UI components

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch (`feature/your-feature`)
3. Commit your changes
4. Push to your fork
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.
See the `LICENSE` file for more details.

---

## 👤 Author

* **Anurag Katenga**
* **GitHub:** [https://github.com/anuragkatenga-web](https://github.com/anuragkatenga-web)
