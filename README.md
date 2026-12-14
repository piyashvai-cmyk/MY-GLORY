# PIYASH VAI — FREE FIRE GLORY SYSTEM

- **Product Name:** PIYASH VAI
- **Subtitle:** FREE FIRE GLORY SYSTEM
- **Admin Username:** `@FFHSELL`
- **Telegram Support:** https://t.me/ONLY_PIYASH_VAI
- **Bot Nickname Prefix:** `PIYASH`
- **Theme:** Premium Emerald Green & Matte Black (`#080D0B` / `#101A14` / `#00E676` / `#00C853`)

## Installation & Setup

1. Install Python 3.10+ dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env and set a strong ADMIN_PASSWORD and PIYASH_LICENSE_SECRET
   ```
3. (Optional) Generate a local signed license key via CLI:
   ```bash
   python app.py make_license 30 1 "Production deployment"
   ```
4. Start the server:
   ```bash
   python app.py
   ```
5. Open in browser:
   - User Login: `http://localhost:20002/login`
   - Dashboard: `http://localhost:20002/dashboard`
   - Live Console: `http://localhost:20002/index`
   - Admin Panel: `http://localhost:20002/admin-panel`

## Security Notes
- Never commit `.env`, `.license_secret`, `users.json`, or `token_cache.json`.
- Always deploy behind HTTPS in production and set `PIYASH_FORCE_SECURE_COOKIE=1`.
- See `SECURITY_AUDIT.md`, `LICENSE_SYSTEM_REPORT.md`, `ARCHITECTURE_AND_MODIFIED_FILES.md`, and `TEST_REPORT.md` for full audit and verification details.
