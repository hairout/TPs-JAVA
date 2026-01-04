---
TP 9 — Web Service Multi-Connecteur Sécurisé
Réalisateur : Ismail Hairout

Objectifs :
Sécuriser l'accès aux services via Spring Security et JWT, tout en conservant l'architecture multi-connecteur.

Connecteurs implémentés :

REST sécurisé (JWT)

GraphQL

SOAP

gRPC

Concepts clés :

JWT (JSON Web Token) pour authentification stateless

Spring Security avec rôles et permissions

Protection fine des endpoints REST

Conservation des autres connecteurs (GraphQL, SOAP, gRPC)

Technologies :

Java 17

Spring Boot 3.x

Spring Security + JWT

Spring Web, GraphQL, WS

gRPC Spring Boot Starter

H2 Database (in-memory)

Architecture :
bank-service-multi-connector-jwt/

config/, dao/, domain/, dtos/

jwt/, security/ (gestion JWT)

service/

presentation/ (rest, graphql, soap, grpc)

BankServiceMultiConnectorApplication.java

Sécurité & Authentification :

Endpoint : POST /auth/signin

Retourne JWT token avec rôles

Rôles : ROLE_AGENT_GUICHET (accès autorisé), ROLE_CLIENT (accès refusé)

Token envoyé via header : Authorization: Bearer <token>

Services exposés :
REST : gestion clients/comptes/transactions (sécurisé)
GraphQL : queries et mutations
SOAP : service BankService avec WSDL
gRPC : service BankService unary

Démarrage rapide :

Lancer l'application Spring Boot

Base H2 : http://localhost:8080/h2
JDBC URL: jdbc:h2:mem:bank_db
User: sa, Password: (vide)

Tests :

Authentification JWT via Postman

Accès autorisé avec ROLE_AGENT_GUICHET

Accès refusé avec ROLE_CLIENT (erreur 500)

Interface H2 Database

Remarques :
Sécurité stateless via JWT.
H2 en mémoire pour tests.
REST sécurisé, autres connecteurs inchangés.
Architecture modulaire et claire.