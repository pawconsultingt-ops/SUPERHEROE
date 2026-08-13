# IA SuperHéroe ⚡🦸

Aplicación interactiva para ferias de clientes.  
Los visitantes se registran, responden 5 preguntas sobre gustos de comida y descubren a qué superhéroe se parecen más.

---

## Stack

| Capa | Tecnología |
|------|-----------|
| Backend | Node.js + Express |
| Base de datos | SQLite (better-sqlite3) |
| Frontend | React 18 + Vite |
| Algoritmo | Similitud Manhattan normalizada |

---

## Estructura

```
IA_SUPERHEROE/
├── backend/
│   ├── domain/            # Modelos, superhéroes, preguntas
│   ├── application/       # Lógica: matching, juego, usuarios
│   ├── infrastructure/    # SQLite + EventBus
│   ├── api/
│   │   ├── routes/        # users.js  game.js
│   │   └── server.js
│   ├── .env
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/    # RegisterForm, GameScreen, QuestionCard, ResultScreen
│   │   ├── services/      # api.js (HTTP)
│   │   ├── styles/        # App.css
│   │   └── App.jsx
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
└── README.md
```

---

## Instalación y puesta en marcha

### Requisitos previos

- **Node.js** 18 o superior — [descargar](https://nodejs.org/)
- **npm** 9 o superior (viene con Node.js)

### 1. Backend

```bash
cd C:\Users\Usuario\IA_SUPERHEROE\backend

# Instalar dependencias
npm install

# El archivo .env ya está configurado.
# Ajusta si necesitas cambiar el puerto o la ruta de la BD:
#   PORT=3001
#   DB_PATH=./data/superheroe.db
#   CORS_ORIGIN=http://localhost:5173

# Iniciar servidor de desarrollo
npm run dev
# → http://localhost:3001
```

### 2. Frontend

Abre una **segunda terminal**:

```bash
cd C:\Users\Usuario\IA_SUPERHEROE\frontend

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
# → http://localhost:5173
```

Abre el navegador en **http://localhost:5173**

---

## Flujo de la aplicación

```
Registro (nombre, apellidos, celular, empresa, teléfono)
        ↓
  [POST /api/users/register]
        ↓
  Inicia juego
  [POST /api/game/start]  →  5 preguntas al azar
        ↓
  Responde cada pregunta
  [POST /api/game/partial] →  ranking parcial en tiempo real
        ↓
  Envía respuestas finales
  [POST /api/game/submit]  →  superhéroe asignado
        ↓
  Pantalla de resultado con destello ⚡
```

---

## API REST

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/users/register` | Registrar usuario |
| GET | `/api/users` | Listar todos los usuarios |
| POST | `/api/game/start` | Iniciar sesión de juego |
| POST | `/api/game/partial` | Ranking parcial (tiempo real) |
| POST | `/api/game/submit` | Enviar respuestas y obtener resultado |
| GET | `/api/health` | Health check |

---

## Superhéroes disponibles (20)

1. Damian Wayne (Robin)
2. Superman
3. Batman
4. Wonder Woman
5. The Flash
6. Aquaman
7. Hulk
8. Thor
9. Iron Man
10. Capitán América
11. Black Widow
12. Hawkeye
13. Spider-Man
14. Doctor Strange
15. Black Panther
16. Capitán Marvel
17. Shazam
18. Cyborg
19. Green Arrow
20. Nightwing

---

## Algoritmo de afinidad

Cada superhéroe tiene un perfil de 10 rasgos alimenticios (carne, picante, comida rápida, dulces, mariscos, carbohidratos, café, pizza, verduras, exótico).

Cada respuesta del usuario actualiza su vector de rasgos.  
Al finalizar las 5 preguntas se calcula la **similitud Manhattan normalizada** entre el vector del usuario y cada héroe.  
El héroe con mayor score es el resultado.

```
score = promedio(1 - |usuario_trait - heroe_trait|) × 100
```

---

## Producción

```bash
# Frontend: build estático
cd frontend && npm run build
# Archivos en: frontend/dist/

# Backend: modo producción
cd backend
NODE_ENV=production node api/server.js
```

Sirve `frontend/dist/` con cualquier servidor estático (nginx, serve, etc.) o integra Express para servirlo directamente.
