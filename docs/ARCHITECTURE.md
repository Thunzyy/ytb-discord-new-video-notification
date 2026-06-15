# Architecture — Discord YouTube Notifications Bot

> État documenté depuis la branche par défaut `main` au 2026-06-15. Cette documentation décrit le code présent dans le dépôt.

## Objectif et périmètre

Ce projet est un bot Discord Node.js qui surveille des flux RSS YouTube et publie un message dans Discord lorsqu'une nouvelle vidéo est détectée. Il permet aussi de gérer les chaînes surveillées via des slash commands Discord.

Hors périmètre actuel : base de données, interface web, file de jobs externe, tests automatisés et gestion multi-process.

## Architecture globale

```mermaid
flowchart TD
    Admin[Administrateur Discord]
    Discord[Discord API / Gateway]
    Bot[index.js\ndiscord.js]
    Config[config.json\ntoken, guild, interval]
    Store[(data/channels.json\nchaînes surveillées)]
    RSS[YouTube RSS feeds]
    Target[Salon Discord de notification]
    Docker[Dockerfile\nnode:18-alpine]

    Admin -->|/addyoutube /removeyoutube /listyoutube| Discord
    Discord --> Bot
    Bot --> Config
    Bot --> Store
    Bot -->|rss-parser| RSS
    Bot -->|nouvelle vidéo| Target
    Docker --> Bot
```

## Briques principales

| Brique | Chemin | Responsabilité |
| --- | --- | --- |
| Process bot | `index.js` | Initialise le client Discord, enregistre les slash commands, lance le polling RSS et envoie les notifications. |
| Configuration runtime | `config.json` (non versionné) | Contient token Discord, `clientId`, `guildId`, intervalle de vérification et éventuellement un salon par défaut. |
| État persistant | `data/channels.json` | Stocke les chaînes YouTube surveillées, la dernière date publiée connue et le salon Discord cible. |
| Dépendances | `package.json`, `package-lock.json` | `discord.js` pour Discord et `rss-parser` pour les flux YouTube. |
| Conteneur | `Dockerfile` | Image Node 18 Alpine, installation npm, lancement `node index.js`. |

## Flux utilisateur et notification

```mermaid
sequenceDiagram
    participant Admin as Admin Discord
    participant Discord as Discord Gateway
    participant Bot as index.js
    participant Store as data/channels.json
    participant RSS as YouTube RSS
    participant Channel as Salon Discord

    Admin->>Discord: /addyoutube channel_id + salon optionnel
    Discord->>Bot: interactionCreate
    Bot->>RSS: GET feed videos.xml
    RSS-->>Bot: titre + dernière vidéo
    Bot->>Store: Enregistre lastVideoDate, titre, notifChannel
    Bot-->>Admin: Réponse éphémère de confirmation
    loop Toutes les config.checkInterval ms
        Bot->>Store: Charge chaînes surveillées
        Bot->>RSS: Lit le flux RSS de chaque chaîne
        RSS-->>Bot: Dernière vidéo publiée
        alt pubDate plus récente que lastVideoDate
            Bot->>Store: Met à jour lastVideoDate
            Bot->>Channel: Envoie titre + lien de la vidéo
        end
    end
```

## Modèle de données persistant

Le projet persiste uniquement un fichier JSON local.

```mermaid
erDiagram
    CONFIG ||--o{ YOUTUBE_CHANNEL : configures
    DISCORD_CHANNEL ||--o{ YOUTUBE_CHANNEL : receives_notifications

    CONFIG {
      string token
      string clientId
      string guildId
      int checkInterval
      string notificationChannel
    }
    YOUTUBE_CHANNEL {
      string channelId
      string title
      string lastVideoDate
      string notifChannel
    }
    DISCORD_CHANNEL {
      string id
      string name_optional
    }
```

`data/channels.json` est modifié par le bot à l'exécution. En Docker, il doit être monté en volume si l'on veut conserver la configuration entre deux conteneurs.

## Runtime, configuration et déploiement

1. Créer un `config.json` local à partir de l'exemple README. Ne jamais versionner le token Discord.
2. Installer les dépendances avec `npm install`.
3. Lancer `node index.js`, ou construire l'image Docker puis la lancer avec un volume pour `data/`.
4. Le bot enregistre les slash commands dans le serveur Discord indiqué par `guildId` au démarrage.

## Limites connues / points ouverts

- `config.json` est obligatoire au démarrage ; il n'y a pas encore de validation de schéma ni de fallback vers variables d'environnement.
- L'état `data/channels.json` est écrit directement depuis le process Node ; en multi-instance, il faudrait un verrou ou une base partagée.
- Les notifications reposent sur une comparaison de dates RSS ; si YouTube modifie le format, le bot peut manquer ou répéter une notification.
- Le script `npm test` est un placeholder qui échoue volontairement ; il n'existe pas encore de smoke test automatisé.
- Le conteneur Docker ne définit pas de volume par défaut pour `data/`, donc l'état peut être perdu si le conteneur est recréé sans montage explicite.
