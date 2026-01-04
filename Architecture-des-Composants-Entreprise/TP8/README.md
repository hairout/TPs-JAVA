TP 8 — React CRUD avec Axios & Backend Mock
Réalisateur : Ismail Hairout

Objectifs :
Développer une application React complète avec opérations CRUD, consommant une API REST via Axios.

Fonctionnalités :

Affichage liste clients

Ajout, modification, suppression

Recherche dynamique

Tri par colonnes

Interface responsive Bootstrap

Backend mock avec json-server

Stack technique :

React 18.x

Axios

Bootstrap 5

Node.js

json-server

Architecture :
tp1/

db.json

server.js

src/

api/axiosConfig.js

components/CustomerComponent.jsx

components/CustomerList.jsx

App.js

Backend mock :

URL : http://localhost:8080

Endpoints :
GET /api/rest/customer/all
POST /api/rest/customer/create
PUT /api/rest/customer/update/{id}
DELETE /api/rest/customer/delete/{id}

Démarrage rapide :

Installation : npm install

Lancer backend : npm run backend

Lancer frontend : npm start

Accès : http://localhost:3000

Tests :

Interface principale

Ajout et modification clients

Recherche, tri et suppression

Interface responsive