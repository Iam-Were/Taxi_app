# Taxi_app

A Windows Forms desktop app for a taxi firm's back office, written in C# on .NET Framework 4.6.1 (2019).

![C#](https://img.shields.io/badge/C%23-WinForms-512bd4) ![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.6.1-512bd4)

```mermaid
flowchart LR
  L[Login] --> D[Drivers<br/>create, update, delete]
  L --> T[Training<br/>create, update, delete]
```

| Form | Purpose |
| --- | --- |
| `loginForm` | Sign in |
| `driverForm` | Driver records: name, surname, email, number |
| `trainingForm` | Training records |

Open `Taxi_app.sln` in Visual Studio and run. It needs the .NET Framework 4.6.1 targeting pack.
