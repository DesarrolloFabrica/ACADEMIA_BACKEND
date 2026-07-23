# FARO — Backend

API REST del Centro de Formación Operativa (FARO).

## Requisitos

- Node.js 20+ (recomendado LTS)
- npm 10+
- PostgreSQL accesible **solo cuando** se vaya a migrar (no requerido para arrancar el API en Fase 0)

## Instalación

```bash
cd ACADEMIA_BACKEND
npm install
cp .env.example .env
```

Edita `.env` con valores reales cuando dispongas de ellos. En particular, `DATABASE_URL` debe apuntar a una base **exclusiva de FARO**.

## Variables de entorno

| Variable | Descripción |
|----------|-------------|
| `DATABASE_URL` | Cadena de conexión PostgreSQL (requerida para migraciones futuras) |
| `PORT` | Puerto HTTP (default `3001`) |
| `FRONTEND_URL` | Origen permitido por CORS (default `http://localhost:5173`) |
| `JWT_SECRET` | Reservado para autenticación en fases posteriores |

Plantilla: ver `.env.example`.

## Ejecución

```bash
# Desarrollo
npm run start:dev

# Build
npm run build

# Producción
npm run start:prod

# Lint
npm run lint

# Tests unitarios
npm run test
```

API disponible en: `http://localhost:3001/api`

## Health check

```http
GET /api/health
```

Respuesta esperada:

```json
{
  "status": "ok",
  "service": "faro-backend",
  "timestamp": "2026-01-01T00:00:00.000Z"
}
```

Este endpoint **no** depende de la base de datos.

## Prisma

Prisma está configurado (`prisma/schema.prisma`) con provider PostgreSQL y `env("DATABASE_URL")`.

**Advertencia:** no ejecutes migraciones ni `db push` hasta disponer de una `DATABASE_URL` válida y exclusiva para FARO:

- `npx prisma migrate dev`
- `npx prisma db push`
- `npx prisma migrate deploy`

Tampoco uses bases de datos de otros proyectos.

## Alcance actual (Fase 0)

Incluye scaffold NestJS, ConfigModule, CORS, ValidationPipe, filtro de errores, Prisma sin modelos de negocio y `GET /api/health`.

No incluye autenticación, usuarios, formaciones ni lógica de dominio.
