💊 Pharmacy Management System

A complete Java-based desktop application for managing pharmacy operations efficiently — including medicine inventory, sales, expiry tracking, supplier management, and user authentication.
Built using Java Swing, MySQL, and Ant, this project offers an intuitive graphical interface for pharmacists to automate and simplify daily workflows.

 🚀 Features

* 🏪 Medicine Management: Add, update, search, and remove medicines.
* 💰 Sales and Billing: Generate and print customer bills easily.
* ⏰ Expiry Alerts: Automatic notifications for expired or near-expiry medicines.
* 🧾 Purchase Records: Manage purchase and supplier details.
* 👩‍⚕️ User Management: Secure login for admin and staff.
* 🔒 Password Security: Change and reset password functionalities.
* 📊 Report Generation: View detailed sales and stock reports.
* 🖼️ Intuitive GUI: Built using **Java Swing** for a smooth user experience.

---

🛠️ Tech Stack

| Category        | Technology         |
| --------------- | ------------------ |
| Language        | Java               |
| GUI Framework   | Java Swing         |
| Database        | MySQL              |
| Build Tool      | Apache Ant         |
| IDE             | NetBeans / Eclipse |
| Version Control | Git                |


📂 Project Structure

Pharmacy-Management-System/
│
├── src/
├── main/                      # Java source files
├── org/eclipse/wb/swing/      # UI helpers
│
├── build/                     # Compiled classes & build artifacts
├── pharmacy.sql               # Database schema
├── build.xml                  # Ant build configuration
├── manifest.mf                # Project manifest
├── CODE_OF_CONDUCT.md         # Contribution guidelines
└── README.md                  # (You are here)


## ⚙️ Setup & Installation

### Prerequisites
Java JDK 8+
MySQL Server
Apache Ant
NetBeans or Eclipse IDE

### Steps

1. Clone the repository

   bash
   git clone https://github.com/<your-username>/Pharmacy-Management-System.git
   cd Pharmacy-Management-System
   

2. Import the project

   * Open in NetBeans or Eclips as an existing Java project.
   * Ensure Ant is configured.

3. Set up the database

   * Open MySQL and create a new database:

     sql
     CREATE DATABASE pharmacy;
     
   * Import the `pharmacy.sql` file:

     sql
     USE pharmacy;
     SOURCE pharmacy.sql;

4. Configure database connection

   * In `src/main/Connect.java`, update your MySQL credentials:

     java
     String url = "jdbc:mysql://localhost/pharmacy";
     String username = "root";
     String password = "yourpassword";
     

5. Build and run

   bash
   ant build
   ant run

💻 Usage

1. Login using admin credentials (default provided in the SQL file).
2. Navigate to manage medicines, suppliers, or sales.
3. Generate bills and view reports.
4. Check expiry notifications automatically on dashboard startup.

 🧠 Future Enhancements

* Cloud-based database support.
* Role-based user permissions.
* REST API integration for online pharmacy systems.
* PDF export for invoices and reports.

 🤝 Contribution Guidelines

Contributions are welcome!
Please follow the steps below:

1. Fork the repository.
2. Create a new branch (`feature/new-feature`).
3. Commit your changes with clear messages.
4. Submit a pull request.

Refer to [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) for community guidelines.

 🐞 Troubleshooting

Login fails: Check database connection in `Connect.java`.
Build errors: Ensure Java SDK and Ant are properly set in your IDE.
UI issues: Make sure all image resources in `build/classes/img/` are accessible.


👨‍💻 Author

Prajwal Hoysal Kumar P K
🎓 B.E. Computer Science & Engineering
🚀 Aspiring Software Development Engineer (SDE)
