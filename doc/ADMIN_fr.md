# Conseils d'administration

## Chemin racine uniquement

AnonymousOverflow utilise des liens relatifs à la racine en dur : il doit donc être installé à la racine (`/`) d'un domaine ou sous-domaine. Le script d'installation refuse tout autre chemin. Un sous-domaine dédié (par exemple `overflow.example.com`) est la configuration habituelle.

## Instance privée ou publique

L'instance récupère les pages StackOverflow **depuis l'IP de votre serveur** et les réécrit. Une instance ouverte aux visiteurs est de fait un proxy utilisable par n'importe qui : les abus (scrapping, charge) feront que votre IP sera limitée ou bloquée par StackOverflow. L'app est installée en privé (tous les utilisateurs) par défaut ; activez la permission publique dans le panneau d'administration uniquement si vous souhaitez héberger une instance publique.

## Limitation de débit

L'amont possède son propre limiteur par IP cliente, basé sur l'en-tête `X-Forwarded-For` posé par la configuration nginx de ce paquet. Ne retirez pas cet en-tête, sinon un seul client pourrait apparaître comme toute l'instance et être bloqué globalement.

## Erreurs 500 sur les pages de questions

StackOverflow bloque activement le scraping depuis certaines IP (notamment les plages de datacenters). Dans ce cas, les pages de questions renvoient une 500 alors que la page d'accueil fonctionne toujours ; c'est un comportement amont que ce paquet ne peut pas corriger.
