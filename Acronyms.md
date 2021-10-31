
### RNS ou NS : Naming Service

À raison d'un par shard c'est un service purement réseau dont le rôle est de coordonner les autres services. Il garde une liste de chaque service lancé, le port sur lequel il écoute, etc. C'est une sorte de “pages jaunes”, DNS dirions-nous dans le jargon informatique.

Service : `ryzom_naming_service`

### TS : Tick Service

À raison d'un par shard c'est un service très simple qui gère le temps jeu (date/heure) et permet la synchronisation de tous les services.

Service : `ryzom_tick_service`

### MS : Mirror Service

Service : `ryzom_mirror_service`

### IOS : Input/Output Service

À raison d'un par shard c'est ce service qui s'occupe des canaux du chat, de tous les textes affichés ainsi que leurs versions locales (traduction).

### GPMS : Global Position Manager Service

Ce service connaît la position de chaque entité (avatar, mobs, etc…) et traite les collisions. 
À raison d'un par shard il connaît la position de chaque entité (avatar, mobs, etc.), détermine qui voit qui pour donner l'information au [FES](#fes--front-end-service), et traite les collisions.

Service : `ryzom_gpm_service`

### EGS : Entity Game Service

À raison d'un service EGS par shard, ce service gère l'état de chaque avatar, les missions, les items, les guildes, les règles du jeu (ex: sorts, combat, récolte, craft, etc). C'est un service central et sans lui le jeu ne peut tourner.

### AIS : AI Service

Le but de ce service est de gérer les IA du monde (le comportement des mobs). Un service AIS est responsable d'une zone géographique. Par exemple sur Ryzom, il y a six services AIS qui tournent : un par continent.

### FES : Front End Service

Un ou plusieurs par shard, ce service est celui qui gère le client de jeu, en lui envoyant les événements mais aussi en calculant quels changements de propriétés lui envoyer sans saturer la bande-passante. Toutes les communications en provenance du client passent par ce service qui route ensuite ces communications vers les bons services. S'il y a plus d'un service FES pour un shard alors les connections sont réparties de manière uniforme entres les différents FES (ndm: round-robin ?). Cela permet donc de répartir la charge entres plusieurs machines si nécessaire.

