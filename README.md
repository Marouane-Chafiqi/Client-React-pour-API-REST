# TP 9 - Client React pour API REST (compte-client)

Pre-requis : Node.js LTS (npm inclus) + le backend ms-banque lance sur le port 8082.

## Lancer
    cd compte-client
    npm install
    npm start
=> http://localhost:3000

## Backend (important)
Le backend ms-banque (zip fourni) contient maintenant CorsConfig.java qui autorise
http://localhost:3000. Sans lui le navigateur bloque les appels (erreur CORS).
Lance-le avec : mvn spring-boot:run

## Fichiers
- src/config.js            URL de base de l'API (http://localhost:8082/banque)
- src/App.js               assemble le formulaire + la liste
- src/components/CompteForm.js, CompteList.js

## Depannage
- "Impossible de charger les comptes" : backend arrete, ou erreur CORS (voir console F12)
- Port 3000 occupe : React propose un autre port ; mets-le dans CorsConfig.java
