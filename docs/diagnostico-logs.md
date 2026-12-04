# Laboratorio de prácticas operativas DevOps

> Al terminar, este archivo va al repositorio como `docs/diagnostico-logs.md` (guía de laboratorio del Tema 7, Parte 4).

> **Cómo completar esta plantilla**
>
> Cada texto que está entre los signos **menor que** y **mayor que** se reemplaza por lo que se pide,
> incluidos los dos signos. El resto queda como está.
>
> | Signo | Nombre |
> |:---:|---|
> | `<` | menor que |
> | `>` | mayor que |
>
> Ejemplo, con `mi-usuario` en lugar del usuario de GitHub:
>
> | En la plantilla | Ya completado |
> |---|---|
> | `https://github.com/<usuario>/api-tareas/tree/lab-ops` | `https://github.com/mi-usuario/api-tareas/tree/lab-ops` |
>
> En la vista previa, algunos de esos textos no se muestran, porque se leen como código HTML. En el editor
> siempre se ven.

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ops` | https://github.com/rzambrana98/api-tareas/tree/lab-ops |
| Ejecución completa en verde, con el resumen y el artefacto de logs | https://github.com/rzambrana98/api-tareas/actions/runs/47256414132 |
| Ejecución detenida por un quality gate | https://github.com/rzambrana98/api-tareas/actions/runs/47259349395 |

## 2. Diagnóstico con logs (casos 1 a 3)

### Caso 1

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
SMOKE FALLO: /health no responde
ModuleNotFoundError: No module named 'app'
[2026-11-01 20:02:55 +0000] [1] [ERROR] Reason: Worker failed to boot.
```

**Causa probable:** La imagen no conserva el paquete `app`, por lo que Gunicorn no puede importarlo y el proceso termina. El Dockerfile confirma que `COPY app/ .` copia los archivos directamente en el directorio de trabajo `/app`.

**Corrección:** Cambiar `COPY app/ .` por `COPY app/ ./app/` y reconstruir la imagen.

**Control:** Esperar el health check del contenedor en staging antes del smoke test. Si el contenedor termina o no alcanza el estado healthy, detener el despliegue y conservar los logs.

### Caso 2

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
OK /health
OK /version -> {"ambiente":"staging","version":"dev"}
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e
2026-11-01 20:04:27,646 INFO api_tareas Iniciando API de tareas version=dev ambiente=staging token_configurado=si
```

**Causa probable:** Probablemente se omitió el argumento de construcción `APP_VERSION` en el pipeline, por lo que la imagen utiliza el valor predeterminado `dev`. La API responde, pero no reporta el SHA esperado. Los logs no permiten confirmar el cambio exacto.

**Corrección:** Restaurar `--build-arg APP_VERSION="$GITHUB_SHA"` en la construcción de la imagen y comprobar que el Dockerfile conserve `ARG APP_VERSION=dev` y `ENV APP_VERSION=${APP_VERSION}`.

**Control:** Comparar la versión devuelta por `/version` con el SHA esperado en el smoke test de staging y bloquear producción si no coincide.

### Caso 3

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
OK /health
OK /version -> {"ambiente":"produccion","version":"3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e"}
OK la version desplegada es 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e
OK /tareas
Smoke test superado
2026-11-01 20:04:35,502 INFO api_tareas Iniciando API de tareas version=3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e ambiente=produccion token_configurado=no
2026-11-01 20:04:41,010 INFO api_tareas POST /tareas -> 201
```

**Causa probable:** La API inició en producción sin token configurado y aceptó una creación de tarea (HTTP 201). Probablemente falta el secreto `API_TOKEN` o no se transmitió al contenedor; los logs no permiten distinguir ambas posibilidades ni identificar al autor de la petición.

**Corrección:** Verificar que el secreto `API_TOKEN` esté configurado en el ambiente de producción y se transmita al contenedor mediante `-e API_TOKEN`. Como mejora, impedir el arranque en producción si falta el token.

**Control:** Validar que el secreto no esté vacío antes de iniciar el contenedor y añadir al smoke test una petición POST con datos válidos sin token, que debe devolver HTTP 401. Ejecutar esta validación en staging y también en producción para comprobar su configuración específica.

## 3. Uso de IA

Se utilizó ChatGPT para interpretar los logs, orientar la ejecución de la prueba de Ruff y redactar el diagnóstico a partir de las evidencias del laboratorio.
