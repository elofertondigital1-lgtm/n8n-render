# Proyecto n8n en Render

Este repositorio contiene la configuración básica para desplegar [n8n](https://n8n.io/) de forma gratuita en [Render](https://render.com/) utilizando una base de datos PostgreSQL de [Supabase](https://supabase.com/).

## Variables de Entorno Requeridas en Render

Cuando crees el "Web Service" en Render y conectes este repositorio, asegúrate de agregar las siguientes Variables de Entorno (Environment Variables):

| Variable | Descripción |
|----------|-------------|
| `N8N_ENCRYPTION_KEY` | Una cadena aleatoria para encriptar tus credenciales. |
| `DB_TYPE` | `postgresdb` |
| `DB_POSTGRESDB_DATABASE` | `postgres` (Por defecto en Supabase) |
| `DB_POSTGRESDB_HOST` | El host de la base de datos que te da Supabase (ej: `aws-0-sa-east-1.pooler.supabase.com`) |
| `DB_POSTGRESDB_PORT` | `5432` o `6543` (Dependiendo de la configuración de Supabase) |
| `DB_POSTGRESDB_USER` | `postgres` (o el usuario de tu BD) |
| `DB_POSTGRESDB_PASSWORD`| Tu contraseña de Supabase |
| `WEBHOOK_URL` | La URL pública de tu servicio en Render (ej: `https://mi-n8n.onrender.com/`) |
