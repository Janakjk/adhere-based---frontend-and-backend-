# e2ee-backend

Integrated monorepo with:
- Spring Boot backend in project root
- React + Vite frontend in `frontend/`

## API Endpoints

All backend routes are namespaced under `/api`.

- Send message (POST): `http://host_name:port_number/api/send`
- Fetch unread/new messages after login (POST): `http://host_name:port_number/api/fetch/new/messages?userId=USER_ID`
- Fetch messages between two users (GET): `http://host_name:port_number/api/fetch/messages/{week}?userId=USER_A&chatUserId=USER_B`

`MessageDTO` request body format:

```json
{
  "senderId": "SENDER_ID",
  "receiverId": "RECEIVER_ID",
  "message": "MESSAGE"
}
```

## Frontend setup

The UI has been integrated from [`adhar-based-chatapp-ui`](https://github.com/Janakjk/adhar-based-chatapp-ui) into `frontend/`.

1. Install frontend dependencies:
   - `cd frontend && npm install`
2. Create env file:
   - `cp .env.example .env`
3. Ensure backend is running on `http://localhost:8080`
4. Start frontend:
   - `npm run dev`

Frontend uses:
- Vite proxy for `/api` to `http://localhost:8080`
- `VITE_API_BASE_URL` (optional override) to target backend directly

## Backend setup

1. Copy sample config:
   - `cp src/main/resources/application-example.properties src/main/resources/application.properties`
2. Fill DB + OAuth values in `application.properties`
3. Run backend:
   - `./mvnw spring-boot:run`

## Run both together

From repo root:

1. Install root tooling:
   - `npm install`
2. Start backend + frontend in one command:
   - `npm run dev`

`npm run dev` starts backend with the `dev` Spring profile (H2 in-memory DB), so MySQL is not required for local UI/API testing.