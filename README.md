SmartBin Backend (auth + ESP32 forwarding)

Setup:
1. cd backend
2. npm install
3. copy .env.example to .env and edit ESP32_IP and JWT_SECRET
4. node server.js

Routes:
POST /register {name,email,password}
POST /login {email,password}
GET /open (Authorization: Bearer <token>)
GET /close (Authorization: Bearer <token>)
GET /fillstatus (Authorization: Bearer <token>)
