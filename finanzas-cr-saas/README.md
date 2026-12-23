# Finanzas CR SaaS

Monorepo para un SaaS de finanzas personales bimoneda (CRC/USD), con workspaces compartidos para familias y parejas.

## Stack tecnológico

- Frontend: React + TypeScript + Tailwind CSS
- Backend y base de datos: Supabase/PostgreSQL
- Gestión del monorepo: npm workspaces

## Estructura de carpetas

```text
finanzas-cr-saas/
├── apps/
│   └── web/                 # Aplicación web React
├── packages/
│   ├── core-domain/         # Modelo y reglas compartidas del dominio
│   └── bank-parsers/        # Parsers bancarios modulares
├── supabase/
│   ├── migrations/          # Migraciones futuras
│   └── functions/           # Edge functions futuras
└── docs/                    # Documentación del proyecto
```
