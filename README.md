# Digital Yarn BinCard

A digital bin card for tracking yarn lots: what came in, what went out, what is left and where it is stored.

Built by **Tanmoy Mazumder** during a 4-week Industrial Engineering internship at American & Efird (Bangladesh) Ltd., 2026.

## The problem

Shop floor stock was not easy to see. This project keeps each lot's balance, movement history and location in one place.

## What is included

| File | What it is |
|---|---|
| `BinCard_Location.xlsm` | Excel BinCard with VBA macros |
| `BINCARD.html` | Web-based ERP prototype, built as a follow-up |

The two files work separately. Entries made in one do not appear in the other.

## Excel BinCard

**Features**

- Enter a lot number to see TKT, package size, supplier, balance, last voucher and location
- Record Issue or Receive transactions
- Automatic new balance, voucher number and box reference
- Confirmation step before a transaction is saved
- Printable bin card layout
- Storage locations A to D

**Sheets**

| Sheet | Purpose |
|---|---|
| Transaction Entry | Look up a lot, enter a transaction, print the card |
| Simulation Database | Transaction history (sample data) |
| _LotLookup | Current details and balance of each lot |

**How to use**

1. Open the file in desktop Microsoft Excel and enable macros.
2. On **Transaction Entry**, type the lot number in `C5`.
3. Choose the type in `C14`, then enter quantity (`C15`) and date (`C16`, DD/MM/YYYY).
4. Check the new balance. To print the card, click **Print** before committing.
5. Click **Commit Transaction**, confirm, then save with `Ctrl+S`.

## Web prototype

**Features**

- Login with four roles: Admin, Manager, Operator, Viewer
- Dashboard, lot list, transaction ledger and lot history
- Register new lots and record transactions
- Blocks an issue larger than the available balance
- QR code for a lot or voucher
- Reports on balance by supplier, TKT and location
- User management and dark mode

**How to run**

Open `BINCARD.html` in a modern browser. An internet connection is needed to load its libraries.

**Demo logins**

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Manager | `manager` | `mgr123` |
| Operator | `operator` | `op123` |
| Viewer | `viewer` | `view123` |

**Built with:** HTML, CSS, JavaScript, React, QRCode.js

## Known limitations

- Excel: new lots cannot be created from the entry sheet.
- Excel: the **Both** type uses one quantity for receive and issue, so the balance does not change. Record them as two separate entries.
- Excel: there is no check against issuing more than the balance.
- Web: data is saved only in that browser, with no shared database.
- Web: logins are for demonstration only and are not secure.

## Possible next steps

- A shared database and secure login
- Separate receive and issue quantities in Excel
- Barcode or QR scanning at the point of entry

## Data note

This project carries the company's name. Get permission from the company before sharing the files publicly.
