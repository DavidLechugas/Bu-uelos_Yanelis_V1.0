# Buñuelos Yanelys

App interna para gestionar pedidos y entregas de Buñuelos Yanelys. La usan el
**administrador** (tablero, pedidos, domiciliarios, productos) y los **domiciliarios**
(solo sus pedidos). No hay clientes ni registro público.

- Web (PWA instalable): https://bu-uelos-yanelis-v1-0.davidinternet224.workers.dev
- API: https://bu-uelos-yanelis-v1-0.onrender.com

## Funciones

- Login real con sesión en cookie HttpOnly, CSRF y bloqueo tras 5 intentos fallidos.
- Pedidos: crear, editar, asignar, avanzar (Pendiente → Asignado → En camino → Entregado) y cancelar.
- Domiciliarios: el administrador los crea, activa/desactiva y restablece su contraseña.
- Tablero en vivo calculado desde los pedidos (se actualiza cada 15 s).
- Productos guardados en MongoDB, perfil propio (nombre, foto, contraseña) y modo oscuro.

## Tecnologías

### Frontend

![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

### Backend

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

### Infraestructura y despliegue

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

### Calidad y herramientas

![Node.js](https://img.shields.io/badge/Node.js_24-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

### Cómo encaja todo

- `frontend/`: PWA instalable. Cloudflare Workers sirve la interfaz y reenvía `/api` a Render.
- `backend/`: API en Spring Boot con Spring Security y notificaciones push, desplegada en Render con Docker.
- Datos: MongoDB Atlas en producción y MongoDB local en desarrollo. El frontend nunca habla directo con la base.

## Desarrollo (Windows)

Requisitos: Node 24, JDK 21 (`C:\Program Files\Java\jdk-21.0.12.1`; el PATH trae Java 26) y MongoDB local en 127.0.0.1:27017.

```powershell
cd backend
$env:JAVA_HOME='C:\Program Files\Java\jdk-21.0.12.1'
.\mvnw.cmd test            # pruebas contra bases locales de prueba
.\mvnw.cmd spring-boot:run # 127.0.0.1:8080

cd frontend
npm run lint; npm run test; npm run build
npm run dev                # :5173, proxy /api -> 127.0.0.1:8080
```
