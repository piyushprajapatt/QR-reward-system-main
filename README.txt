PLAYPERKS v3.4 - PHP / MySQL / XAMPP (college demo)
===================================================
Needs: PHP 8.0+ with PDO MySQL (standard XAMPP). No Node.js, npm, Composer, CDN or internet at runtime.

FRESH INSTALL
1. Copy this folder to C:\xampp\htdocs\playperks  (the hidden files .htaccess and .gitignore must be kept).
2. Start Apache and MySQL in XAMPP.
3. phpMyAdmin (http://localhost/phpmyadmin/) > Import > database.sql. Verify 10 tables:
   settings, batches, codes, redemptions, products, manufacturing, campaigns, batch_links, customers, wallet_entries.
4. Edit config.php: database user/password, admin_password (change it!), optional lan_ip.
5. Open http://localhost/playperks/ and sign in with admin_password from config.php.

UPGRADE FROM v3.1 / v3.2 / v3.3
Back up DB and folder first. Replace all files except config.php. Do NOT import database.sql again if tables exist
(it is safe, but unnecessary). From v3.1 only: import migration_v32.sql once.
v3.4 changes: wallet/ledger timestamps are now stored in UTC (previously shown 5.5 hours ahead in India),
price decimals round correctly, invalid QR links show "Code not found", dropdown cleanup, request body validation.

DEMO WALKTHROUGH
1. Products: add SKU TOY-001 and a product.
2. Manufacturing: register lot LOT-001, quantity 100.
3. Campaigns: active campaign, budget Rs 3000, 100 points, milestone every 5 claims, bonus Rs 20. Default 10 points = Rs 1.
4. Generate QR: choose lot + campaign, quantity 5, validity 365. (Or choose neither for a standalone batch.)
5. Print / QR: print A4, save PDF, download PNG, or export URLs. Scan from a phone on the same Wi-Fi.
   Check detected IPv4 under Settings; set lan_ip in config.php if the wrong adapter is chosen. Never expose to the internet.
6. Claim with a dummy Indian mobile number and choose a 6-digit PIN on the first claim. Same number+PIN afterwards.
   Wallet: http://localhost/playperks/?wallet=1
   After 5 claims in the same campaign: 5 x Rs 10 + Rs 20 milestone + Rs 20 Silver level-up = Rs 90 (900 points).
   Same QR again: rejected. Wrong PIN: rejected, QR stays usable.
7. Withdrawal (demo only): unlocked permanently after 2 claims; withdraws the full balance; writes a negative ledger entry.

RULES
- Tiers by lifetime QR claims: Bronze 0-4, Silver 5-14, Gold 15-29, Diamond 30+.
- Level-up bonus on claim 5/15/30: Rs 20/50/100 once. Later claims earn +10/25/50% of the base reward.
- Campaign budget reserves quantity x (base reward + full milestone bonus). Tier/level bonuses are outside the campaign budget.

LIMITATIONS
- Demo ledger, not real money. No OTP, PIN reset or SMS. Mobile ownership is not verified: use dummy numbers only.
- Local HTTP, default settings: college demo only. Production would need HTTPS, OTP, rate limiting and PIN recovery.
- Products, lots and campaigns can be created and listed but not edited or deleted.
