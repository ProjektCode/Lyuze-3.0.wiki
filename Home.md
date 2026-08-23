# Lyuze 3.0

Lyuze 3.0 is a self-hosted C# Discord bot built with Discord.NET, the .NET Generic Host, dependency injection, and MongoDB.

Each installation owns its own configuration and database. Player profiles and XP are keyed by Discord user ID, and the bot does not use DMs for notifications.

## Start here

- [Setup](Setup)
- [Configuration](Configuration)
- [Commands](Commands)
- [Moderation](Moderation)

## Project documentation

- [Architecture](Architecture)
- [Development](Development)
- [Specification](Specification)
- [Roadmap](Roadmap)
- [Anime and image search](Anime-and-image-search)

## Quick start

Clone the repository, configure the private runtime settings, then build and run:

```bash
git clone https://github.com/ProjektCode/Lyuze-3.0.git
cd Lyuze-3.0
dotnet build "Lyuze 3.0.sln"
dotnet run --project "Lyuze 3.0.csproj"
```

Never commit or share the runtime `settings.json` file. See [Configuration](Configuration) for the expected settings structure.
