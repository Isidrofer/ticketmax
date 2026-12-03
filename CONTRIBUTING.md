# Cómo trabajamos

## Ramas

- `main` siempre desplegable y protegida.
- Ramas cortas: `feature/H-201-alta-evento`, `fix/...`, `docs/...`.
- Todo cambio entra por Pull Request con CI en verde y, si hay más de una persona, una revisión.

## Commits

Formato [Conventional Commits](https://www.conventionalcommits.org/es/):

```
feat: agregar alta de eventos
fix: evitar doble emisión en webhook
docs: actualizar backlog
```

## Idioma

Documentación en español. Elegir un idioma para el código antes de empezar (sugerencia: inglés).

## Seguridad

- Nunca subir `.env`, claves ni tokens. Si se sube uno por error, rotarlo.
- No usar datos reales de personas en pruebas.
