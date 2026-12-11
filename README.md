<!-- HEADER BANNER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:e50914&height=200&section=header&text=🎬%20Movie%20Manager&fontSize=55&fontColor=ffffff&desc=Cinema%20Ticket%20Booking%20and%20Management%20System&descAlignY=75" width="100%" alt="Movie Manager banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-IT008-0A66C2?style=for-the-badge" alt="Course IT008" />
  <img src="https://img.shields.io/badge/UIT-VNU--HCM-003B73?style=for-the-badge" alt="UIT" />
  <img src="https://img.shields.io/badge/C%23-.NET%20Framework%204.8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET Framework 4.8" />
  <img src="https://img.shields.io/badge/UI-WinForms%20%2B%20Guna%20UI2-5C2D91?style=for-the-badge&logo=windows&logoColor=white" alt="WinForms" />
  <img src="https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
</p>

<p align="center">
  <b>A Windows desktop app that runs a whole cinema: movies, showtimes, seats, tickets, snacks, vouchers, staff and revenue.</b>
</p>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏛️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🧪 Testing](#-testing)
- [📄 Documentation](#-documentation)
- [⚠️ Known Limitations](#️-known-limitations)
- [👥 Team](#-team)
- [🙏 Acknowledgements](#-acknowledgements)
- [📜 License](#-license)

---

## 📖 Overview

**Movie Manager** is a WinForms application for managing a cinema's day-to-day operations. It covers the full customer journey — sign-up, movie and seat selection, snack ordering, voucher discounts, payment and ticket issuance — plus back-office tools for movies, showtimes, customers, staff and revenue statistics.

| | |
| :--- | :--- |
| **Course** | IT008 — Visual Programming (Lập trình trực quan), class IT008.Q14 |
| **University** | University of Information Technology (UIT), VNU-HCM |
| **Type** | Team course project (2 members) |
| **Timeline** | November 2025 |
| **Status** | ✅ Completed |

---

## ✨ Key Features

### 🔐 Accounts
- **Sign up / sign in** with an account profile view (`SignUp`, `SignIn`, `AccountDisplay`).
- **Password recovery by email:** a verification code is sent over SMTP with MailKit, then the password is reset (`ForgetPassword` → `ForgetPassVerification` → `ResetPassConfirm`).

### 🎥 Movies, Cinemas & Showtimes
- **Movie management:** add, edit and browse movies with posters (`MovieManage`, `Edit_MovieManage`, `MovieDisplay`, `SelectMovie`).
- **Cinema rooms & seat maps:** three screen layouts for interactive seat picking (`Cinema`, `ScreenLayout1/2/3`).
- **Showtime scheduling:** create and inspect showtimes per movie and hall (`ShowTimeManage`, `AddShowTime`, `Info_ShowTime`).

### 🎟️ Ticketing & Payment
- **Booking:** pick movie, showtime and seats, then issue tickets (`MovieTicket`, `TicketDisplay`).
- **Checkout:** choose a payment method and complete the bill (`Payment`, `PaymentMethod`).
- **Vouchers:** create discount vouchers manually or import them in bulk from Excel with MiniExcel (`VoucherManage`, `VoucherInput`).

### 🍿 Snacks
- **Snack catalogue & ordering** (`SnackManage`, `Edit_SnackManage`, `SnackDisplay`, `SelectSnack`) with order history (`History_SnackManage`).

### 👥 People
- **Customers:** register and edit customer records (`CustomerManage`, `CustomerInput`, `Edit_CustomerManage`).
- **Staff:** manage staff accounts and shifts (`StaffManage`, `Edit_StaffManage`).

### 📊 Statistics
- **Revenue dashboards** by customer, movie, snack and staff, drawn with WinForms charts (`Statistics`, `Analyst`).

---

## 🏛️ System Architecture

A classic **3-layer desktop architecture**: forms never write SQL directly; they go through DAO classes that return DTOs.

```mermaid
flowchart LR
    UI["WinForms UI<br/>(~35 forms, Guna UI2)"] --> DAO["DAO layer<br/>(MovieDAO, TicketDAO, …)"]
    DAO --> DP["DataProvider<br/>(SqlConnection)"]
    DP --> DB[("SQL Server<br/>MovieManager")]
    DAO -. returns .-> DTO["DTO layer<br/>(Movie, Ticket, Bill, …)"]
    DTO -. bound to .-> UI
```

1. **Presentation (`MovieManager/*.cs`):** one form per screen, each with its `.Designer.cs` and `.resx`.
2. **DTO (`MovieManager/DTO`):** plain objects for movies, showtimes, seats, tickets, bills, customers, staff, snacks and vouchers.
3. **DAO (`MovieManager/DAO`):** one class per entity; all go through `DataProvider`, which owns the connection string and runs parameterised queries.
4. **Database:** a normalised SQL Server schema created by `Database/Data.sql` (ER diagram in `Database/Diagram.png`).

---

## 🛠️ Technology Stack

| Component | Technology | Notes |
| :--- | :--- | :--- |
| **Language / Runtime** | `C#` / `.NET Framework 4.8` | `WinExe` project, `MovieManager.sln` |
| **UI** | `WinForms` + `Guna.UI2.WinForms` | Modern controls on every form |
| **Charts** | `System.Windows.Forms.DataVisualization` | Revenue charts in `Statistics` |
| **Database** | `Microsoft SQL Server` + `Microsoft.Data.SqlClient` | Schema & seed data in `Database/Data.sql` |
| **Email** | `MailKit` / `MimeKit` | Password-reset verification codes |
| **Excel import** | `MiniExcel` | Bulk voucher import (`Data/VoucherInput.xlsx`) |
| **IDE** | `Visual Studio 2019/2022` | .NET desktop development workload |

---

## 📂 Project Structure

```text
IT008/
├── MovieManager/            # WinForms project
│   ├── DAO/                 # Data access classes + DataProvider (connection string)
│   ├── DTO/                 # Data transfer objects
│   ├── *.cs / *.Designer.cs # One form per screen
│   └── packages.config      # NuGet packages
├── Database/
│   ├── Data.sql             # Create schema + sample data (database: MovieManager)
│   └── Diagram.png          # ER diagram
├── Data/                    # Posters, snack images, Excel samples (Data.xlsx, VoucherInput.xlsx)
├── Symbol/                  # UI icons
├── Report/BaoCaoDoAn.docx   # Project report (Vietnamese)
└── MovieManager.sln
```

---

## 🚀 Getting Started

### Prerequisites
- Windows 10/11
- **Visual Studio 2019/2022** with the *.NET desktop development* workload (.NET Framework 4.8)
- **SQL Server** (Express or Developer) and optionally **SSMS**

### 1. Clone
```bash
git clone https://github.com/miyxotkem/IT008.git
cd IT008
```

### 2. Create the database
Open `Database/Data.sql` in SSMS and execute it. It creates and populates the `MovieManager` database.

### 3. Configure the connection
The connection string lives in `MovieManager/DAO/DataProvider.cs`. The default targets the local default instance with Windows authentication:

```csharp
private string connectionSTR = @"Data Source=.;Initial Catalog=MovieManager;Integrated Security=True;Encrypt=False;TrustServerCertificate=True";
```

Change `Data Source` if you use a named instance (e.g. `.\SQLEXPRESS`).

### 4. Run
Open `MovieManager.sln`, let Visual Studio restore NuGet packages, set **MovieManager** as the startup project and press **F5**.

---

## 🧪 Testing

There is no automated test project. Features were tested manually against the sample data in `Database/Data.sql`; test scenarios are described in the project report.

---

## 📄 Documentation

| Document | Path |
| :--- | :--- |
| Project report (Vietnamese) | [`Report/BaoCaoDoAn.docx`](Report/BaoCaoDoAn.docx) |
| Database script | [`Database/Data.sql`](Database/Data.sql) |
| ER diagram | [`Database/Diagram.png`](Database/Diagram.png) |

---

## ⚠️ Known Limitations

- The connection string is hard-coded in `DAO/DataProvider.cs` rather than read from `App.config`.
- Windows-only (.NET Framework + WinForms).
- No automated tests.

---

## 👥 Team

<table>
  <tr>
    <td align="center"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="90" alt="Hồ Thịnh Phát" /><br /><b>Hồ Thịnh Phát</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/thichcodedao2006"><img src="https://github.com/thichcodedao2006.png" width="90" alt="Phạm Đan Trường" /><br /><b>Phạm Đan Trường</b></a><br /><sub>Developer</sub></td>
  </tr>
</table>

---

## 🙏 Acknowledgements

- **Nguyễn Thị Xuân Hương** — instructor of IT008, Faculty of Software Engineering, UIT.

---

## 📜 License

This is an academic project developed for **IT008** at UIT. No open-source license has been granted: all rights reserved by the authors. Please contact the team before reusing the code.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:e50914&height=100&section=footer" width="100%" alt="footer" />
</p>
