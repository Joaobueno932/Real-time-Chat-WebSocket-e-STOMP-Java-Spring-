## Real-time Chat – WebSocket e STOMP (Java + Spring)

## Visão Geral

Backend de chat em tempo real com salas e histórico em memória.

## Funcionalidades

* Conexão via WebSocket STOMP
* Salas públicas e privadas
* Histórico recente
* Eventos de entrada e saída de usuários

## Tecnologias Utilizadas

* Java 21
* Spring Boot 3
* Spring WebSocket
* Redis opcional para pub-sub

## Pré-requisitos

* JDK 21
* Maven
* Redis opcional via Docker

## Como Executar

```bash
git clone https://github.com/seu-usuario/realtime-chat-java.git
cd realtime-chat-java
mvn spring-boot:run
```

## Scripts Disponíveis

* `mvn spring-boot:run`
* `mvn test`

## Estrutura do Projeto

```
src/main/java/.../config/WebSocketConfig.java
src/main/java/.../controller/ChatController.java
src/main/java/.../model/Message.java
```

## Habilidades Demonstradas

* Tempo real no backend
* Protocolos de mensageria
* Escalabilidade com Redis pub-sub
