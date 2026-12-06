# FAQ

### Why do I get a NullPointerException when I build with plain `javac`?

The Swing components (`panelDashboard`, buttons, combo boxes) are laid out in IntelliJ GUI Designer `.form` files. The Java sources contain no generated `$$$setupUI$$$` code, so only IntelliJ's form compiler creates those components. Build and run from IntelliJ IDEA, or switch the GUI Designer setting to generate the layout into Java source.

### The README says Paycheck is the deposit window. Which is which?

The code is the reverse: `PaycheckWindow` withdraws (records `WITHDRAW`) and `PaymentWindows` deposits (records `DEPOSIT`). There is no separate bill payment operation in the code.

### History inserts fail on Linux. Why?

The table is created as `tablehistory`, but `PaycheckWindow`, `PaymentWindows` and `HistoryWindow` query `tableHistory`. MySQL on Linux treats table names as case-sensitive by default, so those queries fail there. On Windows and macOS the default settings ignore the case.

### How do I change the database credentials?

Edit the constants in `public/src/DatabaseConnector.java`. The app expects `localhost:3306`, database `atm`, user `root` and an empty password.

### Does the Docker setup connect the app to the MySQL container?

Not without changes. The container publishes port 3308 and sets its own passwords, while the app looks for port 3306 with an empty root password.

### The music does not play.

`Dashboard.playSound()` opens `please_calm_my_mind.wav` as a relative path, so the working directory must be the repository root. `Main` prints the working directory on start to help with this.

### Why is the wrong card's balance shown after I edit the `karty` table?

The selected card ID is computed as the combo box index plus one, so the code assumes card IDs run 1, 2, 3 with no gaps.

### What does the Import button expect?

A CSV file whose name starts with `karty`, `tablehistory` or `stan_konta`; the prefix picks the target table. Export writes `<table>_export.csv` files to `~/Desktop`.

### Are PINs stored securely?

No. PINs are plain four-digit strings in the `karty` table. This is a course project, not banking software.
