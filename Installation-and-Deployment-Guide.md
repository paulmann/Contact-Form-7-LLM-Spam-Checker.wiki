# Installation and Deployment Guide# Installation and Deployment Guide

## 🖥 System Requirements

### Minimum Requirements:
- **WordPress:** 5.0 or higher
- **PHP:** 7.4 or higher (8.0+ recommended)
- **Contact Form 7:** 5.0 or higher
- **MySQL:** 5.6 or higher
- **Server Memory:** 64MB available
- **Disk Space:** 10MB + log storage
- **Write Permissions:** `wp-content/cf7fc_logs/` directory

### Recommended Configuration:
- **PHP:** 8.1 or 8.2 with OPcache enabled
- **Server Memory:** 128MB+ for high-traffic sites
- **Web Server:** Nginx or Apache with mod_security

## 📦 Installation Procedures

### Method 1: WordPress Admin Dashboard (Recommended)
1. Navigate to **Plugins → Add New**.
2. Search for \"1st CF7 Form Checker\".
3. Click **Install Now**, then **Activate**.

### Method 2: Manual Installation via FTP/SFTP
1. Download the plugin ZIP from the repository.
2. Extract the archive.
3. Upload the `contact-form-7-spam-checker` folder to `/wp-content/plugins/`.
4. Activate via **Plugins → Installed Plugins**.

### Method 3: Deployment via Git
Connect to your server via SSH and execute:
```bash
cd wp-content/plugins/
git clone https://github.com/paulmann/Contact-Form-7-Spam-Checker.git
```

## ⚙️ Initial Configuration

Upon first activation, the plugin initializes with production-ready default settings:
- **Language Validation:** Enabled (Russian default).
- **SQL Injection & XSS Protection:** Enabled.
- **CSRF Protection:** Enabled.
- **Rate Limiting:** Enabled (20 requests/minute).
- **Security Logging:** Enabled (30-day retention).

## 🛡 Installation Best Practices

- **Backups:** Create full backups (database + files) before activation.
- **Permissions:** Ensure the `/wp-content/cf7fc_logs/` directory is writable by the web server (usually 755).
- **Conflict Check:** Verify no other aggressive security plugins are blocking the same hooks.
- **SSL/TLS:** Enforce HTTPS for all form submissions to ensure data integrity.

## 🔄 Update Strategy

The plugin supports standard WordPress update notifications. For Git-based deployments, perform a `git pull` to synchronize. After updates, always review the **Security Dashboard** to ensure all features remain active.


## System Requirements

To ensure optimal performance and security, your environment should meet the following specifications:

- **PHP:** 7.4 or higher (8.2+ highly recommended for JIT performance)
- **WordPress:** 6.0 or higher
- **Contact Form 7:** 5.0 or higher
- **File System Permissions:** Write access to `/wp-content/uploads/` for security logging and state management

## Installation Procedures

### Method 1: Manual Installation via FTP/SFTP
1. Download the latest release from the [GitHub Repository](https://github.com/paulmann/Contact-Form-7-Spam-Checker)
2. Extract the archive locally
3. Upload the directory to `/wp-content/plugins/contact-form-7-spam-checker/`
4. Navigate to the **Plugins** menu in your WordPress Dashboard and click **Activate**

### Method 2: Deployment via Git (Recommended for DevOps)
Connect to your server via SSH and execute:
```bash
cd wp-content/plugins
git clone https://github.com/paulmann/Contact-Form-7-Spam-Checker.git
```

## Configuration & Initialization
Upon activation, the plugin initializes its security infrastructure:
1. **Log Directory Creation:** Automatically generates a secure storage path in your uploads folder
2. **State Management:** Initializes `settings.json`, `ban_list.json`, and `white_list.json`
3. **Validation Engine:** Hooks into the CF7 processing pipeline

## Update Strategy
The plugin supports standard WordPress update notifications. For Git-based deployments, perform a pull to synchronize:
```bash
cd wp-content/plugins/contact-form-7-spam-checker
git pull origin main
```

## Deinstallation
When the plugin is deactivated and deleted through the WordPress interface:
- **Application Files:** Removed completely
- **Security Logs:** Retained in the uploads directory by default to preserve audit trails (unless "Hard Wipe" is selected in settings)

---
*Back to [Home](Home)*