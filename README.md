# Pipeline de integración continua con Jenkins

Actividad 3 de la asignatura **Entornos de Integración y Entrega Continua** del Máster en DevOps (UNIR).

Sobre una aplicación de ejemplo (una calculadora con API REST en **Python + Flask**), el repositorio monta un pipeline de **Jenkins** que construye la imagen Docker y ejecuta varios niveles de pruebas, todo dentro de contenedores.

## Pipeline (`jenkinsfile`)

| Etapa | Qué hace |
|---|---|
| Source | Descarga el código de la rama `main` |
| Build | `make build`: construye la imagen `calculator-app` |
| Unit tests | `make test-unit`: pytest con cobertura (XML y HTML) y reporte JUnit |
| API tests | `make test-api`: levanta la API Flask en una red Docker propia y la prueba con pytest |
| E2E tests | `make test-e2e`: levanta backend y frontend y ejecuta **Cypress** en contenedor |
| Post | Publica los reportes JUnit (`results/*_result.xml`) y limpia el workspace |

## Calidad y otras pruebas (`Makefile`)

- **pylint** y **cobertura** (`.pylintrc`, `.coveragerc`).
- **SonarQube** en contenedor (`make start-sonar-server` y `make start-sonar-scanner`). El token se pasa con la variable `SONAR_TOKEN`, no se guarda en el repositorio.
- **Behave** (BDD), **WireMock** para simular la API, **OWASP ZAP** para pruebas de seguridad y **JMeter** para carga.

## API

`GET /calc/{add|substract|multiply|divide|power}/<a>/<b>`, `GET /calc/sqrt/<a>`, `GET /calc/log10/<a>`.

## Uso local

```bash
make build        # imagen Docker
make test-unit    # pruebas unitarias con cobertura
make test-api     # pruebas de API
make server       # API en http://localhost:5000
```

Requisitos: Docker y `make` (Linux o macOS; en Windows, WSL).
