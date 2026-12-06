# AutoParts - Pipeline CI/CD

Aplicacion Django de venta de repuestos automotrices, con pipeline de CI/CD en GitHub Actions.

## Estrategia de ramas

| Rama | Proposito |
|---|---|
| `main` | Codigo estable y listo para produccion. Solo recibe cambios por Pull Request. |
| `develop` | Rama de integracion. Aqui se unen las features. Cada push ejecuta el pipeline. |
| `feature/*` | Una rama por nueva funcionalidad. Sale de `develop` y vuelve a `develop` por PR. |
| `release/*` | Preparacion de una version. Sale de `develop` y se integra a `main` con un tag. |
| `hotfix/*` | Correccion urgente. Sale de `main` y se integra a `main` y a `develop`. |

## Pipeline (GitHub Actions)

- Se ejecuta en cada push a `develop` y en cada Pull Request hacia `main`.
- Ejecuta pruebas, analisis con SonarCloud y construccion de la imagen Docker.

## Ejecucion con Docker

    docker build -t autoparts .
    docker run -d -p 8000:8000 --env-file .env autoparts
