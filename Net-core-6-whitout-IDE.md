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
### 2. Estando dentro del directorio creado, crearemos un contenedor basado en la imagen de dotnet sdk 6.0 y le diremos que la app que estamos creando esta en la carpeta que creamos en tarea1/paso2
```  
docker run -v ${PWD}:/app --workdir /app mcr.microsoft.com/dotnet/sdk:6.0 dotnet new webapi
```  
### 3. Para hacer nuestra imagen de web API, necesitamos crear una dentro de nuestro directorio de aplicaciones un Dockerfile con el siguiente contenido:
```  
 FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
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
docker run -v ${PWD}:/app --workdir /app mcr.microsoft.com/dotnet/sdk:6.0 dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.0
```
### 6. Agrega el Connection String al appsettings.json
```
{
  "ConnectionStrings": {
    "Default": "Server=db;Database=master;User=sa;Password=D3b3serUn4Hu34S3gur4Z11!;"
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
