# Installation and Deployment Guide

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