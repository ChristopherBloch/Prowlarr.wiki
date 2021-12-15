# Comment installer Prowlarr sous Synology
### Ajouter l'image
1. Rechercher l'application **linuxserver/prowlarr** dans le registre
<img src="https://i.ibb.co/6W4KvJn/registre-Prowlarr.png">

2. Double cliquer sur le lien et selectionner la version **amd64-develop**
### Configurer le container
1. Commencer par créer un dossier de configuration en pour acceuillir le dossier de config en dehors du container
   `ex: /volume1/docker/prowlarr/config`

2. Créer le nouveau container et configurer:
 *  Le volume

<img src="https://i.ibb.co/NLYVLQB/Prowlarr-Volume.png">

 *  Le port

<img src="https://i.ibb.co/RzrywzF/Prowlarr-Port.png">

 *  Les variables d'environements

<img src="https://i.ibb.co/tzVqW1j/Prowlarr-Env.png">

### Récupérer l'url et l'api de Sonarr et Radarr

C'est Prowlarr qui va _automatiquement_ configurer l'indexeur dans Radarr et Sonarr grace à l'API.

 *  Api de Sonarr:

<img src="https://i.ibb.co/WkGN3px/Sonarr-API.png">

 *  Api de Radarr:

<img src="https://i.ibb.co/NZdg8MC/Radarr-API.png">

Dorénavant, tu peux ajouter les sites d'index directement dans Prowlarr et il va les configurer dans Sonarr et Radarr à ta place
Si tu veux forcer la synchronisation, tu peux aller dans la partie système puis task pour executer le **Application Indexer Sync**

### Ajouter Sonarr et Radarr dans Prowlarr

Aller dans le menu Apps dans Prowdarr

<img src="https://i.ibb.co/PtYgqtY/Prowlarr-Apps-Menu.png">

Sous Application, cliquer sur le + et ajouter

 * Sonarr: Modifier l'URL de Prowlarr, de Sonarr et renseigner la clé de l'API

<img src="https://i.ibb.co/s1xr7Vy/Sonarr-App.png">

 * Radarr Modifier l'URL de Prowlarr, de Radarr et renseigner la clé de l'API

<img src="https://i.ibb.co/Zzd1JSM/Radarr-App.png">

La vue doit ressembler à ça:

<img src="https://i.ibb.co/4PrYQbn/Prowlarr-App.png">

Dans Sonarr et Radarr, l'indexeur est configuré comme ceci:

<img src="https://i.ibb.co/p280VTz/Radarr-Indexer.png">

### Configurer YGG dans Prowlarr

Aller dans le menu **Indexers** et cliquer sur **+Add_Indexer**

<img src="https://i.ibb.co/wBs3dsM/Prowlarr-Indexers.png">

Renseigner les informations et c'est fini !

