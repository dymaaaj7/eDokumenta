# eDokumenta

A web app where citizens keep their personal documents in one place (ID card,
passport, driving licence, vehicle registration and weapon permit), download
them as PDFs, and book appointments at police stations. Officials verify a
document by scanning its QR code.

Team project at the Faculty of Electronic Engineering, Niš (2023), by Jovan
Jovanović and Dimitrije Janković.

![Login](docs/screenshots/login.jpg)

## Features

- **Accounts:** registration and login with a JWT, passwords hashed with
  BCrypt; profile, photo, username and password can be changed.
- **Documents:** add, view, edit and delete five kinds of documents; export
  each one as a PDF with a QR code.
- **Verification:** an official scans the QR code with the device camera and
  gets the document's PDF.
- **Appointments:** book, change and cancel appointments at stations.
- **Contact page** with a map (Leaflet).
- **Roles:** regular users, officials and customer support; support searches
  users by JMBG and grants or revokes the official role.

## Stack

| Part | Technology |
|---|---|
| Backend | ASP.NET Core 7 Web API, 5 controllers, Swagger in development |
| Database | SQL Server through Entity Framework Core, with migrations |
| Frontend | HTML, CSS and JavaScript (Bootstrap, Leaflet, html5-qrcode), no build step |
| Documents | iTextSharp for PDFs, IronBarCode for QR codes |

## Screenshots

| Registration | My documents | Support: user search |
|---|---|---|
| ![Registration](docs/screenshots/registration.jpg) | ![Documents](docs/screenshots/documents.jpg) | ![Support search](docs/screenshots/support-search.jpg) |

## Running locally

Requirements: Windows, the .NET 7 SDK and SQL Server LocalDB (installed with
Visual Studio). QR codes are drawn with `System.Drawing`, which .NET 7 supports
only on Windows.

```bash
dotnet tool install --global dotnet-ef --version 7.0.5
cd Aplikacija
dotnet user-secrets init
dotnet user-secrets set "IronBarCode:LicenseKey" "<key>"   # optional: without it, QR codes carry a trial watermark
dotnet ef database update
dotnet run --launch-profile http                          # API on http://localhost:5016
```

Then serve `Aplikacija/Front/` with any static server (e.g. VS Code Live Server)
and open `index.html`. The frontend calls the API at `http://localhost:5016`.

The database is `(localdb)\MSSQLLocalDB` by default. To use another SQL Server,
set `ConnectionStrings:BazaCS` with `dotnet user-secrets set`.

## What I would do differently today

- One generic service for the five document types instead of repeating the
  same code in `DokumentiController` for each.
- REST routes (`POST /passports`, `DELETE /passports/{id}`) instead of
  action-named ones (`DodajPasos`, `IzbrisiPasos`).
- Check the JWT on every API request (it is issued at login, but the endpoints
  don't require it), sign it with one key from configuration, and limit CORS
  to the frontend's origin.
- The API URL in one config file instead of in every script.
- Automated tests for the API.
