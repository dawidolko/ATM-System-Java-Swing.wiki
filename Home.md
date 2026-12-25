# ATM System (Java Swing)

![ATM System (Java Swing): a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/ATM-System-Java-Swing/images/banner.jpg)

A desktop cash machine simulator written in Java Swing for an object-oriented programming course. You pick a card, enter its PIN, and then check the balance, withdraw, deposit or view the transaction history. Cards, balances and history are stored in a MySQL database (`atm`), so the account state survives a restart.

Video demo: [YouTube](https://www.youtube.com/watch?v=PrwN3nVvUKE). The app runs locally only; there is no hosted version.

## Features

- Card selection from the `karty` table and a PIN check before the operations menu
- PIN lockout: three wrong PINs block entry for three minutes
- Balance view, withdrawal and deposit, each in its own window; every operation is written to the history table
- Transaction history in a `JTable` (`MyTableModel`), newest first
- CSV export of all three tables to the Desktop and CSV import by file name prefix
- Background music (`please_calm_my_mind.wav`) with a volume slider on the main screen
- `MainRandomPassword`, a separate entry point that writes new random four-digit PINs for each card type
- Class diagram in PlantUML ([`public/src/Diagram.puml`](https://github.com/dawidolko/ATM-System-Java-Swing/blob/main/public/src/Diagram.puml)) and course documentation in [`docs/`](https://github.com/dawidolko/ATM-System-Java-Swing/tree/main/docs)

![Dashboard window with the card type list, the INSERT YOUR CARD button and the volume slider](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo12.png)

![Menu window with four operations: account state, paycheck, payment and transaction history](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo18.png)

## Tech stack

- Java with Swing; window layouts are IntelliJ IDEA GUI Designer `.form` files
- JDBC with MySQL Connector/J 8.2.0 (jar committed at `public/mysql-connector-j-8.2.0.jar`)
- MySQL or MariaDB (SQL dumps exported from phpMyAdmin)
- No Maven or Gradle; the project is an IntelliJ module (`ATM-System-Java-Swing.iml`)

A Polish README is in [`README_POLISH.md`](https://github.com/dawidolko/ATM-System-Java-Swing/blob/main/README_POLISH.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
