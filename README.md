# Employee Dashboard

A React + Vite frontend assignment showcasing login, employee listing, detail view, camera capture, charts, and maps.

## Live Demo
- https://stirring-tartufo-c16faa.netlify.app/

## Features
- Login with validation and localStorage session
- Employee list with search, pagination, loading, and error states
- Details view with photo capture flow
- Salary bar chart and employee location map
- Protected routes and responsive UI

## Tech Stack
- React (Vite)
- JavaScript
- React Router DOM
- Axios
- Tailwind CSS
- Recharts
- React Webcam
- React Leaflet

## Getting Started
```bash
npm install
npm run dev
```

## Demo Credentials
- Username: `testuser`
- Password: `Test123`

## API
- Endpoint: `https://backend.jotish.in/backend_dev/gettabledata.php`
- Method: `POST`
- Body:
```json
{
  "username": "test",
  "password": "123456"
}
```

## Build
```bash
npm run build
npm run preview
```
