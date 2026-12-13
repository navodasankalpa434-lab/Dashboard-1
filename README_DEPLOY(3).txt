ShadowXcheatZz FFGlory Reseller Store

Deploy these four files: app.py, requirements.txt, Procfile, README_DEPLOY.txt.
1. Back up your database. Keep the same persistent DB_PATH/database volume.
2. Replace app.py and deploy the four files.
3. In Kurox Environment Variables add FFGLORY_API_KEY = your personal FFGlory key. Never put it in app.py.
4. Restart the app.
5. Admin: open FFGlory Panel, set reseller prices (Rs) and enabled regions, then Save Prices.
6. Resellers: open Glory Store and buy a group using their own dashboard wallet.

Billing: server checks the admin account's matching Basic/Premium FFGlory balance before launch. If it is empty, reseller wallet is not charged. The wallet is charged only after FFGlory confirms success with a group ID. Resellers never receive upstream balance values. The store refreshes every 60 seconds while open. Resellers can manage only groups they purchased.

Test with one low-cost order before giving access to all resellers. Use persistent storage; the included Procfile uses one Gunicorn worker for SQLite write safety. Live FFGlory authentication/launch must be verified with your own API key and account.
