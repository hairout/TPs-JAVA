TP 7 — Web Service Multi-Connecteur
Réalisateur : Ismail Hairout

Objectifs :
Concevoir un même service bancaire exposé via quatre technologies différentes.

Connecteurs implémentés :

REST (HTTP/JSON)

GraphQL

SOAP (WSDL)

gRPC (HTTP/2)

Concepts clés :

REST : architecture basée sur HTTP/JSON

GraphQL : requêtes flexibles via endpoint unique

SOAP : contrat formel via WSDL

gRPC : RPC moderne avec Protocol Buffers

Technologies :

Java 17

Spring Boot 3.x

Spring Web, GraphQL, WS

gRPC Spring Boot Starter

Protocol Buffers

Architecture :
bank-service-multi-connector/

config/, dao/, domain/, dtos/, service/

presentation/ (rest, graphql, soap, grpc)

BankServiceMultiConnectorApplication.java

Services exposés :
REST : gestion clients, comptes, transactions
GraphQL : queries et mutations
SOAP : service BankService avec WSDL
gRPC : service BankService unary

Démarrage rapide :

Cloner le projet

Générer stubs gRPC : mvn clean install

Lancer l'application
Ports : 8080 (REST/GraphQL/SOAP), 4444 (gRPC)

Tests :

REST : http://localhost:8080/api/rest/swagger-ui/index.html

GraphQL : POST http://localhost:8080/graphql

SOAP WSDL : http://localhost:8080/api/soap/BankService?wsdl

gRPC : localhost:4444 (via Postman gRPC)

Remarques :
Même service métier exposé via 4 technologies.
gRPC n'est pas accessible via navigateur.
SOAP utilise XML/WSDL.
GraphQL permet des requêtes ciblées.

