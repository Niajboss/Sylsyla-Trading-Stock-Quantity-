SELLER INVENTORY MANAGER v2 - OFFLINE ANDROID SOURCE
Modules:
1. Purchase: item-wise incoming quantities.
2. Sales: every sale requires seller name.
3. Damage: item-wise damaged quantities.
4. Stock: automatic Purchase - Sales - Damage.
5. Reports: totals, seller-wise sales, recent transaction list.
21 items: COR, PAR, SAB, NAN, GR, RED, JAR, ON, BGL, PAL, MOLO, ROW, POI, METH, BAR, RAI, KOPI, FIZ, KAN, SBNK, REHN.
Decimal quantities supported (e.g. 12.50).
Sales and Damage are blocked if requested quantity exceeds current stock.
All records are stored in local SQLite on the Android phone. No internet is required after installation.
APK build: push source to GitHub; open Actions; run Build Android APK; download artifact ZIP; extract app-debug.apk and install.
Important: This is the source project ZIP, not a ready-to-install APK. Current version does not include CSV export/backup/restore. Uninstalling the app can delete its local data.
