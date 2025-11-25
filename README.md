Instrucciones para pruebas con postman

1. Levantar mongodb con docker
docker run -d --name mongo-bankx -p 27017:27017 mongo:6

2. Levantar la aplicación

mvn spring-boot:run

La aplicación estará disponible en: http://localhost:8084

3. Endpoints para Probar

1. Crear Transacción (OK)

Método: POST  
URL: http://localhost:8084/api/transactions
Headers:
- Content-Type: application/json

Body:
{
  "accountNumber": "001-0001",
  "type": "DEBIT",
  "amount": 100
}


2. Crear Transacción (rechazo por riesgo)

Método: POST  
URL: http://localhost:8084/api/transactions
Headers:
- Content-Type: application/json

Body:
{
  "accountNumber": "001-0001",
  "type": "DEBIT",
  "amount": 2000
}

3. Crear Transacción (rechazo por fondos insuficientes)

Método: POST  
URL: http://localhost:8084/api/transactions
Headers:
- Content-Type: application/json

{
  "accountNumber": "001-0002",
  "type": "DEBIT",
  "amount": 2000
}

4. Listar Transacciones por Cuenta

Método: GET  
URL: http://localhost:8084/api/transactions?accountNumber=001-0001


5. Stream de Transacciones (SSE)

Método: GET  
URL: http://localhost:8084/api/stream/transactions

En Postman:
- Se verán los eventos en tiempo real: