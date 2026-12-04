# eDokumenta

Keep your personal documents in one place, and let officials verify them with
a QR code.

eDokumenta is a web app we built as a team project at the Faculty of
Electronic Engineering in Niš (2023), by Jovan Jovanović and Dimitrije
Janković. Citizens keep their ID card, passport, driving licence, vehicle
registration and weapon permit in one place, download them as PDFs, and book
appointments at police stations.

![Login](docs/screenshots/login.jpg)

## How it works

1. **Accounts:** users register and log in with a JWT; passwords are hashed
   with BCrypt.
2. **Documents:** each of the five kinds of documents can be added, edited
   and deleted, and exported as a PDF with a QR code.
3. **Verification:** an official scans the QR code with the device camera and
   gets the document's PDF.
4. **Appointments:** users book, change and cancel appointments at police
   stations.
5. **Roles:** regular users, officials and customer support. Support finds
   users by JMBG and grants or revokes the official role.

| Part | Technology |
| --- | --- |
| Backend | ASP.NET Core 7 Web API, Swagger in development |
| Database | SQL Server through Entity Framework Core, with migrations |
| Frontend | HTML, CSS and JavaScript (Bootstrap, html5-qrcode), no build step |
| Documents | iTextSharp for PDFs, IronBarCode for QR codes |

| Registration | My documents | Support: user search |
| --- | --- | --- |
| ![Registration](docs/screenshots/registration.jpg) | ![Documents](docs/screenshots/documents.jpg) | ![Support search](docs/screenshots/support-search.jpg) |

## Quick start

Requires Windows, the .NET 7 SDK and SQL Server LocalDB (installed with
Visual Studio).

```bash
dotnet tool install --global dotnet-ef --version 7.0.5
cd Aplikacija
dotnet user-secrets init
dotnet ef database update
dotnet run --launch-profile http
```

The API runs on <http://localhost:5016>. Serve `Aplikacija/Front/` with any
static server (e.g. VS Code Live Server) and open `index.html`.

Optional settings, set with `dotnet user-secrets set`:

| Setting | What it does |
| --- | --- |
| `IronBarCode:LicenseKey` | removes the trial watermark from QR codes |
| `ConnectionStrings:BazaCS` | another SQL Server instead of `(localdb)\MSSQLLocalDB` |

## Limitations

- Runs only on Windows: QR codes are drawn with `System.Drawing`, which
  .NET 7 supports only there.
- The API address is written into the frontend scripts.

## What I would do differently today

- **One shared logic for all documents.** `DokumentiController` has about
  1500 lines because adding, editing and deleting is written out again for
  each of the five kinds of documents.
- **Real authentication.** The JWT is issued at login, but no endpoint
  requires it, and it carries the password and the JMBG, which anyone holding
  the token can read.
- **Automated tests** for the API.
