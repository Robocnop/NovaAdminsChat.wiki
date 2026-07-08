## [⬇️] Téléchargement du plugin et installation sur votre serveur

Tout d'abord, pour l'installer, téléchargez le fichier [NovaAdminsChat.dll](https://github.com/Robocnop/NovaAdminsChat/releases) de la dernière version du plugin.

Ensuite, mettez-le dans votre dossier plugins et le tour est joué !

>**Important:**
> N'oubliez pas de télécharger les 2 dépendances de ModKit (AAMenu.dll, ModKit.dll). Pour les télécharger, veuillez [cliquer ici](https://github.com/Aarnow/NovaLife_ModKit-Releases/releases).

Au premier démarrage, le plugin crée automatiquement son dossier de configuration :

```
plugins/
└── NovaAdminsChat/
    ├── config.json          <- votre configuration
    └── CONFIG_README.txt    <- explication de chaque option
```

>**Mise à jour du plugin:**
> Pour mettre à jour, remplacez simplement l'ancienne DLL par la nouvelle et redémarrez le serveur. **Votre configuration est conservée** : les nouvelles options sont ajoutées automatiquement à votre `config.json` sans toucher à vos réglages. Le plugin vous prévient aussi dans la console quand une nouvelle version est disponible sur GitHub.

## [✔️] Options en jeu

En jeu, vous disposez de plusieurs façons d'envoyer un message aux admins :

**La touche F11 ou la commande /adminchat**

<img src="https://github.com/Robocnop/NovaAdminsChat/blob/main/Images/Wiki/Capture%20d'%C3%A9cran%202025-04-12%20180315.png">

>**Infos:**
> En entrant la commande `/adminchat` ou en appuyant sur **F11**, vous aurez cette interface qui vous proposera d'envoyer un message dans un canal réservé aux admins et que seuls les admins peuvent voir.
>
> Exemple:
>
>
> <img src="https://github.com/Robocnop/NovaAdminsChat/blob/main/Images/Wiki/Capture%20d'%C3%A9cran%202025-04-12%20180530.png">
>
> <i>Le plugin affiche le pseudo Steam de l'Admin afin de pouvoir plus facilement le reconnaître (désactivable dans la config).</i>

**Envoi rapide sans interface**

Vous pouvez aussi écrire votre message directement dans la commande :

```
/adminchat votre message ici
```

Le message part immédiatement, sans ouvrir de fenêtre.

>**Conditions d'utilisation:**
> - Vous devez être **admin** ;
> - Vous devez être **en service admin**, sinon le plugin vous le rappellera par une notification.

Une entrée **NovaAdminsChat** est également disponible dans le menu admin (AAMenu).

## [⚙️] Configuration JSON

Le plugin dispose d'une config en **.JSON** (`plugins/NovaAdminsChat/config.json`) modifiable selon vos envies. Voici la config par défaut :

```json
{
  "ConfigVersion": "1.3.1",
  "WebhookUrl": "https://discord.com/api/webhooks/TON_WEBHOOK_ICI",
  "AdminChatKey": "F11",
  "ShowSteamUsername": true,
  "AdminChatColor": "#FF0000",
  "MessageColor": "#FFFF00",
  "VerboseLogs": false,
  "CheckForUpdates": true,
  "Credits": true
}
```

| Option | Valeur | Description |
|---|---|---|
| `ConfigVersion` | texte | Gérée automatiquement par le plugin, **ne pas modifier**. |
| `WebhookUrl` | URL | Webhook Discord qui reçoit une copie de chaque message. Laissez tel quel pour désactiver le relais Discord. |
| `AdminChatKey` | touche | Touche qui ouvre le chat admin (ex : `F11`, `F10`, `Insert`). [Liste complète des touches](https://docs.unity3d.com/ScriptReference/KeyCode.html) |
| `ShowSteamUsername` | true/false | Afficher le pseudo Steam à côté du nom RP dans les messages. |
| `AdminChatColor` | couleur hex | Couleur du tag `[CHAT ADMIN]` en jeu (ex : `#FF0000`). |
| `MessageColor` | couleur hex | Couleur du message en jeu (ex : `#FFFF00`). |
| `VerboseLogs` | true/false | Logs détaillés en console, utile pour diagnostiquer un problème. |
| `CheckForUpdates` | true/false | Vérifier au démarrage si une nouvelle version est disponible sur GitHub. |
| `Credits` | true/false | Petite notification au développeur du plugin s'il se connecte à votre serveur. |

>**Créer un webhook Discord:**
> 1. Paramètres du salon Discord → **Intégrations** → **Webhooks**
> 2. **Nouveau Webhook**, choisissez le salon
> 3. **Copier l'URL du webhook** et collez-la dans `WebhookUrl`
>
> Exemple de rendu côté Discord:
>
> <img src="https://github.com/Robocnop/NovaAdminsChat/blob/main/Images/Wiki/Capture%20d'%C3%A9cran%202025-04-12%20181930.png">

>**Bon à savoir:**
> - Si votre `config.json` contient une erreur, le plugin en garde une **copie de secours** (`config.json.bak`) et repart sur une config par défaut — vous ne perdez rien.
> - Si une couleur ou une touche est mal écrite, le plugin utilise la valeur par défaut et vous l'indique dans la console au lieu de planter.
> - Les changements de config demandent un **redémarrage du serveur** pour être pris en compte.

## [🔚] Note de fin

Voilà, le plugin est enfin prêt et configuré ! Si vous avez des questions, n'hésitez pas à aller consulter la section [❓ Q&A](%5B3%5D-Q&A-%28Questions-and-Answers%29) d'abord avant de me ping sur Discord. Merci ;)
