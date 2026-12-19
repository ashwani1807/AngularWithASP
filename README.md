# AngularWithASP

A full-stack web application built using **Angular** and **ASP.NET Core Web API**. This project demonstrates communication between an Angular frontend and an ASP.NET Core backend through HTTP requests.

## Features

- Angular frontend for displaying weather forecast data.
- ASP.NET Core Web API for providing weather forecast information.
- HTTP communication between frontend and backend.
- Dynamic rendering of API data using Angular Signals.
- Application publishing using Visual Studio.

## Technologies Used

**Frontend**
- Angular
- TypeScript
- HTML
- CSS
- Angular Signals
- HttpClient

**Backend**
- ASP.NET Core Web API
- C#
- .NET 10

**Tools**
- Visual Studio
- Node.js
- npm
- Git and GitHub

## Project Structure

```text
AngularWithASP/
│
├── angularwithasp.client/
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.ts
│   │   │   ├── app.html
│   │   │   └── app.css
│   │   └── main.ts
│   ├── package.json
│   └── angular.json
│
├── AngularWithASP.Server/
│   ├── Controllers/
│   │   └── WeatherForecastController.cs
│   ├── Program.cs
│   └── AngularWithASP.Server.csproj
│
└── AngularWithASP.sln
```

## How to Run the Project

### Prerequisites

- Visual Studio with ASP.NET and web development support.
- .NET SDK compatible with the project.
- Node.js and npm.

### Steps

1. Clone the repository:

```bash
git clone https://github.com/ashwani1807/AngularWithASP.git
```

2. Open `AngularWithASP.sln` in Visual Studio.

3. Restore the project dependencies.

4. Set `AngularWithASP.Server` as the startup project if it is not already selected.

5. Run the project using Visual Studio.

6. Open the application in your browser using the URL provided by Visual Studio.

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/weatherforecast` | Retrieves weather forecast data |

## Angular Data Handling

The Angular application uses `HttpClient` to retrieve data from the ASP.NET Core API.

Angular Signals are used to manage the forecast data reactively and update the UI when the API response is received.

## Publishing

The application was published using Visual Studio's Folder Publish option in Release configuration.

## Author

Developed as a learning project to understand Angular and ASP.NET Core integration.