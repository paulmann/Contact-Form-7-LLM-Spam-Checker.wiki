# Installation and Update Guide

This guide covers the system requirements, installation procedures, and update strategies for the CF7 Spam Checker plugin.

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
2. Search for "1st CF7 Form Checker".
3. Click **Install Now**, then **Activate**.

### Method 2: Manual Installation via FTP/SFTP
1. Download the plugin ZIP from the repository.
2. Extract the archive.
3. Upload the `contact-form-7-spam-checker` folder to `/wp-content/plugins/`.
4. Activate via **Plugins → Installed Plugins**.

### Method 3: Deployment via Git (For Developers)
```bash
cd /var/www/html/wp-content/plugins/
git clone https://github.com/paulmann/Contact-Form-7-Spam-Checker.git
chown -R www-data:www-data Contact-Form-7-Spam-Checker/
chmod 755 Contact-Form-7-Spam-Checker/
```

## ⚙️ Initial Configuration
Upon activation, the plugin creates the `/wp-content/cf7fc_logs/` directory and initializes with production-ready defaults:
- **Language Validation:** Enabled (Russian)
- **SQL Injection Protection:** Enabled
- **XSS Protection:** Enabled
- **Rate Limiting:** Enabled (20 req/min)

## 🔄 Update Strategy
To update the plugin:
1. **Automatic Updates:** If installed via WP repository, use the standard "Update Now" button.
2. **Manual Update:** Deactivate and delete the old version, then upload the new ZIP. *Note: Your settings and logs in `/wp-content/cf7fc_logs/` will be preserved.*
3. **Git Update:**
```bash
git pull origin main
```

---
*Author: Mikhail Deynekin*