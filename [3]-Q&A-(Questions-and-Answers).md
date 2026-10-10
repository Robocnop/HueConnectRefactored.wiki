## [❓] Questions fréquentes

**Q : Le plugin affiche « version disponible » dans la console, que faire ?**
R : Téléchargez la dernière version sur la [page Releases](https://github.com/Robocnop/HueConnectRefactored/releases), remplacez le `.dll` dans votre dossier plugins et redémarrez. Votre `config.json` sera migré automatiquement, votre webhook est conservé.

**Q : Dois-je refaire ma config après une mise à jour ?**
R : Non. Depuis la v1.1.0, la config est migrée automatiquement : les nouveaux champs sont ajoutés avec leurs valeurs par défaut et vos réglages existants sont conservés.

**Q : Les joueurs voient-ils les messages de connexion ?**
R : Non. Les messages en jeu sont envoyés uniquement aux admins.

**Q : Les admins recevaient un message à chaque respawn d'un joueur.**
R : Corrigé dans la v1.1.0 : chaque joueur n'est annoncé qu'une fois par connexion.

**Q : Les logs Discord ne fonctionnent pas.**
R : Vérifiez que `LoginWebhookUrl` dans `config.json` commence bien par `https://` et que vous avez redémarré le serveur après l'avoir modifié. Un message dans la console au démarrage vous avertit si aucun webhook n'est configuré.

**Q : Je veux seulement les messages en jeu, sans Discord.**
R : Laissez `LoginWebhookUrl` vide. Les messages aux admins continuent de fonctionner.

**Q : Le serveur n'a pas accès à Internet, le plugin fonctionne-t-il ?**
R : Oui. La vérification de mise à jour échoue silencieusement (simple message en console) et n'affecte pas le reste du plugin. Vous pouvez la désactiver avec `CheckForUpdates: false`.

**Q : Le plugin ne se charge plus après une mise à jour de Nova-Life.**
R : Vérifiez d'abord que vous avez la dernière version du plugin **et** de ModKit / AAMenu. Si le problème persiste, ouvrez une issue avec le log de la console du serveur.

**Q : J'ai trouvé un bug / j'ai une idée d'amélioration.**
R : Ouvrez une [issue sur GitHub](https://github.com/Robocnop/HueConnectRefactored/issues), ou proposez directement une pull request.
