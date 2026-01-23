# Administrator Guide# Administrator Guide

This guide is designed for WordPress administrators responsible for configuring and managing the CF7 Spam Checker security infrastructure.

## 📊 Dashboard Overview

Navigate to **CF7 Security → Dashboard** to access the main control panel.

### Key Metrics
- **Total Attacks:** Cumulative count of all detected malicious attempts since plugin activation.
- **Attacks (24h):** Real-time threat monitoring for the past 24 hours.
- **Banned IPs:** Current number of blocked IP addresses.
- **Protected Forms:** Count of CF7 forms actively monitored by the plugin.

### Attack Statistics Visualization
The dashboard provides a 7-day breakdown of attack types:
- SQL Injection attempts
- XSS (Cross-Site Scripting) vectors
- CSRF token violations
- Rate limit breaches
- Bot detection triggers
- File upload validation failures

## 🛡 Security Configuration

Navigate to **CF7 Security → Settings** to configure protection modules.

### Language Validation
- **Enable Validation:** Master switch for character set checking.
- **Language Selection:** Choose from 20+ supported languages (English, Russian, Chinese, etc.).
- **Extra Russian Validation:** Additional Cyrillic check for multilingual sites.

### Protection Modules
- **SQL Injection Protection:** Blocks database manipulation attempts.
- **XSS Protection:** Prevents malicious script injection.
- **CSRF Protection:** Validates WordPress nonces for all form actions.
- **Bot Detection:** Filters submissions based on known bot user-agents and behavioral signals.
- **File Upload Validation:** Enforces MIME type checks and size limits (10MB).

### Rate Limiting Settings
- **Max Requests per Minute:** Maximum allowed submissions from a single IP.
- **Ban Threshold:** Number of violations before a temporary ban becomes permanent.
- **Default Ban Duration:** Time (in hours) for initial IP blocking.

## 🌐 IP Access Management

Access **CF7 Security → IP Management** for comprehensive IP control.

### Blacklist Operations
- **Viewing Banned IPs:** Real-time list of blocked addresses with reason and expiry.
- **Manual IP Banning:** Directly block suspicious IPs with custom reasons.
- **Unbanning IPs:** Immediately restore access for specific addresses.

### Whitelist Operations
- **Trusted Networks:** Add office IPs or developer environments to bypass all security checks.
- **Whitelist Management:** Maintain a list of permanently trusted sources.

## 📈 Operational Best Practices

- **Daily Monitoring:** Check the dashboard for spikes in attack activity.
- **Weekly Maintenance:** Review the ban list for potential false positives.
- **Monthly Tasks:** Archive security logs and clear expired entries to maintain performance.
- **Incident Response:** Use logged attack payloads to identify and block coordinated campaigns.


This guide is designed for WordPress administrators responsible for configuring and managing the CF7 Spam Checker security infrastructure.

## Dashboard Overview

Navigate to **CF7 Security → Dashboard** to access the main control panel.

### Key Metrics
- **Total Attacks:** Cumulative count of all detected malicious attempts since plugin activation
- **Attacks (24h):** Real-time threat monitoring for the past 24 hours
- **Banned IPs:** Current number of blocked IP addresses
- **Protected Forms:** Count of CF7 forms actively monitored by the plugin

### Attack Statistics Visualization
The dashboard provides a 7-day breakdown of attack types:
- SQL Injection attempts
- XSS (Cross-Site Scripting) vectors
- CSRF token violations
- Rate limit breaches
- Bot detection triggers
- File upload validation failures

## IP Access Management

Access **CF7 Security → IP Management** for comprehensive IP control.

### Blacklist Operations

#### Viewing Banned IPs
The blacklist table displays:
- IP Address
- Ban Reason (manually entered or auto-generated)
- Timestamp (when the ban was applied)
- Expiration (temporary bans show countdown; permanent bans display "Never")
- Status indicator (Active/Expired)

#### Manual IP Banning
1. Navigate to **Manually Ban IP Address** section
2. Enter the target IPv4 address (validated format: `xxx.xxx.xxx.xxx`)
3. Specify **Reason for Ban** (required field, supports alphanumeric and special characters)
4. Select **Ban Duration:**
   - 1 Hour (3600 seconds)
   - 1 Day (86400 seconds)
   - 1 Week (604800 seconds)
   - 1 Month (2592000 seconds)
   - Permanent (no expiration)
5. Optionally enable **Add to attack logs** to create a `MANUAL_BAN` event entry
6. Click **Ban IP Address**

#### Unbanning Procedures
- **Temporary Unban:** Click **Unban** next to the IP entry (removes from blacklist immediately)
- **Convert to Permanent:** Click **Make Permanent** to extend a temporary ban indefinitely
- **Bulk Cleanup:** Use **Clear Expired** button to purge all expired temporary bans

### Whitelist Operations

The whitelist bypasses all security checks for trusted IP addresses.

#### Adding to Whitelist
1. Locate **Add IP to Whitelist** section
2. Enter IPv4 address (validated)
3. Add **Notes** (optional) for future reference (e.g., "Office network", "Dev team VPN")
4. Click **Add to Whitelist**

#### Removing from Whitelist
- Click **Remove** in the whitelisted IPs table
- Confirmation required to prevent accidental removal

## Security Configuration

Access **CF7 Security → Settings** to fine-tune protection mechanisms.

### Language Validation

**Enable language validation for name fields**
- Enforces character set restrictions based on selected language
- Supported languages: Russian, English, Spanish, German, French, Italian, Chinese, Japanese, Arabic, Portuguese
- Regex patterns validate name field input against language-specific character sets

**Enable Russian character validation (extra check)**
- Applies stricter Cyrillic character validation
- Rejects mixed-script inputs (Latin + Cyrillic)

### Protection Modules

Each module can be independently enabled/disabled:

| Module | Function | Default State |
|--------|----------|---------------|
| **SQL Injection Protection** | Detects SQL syntax patterns in field values | Enabled |
| **XSS Protection** | Blocks JavaScript, HTML tags, and event handlers | Enabled |
| **CSRF Protection** | Validates nonce tokens on form submissions | Enabled |
| **Rate Limiting** | Throttles submissions per IP per time window | Enabled |
| **Bot Detection** | Analyzes User-Agent strings against known bot signatures | Enabled |
| **File Upload Validation** | Inspects MIME types, file extensions, and embedded scripts | Enabled |

### Rate Limiting Configuration

**Max Requests per Minute:** `20` (default)
- Threshold for triggering rate limit protection
- Recommended range: 10-50 depending on expected legitimate traffic

**Ban Threshold:** `50` (default)
- Number of attack events before automatic permanent ban
- Counter increments with each blocked malicious attempt

**Default Ban Duration (hours):** `1` (default)
- Auto-ban duration for rate limit violations
- Applies when threshold is reached but not permanent ban criteria

### Logging Configuration

**Enable security logging**
- Master switch for incident recording
- Disable only for testing/debugging to avoid log bloat

**Log successful form submissions**
- Records all valid CF7 submissions (not just attacks)
- Useful for audit trails and GDPR compliance
- Warning: Increases log file size significantly

**Log Retention (days):** `30` (default)
- Automatic purge threshold for old log entries
- Entries older than specified days are deleted on settings save
- Recommended: 30-90 days for production environments

## Operational Best Practices

### Daily Monitoring
1. Review **Dashboard** metrics each morning
2. Check for unusual spikes in attack counts
3. Verify no legitimate IPs are falsely banned (check user reports)

### Weekly Maintenance
1. Audit **IP Management** blacklist for false positives
2. Clear expired bans to reduce lookup overhead
3. Review attack logs for new threat patterns

### Monthly Tasks
1. Export security logs for external analysis (manual download from server)
2. Adjust rate limiting thresholds based on traffic trends
3. Update whitelist if office IPs have changed

### Incident Response

**High Attack Volume Detected:**
1. Identify attack source IP range
2. Apply subnet ban if attack is distributed (requires manual firewall rules)
3. Temporarily increase rate limiting sensitivity
4. Monitor for DDoS patterns

**False Positive Reports:**
1. Locate user's IP in blacklist
2. Click **Unban** immediately
3. Add to whitelist if user is trusted (internal staff, partner organization)
4. Review protection module settings to prevent recurrence

---
*Back to [Home](Home)*