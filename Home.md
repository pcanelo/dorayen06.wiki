# Welcome tod@s **RAYENers**
En este md, vamos a hacer una simple aplicación web utilizando mcr.microsoft.com/dotnet/sdk:6.0image. 
Para llegar a buen puerto, se requiere que estés claro con Docker y ASP.NET Core y , obviamente, es necesario que tengas instalado VScode o Fleet, Docker Engine, Docker Compose y kind en tu compu con el OS que quieras.

Objetivo
Tener creada una simple App con API web .NET Core usando a imagen Docker mcr.microsoft.com/dotnet/sdk:6.0. 
Tener creado un Dockerfile 
Configuración de nuestra aplicación para usar SQL Server.
Tener docker-compose.yml, que orquestara la ejecución d los dos componentes haremos funcionar en contenedores.

### 1. En wsl 2 Crear un directorio para la app ve al Home

``` 
cd ~
``` 
Crea carpeta
```  
mkdir app-dorayen06
```  
### 2. Estando dentro del directorio creado, crearemos un contenedor basado en la imagen de dotnet sdk 7.0 y le diremos que la app que estamos creando esta en la carpeta que creamos en tarea1/paso2
```  
docker run -v ${PWD}:/app --workdir /app mcr.microsoft.com/dotnet/sdk:7.0 dotnet new webapi
```  
### 3. Para hacer nuestra imagen de web API, necesitamos crear una dentro de nuestro directorio de aplicaciones un Dockerfile con el siguiente contenido:
```  
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
COPY ["app.csproj", "./"]
RUN dotnet restore "./app.csproj"
COPY . .
RUN dotnet build "app.csproj" -c Release -o /app

FROM build AS publish
RUN dotnet publish "app.csproj" -c Release -o /app

FROM base AS final
WORKDIR /app
COPY --from=publish /app .
ENTRYPOINT ["dotnet", "app.dll"]
```
El file anterior es encargado de decir a Docker sobre cómo queremos armar nuestra imagen
Escribe en VSCode en un file con extensión .md que hace cada línea del código anterior 

### 4. Crea un docker-compose.yml
```
version: "3.4"

services:
    api:
        build:
          context: .
          dockerfile: Dockerfile
        ports:
          - "8080:80"
        depends_on:
          - db

    db:
        image: "mcr.microsoft.com/mssql/server:2022-latest"
        ports:
          - "1433:1433"

        environment:
            SA_PASSWORD: "D3b3serUn4Hu34S3gur4Z11!"
            ACCEPT_EULA: "Y"
```
### 5. Configurar el proyecto web API pa´que use SQL Server 
Antes de inicializar el servidor SQL, tenemos que agregar una dependencia al [MS SQL Server package](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/)  
usa el siguiente código
```
docker run -v ${PWD}:/app --workdir /app mcr.microsoft.com/dotnet/sdk:7.0 dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.0
```
### 6. Agrega el Connection String al appsettings.json
```
{
  "ConnectionStrings": {
    "Default": "Server=db;Database=db;User=sa;Password=D3b3serUn4Hu34S3gur4Z11!;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```
### 7. Creamos el AppDbContext. Crea Context
```  
mkdir Context
``` 
Crear archivo AppDbContext.cs con el siguiente contenido
```  
 using Microsoft.EntityFrameworkCore;

namespace app.Context
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
        {
        }
    }
}
``` 
### 8.  Registrar AppDbContext en Program.cs

ASP.NET Core incluye inyección de dependencias. Los servicios, como nuestro contexto de base de datos EF (Entity Framework), se registran con inyección de dependencia durante el inicio de la aplicación.

Para registrar AppDbContext como un servicio, abra Program.cs y agregue el código resaltado a continuación a su archivo.
``` 
using app.Context;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
``` 

#### Escribiendo estas pocas líneas de código podemos agregar nuestra base de datos como un servicio dentro de la aplicación. El nombre de la cadena de conexión "Default" que creamos anteriormente se pasa al contexto llamando a un método en un objeto DbContextOptionsBuilder. Para todo el desarrollo local, se leerá del appsettings.json así que no hay que preocuparse de configurar eso.

### 9. necesitamos agregar EntityFramework 
```
docker run -v ${PWD}:/app --workdir /app mcr.microsoft.com/dotnet/sdk:7.0 dotnet add package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore --version 7.0.0
```
Agregamamos swagger a program.cs
```
using app.Context;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<AddDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddDatabaseDeveloperPageExceptionFilter();

var app = builder.Build();

// Configure the HTTP request pipeline.
app.UseSwagger();
app.UseSwaggerUI();

//app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```
### 10. Finalmente construimos la aplicación 

```  
docker-compose build
```  
### 11. Ahora la corremos

```  
docker-compose up
```  
Para bajar el grupo de servicios usar 
```  
docker-compose down
```


### 12. Probar en 

```  
http://localhost:8080/swagger
```  

pkcanelo

# muestra de codigo
```
mkdir holamundo
```

