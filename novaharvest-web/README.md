# NovaHarvest

Web de NovaHarvest (IES Valle del Jerte): conecta a los productores del Valle del Jerte con compradores para aprovechar los excedentes de fruta y verdura.

Autor: Ivan Prados Nuñez · Versión 0.2.0 (fase UT3)

## 1. Arranque

### Con Docker (entorno completo)

```bash
docker compose up -d --build
```

Abrir http://localhost:8080. Para pararlo: `docker compose down`.

### Sin Docker (para desarrollar)

```bash
cd backend/NovaHarvest.Web
dotnet run        # o dotnet watch, que recompila y recarga al guardar
```

Abrir la dirección que muestra la consola (http://localhost:5226, según `Properties/launchSettings.json`).

## 2. Arquitectura

```
Navegador ──> nginx (contenedor web, puerto 8080 del host → 80)
                │  proxy_pass http://backend:8080
                ▼
              Kestrel (contenedor backend, puerto 8080, sin publicar)
              ASP.NET Core + Razor Pages
```

- **web/**: nginx como *reverse proxy*. `nginx.conf` reenvía todas las peticiones (páginas y estáticos) al backend; nginx no sirve ningún fichero.
- **backend/**: la aplicación ASP.NET Core `NovaHarvest.Web`. Su `Dockerfile` compila con la imagen `sdk:10.0` y ejecuta con `aspnet:10.0`; `.dockerignore` deja fuera `bin/` y `obj/`.
- **compose.yaml**: levanta los dos servicios; solo `web` publica un puerto al exterior.
- Las páginas son **Razor Pages** (`.cshtml`), que se compilan dentro de `NovaHarvest.Web.dll`. `Program.cs` no tiene ningún `MapGet`: solo registra Razor Pages, fija la cultura `es-ES` y sirve los estáticos de `wwwroot/`.

## 3. Páginas

| URL | Fichero `.cshtml` | PageModel | Para qué sirve |
|---|---|---|---|
| `/` | `Pages/Index.cshtml` | — | Presentación del proyecto y fecha del día |
| `/surplus` | `Pages/Surplus.cshtml` | `Pages/Surplus.cshtml.cs` (`SurplusModel`) | Ficha del excedente destacado |
| `/about` | `Pages/About.cshtml` | — | Datos del proyecto, versión y contacto |
| `/status` | `Pages/Status.cshtml` | `Pages/Status.cshtml.cs` (`StatusModel`) | Hora del servidor, nombre del servidor y visitas |
| `/ticket` | `Pages/Reservations/Ticket.cshtml` | — | Justificante de reserva para imprimir (sin layout) |

Ficheros especiales de `Pages/`:

- `_ViewImports.cshtml`: directivas comunes a todas las páginas (`@using NovaHarvest.Web.Models` y `@namespace NovaHarvest.Web.Pages`).
- `_ViewStart.cshtml`: se ejecuta antes de cada página y fija `_Layout` como layout por defecto.
- `Shared/_Layout.cshtml`: la estructura común (`<head>`, cabecera con logotipo y menú, y pie con el año y el entorno); `@RenderBody()` marca dónde va cada página.

Datos: `Models/Surplus.cs` (la clase del excedente) y `Models/SiteStats.cs` (contador de visitas, `static`).
