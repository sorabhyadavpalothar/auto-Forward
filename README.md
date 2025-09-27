# MariaDB & phpMyAdmin Setup Guide

This guide walks through the installation and configuration of MariaDB database server with phpMyAdmin web interface.

## Prerequisites

- Package manager with MariaDB, PHP, and phpMyAdmin packages available
- Terminal/command line access
- Text editor (nano is used in this guide)

## Installation

Install the required packages:

```bash
pkg install mariadb php phpmyadmin
```

## MariaDB Setup

### 1. Initialize the Database

```bash
mariadb-install-db
```

### 2. Start MariaDB Server

```bash
mariadbd-safe -u root &
```

This starts the MariaDB daemon in the background as the root user.

### 3. Secure the Installation

```bash
mariadb-secure-installation
```

Follow the prompts to:
- Set a root password
- Remove anonymous users
- Disable remote root login
- Remove test database
- Reload privilege tables

## phpMyAdmin Configuration

### 1. Navigate to phpMyAdmin Directory

```bash
cd ../usr/share/phpmyadmin/
```

### 2. Configure phpMyAdmin

Edit the configuration file:

```bash
nano config.inc.php
```

Make the following changes:

```php
// Change host from localhost to IP address
$cfg['Servers'][$i]['host'] = '127.0.0.1';

// Require password authentication
$cfg['Servers'][$i]['AllowNoPassword'] = true;
```

**Note:** The original notes show conflicting information about the password setting. The configuration above allows no password, but for security, consider setting it to `false` and ensuring proper authentication.

### 3. Start PHP Development Server

```bash
php -S localhost:8080 &
```

This starts a PHP development server on port 8080 serving phpMyAdmin.

## Access phpMyAdmin

Open your web browser and navigate to:
```
http://localhost:8080
```

Log in with your MariaDB root credentials.

## Stopping Services

### Stop MariaDB

```bash
cd ~/
killall mariadbd
```

### Alternative: Start MariaDB in Recovery Mode

If you need to start MariaDB without authentication (for recovery):

```bash
mysqld --skip-grant-tables --general-log &
```

**Warning:** This bypasses all authentication. Only use for emergency access and secure your database immediately after.

## Security Notes

- Always use strong passwords for database users
- Consider changing the default phpMyAdmin port from 8080
- The `--skip-grant-tables` option should only be used for emergency access
- Regularly update both MariaDB and phpMyAdmin for security patches

## Troubleshooting

- If MariaDB fails to start, check the error logs
- Ensure no other services are using the required ports
- Verify file permissions in the MariaDB data directory
- For connection issues, confirm the host setting in phpMyAdmin config matches your MariaDB configuration

## File Locations

- phpMyAdmin config: `/usr/share/phpmyadmin/config.inc.php`
- MariaDB data directory: Usually `/var/lib/mysql/` or similar
- MariaDB config: `/etc/mysql/my.cnf` or `/etc/my.cnf`
