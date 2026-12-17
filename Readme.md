💻 SQL PLAYGROUND

Practice SQL. Explore Databases. Master Queries.

SQL PLAYGROUND is a full-stack, web-based SQL practice platform built using the MERN stack. It provides an interactive environment where students and developers can write, execute, and experiment with SQL queries using predefined relational databases.

No local MySQL installation or database configuration is required to start practising through the hosted application.

🌐 Live Demo: "SQL Playground" (https://sqlpractice-playground.vercel.app/)

---

🚀 Features

📝 Interactive SQL Editor

- Write and execute SQL queries directly in the browser.
- Practise database operations in an interactive environment.
- View query execution results.
- Receive feedback when queries encounter errors.

🏥 Preloaded Hospital Management Database

Practice SQL using a realistic hospital management database containing entities such as:

- Patients
- Doctors
- Departments
- Appointments
- Admissions
- Rooms
- Billing records

🔐 Authentication & Authorization

- User authentication.
- Authorization-based access control.
- Protected application resources.

📊 Query Results & Feedback

- View query execution output.
- Understand SQL errors through execution feedback.
- Experiment with relational queries and database operations.

⚡ Full-Stack Architecture

- React-based frontend.
- Node.js and Express backend.
- MongoDB for application data and persistence.
- SQL execution engine for relational query processing.

📱 Responsive Interface

Designed to provide a clean and accessible SQL practice experience across different screen sizes.

---

🛠️ Technology Stack

Technology| Purpose
React.js| Frontend development
JavaScript (ES6+)| Application logic
HTML5 & CSS3| UI structure and styling
Node.js| Backend runtime
Express.js| REST API development
MongoDB| Application data storage
SQL| Relational database queries
Vercel| Deployment

---

🏗️ Project Architecture

SQLl-PLAYGROUND/
│
├── admin-dashboard/
│
├── hospital_db_sql/
│   └── SQL schema and sample database
│
├── client/
│   └── React frontend
│
├── server/
│   └── Node.js + Express backend
│
├── package.json
├── package-lock.json
└── Readme.md

---

⚙️ Getting Started

Follow these instructions to run the project locally.

Prerequisites

Make sure you have the following installed:

- Node.js v18 or higher
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

1. Clone the Repository

git clone https://github.com/AdarshPawade/SQLl-PLAYGROUND.git

cd SQLl-PLAYGROUND

2. Install Dependencies

npm install

3. Configure Environment Variables

Create a ".env" file in the project root.

PORT=5000
MONGO_URI=your_mongodb_connection_string

Replace the MongoDB URI with your actual database connection string.

Do not commit your ".env" file or expose database credentials.

4. Start the Application

npm start

Open the local application using the frontend URL configured in your project.

Note: Frontend and backend may require separate development commands depending on your local package scripts. Check the respective "client" and "server" package configurations if necessary.

---

🧪 Sample SQL Queries

The hospital database provides an environment to practise common SQL operations.

1. Display Available Tables

SHOW TABLES;

2. Retrieve Patient and Doctor Information

SELECT
    p.patient_id,
    p.name AS patient_name,
    d.name AS doctor_name,
    d.specialization
FROM patients p
JOIN doctors d
    ON p.doctor_id = d.doctor_id;

3. Retrieve All Patients

SELECT *
FROM patients;

4. Count Total Patients

SELECT COUNT(*) AS total_patients
FROM patients;

These examples demonstrate how users can practise SQL queries using relational database tables.

---

🎯 Project Objectives

The primary objective of SQL PLAYGROUND is to make SQL learning and practice more accessible.

The platform focuses on:

- Providing a browser-based SQL practice environment.
- Helping students understand relational database concepts.
- Offering realistic datasets for practical SQL exercises.
- Eliminating the need for local database setup when using the hosted platform.
- Combining frontend development, backend APIs, authentication, and database integration in one application.

---

🔮 Future Improvements

Potential improvements for the platform include:

- More sample databases and schemas.
- SQL query history and saved snippets.
- User-specific practice workspaces.
- Interactive SQL challenges.
- Query execution time analysis.
- Leaderboards and progress tracking.
- More database operations and advanced SQL exercises.

---

🤝 Contributing

Contributions and suggestions are welcome!

1. Fork this repository.
2. Create a new branch.

git checkout -b feature/your-feature

3. Commit your changes.

git commit -m "Add: your feature"

4. Push your branch.

git push origin feature/your-feature

5. Open a Pull Request.

---

👨‍💻 Author

Adarsh Pawade

- GitHub: "@AdarshPawade" (https://github.com/AdarshPawade)
- Project Repository: "SQL PLAYGROUND" (https://github.com/AdarshPawade/SQLl-PLAYGROUND)
- Live Application: "Try SQL PLAYGROUND" (https://sqlpractice-playground.vercel.app/)

---

📜 License

Refer to the repository's license file for licensing information.

---

⭐ If you find this project useful, consider giving the repository a star!

Built with ❤️ to make SQL learning practical and accessible.
