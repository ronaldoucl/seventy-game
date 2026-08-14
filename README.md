# Seventy Game

Juego multijugador web y móvil basado en el "juego del 70% del promedio": cada jugador
elige un número dentro de un rango y gana quien más se acerque al 70% del promedio de
todas las elecciones.

## Estructura

```
seventy-game/
├── client/   → React + Vite (web; móvil con Capacitor en fases posteriores)
├── server/   → Node.js + Express + Socket.io
└── package.json (raíz con npm workspaces)
```

## Requisitos

- Node.js 18+
- npm 9+ (soporte de workspaces)

## Instalación

Desde la raíz del proyecto:

```bash
npm install
```

Esto instala las dependencias de todos los workspaces.

## Desarrollo

Levantar el servidor (puerto 3001):

```bash
npm run dev:server
```

Levantar el cliente (puerto 5173 por defecto):

```bash
npm run dev:client
```

Ejecuta cada comando en una terminal separada.

### Verificación rápida

Con el servidor corriendo:

```bash
curl http://localhost:3001/health
# {"status":"ok","service":"seventy-game-server"}
```
