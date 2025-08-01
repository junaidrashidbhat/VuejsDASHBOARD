
# Project Overview
====================================


# Run Frontend
# Frontend at http://localhost:8080

1. cd vue-dashboard
2. npm install
3. npm run serve


# Run Backend
# Server runs at http://localhost:3000
1. npm install
2. node server.js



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
