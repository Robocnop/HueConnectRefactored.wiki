## [⬇️] Téléchargement du plugin et installation sur votre serveur

Tout d'abord, téléchargez le fichier [HueConnectRefactored.dll](https://github.com/Robocnop/HueConnectRefactored/releases) de la dernière version du plugin.

Ensuite, mettez-le dans votre dossier plugins et le tour est joué !
>**Important:**
> N'oubliez pas de télécharger les 2 dépendances de ModKit (AAMenu.dll, ModKit.dll). Pour les télécharger, veuillez [cliquer ici](https://github.com/emilenkz/NovaLife_ModKit-Releases/releases).

>**Astuce (depuis la v1.1.0):**
> Au démarrage du serveur, le plugin vérifie automatiquement si une version plus récente est disponible sur GitHub. Si c'est le cas, un avertissement s'affiche dans la console avec le lien de téléchargement.

## [🔔] Fonctionnement

Le plugin n'a aucune commande : tout est automatique.

**Connexion d'un joueur**

Quand un joueur arrive sur le serveur, tous les admins connectés reçoivent dans le chat :

> [Serveur] Le joueur **Prénom Nom** vient de se connecter.

Les joueurs non-admin ne voient rien.

**Connexion d'un admin**

Si le joueur qui se connecte est admin, les admins reçoivent en plus :

> [Serveur] L'admin **NomDeCompte** (lvl X) vient de se connecter.

>**Infos:**
> L'annonce n'est faite **qu'une fois par connexion**. Mourir ou respawn ne renvoie pas de message. Après une déconnexion, la prochaine connexion est de nouveau annoncée.

**Onglet HueConnectRefactored dans "Administration"**

Le plugin apparaît dans Menu → Administration et dans la liste des plugins admin, avec son auteur et sa version. Cela permet de vérifier en jeu qu'il est bien installé et à jour.

## [💜] Log Discord

Si un webhook est configuré, chaque connexion envoie un embed sur votre salon Discord :

| Champ | Contenu |
|---|---|
| 🎭 Nom RP | Prénom et nom du personnage |
| 💤 Compte | Nom de compte Nova-Life |
| 🎮 Nom Steam | Pseudo Steam du joueur |
| 💾 SteamID | SteamID64 |
| 🔗 Profil | Lien vers le profil Steam |
| 🛡️ Admin | Niveau admin (uniquement pour les admins) |

L'embed est vert pour un joueur (« 🔔 Nouvelle connexion ») et rouge pour un admin (« 🔔 Connexion d'un admin »).

## [⚙️] Configuration JSON

La config se trouve dans `Plugins/HueConnectRefactored/config.json`. (Le dossier est généré au lancement du serveur si `HueConnectRefactored.dll` se trouve dans votre dossier plugins.)

Voici la config générée par défaut (v1.1.0) :

```json
{
  "ConfigVersion": "1.1.0",
  "LoginWebhookUrl": "",
  "CheckForUpdates": true
}
```

| Champ | Description |
|---|---|
| `ConfigVersion` | **Géré automatiquement par le plugin**, ne pas modifier. Permet la migration automatique de la config entre versions. |
| `LoginWebhookUrl` | Webhook Discord qui log chaque **connexion** de joueur. Laissez vide pour désactiver les logs Discord. |
| `CheckForUpdates` | `true` : vérifie au démarrage si une nouvelle version est disponible sur GitHub. |

Collez simplement le lien de votre webhook Discord dans `LoginWebhookUrl`, puis redémarrez le serveur. Si le champ est vide ou ne commence pas par `https://`, les logs Discord sont désactivés et un avertissement s'affiche en console (les messages en jeu fonctionnent quand même).

>**Note:**
> Lors d'une mise à jour du plugin, **ne supprimez pas votre config** : elle est migrée automatiquement au premier démarrage (les nouveaux champs apparaissent tout seuls, votre webhook est conservé). Une config de la v1.0.x est compatible.

## [🔚] Note de fin

Voilà, le plugin est prêt et configuré ! Si vous avez des questions, n'hésitez pas à aller consulter la section **Q&A** d'abord avant de me ping sur Discord. Merci ;)
