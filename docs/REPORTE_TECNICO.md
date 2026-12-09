# Reporte técnico - Pipeline CI/CD de la API de tareas
> Autor: Roberto Zambrana Serrano
>
> Repositorio: https://github.com/rzambrana98/api-tareas
>
> Tag de entrega: proyecto-final
## 1. Resumen
El proyecto consiste en la implementación de un pipeline CI/CD mediante GitHub Actions para automatizar la validación, construcción, pruebas y despliegue de una API de tareas desarrollada en Python con Flask. Los cambios se integran mediante Pull Requests y pasan por controles de calidad antes de generar una imagen Docker publicada en GHCR. Posteriormente, la imagen se despliega en staging y producción, donde se valida su funcionamiento mediante health checks y smoke tests. El despliegue en producción requiere aprobación manual.
## 2. Flujo del pipeline
```mermaid
flowchart TD
    A["Cambio en una rama"] --> B["Pull Request hacia main"]
    B --> C["CI: dependencias, build, lint y pruebas"]
    C --> D{"Quality gates exitosos?"}
    D -- No --> E["Detener integración y corregir"]
    E --> A
    D -- Si --> F["Merge a main"]
    F --> G["CI: validaciones y pruebas"]
    G --> H{"CI exitoso?"}
    H -- No --> I["Detener pipeline"]
    H -- Si --> J["Construir imagen Docker"]
    J --> K["Publicar imagen en GHCR con SHA"]
    K --> L["Desplegar en staging"]
    L --> M["Health check y smoke test"]
    M --> N{"Validación exitosa?"}
    N -- No --> O["Detener despliegue y revisar logs"]
    N -- Si --> P{"Aprobación manual"}
    P -- Rechazada --> Q["No desplegar en producción"]
    P -- Aprobada --> R["Desplegar en producción"]
    R --> S["Health check y smoke test"]
    S --> T{"Validación exitosa?"}
    T -- Si --> U["Despliegue exitoso"]
    T -- No --> V["Revisar logs y diagnosticar"]
    W["Rollback manual en staging"] --> X["Desplegar imagen de un SHA anterior"]
    X --> Y["Health check y smoke test"]
```
El pipeline también permite ejecuciones manuales mediante workflow_dispatch. Los jobs de empaquetado y despliegue no se ejecutan durante un Pull Request. El rollback corresponde a un workflow independiente de ejecución manual.
## 3. Etapas y decisiones
| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
|---|---|---|---|
| CI - Instalación | Instala las dependencias de Python. | Push a main, Pull Request o ejecución manual. | Se utilizan archivos de dependencias con versiones fijas para evitar instalaciones inconsistentes. |
| CI - Build | Compila el código y comprueba que la aplicación pueda inicializarse. | Instalación exitosa de dependencias. | Se automatiza la validación en lugar de realizarla manualmente. |
| CI - Lint | Analiza la calidad del código mediante Ruff. | Build exitoso. | Se utiliza un control automatizado en lugar de depender únicamente de revisiones manuales. |
| CI - Pruebas | Ejecuta pytest, genera el reporte JUnit y exige una cobertura mínima del 80%. | Lint exitoso. | Se establecen quality gates para detener cambios que no cumplan los requisitos. |
| Empaquetado | Construye y publica la imagen Docker en GHCR. | CI exitoso, excepto durante Pull Requests. | Se etiqueta la imagen con el SHA del commit en lugar de utilizar únicamente latest. |
| Staging | Despliega la imagen y ejecuta health checks y smoke tests. | Empaquetado exitoso. | Se valida la imagen en un ambiente controlado antes de producción. |
| Producción | Despliega la misma imagen validada en staging. | Empaquetado y staging exitosos, con aprobación manual. | Se mantiene un punto de aprobación para evitar despliegues sin autorización. |
| Rollback | Permite recuperar una versión anterior en staging. | Ejecución manual. | Se reutiliza una imagen versionada en lugar de reconstruir código anterior. |
### Dependencias utilizadas
- Python 3.12
- Flask 3.1.3
- Gunicorn 26.2.0
- pytest 9.1.1
- pytest-cov 7.1.0
- Ruff 0.17.2
### Cambio funcional del proyecto final
Se incorporó el endpoint PATCH /tareas/{id}/completar, que permite marcar una tarea existente como completada.
La funcionalidad valida el token de autorización cuando está configurado y devuelve los siguientes códigos HTTP:
- 200: tarea completada correctamente.
- 401: solicitud no autorizada.
- 404: tarea no encontrada.
El cambio se desarrolló en la rama proyecto-final-completar-tarea y se integró mediante el Pull Request #29.
Se agregaron cinco pruebas automatizadas, alcanzando un total de 27 pruebas exitosas y una cobertura local del 100%.
## 4. Configuración, variables y secretos
| Nombre | Tipo | Environment | Para qué sirve |
|---|---|---|---|
| APP_ENV | Variable | staging y produccion | Identifica el ambiente de ejecución de la aplicación. |
| API_TOKEN | Secreto | staging y produccion | Protege las operaciones de escritura de la API. |
| GITHUB_TOKEN | Token automático de GitHub | Jobs del workflow | Permite autenticarse en GHCR según los permisos asignados. |
| APP_VERSION | Argumento de construcción y variable de entorno | Imagen Docker | Identifica la versión mediante el SHA del commit. |
| VERSION_ESPERADA | Variable de ejecución | staging y produccion | Permite verificar que la versión desplegada coincide con el SHA esperado. |
### Permisos del GITHUB_TOKEN
| Job | Permisos | Justificación |
|---|---|---|
| CI | contents: read | Permite consultar el código del repositorio. |
| Empaquetar | contents: read, packages: write | Permite consultar el código y publicar imágenes en GHCR. |
| Staging | contents: read, packages: read | Permite descargar la imagen para su despliegue. |
| Producción | contents: read, packages: read | Permite descargar la imagen sin otorgar permisos de publicación. |
Se aplica el principio de mínimo privilegio, asignando únicamente los permisos necesarios para cada job. Los secretos se administran mediante GitHub Environments y no se almacenan directamente en el código fuente.
Antes de iniciar los contenedores, el pipeline comprueba que APP_ENV y API_TOKEN no estén vacíos.
## 5. Evidencia
| Evidencia | Enlace |
|---|---|
| Ejecución completa en verde con aprobación de producción | https://github.com/rzambrana98/api-tareas/actions/runs/48199630268 |
| Publicación de la imagen en GHCR con el tag del SHA | https://github.com/rzambrana98/api-tareas/actions/runs/48199630268/job/147948435966 |
| Ejecución con un fallo detenido por el pipeline | https://github.com/rzambrana98/api-tareas/actions/runs/47259349395 |
| Ejecución del rollback | https://github.com/rzambrana98/api-tareas/actions/runs/47262793084 |
| Pull Request del cambio funcional | https://github.com/rzambrana98/api-tareas/pull/29 |
| Validación CI del Pull Request | https://github.com/rzambrana98/api-tareas/actions/runs/48199470584 |
| Diagnóstico de fallos de CI | https://github.com/rzambrana98/api-tareas/blob/lab-ops/docs/diagnostico-ci.md |
| Diagnóstico mediante logs | https://github.com/rzambrana98/api-tareas/blob/lab-ops/docs/diagnostico-logs.md |
### Trazabilidad de la ejecución del cambio funcional
- Commit: 71996a5339942761ad2464323d59f2d719bddc7b
- Imagen: ghcr.io/rzambrana98/api-tareas:71996a5339942761ad2464323d59f2d719bddc7b
- Ejecución: 48199630268
- Resultado: exitoso.
- Aprobación de producción: confirmada.
- Pruebas automatizadas locales: 27 exitosas.
- Cobertura local: 100%.
- Cobertura mínima requerida: 80%.
### Artefactos generados
- reporte-pruebas
- logs-staging
- logs-produccion
- logs-rollback (generado en la ejecución independiente del rollback).
Los logs y resúmenes permiten relacionar el commit, la imagen Docker y la ejecución correspondiente del pipeline.
## 6. Fallos diagnosticados
### Caso 1: Dependencias de pruebas faltantes
Síntoma:
```text
/opt/hostedtoolcache/Python/3.12.16/x64/bin/python: No module named pytest
Process completed with exit code 1.
```
Causa: El pipeline instalaba requirements.txt en lugar de requirements-dev.txt, por lo que pytest no estaba disponible.
Corrección: Se modificó el workflow para instalar las dependencias de desarrollo desde requirements-dev.txt.
Control: Se mantienen las dependencias con versiones fijas y la ejecución obligatoria de las pruebas antes del empaquetado.
Evidencia: https://github.com/rzambrana98/api-tareas/pull/12
### Caso 2: Versión incorrecta de la aplicación
Síntoma identificado durante el laboratorio de diagnóstico:
```text
OK /health
OK /version -> {"ambiente":"staging","version":"dev"}
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e
```
Causa probable: La imagen se construyó sin transmitir correctamente el argumento APP_VERSION.
Corrección: Incorporar el SHA del commit mediante el argumento de construcción APP_VERSION.
Control: El smoke test compara la versión reportada por la API con el SHA esperado y detiene el pipeline si no coinciden.
### Caso 3: Ausencia del token de autorización
Síntoma identificado durante el laboratorio de diagnóstico:
```text
token_configurado=no
POST /tareas -> 201
```
Causa probable: El secreto API_TOKEN no estaba configurado o no fue transmitido al contenedor.
Corrección: Configurar el secreto por ambiente y transmitirlo al contenedor mediante variables de entorno.
Control: El pipeline verifica que API_TOKEN no esté vacío antes de desplegar la aplicación.
## 7. Mejoras pendientes
- Incorporar análisis de vulnerabilidades de dependencias e imágenes Docker para identificar componentes inseguros antes del despliegue.
- Implementar análisis de seguridad del código fuente mediante herramientas SAST.
- Incorporar almacenamiento persistente para evitar la pérdida de tareas cuando se reinicia el contenedor.
- Implementar despliegues en infraestructura permanente con HTTPS, monitoreo continuo y alertas.
- Ampliar las pruebas de integración y los smoke tests para validar las operaciones de escritura y sus controles de autorización.
- Implementar mecanismos de rollback para producción con aprobación y validación posterior.
Actualmente, staging y producción corresponden a ambientes controlados de laboratorio ejecutados en runners de GitHub Actions, no a servidores permanentes.
## 8. Uso de herramientas de IA
Se hace uso de IA como soporte en la elaboración, organización y redacción del presente reporte técnico.
