# FAQ and Troubleshooting

This page addresses common questions and provides solutions to frequently encountered issues with the CF7 Spam Checker plugin.

## Frequently Asked Questions

### General Questions

**Q: Does this plugin replace Contact Form 7?**

A: No. CF7 Spam Checker is an **extension** of Contact Form 7. CF7 must be installed and active for this plugin to function.

---

**Q: Will the plugin slow down my website?**

A: No measurable performance impact. Validation occurs only during form submission (not page load). JSON file operations are optimized with lazy loading and write buffering.

---

**Q: Is the plugin compatible with other CF7 extensions?**

A: Yes. Compatible with:
- **CF7 Conditional Fields**
- **CF7 Database Addon (Flamingo)**
- **CF7 Multi-Step Forms**
- **CF7 Redirect**

Validation hooks execute at priority 20, avoiding conflicts with most extensions.

---

**Q: Can I use this with Google reCAPTCHA?**

A: Absolutely. The two plugins complement each other:
- **reCAPTCHA:** Human verification
- **CF7 Spam Checker:** Content analysis and IP management

---

**Q: Does the plugin create database tables?**

A: No. All data stored in JSON files (`settings.json`, `ban_list.json`, `security_incidents.json`). This simplifies backup and migration.

---

### Installation & Configuration

**Q: After activation, I don't see the CF7 Security menu.**

A: **Possible causes:**
1. Contact Form 7 is not installed/active (dependency required)
2. Your user role lacks `manage_options` capability (administrators only)
3. Plugin conflict or PHP error (check `/wp-content/debug.log`)

**Solution:**
```bash
# Enable WordPress debug mode
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```
Check `debug.log` for initialization errors.

---

**Q: How do I configure the plugin after installation?**

A: Navigate to **CF7 Security → Settings** and configure:
1. Enable desired protection modules
2. Set rate limiting thresholds
3. Configure log retention period
4. Save settings

Default settings provide strong protection out-of-the-box.

---

**Q: Where are log files stored?**

A: Default location: `/wp-content/uploads/cf7-security/`

Files:
- `security_incidents.json` — Event logs
- `ban_list.json` — Blacklisted IPs
- `white_list.json` — Whitelisted IPs
- `settings.json` — Plugin configuration

**Security Note:** These files are outside the web root when possible. Direct URL access should return 403 Forbidden.

---

### False Positives

**Q: Legitimate users are being blocked. What should I do?**

A: **Immediate action:**
1. Go to **CF7 Security → IP Management**
2. Locate the user's IP in the **Banned IPs** table
3. Click **Unban**
4. Add IP to **Whitelist** to prevent future blocks

**Long-term solution:**
- Review **Settings → Protection Modules** and disable overly aggressive filters
- Adjust **Language Validation** if international users are affected
- Increase **Rate Limiting** thresholds for high-traffic forms

---

**Q: How do I identify which rule blocked a submission?**

A: Check **Dashboard → Attack Statistics**:
1. Review event type distribution
2. Correlate timestamps with user reports
3. Inspect `security_incidents.json` for detailed event data:

```json
{
  "timestamp": 1737619200,
  "event_type": "LANGUAGE_VALIDATION_FAILURE",
  "ip": "203.0.113.42",
  "data": {
    "field_name": "your-name",
    "invalid_value": "John123"
  }
}
```

---

### IP Management

**Q: How do I manually ban an IP address?**

A: **Steps:**
1. Navigate to **CF7 Security → IP Management**
2. Scroll to **Manually Ban IP Address** section
3. Enter IP address (e.g., `192.168.1.100`)
4. Specify **Reason for Ban** (required)
5. Select **Ban Duration** (1 hour to Permanent)
6. Click **Ban IP Address**

---

**Q: Can I ban an entire IP range (subnet)?**

A: Not directly through the UI. **Workaround:**

**Option 1: Server-Level Firewall**
```bash
# iptables example (Linux)
iptables -A INPUT -s 192.168.1.0/24 -j DROP
```

**Option 2: .htaccess (Apache)**
```apache
<RequireAll>
    Require all granted
    Require not ip 192.168.1.0/24
</RequireAll>
```

**Option 3: Manual JSON Edit**
Edit `ban_list.json` and add multiple IPs:
```json
[
  {"ip": "192.168.1.1", "reason": "Subnet ban", ...},
  {"ip": "192.168.1.2", "reason": "Subnet ban", ...}
]
```

---

**Q: How do I export the ban list for analysis?**

A: **Method 1: Direct File Access**
```bash
cp /path/to/wp-content/uploads/cf7-security/ban_list.json ~/ban_list_export.json
```

**Method 2: Admin Dashboard** (future feature)
Currently, manual file download required.

---

### Performance & Optimization

**Q: My site has 10,000+ form submissions daily. Will JSON files become too large?**

A: **Log Rotation:**
- Configure **Log Retention (days)** in Settings (e.g., 7 days for high-traffic sites)
- Old events automatically purged
- Typical log size: ~1 KB per event → 10,000 events/day = 10 MB/day

**Optimization for High Traffic:**
```php
// Add to functions.php: Implement object caching
function cf7sc_cached_ban_list() {
    $cache = wp_cache_get('cf7_ban_list');
    if ($cache === false) {
        // Load from JSON
        $cache = /* ... */;
        wp_cache_set('cf7_ban_list', $cache, '', 300); // 5 min cache
    }
    return $cache;
}
```

---

**Q: Can I move log files to a different directory?**

A: Yes. Modify the constant in `cf7_check.php`:
```php
define('CF7FC_LOG_DIR', '/custom/path/to/logs/');
```
Ensure the directory is writable by the web server:
```bash
chmod 755 /custom/path/to/logs/
```

---

### Error Messages

**Q: "Permission denied" error when accessing CF7 Security menu.**

A: Your user account lacks `manage_options` capability.

**Solution:**
1. Contact site administrator to grant permissions
2. Or temporarily add capability:
```php
// functions.php (temporary)
$user = wp_get_current_user();
$user->add_cap('manage_options');
```

---

**Q: "Failed to write to settings file" error when saving settings.**

A: File permissions issue.

**Solution:**
```bash
# SSH access required
chmod 644 /path/to/cf7-security/settings.json
chown www-data:www-data /path/to/cf7-security/settings.json  # Replace www-data with your web server user
```

---

**Q: Dashboard shows "0 attacks" but I know spam was blocked.**

A: **Possible causes:**
1. **Logging disabled:** Go to **Settings → Logging Configuration** and enable **Enable security logging**
2. **Log file corrupted:** Delete `security_incidents.json` (will regenerate on next event)
3. **Browser cache:** Hard refresh (Ctrl+F5) the dashboard

---

### Compatibility Issues

**Q: Plugin conflicts with [other plugin name]?**

A: **Debugging steps:**
1. Deactivate all plugins except CF7 and CF7 Spam Checker
2. Test form submission
3. Reactivate plugins one-by-one to identify conflict

**Known Conflicts:**
- **None reported** as of version 1.0

**Report conflicts:** [GitHub Issues](https://github.com/paulmann/Contact-Form-7-Spam-Checker/issues)

---

**Q: Forms not submitting after plugin activation.**

A: **Quick diagnostics:**
1. Check if IP is banned: **IP Management → Banned IPs** (search for your IP)
2. Temporarily disable protection: **Settings → Disable all modules** and test
3. Review browser console for JavaScript errors

**Debug mode:**
```php
// functions.php
add_action('wpcf7_before_send_mail', function($contact_form) {
    error_log('CF7 form submitted: ' . print_r($_POST, true));
});
```

---

### Data & Privacy

**Q: Is the plugin GDPR compliant?**

A: Yes, with proper configuration:
- **IP addresses** are personal data under GDPR
- **Lawful basis:** Legitimate interest (security)
- **Data subject rights:** Supported (manual IP removal)
- **Retention:** Configurable (30-90 days recommended)

**GDPR Checklist:**
- [ ] Add privacy notice explaining IP logging
- [ ] Configure reasonable log retention period
- [ ] Provide contact method for IP removal requests

---

**Q: How do I delete all logs for GDPR compliance?**

A: **Manual deletion:**
```bash
rm /path/to/cf7-security/security_incidents.json
rm /path/to/cf7-security/ban_list.json
```

**Selective deletion:**
Edit JSON files and remove entries for specific IPs.

---

### Advanced Troubleshooting

**Q: How do I enable debug logging?**

A: Add to `wp-config.php`:
```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

Logs written to `/wp-content/debug.log`.

---

**Q: Plugin activated but no validation occurring.**

A: **Verification test:**
1. Submit form with SQL keyword (e.g., name: `DROP TABLE`)
2. Check if blocked

**If not blocked:**
```php
// Verify hooks registered
add_action('init', function() {
    global $wp_filter;
    error_log('WPCF7 validation hooks: ' . print_r($wp_filter['wpcf7_validate_text'], true));
});
```

---

**Q: JSON file corruption detected. How do I recover?**

A: **Reset to defaults:**
```bash
# Backup first
cp settings.json settings.json.bak

# Reset (plugin will regenerate)
rm settings.json
rm ban_list.json
rm white_list.json
```

Reactivate plugin to regenerate defaults.

---

## Still Need Help?

**Community Support:**
- GitHub Issues: [Report bugs/request features](https://github.com/paulmann/Contact-Form-7-Spam-Checker/issues)
- GitHub Discussions: [Ask questions](https://github.com/paulmann/Contact-Form-7-Spam-Checker/discussions)

**Developer Contact:**
- Email: mid1977@gmail.com
- Website: [https://deynekin.com](https://deynekin.com)

---
*Back to [Home](Home)*