
# Project Overview
================================================================



# Run Frontend
cd vue-dashboard
npm run serve
# Frontend at http://localhost:8080

# Run Backend
node server.js
# Server runs at http://localhost:3000



# Project Structure Overview
vue-pg-dashboard/
├── vue-dashboard/      → Frontend (Vue 2)
├── server.js           → Backend (Node.js + Express)
├── .env                → PostgreSQL credentials
├── package.json        → Backend dependencies



# How It All Works
Frontend (Vue) calls API endpoint http://localhost:3000/api/employees

Backend (Node.js) handles this request and fetches data from PostgreSQL

Data is returned to Vue frontend and displayed in a data table
