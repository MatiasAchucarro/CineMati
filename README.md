# CineMati

Aplicación web para administrar un catálogo de películas.

## Qué hace

- Registro e inicio de sesión con JWT. Sin sesión no se accede al catálogo.
- Agregar, editar y eliminar películas, con título, descripción e imagen.
- Búsqueda por título.

## Capturas

![Inicio de sesión](https://github.com/user-attachments/assets/517ed0d4-5b57-4e48-ad7d-482af22393be)

![Registro](https://github.com/user-attachments/assets/769a65c6-37ab-42bc-8ec0-9d314bef277f)

![Catálogo de películas](https://github.com/user-attachments/assets/3d65df2f-4c2c-4008-8f04-4ac5819b8c9d)

## Tecnologías

- **Frontend:** React 18, React Router, React Hook Form y Bootstrap
- **Backend:** API en C# .NET 8 con Entity Framework Core
- **Base de datos:** SQL Server

## Cómo levantarlo

1. En `WebApiCine/WebApiCine/appsettings.json`, poné tu conexión de SQL Server y una clave propia en `Jwt:key`.
2. Creá la base desde `WebApiCine/WebApiCine`: `dotnet ef database update`. Si no tenés esa herramienta: `dotnet tool install --global dotnet-ef --version 8.0.4`.
3. Abrí `WebApiCine/WebApiCine.sln` en Visual Studio y ejecutalo con IIS Express.
4. En `FrontEnd`: `npm install` y `npm start`.
