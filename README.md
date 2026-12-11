<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Movie Manager — cinema ticketing and operations for Windows" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#documentation">Docs</a> &nbsp;·&nbsp;
  <a href="#team">Team</a>
</p>

<br />

## Overview

Movie Manager is a Windows desktop app that runs a cinema end to end. Customers sign up, pick a movie, a showtime and seats, add snacks, apply a voucher and pay; staff manage movies, halls, showtimes, customers and staff accounts, and follow revenue on charts.

| Course | Lecturer | Team | Timeline | Status |
| :-- | :-- | :-- | :-- | :-- |
| IT008 · Visual Programming (Lập trình trực quan) · UIT, VNU-HCM | Dr. Nguyễn Thị Xuân Hương | 2 members | Nov 2025 | Completed |

## Highlights

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Booking flow</b><br />
      <sub>Movie → showtime → seats → snacks → voucher → payment → ticket, in one guided path.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Seat maps</b><br />
      <sub>Three hall layouts (<code>ScreenLayout1/2/3</code>) with live seat availability per showtime.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Snacks & vouchers</b><br />
      <sub>Snack catalogue and order history; vouchers created by hand or imported from Excel with MiniExcel.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b>Email password reset</b><br />
      <sub>A verification code is mailed with MailKit before the password can be reset.</sub>
    </td>
    <td valign="top">
      <b>Back office</b><br />
      <sub>Manage movies, showtimes, customers and staff with shifts from dedicated forms.</sub>
    </td>
    <td valign="top">
      <b>Revenue statistics</b><br />
      <sub>Charts by customer, movie, snack and staff in <code>Statistics</code>.</sub>
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    UI["WinForms UI<br/>~35 forms · Guna UI2"] --> DAO["DAO layer<br/>MovieDAO · TicketDAO · …"]
    DAO --> DP["DataProvider"]
    DP --> DB[("SQL Server<br/>MovieManager")]
    DAO -. "DTOs" .-> UI
```

Forms never write SQL. They call one DAO per entity, which goes through `DataProvider` (connection string + parameterised queries) and returns DTOs. The schema and sample data come from `Database/Data.sql`; the ER diagram is in `Database/Diagram.png`.

<details>
<summary><b>Tech stack</b></summary>
<br />

| Layer | Technology |
| :-- | :-- |
| Runtime | C# · .NET Framework 4.8 (WinExe) |
| UI | WinForms · Guna.UI2.WinForms · WinForms charts |
| Data | SQL Server · Microsoft.Data.SqlClient · T-SQL |
| Email | MailKit · MimeKit |
| Excel | MiniExcel |
| IDE | Visual Studio 2019 / 2022 |

</details>

<details>
<summary><b>Project structure</b></summary>
<br />

```text
IT008/
├── MovieManager/          WinForms project
│   ├── DAO/               data access + DataProvider (connection string)
│   ├── DTO/               data transfer objects
│   └── *.cs               one form per screen
├── Database/              Data.sql (schema + sample data), Diagram.png
├── Data/                  posters, snack images, Excel samples
├── Symbol/                UI icons
├── Report/                BaoCaoDoAn.docx
└── MovieManager.sln
```

</details>

## Getting started

You need **Windows**, **Visual Studio** with the *.NET desktop development* workload and **SQL Server** (Express is fine).

**1 · Clone**

```bash
git clone https://github.com/miyxotkem/IT008.git
```

**2 · Create the database** — open `Database/Data.sql` in SSMS and run it. It creates the `MovieManager` database with sample data.

**3 · Check the connection** — `MovieManager/DAO/DataProvider.cs` targets the local default instance with Windows authentication:

```csharp
@"Data Source=.;Initial Catalog=MovieManager;Integrated Security=True;Encrypt=False;TrustServerCertificate=True"
```

Use `.\SQLEXPRESS` as `Data Source` if you run a named instance.

**4 · Run** — open `MovieManager.sln`, restore NuGet packages and press <kbd>F5</kbd>.

### Tests

There is no automated test project; features were tested by hand against the sample data. Test scenarios are in the project report.

## Documentation

- **[Project report](Report/BaoCaoDoAn.docx)** — requirements, design and implementation *(Vietnamese)*
- **[Database script](Database/Data.sql)** — schema and sample data
- **[ER diagram](Database/Diagram.png)** — entity-relationship overview

## Team

<table>
  <tr>
    <td align="center" width="120"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="72" alt="" /><br /><sub><b>Hồ Thịnh Phát</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/thichcodedao2006"><img src="https://github.com/thichcodedao2006.png" width="72" alt="" /><br /><sub><b>Phạm Đan Trường</b></sub></a></td>
  </tr>
</table>

<sub>Built for IT008 at the University of Information Technology, VNU-HCM. Academic project — no open-source license is granted; all rights reserved by the authors.</sub>
