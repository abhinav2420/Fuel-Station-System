# ⚡ Energy 24/7

### Fuel station management, from the price board to the final printout.

**Energy 24/7** is a Flask web app that brings fuel station operations into one dashboard. Customers can check live prices and stock, while admins and staff manage inventory, record sales, and print invoices.

`Python` · `Flask` · `Jinja2` · `HTML5` · `CSS3`

---

## ⛽ One station, three workflows

| Customer | Admin | Staff |
| :--- | :--- | :--- |
| Check available fuel | Log in to the admin panel | Select an employee for the shift |
| View the live price board | Update stock and unit prices | Record a fuel sale |
| See total sales earnings | Manage station inventory | Print an invoice or start the next sale |

## ✨ Feature highlights

### 📊 Live station dashboard
- Display available Petrol and Diesel quantities.
- Show total earnings from recorded sales.
- View a price board for Petrol and Diesel (₹/litre) and EV charging (₹/kWh).

### 🔐 Admin control panel
- Log in with an admin name and password.
- Show an alert when login credentials are invalid.
- Update available quantity and unit price for each fuel type.

### 🧾 Sales counter
- Record the selected employee and shift start time.
- Enter fuel type, quantity, customer name, and mobile number.
- Warn staff when a requested sale exceeds available stock.
- Print an invoice with transaction details, employee and customer IDs, and a QR code.
- Jump straight to the next sale, view the receipt, or log out.

## 🔄 How a sale flows

```mermaid
flowchart LR
    A[Admin login] --> B[Select employee]
    B --> C[Enter sale details]
    C --> D{Enough stock?}
    D -- No --> E[Show low-stock warning]
    E --> C
    D -- Yes --> F[Record sale and update stock]
    F --> G[View or print invoice]
    G --> H[Next sale or log out]
```

## 🛠️ Built with

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Templates | HTML5, Jinja2 |
| Styling | Custom CSS, Poppins and Inter |
| Database | Add your database engine here |

## 📁 Project map

```text
Energy-24-7/
├── app.py                    # Flask routes and database logic
├── templates/
│   ├── index.html            # Live station dashboard
│   ├── showPrices.html       # Fuel and EV price board
│   ├── adminLogin.html       # Admin login
│   ├── selectTask.html       # Admin menu
│   ├── updatestock.html      # Stock and price editor
│   ├── selectEmployee.html   # Employee selection
│   ├── transaction.html      # Sales entry form
│   ├── selectPrint.html      # Post-sale actions
│   ├── print.html            # Printable invoice
│   └── warning.html          # Login and stock alerts
└── static/
    ├── *.css                 # Page stylesheets
    └── QR.svg                # Invoice QR code
```

## 🚀 Quick start

### Requirements

- Python 3.9 or newer
- pip
- Git

### 1. Clone the repository

Replace `YOUR-USERNAME` and `YOUR-REPO` with your GitHub details.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Flask

```bash
pip install flask
```

Install any additional dependencies used by your database driver before starting the app.

### 4. Configure and run

Configure the database connection and admin credentials for your local environment, then run:

```bash
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

> **Keep credentials private:** Use environment variables for passwords and the Flask secret key. Never commit them to GitHub.

## 🗺️ Route directory

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Live stock and total earnings |
| GET | `/showprices` | Current price board |
| GET | `/adminlogin` | Admin login page |
| POST | `/check_login` | Validate admin credentials |
| GET | `/updatestock` | Open the stock editor |
| POST | `/execute_update` | Save stock and price changes |
| GET | `/Employee` | Open employee selection |
| POST | `/choose_employee` | Save the selected employee in the session |
| POST | `/create_transaction` | Record a fuel sale |
| POST | `/print` | Display the latest invoice |

## 🧭 Roadmap

- [ ] Hash admin passwords and strengthen session and role management.
- [ ] Add daily and monthly sales reports.
- [ ] Load the employee list from the database.
- [ ] Add separate EV charging usage tracking.
- [ ] Improve the layout for mobile screens.

## 📄 License

If you choose the MIT License, add a `LICENSE` file to the repository and update this section to link to it.

---

**Energy 24/7** · Built with Flask for fuel station operations.
