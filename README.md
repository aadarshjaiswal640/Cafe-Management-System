# Café Management System

A Flask-based application for managing a café, including menu items and order processing.

## Requirements

- Python 3.6+
- MySQL 5.7+ or 8.0+
- Flask and other dependencies

## Setup Instructions for Local Deployment with MySQL

### 1. Set up the MySQL Database

1. Open MySQL Workbench or your preferred MySQL client
2. Connect to your MySQL server
3. Run the SQL commands in the `mysql_setup.sql` file to create the database and tables

### 2. Configure the Application

1. Open `config.py` and update the MySQL connection details:

```python
MYSQL_HOST = 'localhost'  # Your MySQL host
MYSQL_USER = 'root'        # Your MySQL username
MYSQL_PASSWORD = ''        # Your MySQL password
MYSQL_DB = 'cafe_management'  # Database name
MYSQL_PORT = 3306         # MySQL port
```

### 3. Install Required Packages

```bash
pip install flask flask-sqlalchemy mysql-connector-python
```

### 4. Run the Application

```bash
python main.py
```

The application will be accessible at `http://localhost:5000`

## Features

- Menu Management: Add, edit, and delete menu items
- Order Processing: Place new orders and track their status
- Order Management: Mark orders as completed or cancelled
- Category Organization: Group menu items by categories

## Database Schema

- **categories**: Store menu categories
- **menu_items**: Store menu items with prices and descriptions
- **orders**: Store customer orders with status tracking
- **order_items**: Store individual items within each order

## Troubleshooting

- If you get database connection errors, verify your MySQL credentials in `config.py`
- Ensure MySQL is running on your system
- Check that the database and tables have been created using the provided SQL script
