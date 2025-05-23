✅ Día 1 – Objetivo: Dejar todo listo para comenzar a construir
💡 ¿Qué necesitamos completar hoy?
✔️ Tailwind funcionando en React (¡ya lo arreglaste!).

🧱 Crear estructura de carpetas para frontend y backend.

🧰 Iniciar repositorio GitHub y conectar los proyectos.

🔄 Crear rutas básicas de navegación con React Router.
🔧 Paso 1: Estructura de carpetas recomendada
Organizá tus carpetas así:

css
Copiar
Editar
techstore/
├── techstore-frontend/   ← Proyecto en React + Tailwind + Vite
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── services/     ← Llamadas a la API
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   └── tailwind.config.js

├── techstore-backend/    ← Proyecto backend con Node.js + Express
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── index.js
│   ├── .env
│   ├── package.json
│   └── README.md

📁 Paso 2: Crear carpetas
Desde la terminal, ejecutá en la raíz (techstore/):
mkdir techstore-backend
cd techstore-backend
npm init -y

Esto te crea el backend. Luego creamos las carpetas internas:
mkdir -p src/controllers src/models src/routes src/middleware

mkdir -p src/controllers src/models src/routes src/middleware
🐙 Paso 3: Iniciar tu repositorio GitHub
Creá un nuevo repo llamado techstore-online en GitHub.

Desde tu carpeta techstore/ corré:
git init
git remote add origin https://github.com/TU_USUARIO/techstore-online.git
git add .
git commit -m "Inicio del proyecto TechStore (frontend y backend)"
git branch -M main
git push -u origin main

🧭 Paso 4: Agregar React Router al frontend
Dentro de techstore-frontend, instalá React Router:
npm install react-router-dom

Y en src/App.jsx, dejá esto como base:
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import Login from './pages/Login';
import Register from './pages/Register';

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
      </Routes>
    </Router>
  );
}

export default App;

🎯 Resumen del Día 1</h2>


Tailwind funcionando | ✅
Estructura de carpetas | ✅
Repositorio GitHub creado | ✅
Rutas básicas en React Router | ✅






