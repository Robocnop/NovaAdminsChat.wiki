## [❓] Questions fréquentes

### La touche F11 ne fait rien, pourquoi ?

Vérifiez dans l'ordre :
1. Vous êtes bien **admin** sur le serveur ;
2. Vous êtes bien **en service admin** (sinon une notification vous le rappelle) ;
3. Vous n'êtes pas en train d'écrire dans un menu ou un champ de texte (la touche est volontairement ignorée à ce moment-là) ;
4. La touche n'a pas été changée dans `config.json` (option `AdminChatKey`).

### Les messages n'arrivent pas sur Discord

- Vérifiez que `WebhookUrl` dans `config.json` contient bien une **URL de webhook Discord valide** (elle commence par `https://discord.com/api/webhooks/...`) ;
- Au démarrage du serveur, la console indique clairement si le webhook est configuré ou non ;
- Lors de l'envoi d'un message, la notification vous précise si le relais Discord est actif (« Message envoyé ! ») ou non (« Discord non configuré ») ;
- Le webhook n'a pas été supprimé côté Discord ? Testez-le dans les paramètres du salon.

Le chat **en jeu** fonctionne dans tous les cas, même sans Discord.

### Comment changer la touche du chat admin ?

Modifiez l'option `AdminChatKey` dans `config.json` (ex : `"F10"`, `"Insert"`, `"Delete"`) puis redémarrez le serveur. La liste complète des noms de touches est [ici](https://docs.unity3d.com/ScriptReference/KeyCode.html). Majuscules/minuscules sans importance. Si le nom est invalide, le plugin revient sur F11 et vous l'indique en console.

### J'ai cassé mon config.json, tout est perdu ?

Non. Si le fichier est illisible, le plugin en garde une copie dans `config.json.bak` avant de régénérer une config par défaut, et vous explique le problème dans la console. Récupérez vos valeurs (webhook, couleurs...) dans le `.bak` et recollez-les dans le nouveau `config.json`.

### Un message avec @everyone va-t-il ping tout mon Discord ?

Non. Depuis la v1.3.1, les mentions (`@everyone`, `@here`, `@role`...) sont neutralisées automatiquement avant l'envoi sur Discord.

### Après une mise à jour du plugin, dois-je refaire ma config ?

Non. Le plugin ajoute automatiquement les nouvelles options à votre `config.json` en **conservant vos réglages existants**. Un message en console vous informe de la migration (ex : `Config mise a jour : 1.3.0 -> 1.3.1`).

### C'est quoi le message « version X disponible sur le repo » dans la console ?

C'est le vérificateur de mise à jour : votre version du plugin est plus ancienne que la dernière publiée sur GitHub. Téléchargez la nouvelle DLL sur la [page des releases](https://github.com/Robocnop/NovaAdminsChat/releases). Vous pouvez désactiver cette vérification avec `"CheckForUpdates": false`.

### Les joueurs peuvent-ils voir les messages du chat admin ?

Non. Les messages sont envoyés uniquement aux **admins** connectés, via le système de messages du jeu.

### Une question qui n'est pas ici ?

Ouvrez une [issue GitHub](https://github.com/Robocnop/NovaAdminsChat/issues) ou contactez `@robocnop` sur Discord — après avoir lu cette page ;)
