# Data Sonar - Web Content Monitoring Telegram Bot

<p align="center">
  <strong>A sophisticated, personal web assistant that automates website monitoring for keywords and content changes, built to be scalable and user-friendly.</strong>
</p>

<p align="center">
  <a href="https://t.me/Data_Sonar_Bot">
    <img src="https://img.shields.io/badge/Telegram-Live%20Demo%20on%20Telegram-blue.svg?logo=telegram" alt="Try Data Sonar Bot">
  </a>
  <img src="https://img.shields.io/badge/Python-3.9+-blue.svg?logo=python" alt="Python Version">
  <img src="https://img.shields.io/badge/Database-SQLite-blue.svg?logo=sqlite" alt="SQLite Database">
</p>

---

## 🌟 About The Project

[cite_start]Tired of manually checking websites for updates? [cite: 46] [cite_start]Ever missed a great deal, a job opening, or an important update just because you didn't check a website in time? [cite: 46] [cite_start]Data Sonar solves this problem by acting as your personal web assistant that watches pages for you. [cite: 47]

[cite_start]This sophisticated Telegram bot allows users to set up alerts for specific keywords on any URL. [cite: 48] [cite_start]The bot then leverages a powerful backend to periodically scan the page, intelligently distinguishing between new and existing content. [cite: 52] [cite_start]Users are notified instantly only when a new mention of their keyword appears, making the monitoring process efficient and noise-free. [cite: 49, 52]

[cite_start]The project is architected to handle multiple users, scheduled background tasks, and a complex in-app economy, all managed through an intuitive conversational interface. [cite: 50, 57, 75]

---

## 📸 Key Features & Screenshots

The bot provides a seamless user experience, from initial setup to advanced administrative control.

<p align="center">
  <strong>1. Effortless Alert Creation</strong><br>
  <em>The bot utilizes Telegram's `ConversationHandler` to guide users through a simple, multi-step process of providing a URL and a keyword, making the setup process intuitive and error-proof.</em><br>
  <img src="Screenshot_01_Create_New_Alert.png" width="300" alt="Creating a new alert for a keyword on a URL.">
</p>
<p align="center">
  <strong>2. Clear Alert Management</strong><br>
  [cite_start]<em>Users can easily view a list of all their active and paused alerts, complete with status, target details, and expiry information, allowing for full visibility over their monitoring tasks. [cite: 68]</em><br>
  <img src="Screenshot_02_View_Alerts_List.png" width="300" alt="Viewing a list of active alerts with details.">
</p>
<p align="center">
  <strong>3. Integrated User Wallet</strong><br>
  [cite_start]<em>A comprehensive wallet system tracks user balances of `Credits`, `Monthly Alerts`, and `Daily Alerts`. [cite: 57, 69] This screen shows available assets versus those currently in use, giving users a clear overview of their account.</em><br>
  <img src="Screenshot_03_Managing_Wallet.png" width="300" alt="Checking the wallet balance of credits and alerts.">
</p>
<p align="center">
  <strong>4. Role-Based Permissions (Manager View)</strong><br>
  <em>The bot features a multi-tiered permission system. [cite_start]This "Manager" view includes a special button to 'Send Credits And Alerts', demonstrating role-based access control (RBAC) for specific user functions. [cite: 64, 70]</em><br>
  <img src="Screenshot_04_Manager_Menu.png" width="300" alt="The specialized menu for Manager-level users.">
</p>
<p align="center">
  <strong>5. Powerful Admin Control Panel</strong><br>
  [cite_start]<em>The admin panel provides complete control over the bot's ecosystem. [cite: 61, 71] [cite_start]Admins can manage all users, adjust wallets, edit bot-wide text, set the global scraping interval, and oversee manager accounts, all from within Telegram. [cite: 61, 62, 63, 64, 65]</em><br>
  <img src="Screenshot_05_Admin_Menu.png" width="300" alt="The comprehensive Admin Panel for full bot management.">
</p>

---

## 🛠️ Technical Architecture & Skills Demonstrated

This project was built to be robust, scalable, and maintainable, showcasing a wide range of backend development skills.

* [cite_start]**Asynchronous Core with `python-telegram-bot`**: The application is built on an asynchronous foundation to handle numerous concurrent users and long-running I/O operations efficiently without blocking. [cite: 72]

* **Hybrid Web Scraping Engine**: A dual-strategy approach to scraping ensures maximum compatibility and performance.
    * [cite_start]**`Requests` & `BeautifulSoup4`**: Used for lightweight and rapid scraping of static HTML websites. [cite: 73, 76]
    * [cite_start]**`Selenium`**: Employed to handle complex, dynamic websites that rely heavily on JavaScript to render content, ensuring even the most modern web apps can be monitored. [cite: 74]

* **Persistent & Scheduled Task Management**:
    * [cite_start]**`APScheduler`**: Manages all background scraping tasks, ensuring alerts are checked reliably on a configurable schedule, even if the bot is restarted. [cite: 75]
    * **Stateful Hashing**: To prevent spamming users with repeat notifications, the bot hashes the content of each keyword mention. [cite_start]It maintains a state for each alert, only triggering a notification when a new, previously unseen hash is detected. [cite: 52]

* **Robust Database Management with `SQLite`**:
    * [cite_start]A carefully designed relational database schema stores all user data, alerts, wallet balances, referrals, and application settings. [cite: 73]
    * Optimized for concurrency using `PRAGMA journal_mode=WAL` to prevent 'database is locked' errors during high-traffic periods.

* **Secure, Multi-Tiered Application Logic**:
    * **Role-Based Access Control (RBAC)**: The application distinguishes between regular users, "Managers" (who can transfer assets), and "Admins" (with full control). [cite_start]Access to sensitive functions is restricted using decorators (`@admin_only`). [cite: 61, 64]
    * [cite_start]**Dynamic Configuration**: All user-facing text (Instructions, Welcome Messages, etc.) is stored in the database and can be edited live by an admin via the bot interface, eliminating the need for code deployments for simple text changes. [cite: 63]

---

## 🚀 Project Status & Contact

The Data Sonar bot is fully functional and live on Telegram. While the source code for this project is private, I am happy to discuss the technical architecture and my development process in more detail.

* [cite_start]**Author**: Haidar Dagham [cite: 81]
* **Contact**: You can reach me via Telegram at **@DAGHAM_com** or through my website, **Dagham.com**.

