## [✅] A respecter

Ce projet est publié sous la licence GNU General Public License version 3 (GPLv3). Cette licence garantit plusieurs libertés importantes pour tous les utilisateurs, et je tiens à ce que ces principes soient respectés. Voici ce que cela signifie pour vous :

Vous êtes libre d'utiliser ce projet comme bon vous semble.
Vous avez accès au code source, ce qui vous permet de l'étudier, de l'améliorer ou de l'adapter à vos propres besoins.
Vous pouvez partager ce projet, que ce soit la version originale ou une version modifiée, mais il y a une condition importante : si vous publiez une version modifiée, je vous demande de me créditer en tant que créateur original du projet et de remettre la même licence sur la version modifiée.

Cela signifie que si vous décidez d'apporter vos propres modifications et de les redistribuer, vous devez mentionner mon travail et me reconnaître comme la personne ayant initié ce projet. Cela respecte l'esprit du logiciel libre tout en valorisant les efforts qui ont été investis.

Pour plus de détails, vous pouvez consulter le texte complet de la licence ici : [GNU GPL v3](https://github.com/Robocnop/NovaAdminsChat/blob/main/LICENSE)

Merci de respecter ces principes afin de contribuer à une communauté de partage ouverte et respectueuse ! 😊

## [ℹ️] Transparence

Ce plugin **n'envoie aucune donnée** de votre serveur vers l'extérieur, à deux exceptions près, toutes deux visibles dans le code source :

- **Votre propre webhook Discord** (`WebhookUrl`) : les messages du chat admin y sont relayés **uniquement si vous le configurez** vous-même.
- **La vérification de mise à jour** (`CheckForUpdates`) : au démarrage, le plugin consulte l'API publique de GitHub pour comparer votre version à la dernière release. Aucune information sur votre serveur n'est transmise. Désactivable dans la config.

Enfin, l'option `Credits` affiche une petite notification **au développeur du plugin uniquement**, s'il se connecte un jour à votre serveur. Elle peut elle aussi être désactivée dans la config.
