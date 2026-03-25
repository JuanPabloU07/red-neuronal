# Red Neuronal

Repositorio para la base de código de la red neuronal.

## Flujo de Trabajo

- La rama `main` es la principal y contiene código de producción.
- La rama `develop` es la rama de integración.
- Las nuevas características deben desarrollarse en ramas `feature/` que nacen de `develop`.
- Una vez terminada una feature, debe integrarse mediante un Pull Request (merge) a `develop`.
- No se permiten commits directos en `main` ni en `develop`. Todo cambio debe pasar por un Pull Request.

## Estructura de Directorios

- `/docs`: Documentación de requisitos, diseño, etc.
- `/src`: Código fuente de la red neuronal.
- `/tests`: Pruebas automatizadas (Unit testing, QA).
