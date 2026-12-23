# Contribuir

## Crear una rama

Crea una rama descriptiva desde `main`:

```bash
git switch -c feat/nombre-del-cambio
```

## Commits

Usar mensajes claros y breves. El formato recomendado es:

```text
tipo: descripción breve de que cambios se realizaron 
```

Ejemplos: `feat: agregar vista de presupuestos` o `docs: actualizar arquitectura`.

## Nuevos parsers bancarios

Los parsers nuevos se agregarán en `packages/bank-parsers/src/plugins/`. Cada parser debe mantenerse aislado y seguir un contrato común definido posteriormente en el paquete `bank-parsers`.
