# IS2 Kata 7 — DevOps con GitHub Actions (CI/CD y Releases)

### Objetivo

El objetivo de esta kata es automatizar la integración continua y la entrega continua (**CI/CD**) de un proyecto Maven multimódulo (`fibonacci-service` y `fibonacci-client`) utilizando **GitHub Actions**. A través de un flujo de trabajo definido en `.github/workflows/tests-and-release.yaml`, se automatiza la ejecución de pruebas, el empaquetado de los artefactos `.jar` y la publicación de **Releases** en GitHub al lanzar un nuevo tag de versión.

---

### Cómo compilar, probar y lanzar una Release

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/TextBox75/kata7.git
   cd kata7
   ```

2. **Ejecutar tests y empaquetar en local:**

   ```bash
   mvn test
   mvn package -DskipTests
   ```

   Esto generará los archivos `fibonacci-*.jar` dentro de `applications/*/target/`.

3. **Lanzar una Release automática con Git:** El workflow está configurado para publicar una release automáticamente cuando se sube un tag nuevo que empiece por `v` (por ejemplo, `v1.0.0`):

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

   Una vez subido, GitHub Actions ejecutará los tests, empaquetará los módulos y creará la Release con los `.jar` adjuntos y las notas generadas automáticamente.

---

### Flujo de trabajo en GitHub Actions

El archivo `.github/workflows/tests-and-release.yaml` define dos *jobs* secuenciales sobre `ubuntu-latest`:

| Job | Disparador / Condición | Permisos | Acciones principales |
| :--- | :--- | :--- | :--- |
| **`test`** | `push` a `master` o tags `v*`, `pull_request` a `master`, o ejecución manual (`workflow_dispatch`) | `contents: read` | Descarga el repositorio, configura **Java 25 (Temurin)**, ejecuta `mvn test`, genera los JAR con `mvn package -DskipTests` y sube los artefactos (`distribution`). |
| **`release`** | Solo al crear un tag nuevo (`refs/tags/` y `github.event.created == true`), tras pasar `test` (`needs: test`) | `contents: write` | Descarga el artefacto `distribution` y publica la Release mediante `gh release create` adjuntando `applications/*/target/fibonacci-*.jar`. |

---

### Estructura del proyecto y tecnologías

* **JDK 25 o superior** (Temurin en GitHub Actions).
* **Maven** (`pom.xml` raíz multimódulo).
* **Javalin** y **Gson** (en el servicio web) y `java.net.http.HttpClient` (en el cliente).
* **GitHub CLI (`gh`)**: utilizada dentro del runner para crear la Release de forma automática.

**Estructura principal:**

* `.github/workflows/tests-and-release.yaml`: definición del pipeline de CI/CD.
* `pom.xml`: configuración padre de Maven (`es.ulpgc.katas:kata7:1.0`).
* `applications/fibonacci-service/`: servicio web en Javalin con endpoints `/` (secuencia de Fibonacci) y `/health` (registro en Consul).
* `applications/fibonacci-client/`: cliente HTTP que consume el servicio a través del balanceador (`http://localhost:8080/api/v1/fibonacci/`).

---

### Variaciones y ajustes al `.yaml`

Para cumplir con la dinámica de repetición y práctica de la kata, se han realizado ajustes sobre el workflow original:

* **Disparadores adicionales:** se añadieron `pull_request` (hacia `master`) y `workflow_dispatch` (ejecución manual desde la pestaña *Actions*) para validar cambios antes de fusionarlos y poder lanzar el pipeline bajo demanda.
* **Publicación por tags:** control de versión mediante etiquetas semánticas (`v1.0.0`, etc.) asegurando que el job `release` solo se dispare cuando el tag es nuevo y los tests han pasado correctamente.

### Verificación

En la pestaña de actions se puede observar las diferentes ejecuciones de la máquina virtual. También se puede observar en los tags y releases del repositorio los ejecutables generados por los actions.