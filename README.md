# 🛒 Online Retail Application Management System

![Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1a0a2e&height=200&section=header&text=Online%20Retail%20System&fontSize=48&fontColor=ff6b6b&animation=twinkling&fontAlignY=35&desc=Full-Stack%20E-Commerce%20Management%20Platform&descAlignY=55&descColor=ffb4b4)

<p align="center">
  <img src="https://img.shields.io/badge/Backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</p>

---

## 📌 Project Overview

This application simulates a real-world **e-commerce environment** with features for both customers and administrators. It enables customers to browse products, manage their shopping carts, place orders, and view invoices. Administrators can manage users, products, inventory, and orders.

---

## 🎯 Objectives

```
✔ Implement real-world database engineering principles (ER modeling, normalization)
✔ Design a secure and efficient relational database system
✔ Develop a user-friendly and responsive interface
✔ Enable role-based authentication and authorization
✔ Provide complete e-commerce functionality including checkout and order history
```

---

## 🛠️ Tech Stack

| Layer | Technology Used |
|---|---|
| **Frontend** | HTML, CSS, Bootstrap, JavaScript |
| **Backend** | Python (Flask Framework) |
| **Database** | MySQL |
| **Others** | Font Awesome, Flask-MySQLdb, Jinja2 Templates |

---

## 🔐 Key Features

### 👤 User Features
- ✅ Register/Login with role selection
- ✅ Browse products with images
- ✅ Add items to cart and checkout
- ✅ View order history and invoice

### 🔧 Admin Features
- ✅ Admin dashboard
- ✅ Add/Edit/Delete Products
- ✅ Manage Users
- ✅ Track orders and generate invoices

---

## 🧱 Database Design

- Properly normalized tables (**UNF → 3NF**)
- Entities: `users`, `products`, `cart`, `orders`, `order_items`, `invoices`
- ER Diagram and relational schema included in documentation

---

## 📸 Screenshots

| Page | Description |
|---|---|
| 🔑 Login / Register | Authentication screens |
| 📊 Admin Dashboard | Management overview |
| 🛍️ Product Listings | Browse catalog with images |
| 🛒 Cart & Checkout | Order placement flow |
| 🧾 Invoice Page | Generated order invoice |

> Screenshots available in the `/screenshots` folder

---

## 📁 Project Structure

```
online-retail-app/
├── app.py                  # Main Flask application
├── database/
│   └── retail_store.sql    # Database schema
├── screenshots/            # UI screenshots
├── requirements.txt        # Dependencies
└── README.md                # Project documentation
```

---

## ✅ Requirements

```
Flask==2.2.5
Flask-MySQLdb==1.0.1
mysqlclient==2.2.0
Werkzeug==2.2.3
```

---

## 🚀 Installation & Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/online-retail-app.git
cd online-retail-app
```

### Step 2: Create & Activate Virtual Environment
```bash
python -m venv venv
```

- On **Windows**:
  ```bash
  venv\Scripts\activate
  ```
- On **macOS/Linux**:
  ```bash
  source venv/bin/activate
  ```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Setup MySQL Database
- Create a database named `retail_store`
- Import the SQL schema provided in `/database/retail_store.sql`

### Step 5: Run the Application
```bash
python app.py
```

### Step 6: Visit in Browser
> Navigate to `http://127.0.0.1:5000`

---

## 🧠 Key Learnings

- ✅ Practical experience in ER modeling and database normalization
- ✅ Role-based authentication improves security and access control
- ✅ Flask + Jinja2 enables rapid, maintainable web development
- ✅ Structured invoice/order systems require careful relational design

---

## 📄 License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).

---

<p align="center">
  ⭐ If you found this project helpful, please <strong>star the repo</strong> and share it!
</p>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:1a0a2e,100:0d1117&height=120&section=footer&fontColor=ff6b6b)
