# 📋 Guida Parte Aggiuntiva — Autovelox / RifugiPiemonte

> Recensioni · Stored Procedure · ASP.NET Core MVC · Identity · Dashboard

---

## Indice

- [STEP A · Tabella Recensioni](#step-a--tabella-recensioni)
- [STEP B · Stored Procedure](#step-b--stored-procedure)
- [STEP C · Creare il Progetto MVC](#step-c--creare-il-progetto-mvc)
- [STEP D · Collegare il Database](#step-d--collegare-il-database-ef-core-scaffold)
- [STEP E · ASP.NET Identity](#step-e--aspnet-identity--autenticazione-utenti)
- [STEP F · Controller e View Rifugi](#step-f--controller-e-view-per-i-rifugi)
- [STEP G · Controller Recensioni con Authorize](#step-g--controller-recensioni-con-authorize)
- [STEP H · Aggiungere i Link nella Navbar](#step-h--aggiungere-i-link-nella-navbar)
- [STEP I · View Dashboard con CRUD](#step-i--view-dashboard-con-crud-recensioni)
- [Riepilogo Completo](#riepilogo-completo)

---

## STEP A · Tabella Recensioni

Esegui questa query sul database per creare la tabella con tutti i campi richiesti:

```sql
USE Autovelox; -- (oppure RifugiPiemonte)
GO

CREATE TABLE Recensione (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    IdRifugio           INT NOT NULL,
    Titolo              NVARCHAR(200) NOT NULL,
    DataInserimento     DATE NOT NULL DEFAULT GETDATE(),
    NomeRecensore       NVARCHAR(100) NOT NULL,
    CognomeRecensore    NVARCHAR(100) NOT NULL,
    EmailRecensore      NVARCHAR(200) NOT NULL,
    PeriodSoggiorno     NVARCHAR(100),
    Descrizione         NVARCHAR(MAX),
    Voto                TINYINT NOT NULL CHECK (Voto BETWEEN 1 AND 5),
    CONSTRAINT FK_Recensione_Rifugio
        FOREIGN KEY (IdRifugio) REFERENCES Rifugio(Id)
);
GO
```

Popolamento con 10 record di esempio:

```sql
INSERT INTO Recensione
    (IdRifugio, Titolo, NomeRecensore, CognomeRecensore,
     EmailRecensore, PeriodSoggiorno, Descrizione, Voto)
VALUES
(1,'Ottima esperienza','Mario','Rossi','mario@email.it','Agosto 2024','Rifugio accogliente, personale gentile.',5),
(1,'Consigliato','Laura','Bianchi','laura@email.it','Luglio 2024','Cibo ottimo e panorama mozzafiato.',4),
(2,'Buona struttura','Paolo','Verdi','paolo@email.it','Giugno 2024','Camere pulite, prezzi nella norma.',4),
(2,'Esperienza nella media','Anna','Neri','anna@email.it','Settembre 2024','Niente di speciale.',3),
(3,'Fantastico!','Luca','Ferrari','luca@email.it','Agosto 2024','Uno dei migliori rifugi alpini.',5),
(3,'Tornerò','Sara','Conti','sara@email.it','Luglio 2024','Atmosfera unica, personale disponibile.',5),
(4,'Discreto','Marco','Ricci','marco@email.it','Giugno 2024','Struttura datata ma funzionale.',3),
(4,'Deludente','Giulia','Esposito','giulia@email.it','Maggio 2024','Troppo affollato, servizio lento.',2),
(5,'Meraviglioso','Roberto','Romano','roberto@email.it','Agosto 2024','Posto magico, ci tornerò.',5),
(5,'Ottimo rapporto','Elena','Colombo','elena@email.it','Settembre 2024','Consigliato a tutti.',4);
GO
```

---

## STEP B · Stored Procedure

### SP 1 — Rifugi per Provincia

```sql
CREATE PROCEDURE sp_RifugiPerProvincia
    @NomeProvincia NVARCHAR(100)
AS
BEGIN
    SELECT
        q.Denominazione AS Qualifica,
        r.Denominazione AS Rifugio,
        r.Indirizzo,
        c.Denominazione AS Comune,
        r.Altitudine,
        r.PostiLetto
    FROM Rifugio r
    INNER JOIN Comune    c ON r.IdComune    = c.Id
    INNER JOIN Provincia p ON c.IdProvincia = p.Id
    INNER JOIN Qualifica q ON r.IdQualifica = q.Id
    WHERE p.Denominazione = @NomeProvincia
    ORDER BY r.Denominazione;
END
GO

-- Esecuzione:
EXEC sp_RifugiPerProvincia @NomeProvincia = 'Torino';
```

### SP 2 — Rifugi da una certa Altitudine

```sql
CREATE PROCEDURE sp_RifugiPerAltitudine
    @AltitudineMin INT
AS
BEGIN
    SELECT
        a.Denominazione AS ATL,
        q.Denominazione AS Qualifica,
        r.Denominazione AS Rifugio,
        r.Indirizzo,
        c.Denominazione AS Comune,
        p.Denominazione AS Provincia,
        r.Altitudine
    FROM Rifugio r
    INNER JOIN Comune    c ON r.IdComune    = c.Id
    INNER JOIN Provincia p ON c.IdProvincia = p.Id
    INNER JOIN Qualifica q ON r.IdQualifica = q.Id
    INNER JOIN ATL       a ON r.IdATL       = a.Id
    WHERE r.Altitudine >= @AltitudineMin
    ORDER BY r.Altitudine DESC;
END
GO

-- Esecuzione:
EXEC sp_RifugiPerAltitudine @AltitudineMin = 2000;
```

### SP 3 — Numero Recensioni per Rifugio

```sql
CREATE PROCEDURE sp_RecensioniPerRifugio
AS
BEGIN
    SELECT
        r.Denominazione AS Rifugio,
        COUNT(rec.Id)   AS NumeroRecensioni
    FROM Rifugio r
    LEFT JOIN Recensione rec ON r.Id = rec.IdRifugio
    GROUP BY r.Id, r.Denominazione
    ORDER BY NumeroRecensioni DESC;
END
GO

EXEC sp_RecensioniPerRifugio;
```

### SP 4 — Media Voti per Comune (con voto minimo)

```sql
CREATE PROCEDURE sp_MediaVotiPerComune
    @NomeComune NVARCHAR(100),
    @VotoMinimo TINYINT
AS
BEGIN
    SELECT
        r.Denominazione AS Rifugio,
        ROUND(AVG(CAST(rec.Voto AS DECIMAL(5,2))), 2) AS MediaVoti
    FROM Rifugio r
    INNER JOIN Recensione rec ON r.Id       = rec.IdRifugio
    INNER JOIN Comune     c   ON r.IdComune = c.Id
    WHERE c.Denominazione = @NomeComune
    GROUP BY r.Id, r.Denominazione
    HAVING AVG(CAST(rec.Voto AS DECIMAL(5,2))) >= @VotoMinimo
    ORDER BY MediaVoti DESC;
END
GO

-- Esecuzione:
EXEC sp_MediaVotiPerComune @NomeComune = 'Torino', @VotoMinimo = 3;
```

---

## STEP C · Creare il Progetto MVC

> ⚠️ Questo è **diverso** dalla guida WebAPI. L'esame usa **ASP.NET Core MVC** con View Razor.

1. Apri Visual Studio → **Create a new project**
2. Cerca **ASP.NET Core Web App (Model-View-Controller)** → **Next**
3. Nome: `RifugiPiemonte`
4. Framework: `.NET 8.0`
5. Spunta **HTTPS**
6. Authentication type: **Individual Accounts** ← fondamentale per Identity!
7. **Deseleziona** "Use top-level statements"
8. Clicca **Create**

Modifica le porte in `Properties/launchSettings.json`:

```json
"applicationUrl": "https://localhost:5001;http://localhost:5000"
```

---

## STEP D · Collegare il Database (EF Core Scaffold)

Installa i pacchetti dalla **Package Manager Console**:

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```

Esegui lo scaffold (con il progetto come Default nel PMC):

```powershell
Scaffold-DbContext "Server=.\SQLEXPRESS;Database=RifugiPiemonte;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models/DB -Force
```

In `appsettings.json`:

```json
"ConnectionStrings": {
  "RifugiDB": "Server=.\\SQLEXPRESS;Database=RifugiPiemonte;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

In `Program.cs`:

```csharp
builder.Services.AddDbContext<RifugiPiemonteContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("RifugiDB")));
```

---

## STEP E · ASP.NET Identity — Autenticazione Utenti

Identity è già incluso grazie a **Individual Accounts**. Applica le migration:

```powershell
Add-Migration InitIdentity
Update-Database
```

Questo crea nel database le tabelle: `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, ecc.

Per registrare l'utente di test:
1. Premi **F5** per avviare il progetto
2. Clicca **Registrati** in alto a destra
3. Email: `utente@its.net` — Password: `Its-2025`
4. Clicca **Registra**

---

## STEP F · Controller e View per i Rifugi

**Controllers/RifugiController.cs:**

```csharp
public class RifugiController : Controller
{
    private readonly RifugiPiemonteContext _context;

    public RifugiController(RifugiPiemonteContext context)
        => _context = context;

    // GET: /Rifugi — elenco con ricerca
    public async Task<IActionResult> Index(string? cerca)
    {
        var rifugi = _context.Rifugios
            .Include(r => r.IdComuneNavigation)
            .Include(r => r.IdQualificaNavigation)
            .AsQueryable();

        if (!string.IsNullOrEmpty(cerca))
            rifugi = rifugi.Where(r => r.Denominazione.Contains(cerca));

        ViewBag.Cerca = cerca;
        return View(await rifugi.ToListAsync());
    }

    // GET: /Rifugi/Dettaglio/5
    public async Task<IActionResult> Dettaglio(int id)
    {
        var rifugio = await _context.Rifugios
            .Include(r => r.IdComuneNavigation)
                .ThenInclude(c => c.IdProvinciaNavigation)
            .Include(r => r.IdQualificaNavigation)
            .Include(r => r.IdAtlnavigation)
            .Include(r => r.Recensiones)
            .FirstOrDefaultAsync(r => r.Id == id);

        if (rifugio == null) return NotFound();
        return View(rifugio);
    }

    // GET: /Rifugi/Recensioni/5
    public async Task<IActionResult> Recensioni(int id)
    {
        var rifugio = await _context.Rifugios
            .Include(r => r.Recensiones)
            .FirstOrDefaultAsync(r => r.Id == id);

        if (rifugio == null) return NotFound();
        return View(rifugio);
    }
}
```

**Views/Rifugi/Index.cshtml:**

```html
@model IEnumerable<RifugiPiemonte.Models.DB.Rifugio>

<h2>Elenco Rifugi</h2>

<form method="get">
    <input type="text" name="cerca" value="@ViewBag.Cerca"
           placeholder="Cerca per denominazione..." class="form-control d-inline w-auto" />
    <button type="submit" class="btn btn-primary">Cerca</button>
</form>
<hr />

<table class="table table-striped">
    <thead>
        <tr><th>Denominazione</th><th>Comune</th><th>Qualifica</th><th></th></tr>
    </thead>
    <tbody>
    @foreach (var r in Model)
    {
        <tr>
            <td>@r.Denominazione</td>
            <td>@r.IdComuneNavigation?.Denominazione</td>
            <td>@r.IdQualificaNavigation?.Denominazione</td>
            <td>
                <a asp-action="Dettaglio" asp-route-id="@r.Id"
                   class="btn btn-sm btn-outline-primary">Dettagli</a>
            </td>
        </tr>
    }
    </tbody>
</table>
```

**Views/Rifugi/Dettaglio.cshtml (parte chiave):**

```html
@model RifugiPiemonte.Models.DB.Rifugio

<h2>@Model.Denominazione</h2>
<dl class="row">
    <dt class="col-sm-3">Comune</dt>
    <dd class="col-sm-9">@Model.IdComuneNavigation?.Denominazione</dd>
    <dt class="col-sm-3">Altitudine</dt>
    <dd class="col-sm-9">@Model.Altitudine m</dd>
    <dt class="col-sm-3">Posti letto</dt>
    <dd class="col-sm-9">@Model.PostiLetto</dd>
</dl>

<a asp-action="Recensioni" asp-route-id="@Model.Id" class="btn btn-secondary">
    Vedi Recensioni
</a>

@if (User.Identity!.IsAuthenticated)
{
    <a asp-controller="Recensioni" asp-action="Inserisci"
       asp-route-idRifugio="@Model.Id" class="btn btn-success">
        Inserisci la tua recensione
    </a>
}
else
{
    <a asp-area="Identity" asp-page="/Account/Login" class="btn btn-outline-success">
        Accedi per recensire
    </a>
}
```

---

## STEP G · Controller Recensioni con [Authorize]

**Controllers/RecensioniController.cs:**

```csharp
using Microsoft.AspNetCore.Authorization;

public class RecensioniController : Controller
{
    private readonly RifugiPiemonteContext _context;
    public RecensioniController(RifugiPiemonteContext context) => _context = context;

    // GET: /Recensioni/Inserisci?idRifugio=5
    [Authorize]
    public IActionResult Inserisci(int idRifugio)
    {
        ViewBag.IdRifugio = idRifugio;
        return View();
    }

    // POST: /Recensioni/Inserisci
    [HttpPost, Authorize]
    public async Task<IActionResult> Inserisci(Recensione rec)
    {
        if (ModelState.IsValid)
        {
            rec.DataInserimento = DateOnly.FromDateTime(DateTime.Today);
            _context.Recensiones.Add(rec);
            await _context.SaveChangesAsync();
            return RedirectToAction("Dettaglio", "Rifugi", new { id = rec.IdRifugio });
        }
        return View(rec);
    }

    // GET: /Recensioni/Dashboard
    [Authorize]
    public async Task<IActionResult> Dashboard()
    {
        var email = User.Identity!.Name;
        var recensioni = await _context.Recensiones
            .Include(r => r.IdRifugioNavigation)
            .Where(r => r.EmailRecensore == email)
            .ToListAsync();
        return View(recensioni);
    }

    // GET: /Recensioni/Modifica/3
    [Authorize]
    public async Task<IActionResult> Modifica(int id)
    {
        var rec = await _context.Recensiones.FindAsync(id);
        if (rec == null || rec.EmailRecensore != User.Identity!.Name)
            return Forbid();
        return View(rec);
    }

    // POST: /Recensioni/Modifica
    [HttpPost, Authorize]
    public async Task<IActionResult> Modifica(Recensione rec)
    {
        if (ModelState.IsValid)
        {
            _context.Update(rec);
            await _context.SaveChangesAsync();
            return RedirectToAction("Dashboard");
        }
        return View(rec);
    }

    // POST: /Recensioni/Elimina/3
    [HttpPost, Authorize]
    public async Task<IActionResult> Elimina(int id)
    {
        var rec = await _context.Recensiones.FindAsync(id);
        if (rec != null && rec.EmailRecensore == User.Identity!.Name)
        {
            _context.Recensiones.Remove(rec);
            await _context.SaveChangesAsync();
        }
        return RedirectToAction("Dashboard");
    }
}
```

---

## STEP H · Aggiungere i Link nella Navbar

In `Views/Shared/_Layout.cshtml`, aggiungi nella sezione dei link:

```html
<li class="nav-item">
    <a class="nav-link" asp-controller="Rifugi" asp-action="Index">Rifugi</a>
</li>

@if (User.Identity!.IsAuthenticated)
{
    <li class="nav-item">
        <a class="nav-link" asp-controller="Recensioni" asp-action="Dashboard">
            Dashboard
        </a>
    </li>
}
```

---

## STEP I · View Dashboard con CRUD Recensioni

**Views/Recensioni/Dashboard.cshtml:**

```html
@model IEnumerable<RifugiPiemonte.Models.DB.Recensione>

<h2>Le mie Recensioni</h2>

@if (!Model.Any())
{
    <p>Non hai ancora inserito recensioni.</p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Rifugio</th><th>Titolo</th><th>Voto</th><th>Data</th><th></th>
            </tr>
        </thead>
        <tbody>
        @foreach (var r in Model)
        {
            <tr>
                <td>@r.IdRifugioNavigation?.Denominazione</td>
                <td>@r.Titolo</td>
                <td>@r.Voto / 5</td>
                <td>@r.DataInserimento.ToString("dd/MM/yyyy")</td>
                <td>
                    <a asp-action="Dettaglio" asp-route-id="@r.Id"
                       class="btn btn-sm btn-outline-info">Dettaglio</a>
                    <a asp-action="Modifica" asp-route-id="@r.Id"
                       class="btn btn-sm btn-outline-warning">Modifica</a>
                    <form asp-action="Elimina" asp-route-id="@r.Id"
                          method="post" class="d-inline"
                          onsubmit="return confirm('Eliminare la recensione?')">
                        <button type="submit"
                                class="btn btn-sm btn-outline-danger">Elimina</button>
                    </form>
                </td>
            </tr>
        }
        </tbody>
    </table>
}
```

---

## Riepilogo Completo

| Argomento | Stato |
|---|---|
| Tabella Recensioni + 10 record di esempio | ✅ |
| SP 1: Rifugi per Provincia | ✅ |
| SP 2: Rifugi da una certa Altitudine | ✅ |
| SP 3: Numero Recensioni per Rifugio | ✅ |
| SP 4: Media Voti per Comune con filtro | ✅ |
| Progetto ASP.NET Core MVC (non WebAPI) | ✅ |
| EF Core Scaffold + Connection String | ✅ |
| ASP.NET Identity + migration database | ✅ |
| Registrazione utente `utente@its.net` | ✅ |
| Controller Rifugi (elenco, ricerca, dettaglio) | ✅ |
| Controller Recensioni con `[Authorize]` | ✅ |
| View Razor (Index, Dettaglio, Dashboard) | ✅ |
| Navbar con link Rifugi e Dashboard | ✅ |
| CRUD recensioni (dettaglio, modifica, elimina) | ✅ |

---

*Guida Parte Aggiuntiva — In bocca al lupo per l'esame! 🍀*
