TP 12 — Spring Cloud Stream & Kafka
Réalisateur : Ismail Hairout

Objectifs :
Mettre en œuvre une architecture événementielle avec Spring Cloud Stream et Apache Kafka.

Concepts clés :

Spring Cloud Stream (Function Model)

Apache Kafka comme broker de messages

Kafka Streams pour l'analyse temps réel

Technologies :

Java 17

Spring Boot 3.x

Apache Kafka 7.6.1

Docker

Architecture :
spring-cloud-kafka-streams-function/

SpringCloudKafkaStreamsFunctionApplication.java

controllers/NotificationController.java

service/NotificationService.java

Fonctions implémentées :

notificationSupplier (génération automatique)

notificationConsumer (consommation)

notificationFunction (transformation)

kStreamFunction (analytics)

Broker Kafka :

Image Docker : confluentinc/cp-kafka:7.6.1

Bootstrap server : localhost:9092

Topics : I1, O1, O2, O3

Démarrage rapide :

Lancer Kafka :
docker compose up -d

Créer les topics Kafka

Lancer l'application Spring Boot

Tests :

HTTP Producer → Kafka (I1) :
http://localhost:8080/publish/I1/A16777

Supplier automatique (O1)

Function (transformation O1 → O2)

Kafka Streams Analytics (O3)

Endpoint Analytics SSE :
http://localhost:8080/analytics