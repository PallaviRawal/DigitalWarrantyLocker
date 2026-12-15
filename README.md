# Digital Warranty Locker

A web-based application that helps users manage product warranties, store purchase bills, track warranty expiry dates, and handle product-related complaints from one place.

Digital Warranty Locker simplifies warranty management by combining document storage, OCR-based bill scanning, automated reminders, complaint tracking, and shared access to product warranty information.

## Features

### 1. User Authentication and Access Management
- User registration and login.
- Role-based access for administrators, product owners, and members.
- Shared access to warranty information for multiple users.

### 2. Product and Warranty Management
- Add and manage purchased products.
- Store product details such as name, brand, category, serial number, and purchase date.
- Record warranty duration and expiry dates.
- Upload and manage purchase bills.
- View and organize registered products.

### 3. OCR-Based Bill Scanning
- Extract information from uploaded bills using Optical Character Recognition (OCR).
- Uses Tesseract OCR to process bill images.
- Reduces the need for manually entering purchase information.

### 4. Warranty Expiry Reminders
- Track product warranty expiry dates.
- Receive reminders about upcoming warranty expirations.
- View warranty-related notifications through the application.

### 5. Complaint Management
- Register complaints against purchased products.
- Provide complaint descriptions and priority levels.
- Attach images and audio recordings as supporting evidence.
- Track complaint progress through different statuses.

### 6. Dashboard and Insights
- View an overview of registered products and warranty information.
- Access notifications and warranty-related updates.
- Explore warranty tracking insights through the dashboard.

## Tech Stack

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side functionality |
| Bootstrap | UI components |
| Tesseract OCR | Bill text extraction |
| PHPMailer | Email functionality |
| Composer | PHP dependency management |
| XAMPP | Local development environment |

## Project Structure

```text
DigitalWarrantyLocker/
│
├── admin/              # Administrative functionality
├── auth/               # Authentication
├── complaints/         # Complaint management
├── css/                # Stylesheets
├── heatmap/            # Heatmap-related functionality
├── images/             # Application images
├── includes/           # Shared PHP files
├── js/                 # JavaScript files
├── multi_access/       # Shared warranty access
├── ocr/                # OCR functionality
├── products/           # Product management
├── renewals/           # Warranty renewal and reminders
├── scripts/            # Supporting scripts
├── uploads/            # Uploaded files
├── vendor/             # Composer dependencies
│
├── add_product.php
├── dashboard.php
├── dashboard_home.php
├── get_notifications.php
├── index.html
├── warranty_locker_db.sql
├── composer.json
└── README.md
```

## Installation and Setup

### Prerequisites

Install the following before running the application:

- [XAMPP](https://www.apachefriends.org/)
- PHP 8.2 or compatible version
- MySQL or MariaDB
- [Composer](https://getcomposer.org/)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)

### Step 1: Clone the Repository

```bash
git clone https://github.com/PallaviRawal/DigitalWarrantyLocker.git
```

Navigate into the project directory:

```bash
cd DigitalWarrantyLocker
```

### Step 2: Configure the Local Server

1. Start Apache and MySQL from the XAMPP Control Panel.
2. Move or clone the project into the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\DigitalWarrantyLocker
```

### Step 3: Set Up the Database

1. Open phpMyAdmin:

   http://localhost/phpmyadmin

2. Create a database named:

```sql
warranty_locker
```

3. Select the newly created database.
4. Import the `warranty_locker_db.sql` file from the project directory.

### Step 4: Configure Database Connection

Update the database connection settings in the application's database configuration file.

Use your local MySQL credentials:

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "warranty_locker";
```

Adjust these values according to your local MySQL configuration.

### Step 5: Install PHP Dependencies

Open a terminal in the project directory and run:

```bash
composer install
```

This installs the dependencies defined in `composer.json`, including PHPMailer and the Tesseract OCR PHP library.

### Step 6: Configure Tesseract OCR

1. Install Tesseract OCR on your system.
2. Ensure the Tesseract executable is accessible through your system PATH.
3. Verify the installation:

```bash
tesseract --version
```

Make sure the OCR functionality points to the correct Tesseract executable if your application uses a custom executable path.

### Step 7: Configure Email Functionality

Configure the SMTP settings used by PHPMailer in the application's email configuration.

Set the appropriate SMTP host, port, authentication credentials, and sender details.

Do not commit actual email passwords or SMTP credentials to GitHub.

### Step 8: Run the Application

Open your browser and navigate to:

```text
http://localhost/DigitalWarrantyLocker/
```

The application should now be accessible through your local XAMPP server.

## Database

The application uses a MySQL database named `warranty_locker`.

The database includes tables for:

- `users` – User accounts and access roles.
- `products` – Product information and warranty details.
- `complaints` – Product-related complaints and attachments.
- `notifications` – User notifications.
- `warranty_shared_members` – Shared warranty access between users.

## Security Considerations

- Store passwords using secure password hashing.
- Keep database and SMTP credentials outside publicly accessible source code.
- Validate uploaded files before storing them.
- Apply appropriate access checks when handling user and shared warranty information.

## Future Improvements

- Improve OCR accuracy and automatic field extraction.
- Add more advanced warranty analytics.
- Introduce additional notification channels.
- Improve document organization and search.
- Extend complaint tracking and reporting capabilities.

## Author

**Pallavi Rawal**

[GitHub](https://github.com/PallaviRawal)

---

*Developed as a web application project to simplify product warranty management and improve the way users organize purchase records, warranty information, and product complaints.*
