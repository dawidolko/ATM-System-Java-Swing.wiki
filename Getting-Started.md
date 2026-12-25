# Getting Started

## Prerequisites

- A JDK (the README asks for 17 or newer; the IntelliJ project is set to JDK 23, the Docker image uses 21)
- IntelliJ IDEA, because the window layouts are GUI Designer `.form` files (see [[FAQ]])
- MySQL or MariaDB on `localhost:3306` with user `root` and an empty password, or change the constants in `DatabaseConnector.java`

## Clone

```bash
git clone https://github.com/dawidolko/ATM-System-Java-Swing.git
cd ATM-System-Java-Swing
```

## Create the database

```bash
mysql -u root -p -e "CREATE DATABASE atm;"
mysql -u root -p atm < database/karty.sql
mysql -u root -p atm < database/stan_konta.sql
mysql -u root -p atm < database/tablehistory.sql
```

The dumps create and fill the `karty` (cards and PINs), `stan_konta` (balances) and `tablehistory` (operations) tables. The same data is in CSV files next to them. [`database/README.md`](https://github.com/dawidolko/ATM-System-Java-Swing/blob/main/database/README.md) describes the phpMyAdmin route (XAMPP or WAMP).

![SQL code creating the stan_konta, karty and tablehistory tables and filling them with values](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo11.png)

## Connection settings

[`public/src/DatabaseConnector.java`](https://github.com/dawidolko/ATM-System-Java-Swing/blob/main/public/src/DatabaseConnector.java):

```java
private static final String DATABASE_URL = "jdbc:mysql://localhost:3306/atm";
private static final String DATABASE_USER = "root";
```

The password constant is empty. Edit the file if your server differs.

![Project Structure window: Modules, Dependencies, plus button, JARs or Directories](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo8.png)

## Run in IntelliJ IDEA

1. Open the repository folder as a project. The module file and the MySQL driver library are already configured in `.idea/`.
2. Set the working directory of the run configuration to the repository root, so `please_calm_my_mind.wav` is found.
3. Run `Main`.

`MainRandomPassword` is a second `main` class. Running it overwrites every card's PIN with a random one and prints the new PINs to the console.

## Command line

The README gives this command. The driver jar in the repository is `public/mysql-connector-j-8.2.0.jar`, so adjust the file name:

```bash
javac -cp public/mysql-connector-j-8.2.0.jar -d out public/src/*.java
java -cp out:public/mysql-connector-j-8.2.0.jar Main
```

Plain `javac` does not process the `.form` files, so the windows may fail to open this way. See [[FAQ]].

There are no automated tests in the repository.
