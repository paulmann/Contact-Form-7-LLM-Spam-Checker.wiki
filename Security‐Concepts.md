# Security Architecture

This document outlines the security principles, threat models, and defense mechanisms implemented in the CF7 Spam Checker plugin.

## Defense-in-Depth Strategy

The plugin employs a **multi-layered security approach**, ensuring that if one protection mechanism is bypassed, additional layers provide redundancy.

### Layer 1: Network-Level Filtering
**IP Blacklist/Whitelist**
- Pre-validation IP checks prevent processing of submissions from known malicious sources
- Whitelist bypass for trusted networks (office IPs, development environments)
- Automatic ban escalation based on attack threshold

### Layer 2: Rate Limiting
**Request Throttling**
- Limits submission frequency per IP address
- Configurable thresholds: requests per minute, ban duration, permanent ban trigger
- Prevents brute-force attacks and automated spam bots

### Layer 3: Input Validation
**Field-Level Inspection**
- Language-specific character set validation
- Length constraints (min/max) for name, email, message fields
- MIME type verification for file uploads
- Pattern matching against attack signatures

### Layer 4: Content Analysis
**Malicious Pattern Detection**
- SQL injection syntax detection
- XSS vector identification (script tags, event handlers)
- CSRF token validation
- Spam keyword filtering

### Layer 5: Behavioral Analysis
**Bot Detection**
- User-Agent string fingerprinting
- Known bot signature database
- Timing analysis (submissions too fast for human interaction)

### Layer 6: Logging and Monitoring
**Incident Response**
- Real-time event logging with structured JSON format
- Attack pattern visualization in dashboard
- Retention policies for compliance (GDPR, PCI-DSS)

## Threat Model

### Identified Threats

#### T1: SQL Injection via Form Fields
**Attack Vector:** Attacker submits SQL syntax in text fields to manipulate backend queries.

**Mitigation:**
- Pattern matching for SQL keywords: `SELECT`, `UNION`, `DROP`, `INSERT`, `DELETE`
- Detection of SQL comment syntax: `--`, `/*`, `*/`
- Validation rejects submissions containing detected patterns
- Logged as `SQL_INJECTION` event

**Residual Risk:** Zero-day SQL injection variants may evade pattern detection.

#### T2: Cross-Site Scripting (XSS)
**Attack Vector:** Injection of JavaScript or HTML tags to execute malicious code in admin context.

**Mitigation:**
- Blocking of `<script>`, `<iframe>`, `<object>`, `<embed>` tags
- Detection of event handlers: `onclick=`, `onerror=`, `onload=`
- Data URI scheme filtering: `javascript:`, `data:text/html`
- Logged as `XSS_ATTACK` event

**Residual Risk:** Obfuscated XSS payloads (base64-encoded, hex-encoded) may bypass filters.

#### T3: Cross-Site Request Forgery (CSRF)
**Attack Vector:** Unauthorized form submissions from attacker-controlled sites.

**Mitigation:**
- WordPress nonce validation on form processing
- Referrer header verification
- Token expiration after configurable period
- Logged as `CSRF_ATTEMPT` event

**Residual Risk:** CSRF attacks require nonce implementation in CF7 form configuration (not automatic).

#### T4: Automated Bot Submissions
**Attack Vector:** Mass spam submissions via automated scripts.

**Mitigation:**
- User-Agent blacklist (known bot patterns: `python-requests`, `curl`, `wget`)
- Rate limiting (max requests per minute)
- Behavioral timing analysis
- Logged as `BOT_DETECTED` event

**Residual Risk:** Sophisticated bots mimicking legitimate browser User-Agents may bypass detection.

#### T5: File Upload Exploitation
**Attack Vector:** Uploading executable files or scripts disguised as documents.

**Mitigation:**
- Extension whitelist: `.pdf`, `.jpg`, `.png`, `.docx`, `.txt`
- MIME type validation against file extension
- Size limit enforcement (default: 10 MB)
- Script tag detection in uploaded files
- Logged as `FILE_UPLOAD_VIOLATION` event

**Residual Risk:** Polyglot files (valid image + executable payload) may evade detection.

## Security Design Principles

### Principle 1: Fail-Safe Defaults
- All protection modules enabled by default
- Strict validation rules (can be relaxed by administrator)
- Deny-by-default IP access (whitelist overrides)

### Principle 2: Least Privilege
- Admin functions require `manage_options` capability
- AJAX endpoints protected with nonce verification
- Log files stored outside web root (when possible)

### Principle 3: Complete Mediation
- Every CF7 submission passes through validation pipeline
- No bypasses for "trusted" form IDs (unless whitelisted IP)
- Validation occurs at priority 20 (after CF7 built-ins)

### Principle 4: Open Design
- Security through transparency (no "security by obscurity")
- Source code publicly available on GitHub
- Validation rules documented in admin settings UI

### Principle 5: Separation of Duties
- Validation logic isolated from logging
- IP management decoupled from event recording
- Settings persistence independent of operational state

## Data Privacy and Compliance

### GDPR Considerations

**Personal Data Collected:**
- IP addresses (Article 4(1) defines IP as personal data)
- User-Agent strings (may reveal device/OS information)
- Submission timestamps

**Lawful Basis:**
- **Legitimate Interest** (Article 6(1)(f)): Security of website and prevention of abuse

**Data Subject Rights:**
- **Right to Access:** Administrators can search logs by IP
- **Right to Erasure:** IP entries can be removed from ban list and logs
- **Right to Rectification:** Ban reasons can be edited

**Data Retention:**
- Configurable log retention (default: 30 days)
- Automatic purge of expired records
- Permanent bans retained indefinitely (until manually removed)

### PCI-DSS Implications

If contact forms collect payment card data:
- **Requirement 6.5.1:** SQL injection protection (implemented)
- **Requirement 6.5.7:** XSS protection (implemented)
- **Requirement 10:** Logging and monitoring (implemented)

**Note:** CF7 Spam Checker does NOT handle, store, or transmit cardholder data directly.

## Incident Response Workflow

### Detection
1. Malicious submission triggers validation rule
2. Event logged to `security_incidents.json`
3. IP added to temporary ban list (if rate limit exceeded)
4. Dashboard metrics updated in real-time

### Analysis
1. Administrator reviews **Dashboard → Attack Statistics**
2. Identifies attack type distribution
3. Correlates IP addresses with repeated offenses

### Containment
1. Apply **Permanent Ban** to persistent attackers
2. Adjust rate limiting thresholds if under DDoS
3. Enable additional protection modules (if disabled)

### Recovery
1. Unban false positives (legitimate users)
2. Whitelist trusted IP ranges
3. Reconfigure language validation for international audiences

### Lessons Learned
1. Export security logs for offline analysis
2. Update pattern matching rules based on new attack vectors
3. Adjust ban thresholds to balance security and usability

## Security Limitations

### Known Limitations

1. **Client-Side Bypass:** Plugin operates server-side; attackers can bypass JavaScript-based protections
2. **Distributed Attacks:** Single IP rate limiting ineffective against botnets
3. **Zero-Day Exploits:** Novel attack patterns not in detection database may succeed
4. **Social Engineering:** Plugin cannot detect phishing or impersonation in message content
5. **CAPTCHA Not Included:** No human verification mechanism (recommend pairing with reCAPTCHA)

### Not Protected Against

- **DDoS (Layer 7):** High-volume attacks require upstream mitigation (CDN, WAF)
- **Account Takeover:** Plugin does not validate user credentials
- **Email Spoofing:** Does not verify sender email authenticity
- **Insider Threats:** Administrators can disable all protections

## Recommended Complementary Security

### Additional WordPress Security Plugins
- **Wordfence** or **Sucuri**: Web Application Firewall (WAF)
- **Akismet**: Cloud-based spam filtering
- **Google reCAPTCHA**: Human verification

### Server-Level Security
- **Fail2Ban**: Automatic firewall rule generation
- **ModSecurity**: Apache/Nginx WAF
- **SSL/TLS**: Encrypt form submissions (HTTPS required)

### Network Security
- **CDN with DDoS Protection**: Cloudflare, AWS CloudFront
- **Rate Limiting at Reverse Proxy**: Nginx `limit_req_zone`

---
*Back to [Home](Home)*