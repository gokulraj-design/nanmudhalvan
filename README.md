# IntelliFarm Execution Guide

This project is modular. Follow these steps to set up and run each component.

## 1. AI Disease Detection Backend (Python)
Navigate to the `backend/ai-python` directory and install dependencies:

```bash
cd intellifarm/backend/ai-python
pip install -r requirements.txt
python app.py
```
The AI API will be available at `http://localhost:8000`.

## 2. Frontend Application (React)
Navigate to the `frontend` directory:

```bash
cd intellifarm/frontend
npm install
npm start
```
The web app will be available at `http://localhost:3000`.

## 3. Database Setup (PostgreSQL)
Ensure you have PostgreSQL installed. Run the schema script to set up your tables:

```bash
psql -U your_username -d your_database -f ../database/schema.sql
```

## Note on Progressive Web App (PWA)
The `service-worker.js` is located in the `frontend/public` folder. Offline features will be active once the app is built and served over HTTPS or via `localhost`.
