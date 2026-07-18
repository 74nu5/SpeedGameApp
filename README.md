# SpeedGameApp

Application Blazor Server pour animer des jeux de rapidité en équipe : questions à choix multiples (QCM) et blind tests, avec buzzer, gestion des scores et des thèmes.

L'application est organisée en couches (présentation Blazor, logique métier, accès aux données) : l'état des parties en cours est géré en mémoire tandis que les données persistantes (parties, équipes, questions, thèmes) sont stockées via Entity Framework Core.

## Utilisation

```bash
# Compiler la solution
dotnet build SpeedGameApp.sln

# Lancer l'application
dotnet run --project SpeedGameApp/SpeedGameApp.csproj
```

En développement, l'application utilise une base SQLite locale ; en production, elle s'appuie sur SQL Server (chaîne de connexion dans `appsettings.Production.json`). Des scripts SQL sont fournis dans le dossier `sql/`.

## Technologies

C# / .NET 10, Blazor Server, Entity Framework Core, FluentValidation, Tailwind CSS.
