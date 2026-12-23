# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 36 ملفاً · 1556 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: repomap.py 151 · ui_audit.py 107 · AssignScreen.kt 103 · Dao.kt 91 · Entities.kt 83 · unpack-zip.yml 79 · CustomerDetailsScreen.kt 68 · build.gradle 65

### ./
- CLAUDE.md (56)
- README.md (3)
- build.gradle (6)
- settings.gradle (17)
### .github/workflows/
- repomap.yml (41)
- unpack-zip.yml (79)
### app/
- build.gradle (65)
### app/src/main/
- AndroidManifest.xml (27)
### app/src/main/java/com/abdullah/netsubsmanager/
- App.kt (6): App
- MainActivity.kt (59): MainActivity, AppNavHost, Routes
### app/src/main/java/com/abdullah/netsubsmanager/data/
- AppDatabase.kt (32): AppDatabase
- Dao.kt (91): AccountDao, CustomerDao, AssignmentDao, PaymentDao, ReportsDao
- Entities.kt (83): Account, Customer, Assignment, Payment, CustomerStats, DeliveredUser
### app/src/main/java/com/abdullah/netsubsmanager/repo/
- Repository.kt (50): Repository
### app/src/main/java/com/abdullah/netsubsmanager/ui/screens/
- AccountsScreen.kt (51): AccountsScreen
- AssignScreen.kt (103): AssignScreen
- CustomerDetailsScreen.kt (68): CustomerDetailsScreen
- CustomersScreen.kt (46): CustomersScreen
- DashboardScreen.kt (45): DashboardScreen
- ImportExportScreen.kt (39): ImportExportScreen
- PaymentsScreen.kt (54): PaymentsScreen, DropdownMenuBox
- SettingsScreen.kt (32): SettingsScreen
### app/src/main/java/com/abdullah/netsubsmanager/ui/theme/
- Color.kt (4)
- Theme.kt (14): AppTheme
- Type.kt (4)
### app/src/main/java/com/abdullah/netsubsmanager/util/
- Clipboard.kt (13): copyToClipboard
- FileIO.kt (45): parseBdfOrCsv, Backup, SimpleAccount, SimpleCustomer, SimpleAssignment, SimplePayment
- Formatters.kt (25): defaultMessageTemplate, renderTemplate, daysRemaining
- Notifications.kt (60): ensureChannel, scheduleExpiryReminder, ExpiryReceiver
- Settings.kt (27): SettingsKeys, Settings
- Sms.kt (14): sendSms
### app/src/main/resources/values/
- strings.xml (6)
### app/src/main/resources/xml/
- backup_rules.xml (9)
### docs/
- repo-map.md (24)
### tools/
- repomap.py (151): files, symbols, build, main
- ui_audit.py (107): kt_files, audit, top, render, main
<!-- repomap:auto:end -->
