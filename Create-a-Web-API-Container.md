## Dockerised a Simple Weather Forecast Web API 
The API is a simple weather forecast application with no database dependency. It includes a get endpoint to fetch multiple weather forecasts.

> **Note**
> Using visual studio code with docker extensions is recommended to create the docker file.

 - Clone github repository to download the source code
   ```
    git clone https://github.com/Adeola-Aderibigbe/WeatherForecastAPI.git
   ```
 - Create a file called `Dockerfile`

 - Specify the .net version the application is running on. The API is using dotnet 6
   ```
    FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build-env
   ```
 - Set up a working directory.
   ```
     WORKDIR /app 
   ```
 - Copy the project file
   ```
     COPY *.csproj ./
   ```
 - Restore the dependencies
   ```
     RUN dotnet restore
   ```
 - Copy the remaining project files
   ```
     COPY  . ./
   ```
 - Publish the project files
   ```
     RUN  dotnet publish -c Release -o out
   ```
 - Specify the .net version to be use as runtime
   ```
     FROM  mcr.microsoft.com/dotnet/sdk:6.0
   ```
 - Set up a working directory.
   ```
     WORKDIR /app 
   ```
 - Copy the directory from the build-env stage into runtime image
   ```
   COPY --from=build-env /app/out .
   ```
 - Expose port 80 to incoming requests
   ```
   EXPOSE 80
   ```
 - Specify the environment variable to connect to any port listening to port 80
   ```
   ENV ASPNETCORE_URLS=http://+:80
   ```
 - Runs the application using project dll file.
   ```
   ENTRYPOINT ["dotnet", "WeatherForecastAPI.dll"]
   ```
It should look like this all together.
   ```
    FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build-env

    WORKDIR /app

    COPY *.csproj ./ 

    RUN dotnet restore

    COPY  . ./

    RUN  dotnet publish -c Release -o out

    FROM  mcr.microsoft.com/dotnet/sdk:6.0

    WORKDIR /app

    COPY --from=build-env /app/out .

    EXPOSE 80

    ENV ASPNETCORE_URLS=http://+:80

    ENTRYPOINT ["dotnet", "WeatherForecastAPI.dll"]
   
   ```
### Build and Create Container for Weather Forecast API
 - Build the docker image using the docker file
   ```
    docker build -t weatherforecast_image .
   ```
 
- Create and run the weather forecast API container at port 5000
  ```
   docker run -p 5000:80 --name weatherforecast_api weatherforecast_image
  ```
After running the container, you should see this.
```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://[::]:80
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /app/
```
