# Kernel · mesa de ayuda para un centro de mantenimiento

![Pantalla de inicio de sesión de Kernel: panel verde oscuro con el logo K a la izquierda y el formulario a la derecha](docs/kernel-login.webp)

Plataforma web para un centro de mantenimiento de computadores. El cliente registra sus equipos y reporta una falla con un ticket; el administrador lo asigna a un técnico según su especialidad, y cada caso queda documentado con seguimientos y notificaciones hasta que se cierra.

**[Abrir la página publicada](https://kernellab-hazel.vercel.app)** · [Estado de la API](https://kernel-fszg.onrender.com/api/estado)

> La API corre en el plan gratis de Render: si nadie la usó en los últimos 15 minutos, la primera carga tarda unos 50 segundos.

Proyecto integrador de cuarto semestre de Ingeniería de Sistemas (Universidad Santo Tomás, curso de Construcción de Software). Era un trabajo en grupo sobre una base que entregó el docente (la API con autenticación y una parte del frontend); el código que hay en este repositorio lo escribí yo, Santiago Angarita ([kyotto44](https://github.com/kyotto44)), a partir de esa base.

## Qué hace

| Rol | Qué puede hacer |
| --- | --- |
| **Cliente** | Registra sus computadores, abre tickets eligiendo el equipo con la falla y sigue el avance de sus casos. Solo ve lo suyo. |
| **Técnico** | Ve los tickets que tiene asignados, cambia su estado dentro de las transiciones permitidas y deja seguimientos. |
| **Administrador** | Gestiona usuarios, técnicos, categorías y equipos; asigna tickets y exporta reportes en PDF. |
| **Superadministrador** | Todo lo anterior, incluida la gestión de administradores. |

- Tickets con máquina de estados: Abierto → Asignado → En proceso → Resuelto → Cerrado, con reapertura.
- Notificaciones creadas por triggers de PostgreSQL cuando cambia un ticket o llega un seguimiento.
- Panel con métricas y gráficas por estado, y reporte en PDF (jsPDF).
- Cambio obligatorio de contraseña en el primer ingreso. Las bajas son lógicas: nada se borra.

## Lo que agregué sobre la base

- **Módulo de equipos completo** (base de datos, API y pantallas): el cliente registra sus computadores, los elige al abrir un ticket y cada equipo tiene su historial de casos. No puede ver ni usar los equipos de otro cliente (la API responde 404, no 403, para no revelar que existen).
- **Despliegue**: frontend en Vercel y API en Render, conectados por variables de entorno (`VITE_API_URL`, `CORS_ORIGINS`). Cada push a `main` vuelve a publicar los dos.
- **Identidad propia**: nombre y logo de Kernel (SVG), paleta verde con los colores como variables CSS, tipografía Geist, inicio de sesión dividido e iconos SVG en lugar de emojis.
- **Accesibilidad**: contraste revisado según WCAG AA (por ejemplo, el botón amarillo pasó de 1,6 a 5,9), foco visible al navegar con teclado, `lang="es"` y animaciones que respetan «reducir movimiento».
- **Código comentado**: 231 líneas de comentarios en 61 archivos que explican *por qué* está cada parte (permisos, bloqueos `FOR UPDATE`, máquina de estados).
- **Pruebas en Postman**: 76 casos de la colección base más 31 del módulo de equipos y de tickets con equipo.

La [bitácora](BITACORA_KERNEL.txt) cuenta cada cambio, qué archivos tocó y cómo se probó.

## Seguridad

- Autenticación con Supabase Auth (JWT) y autorización por roles (RBAC) en cada ruta.
- Protección contra BOLA/IDOR: un usuario no puede leer ni modificar tickets, seguimientos o equipos que no le pertenecen.
- Helmet, límite de peticiones (`express-rate-limit`), validación de entradas (`express-validator`) y CORS limitado a los frontends autorizados.
- Ninguna clave está en el repositorio: viven solo en Render, Vercel y los `.env` locales.

## Tecnologías

| Parte | Stack |
| --- | --- |
| Frontend ([`kernel-frontend/`](kernel-frontend)) | React 19, React Router 7, Vite, Bootstrap 5, jsPDF |
| Backend ([`kernel-backend/`](kernel-backend)) | Node.js 20+, Express 4, `pg`, Supabase JS |
| Base de datos | PostgreSQL en Supabase, con triggers y Row Level Security |
| Publicación | Vercel (frontend) y Render (API) |

## Correrlo en local

Necesitas Node.js 20 o superior y un proyecto de Supabase.

```bash
# API
cd kernel-backend
cp .env.example .env        # completa la conexión a Supabase
npm install
npm run dev                 # http://localhost:3000/api/estado

# Frontend (en otra terminal)
cd kernel-frontend
cp .env.example .env        # VITE_API_URL=http://localhost:3000
npm install
npm run dev
```

Los scripts SQL van en orden en [`kernel-backend/database/`](kernel-backend/database) (ver `README_ORDEN_SQL.md`). La guía completa de instalación y la lista de pruebas de Postman están en [`kernel-backend/readme.md`](kernel-backend/readme.md) y [`kernel-frontend/README.md`](kernel-frontend/README.md).
