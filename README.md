# Ninja Network

This is a simple Laravel project created for learning purposes. It demonstrates basic CRUD (Create, Read, Update, Delete) operations and Authentication.

## 📚 About the Project

**Ninja Network** is a practice application where users can manage "Ninjas" and their associated "Dojos".

### Features
*   **Authentication**: User registration and login functionality.
*   **Ninja Management**:
    *   View a list of all Ninjas.
    *   View individual Ninja details (Name, Skill, Bio).
    *   Create new Ninjas and assign them to a Dojo.
    *   Delete Ninjas.
*   **Database Relationships**: Implementation of One-to-Many relationship between Dojos and Ninjas.

## 🛠️ Technology Stack

*   **Framework**: Laravel 12.x
*   **Language**: PHP
*   **Database**: MySQL
*   **Frontend**: Blade Templates

## 🚀 Getting Started

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Dunaman10/ninja_network.git
    ```
2.  **Install dependencies**
    ```bash
    composer install
    npm install
    ```
3.  **Configure Environment**
    Copy `.env.example` to `.env` and set up your database credentials.
    ```bash
    cp .env.example .env
    php artisan key:generate
    ```
4.  **Run Migrations**
    ```bash
    php artisan migrate
    ```
5.  **Serve the Application**
    ```bash
    php artisan serve
    ```

---
*This project is for educational purposes.*
