TP 9-1 — JMS avec ActiveMQ
Réalisateur : Ismail Hairout

Objectifs :
Mettre en œuvre la communication asynchrone Java avec JMS et Apache ActiveMQ.

Concepts clés :

Queue : communication point-à-point

Topic : modèle publish/subscribe

Technologies :

Java 17

Apache ActiveMQ 6.1.4

JMS API

Architecture :
tp9-1-jms-activemq/

jms-activemq-queue-example/

jms-activemq-topic-producer-example/

jms-activemq-topic-consumer-example/

Démarrage rapide :

Lancer ActiveMQ :
./apache-activemq-6.1.4/bin/activemq start

Console web :
http://localhost:8161/admin
Login : admin
Password : admin

Tests :
Pour tester la file d'attente :
jms-activemq-queue-example/Main.java

Pour tester le topic :

Lancer le consumer

Lancer le producer