# 💸 Banking Transaction Service

Microservicio de gestión de transacciones bancarias. Responsable de procesar depósitos, retiros y transferencias entre cuentas, garantizando la consistencia del saldo en cada operación.

## 📌 Responsabilidades

```
✅ Procesar depósitos en cuentas
✅ Procesar retiros de cuentas
✅ Ejecutar transferencias entre cuentas
✅ Registrar historial de transacciones
✅ Publicar eventos de transacción completada (RabbitMQ)
```

## 🛠️ Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 (LTS) | Lenguaje principal |
| Spring Boot | 3.x | Framework base |
| Spring Web MVC | 6.x | Exposición de API REST |
| Spring Data JPA | 3.x | Acceso a base de datos |
| Spring AMQP | 3.x | Mensajería con RabbitMQ |
| OpenFeign | 4.x | Comunicación con account-service |
| PostgreSQL | 15 | Base de datos del servicio |
| Maven | 3.x | Gestión de dependencias |

## ▶️ Puerto

| Entorno | Puerto |
|---|---|
| Local | 8083 |

> ⚠️ Asegúrate de que la infraestructura esté corriendo antes de levantar este servicio. Ver [banking-infrastructure](https://github.com/TU_USUARIO/banking-infrastructure).

## 🚀 Correr el servicio

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/banking-transaction-service
cd banking-transaction-service

# Compilar
mvn clean install

# Correr
mvn spring-boot:run
```

## 📁 Estructura del proyecto

```
banking-transaction-service/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/banking/transactionservice/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── model/
│       │       ├── client/         ← Feign clients
│       │       └── TransactionServiceApplication.java
│       └── resources/
│           └── application.yml
└── pom.xml
```

## 🔗 Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/transactions/deposit` | Realizar depósito |
| POST | `/api/transactions/withdraw` | Realizar retiro |
| POST | `/api/transactions/transfer` | Realizar transferencia |
| GET | `/api/transactions/{id}` | Consultar transacción por ID |
| GET | `/api/transactions/account/{accountId}` | Historial de una cuenta |

## 📨 Eventos publicados (RabbitMQ)

| Evento | Cuándo se publica |
|---|---|
| `transaction.completed` | Al completar cualquier transacción exitosa |
| `transaction.failed` | Al fallar una transacción |

## 🔁 Comunicación con otros servicios

| Servicio | Tipo | Para qué |
|---|---|---|
| account-service | Síncrono (Feign) | Validar saldo y actualizar cuentas |
| notification-service | Asíncrono (RabbitMQ) | Notificar al usuario del movimiento |

## 🗂️ Repositorios relacionados

- [banking-infrastructure](https://github.com/TU_USUARIO/banking-infrastructure)
- [banking-config-server](https://github.com/TU_USUARIO/banking-config-server)
- [banking-gateway](https://github.com/TU_USUARIO/banking-gateway)
- [banking-user-service](https://github.com/TU_USUARIO/banking-user-service)
- [banking-account-service](https://github.com/TU_USUARIO/banking-account-service)
- [banking-notification-service](https://github.com/TU_USUARIO/banking-notification-service)
