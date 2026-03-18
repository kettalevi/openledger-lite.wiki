# ⚙️ Installation Guide

Follow these steps to set up OpenLedger Lite locally.

---

## 1. Clone Repository

```bash
git clone https://github.com/kettalevi/openledger-lite.git
cd openledger-lite
```

---

## 2. Create Database

```sql
CREATE DATABASE openledger_lite;
```

Import the provided:

```
database.sql
```

---

## 3. Configure Database

Edit:

```
includes/config.php
```

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'openledger_lite');
define('DB_USER', 'root');
define('DB_PASS', '');
```

---

## 4. Create Admin User

```php
<?php
require 'includes/db.php';

$password = password_hash("admin123", PASSWORD_DEFAULT);

$conn->prepare("INSERT INTO users (name, email, password) VALUES (?, ?, ?)")
     ->execute(["Admin", "[admin@test.com](mailto:admin@test.com)", $password]);
```

---

## 5. Run Application

Open:

```
http://localhost/openledger-lite
```

---

## 🔐 Default Login

* Email: [admin@test.com](mailto:admin@test.com)
* Password: admin123