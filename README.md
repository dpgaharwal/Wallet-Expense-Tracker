<h1 align="center">💼 Wallet Expense Manager 💼</h1>

<p align="center">
  <img alt="Static Badge" src="https://img.shields.io/badge/Spring%20Boot-darkgreen?style=for-the-badge">
  <img alt="Static Badge" src="https://img.shields.io/badge/React.js-blue?style=for-the-badge">
  <img alt="Static Badge" src="https://img.shields.io/badge/MySQL-red?style=for-the-badge">
  <img alt="Static Badge" src="https://img.shields.io/badge/CSS-purple?style=for-the-badge">
  <img alt="Static Badge" src="https://img.shields.io/badge/JWT-orange?style=for-the-badge">
</p>

## 📌 Table of Contents

1. [Overview](#overview)
2. [Setup Guide](#)
3. [Screenshots](#screenshots)

---

## 📖 Overview

This is a full-stack expense management application designed to help users efficiently track and manage their financial activities.

### 🔹 Key Features

- Built using **Spring Boot, React.js, and MySQL** for a complete end-to-end solution.
- Secure authentication system with **JWT-based login/signup**, password reset, and email verification.
- Personalized dashboard for users to monitor:
  - Income & expenses
  - Monthly summaries
  - Budget tracking
  - Recurring transactions
- Advanced transaction handling with **search, filtering, and pagination**.
- Admin panel to manage:
  - Users
  - Categories
  - Transactions

## How to run?

### Step 1: Fork and Clone the Repository

1. Fork the repository to your GitHub account.

2. Clone the forked repository to your local machine.

```sh
git clone https://github.com/<your-username>/Fullstack-Expense-Tracker
```

### Step 2: Setting up e-mail and database configurations

- Configure the following credentials in the [`application.properties`](https://github.com/dpgaharwal/Fullstack-Expense-Tracker/blob/main/backend/src/main/resources/application.properties) file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/YOUR_DATABASE_NAME
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.mail.username=YOUR_USERNAME
spring.mail.password=YOUR_PASSWORD
```

### Step 3: Run the backend.

- Run the backend application. It will automatically create the required tables.
- Add some custom data manually in the [categories](https://github.com/dpgaharwal/Fullstack-Expense-Tracker/blob/7ecea71aaeca4e26a4aafd02fd602abe4d9da67d/backend/src/main/java/com/fullStack/expenseTracker/models/Category.java#L13) table for both [type](https://github.com/dpgaharwal/Fullstack-Expense-Tracker/blob/7ecea71aaeca4e26a4aafd02fd602abe4d9da67d/backend/src/main/java/com/fullStack/expenseTracker/models/TransactionType.java#L13) `expense` and `income`.
- To start as admin, Insert a new user manually with role admin in [`users`](https://github.com/dpgaharwal/Fullstack-Expense-Tracker/blob/7ecea71aaeca4e26a4aafd02fd602abe4d9da67d/backend/src/main/java/com/fullStack/expenseTracker/models/User.java#L20) table.

### Step 4: Run the frontend

1. Navigate to [frontend direcory](https://github.com/dpgaharwal/Fullstack-Expense-Tracker/tree/main/frontend).

```
cd ./frontend
```

2. Install dependencies.

```
npm install
```

3. Run the app.

```
npm start
```

Access the application at [`http://localhost:3000/`](http://localhost:3000/).
To get started create a new account using your email.

## Screenshots

<img width="1905" height="927" alt="323459784-7637b70d-8b9f-485e-84f6-bce3c940f3f2" src="https://github.com/user-attachments/assets/53248291-b08a-4a3d-9a1f-f09c2e7b5815" />

<img width="1901" height="918" alt="323459796-f58e2e13-7db4-439a-b371-ce9b6e5838c7" src="https://github.com/user-attachments/assets/aadba70f-64d6-4c1f-b424-f5fb1d42a5d8" />

<img width="1909" height="963" alt="323459804-dbcfdbd2-d515-4197-b5ff-11ba0aed2dcf" src="https://github.com/user-attachments/assets/3d41ea3a-29e5-4e10-9613-0e35ec6c8746" />

<img width="1909" height="963" alt="323459804-dbcfdbd2-d515-4197-b5ff-11ba0aed2dcf" src="https://github.com/user-attachments/assets/6a9deecf-0adb-4dc1-b864-a282047af76f" />

<img width="1899" height="921" alt="323459812-9d271a52-1444-4739-afe4-f51aa616d55e" src="https://github.com/user-attachments/assets/67116385-fd1b-4ba9-9e9d-81293a7a0ca6" />



User's Stuff


<img width="1903" height="975" alt="324421868-a8e6d65b-626f-493e-922d-dd7c26d8294c" src="https://github.com/user-attachments/assets/1d458b14-6855-44db-9bd9-7c922b7dbb35" />

<img width="1903" height="973" alt="324421983-ed01d05e-cead-43c5-8959-6b64615fee43" src="https://github.com/user-attachments/assets/eba96726-76f5-4506-9ac8-7dc1147482af" />

<img width="1909" height="971" alt="324422008-40ab0b82-b38d-4a19-9044-d226e3f345ed" src="https://github.com/user-attachments/assets/f28926fe-1ba6-4820-871d-a4ba496ba614" />

<img width="1905" height="979" alt="324422041-8f8bef4e-6735-464f-a180-f2bc17633b1b" src="https://github.com/user-attachments/assets/56222e4c-f2f3-4f53-b301-08279ef1bb55" />

<img width="1906" height="976" alt="324422071-994d23f0-e7c1-42a6-9571-44fd4353396e" src="https://github.com/user-attachments/assets/aec2d4b2-d478-4806-8f87-59834c049771" />

<img width="1903" height="972" alt="324422170-7e43cb13-6187-4af0-8900-66afef908f66" src="https://github.com/user-attachments/assets/51c5312d-a63b-4482-a1d4-fd844f74f3ba" />

<img width="1908" height="972" alt="324422210-1b308447-f5ef-4f26-826b-0e9f42e5914f" src="https://github.com/user-attachments/assets/6d307730-9063-4034-aed6-2a592fe73f31" />


Admin's Stuff


<img width="1901" height="919" alt="323460242-06454812-f542-4404-b9bf-e7d9b96b043d" src="https://github.com/user-attachments/assets/7e8977e9-bc52-4dc4-9da8-d0df9cd81151" />

<img width="1902" height="920" alt="323460267-a024fadc-5f6a-4e3f-96f6-f38dd1f6b477" src="https://github.com/user-attachments/assets/c49e3289-96c1-4c4b-a69f-5a754584d5db" />

<img width="1901" height="917" alt="323460313-5e93095e-f4be-4245-b3a4-8653cd9fea27" src="https://github.com/user-attachments/assets/b46793da-6de3-47cf-8ea3-4ad364a15bd1" />

<img width="1898" height="919" alt="323460358-5d40498e-ec3b-4559-ba15-efdf9c248d22" src="https://github.com/user-attachments/assets/f1a4ef7e-2224-4eca-b3b2-976b9da27fe2" />

<img width="1897" height="922" alt="323461118-aa94d2da-0080-421b-a191-d2ff9fb4472f" src="https://github.com/user-attachments/assets/d9289265-70fe-4cef-9294-7ea3d002c05b" />

<img width="1902" height="919" alt="323461122-6cb49c2c-8317-4cec-ad16-b9496d97b16f" src="https://github.com/user-attachments/assets/e8b6a49d-6032-46c0-a682-55e4497964a8" />
