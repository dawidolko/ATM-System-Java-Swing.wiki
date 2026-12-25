# Architecture

## Folder structure

```text
ATM-System-Java-Swing/
├── public/src/                 all Java sources, .form layouts, images, PlantUML diagram
├── public/mysql-connector-j-8.2.0.jar
├── database/                   SQL dumps and CSV exports of karty, stan_konta, tablehistory
├── docs/                       course documentation (PDF, DOCX)
├── img/                        README screenshots
├── please_calm_my_mind.wav     background music loaded from the working directory
└── .tools/docker/              Dockerfile and docker-compose.yml
```

The `public/production/` and `out/` folders hold compiled IntelliJ output, not sources.

## Classes

| Class | Role |
| --- | --- |
| `Main` | Entry point: tests the database connection, opens `Dashboard` and starts the music |
| `Dashboard` | Main screen: card list, card type radio buttons, CSV export and import, volume slider, exit |
| `PinWindow` | Checks the PIN against `karty`; three failures lock entry for three minutes |
| `MenuWindow` | Operations menu for the selected card |
| `BalanceWindow` | Reads `saldo` from `stan_konta` |
| `PaycheckWindow` | Withdrawal: subtracts from the balance and records `WITHDRAW` |
| `PaymentWindows` | Deposit: adds to the balance and records `DEPOSIT` |
| `HistoryWindow` | Lists the card's rows from the history table, newest first |
| `MyTableModel`, `CardItem` | Table model and card list item |
| `DatabaseConnector` | Opens a JDBC connection with hard-coded URL and credentials |
| `MainRandomPassword` | Separate tool that regenerates PINs |

Every window opens its own JDBC connection through `DatabaseConnector.connect()` and runs SQL directly; there is no DAO layer.

![UML class diagram with the fields and methods of every class](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo3.png)

## Window flow

```mermaid
flowchart LR
    M[Main] --> D[Dashboard]
    D -->|choose card| P[PinWindow]
    P -->|correct PIN| MW[MenuWindow]
    P -->|3 wrong PINs| L[3 min lockout]
    MW --> B[BalanceWindow]
    MW --> W[PaycheckWindow - withdraw]
    MW --> Dep[PaymentWindows - deposit]
    MW --> H[HistoryWindow]
    B & W & Dep & H -->|return| MW
    D & B & W & Dep & H & MW -.-> DB[(MySQL atm)]
```

![PIN window with four hidden digits typed in and the ENTER button](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo17.png)

![Transaction history window with the account statement table and the EDIT, DELETE and CLEAR buttons](https://raw.githubusercontent.com/dawidolko/ATM-System-Java-Swing/main/img/photo22.png)

## Database

| Table | Columns |
| --- | --- |
| `karty` | `id`, `typ`, `PIN` |
| `stan_konta` | `id`, `karta_id`, `saldo` |
| `tablehistory` | `transaction_id`, `karta_id`, `transaction_type`, `amount`, `transaction_date` |
