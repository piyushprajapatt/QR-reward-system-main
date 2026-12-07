# PlayPerks | QR-based factory loyalty system

PlayPerks v3.4 (v3.3 + fixes, see README.txt) is a local demonstration of a reward platform for a factory selling boxed physical products. An owner issues unique QR labels; a customer claims a guaranteed reward using a mobile number and PIN. The customer can earn points, unlock loyalty tiers and record simulated withdrawals. Admins can track product lots, campaigns, budgets, customer activity and redemptions.

**Deployment:** No public deployment is available. Local admin: http://localhost/playperks/ ; customer wallet: http://localhost/playperks/?wallet=1 . Customer QR links use the detected LAN IPv4, not localhost.

## Technology
PHP 8+ (PDO MySQL, sessions, password hashing), MySQL/MariaDB (XAMPP), Apache, HTML, CSS, vanilla JavaScript and bundled offline QR library (see LICENSE-QR.txt). No Node.js, npm, Composer or CDN needed for the final application. Node is used only for optional developer syntax checks.

## Installation on Windows / XAMPP
1. Start Apache and MySQL in XAMPP. Copy the repository application files into `C:\xampp\htdocs\playperks` (exclude `.git` and tests if deploying a copy).
2. For a **fresh database only**, open http://localhost/phpmyadmin/ and import `database.sql` (same content as `schema.sql`). It creates `qr_reward_system` and ten tables.
3. Edit `config.php` (DB host/port/user/password, `admin_password`, optional `lan_ip`). Change the default admin password. Default DB settings are for local XAMPP only.
4. Open the admin URL and sign in with the `admin_password` from `config.php`. Keep Apache and MySQL running; no terminal server command is needed.
5. For an **existing working v3.2/v3.3 installation**, keep your database untouched and keep your existing `config.php` when replacing files. This preserves the existing admin password and DB connection. Do not run any SQL for this upgrade. The final UI-only patch requires no migration. For older v2/v3/v3.1 installations back up first and apply the appropriate migrations in order (`migration_v3.sql`, `migration_v31.sql`, `migration_v32.sql`, as needed); do not apply older migrations over v3.2/v3.3.

## Demo workflow
- Create product TOY-001, manufacturing lot LOT-001 (100 units), active campaign with ₹3,000 budget, 100 points per QR, milestone every 5 claims and ₹20 milestone bonus. Generate 5 or more codes (maximum 1,000 per batch), print labels or save PDF via browser, or download PNG.
- Use a phone on the same private Wi-Fi. Allow Apache through private-network firewall; verify network URL in Settings. If automatic detection picks the wrong adapter, use the local `lan_ip` override. Existing printed links need reprinting after IP changes; tokens stay valid.
- Claim a QR using a dummy Indian mobile number and a six-digit PIN. Scratch animation is cosmetic. First successful claim earns ₹10 at default rate and locks withdrawal; second unlocks permanently. Withdraw the full available balance, see a negative ledger entry, and claim another QR to earn again. Duplicate/expired/disabled codes are rejected.
- Refresh admin dashboard to see updates. Five same-campaign claims yield ₹50 base + ₹20 milestone + ₹20 Silver level-up bonus = ₹90 earned (before withdrawals). From claim six, Silver adds 10% to base reward. Gold and Diamond have higher bonuses.

## Configuration and secrets
Settings live in `config.php`. `.env.example` is a placeholder list only and is not read by the application (no dotenv or environment support in this package). Do not commit real passwords or customer data; change `admin_password` before sharing the code. Run the wallet logic test with `php tests/wallet_test.php` (needs PHP CLI, no database).

## Documentation and testing
- [ASSUMPTIONS.md](ASSUMPTIONS.md) — decisions and limitations.
- [ARCHITECTURE.md](ARCHITECTURE.md) — stack, data model, diagrams and API flows.
- [AI_LOG.md](AI_LOG.md) — key AI interactions and corrections.
- [TESTS.md](TESTS.md) — executed checks and manual test plan.
- [HISTORY.md](HISTORY.md) — provenance of reconstructed version commits.

This is a college demonstration, not a real payment service. No real money is transferred, no OTP/PIN recovery is implemented, and no public production deployment has been verified.
