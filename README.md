# 🍬 Candy API - Laravel E-commerce Backend

A robust RESTful API developed in **Laravel** for user authentication and comprehensive data management. This project serves as a full-stack MVP featuring secure token-based auth, inventory control, and automated reporting.

## 🎯 Project Goals (MVP)

*   **Secure Authentication:** User registration, login, and local token storage.
*   **Data Management:** Full CRUD operations for product data via a RESTful API.
*   **Automated Reporting:** Generation of PDF invoices/receipts using DomPDF.
*   **Integration:** Seamless consumption of API endpoints (GET, POST, PUT, DELETE).

## 🚀 Tech Stack

*   **Backend:** PHP, Laravel Framework
*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
*   **Database:** MySQL
*   **Tools:** DomPDF, Mailtrap (for email testing), Postman (API Documentation)

## ⚙️ Key Features & Endpoints

### 🔐 Authentication & Security
*   **User Registration:** `POST /api/Cadastro_usuario`
*   **Login & Token Generation:** `POST /api/Login`
*   **Email Verification:** `GET /api/testa-email/{id}` (Integrated with Mailtrap for 2FA simulation)

### 🍭 Product Management (CRUD)
*   **View Single Item:** `GET /api/exibe_doce/{id}?token={token}`
*   **Create Item:** `POST /api/salva_doce?token={token}`
*   **Update Item:** `PUT /api/atualiza_doce/{id}?token={token}`
*   **Delete Item:** `DELETE /api/deleta_doce/{id}?token={token}`
*   **Catalog View:** `GET /api/todos_doces`

### 📄 Documentation & Project Management
*   📬 **API Docs (Postman):** [View Documentation](https://documenter.getpostman.com/view/51855037/2sBXirkURM)
*   📘 **Full Project Report:** [View PDF](https://drive.google.com/file/d/1xUXRyPjd9lmlEVtiH8T_wRGjt-9rtQy4/view)
*   🚩 **Test Cases (Trello):** [View Board](https://trello.com/invite/b/68d3c7e37f0c4de478c6c8cf/ATTI04b52685a1f2e0512619eb551dd9d5c5C93E995B/caso-de-teste)
*   📊 **Project Management (Jira):** [View Board](https://dstatuibenso.atlassian.net/jira/software/projects/PC/boards/2?atlOrigin=eyJpIjoiM2Y3ZDM4NGYwZWExNDdmY2I5Nzg3NmYxYjJmYjVjZmYiLCJwIjoiaiJ9)

## 🏃‍♂️ How to Run

```bash
# Clone repository
git clone https://github.com/IceZnn/Candy-API.git

# Access folder
cd Candy-API

# Install dependencies
composer install

# Configure environment (create .env and set DB credentials)
cp .env.example .env
php artisan key:generate

# Run migrations
php artisan migrate

# Start server
php artisan serve

```


👨‍💻 Authors
Kauã S. Rodrigues
Kauan V. Bonome Da Silva
