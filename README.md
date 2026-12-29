# Ruby Vault
A Thai-language personal game resource tracker, buildless and mobile-first.
## Run
Open index.html, or deploy the root directory to GitHub Pages. HTTPS enables offline PWA support.
Records remain in the device's localStorage. No login, server, analytics, game integration, or external requests. Public repository contains app code and original icons only. Use JSON backup in Settings to migrate devices. The local backup contains your data; keep it private.
On first launch, an optional URL fragment `#start=NUMBER` initializes the main account, with target 7000 and weekly rank reward 80. The fragment isn't transmitted to the web server. It is ignored after data has been saved.
Monthly stats exclude initial balances; predictions use Saturdays at 22:00 Asia/Bangkok and estimated extra rewards at month-end. Records must be entered manually.
All included icons are original generic game-style designs, not official game characters or art.
