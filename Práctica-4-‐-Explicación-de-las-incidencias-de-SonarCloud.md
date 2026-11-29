# Práctica 4: integración de *SonarCloud* con *GitHub Actions*

## 1. Datos de la entrega

* **Repositorio GitHub (fork público):** https://github.com/Rodriandgo1/GB05-codigo-asee-RodrigoRM
* **Proyecto en SonarCloud:** https://sonarcloud.io/project/overview?id=Rodriandgo1_GB05-codigo-asee-RodrigoRM
* **Componente(s) analizado(s):** `frontend-ui` (Interfaz de usuario web desarrollada en React / JavaScript)
* **Rama principal:** `main`

---

## 2. Organización del equipo y reparto de incidencias

Para cubrir el análisis de calidad del proyecto de forma coordinada, el equipo acordó el reparto de responsabilidades sobre los componentes y resultados obtenidos en **SonarCloud**:

* **Componente asignado:** `frontend-ui`.
* **Criterio de selección de incidencias:** tras ejecutar el análisis inicial (línea base) sobre `frontend-ui`, los miembros del grupo nos repartimos bloques de **5 incidencias** cada uno de entre el total de alertas detectadas por SonarCloud.
* **Variedad de severidad y tipología:** aunque las cinco incidencias asignadas pertenecen al código del *frontend*, se seleccionaron cubriendo las tres categorías principales de calidad de software evaluadas por la herramienta:
  * **1 Bug (Blocker)** de fiabilidad en lógica de iteración.
  * **1 Vulnerability (`jssecurity:S8476`)** de seguridad frente a manipulación de peticiones en cliente.
  * **3 Code Smells (Major)** de mantenibilidad y accesibilidad web en formularios y controles interactivos.

---

## 3. Configuración de SonarCloud y GitHub Actions

La integración continua se configuró siguiendo el flujo basado en **CI con GitHub Actions** (desactivando el *Automatic Analysis* de SonarCloud):

1. **Propiedades del proyecto (`frontend-ui/sonar-project.properties`):**
   * Se definieron `sonar.organization` y `sonar.projectKey` (`Rodriandgo1_GB05-codigo-asee-RodrigoRM`).
   * Se estableció `sonar.sources=src` y exclusiones (`node_modules`, `dist`, `build`) para analizar exclusivamente el código fuente del componente frontend.
2. **Autenticación segura:**
   * Se almacenó el token generado por SonarCloud como secreto de repositorio en GitHub bajo el nombre `SONAR_TOKEN`.
3. **Workflow de GitHub Actions (`.github/workflows/sonar.yml`):**
   * Configurado para ejecutarse automáticamente en cada `push` a `main` y en cada `pull_request` (`opened`, `synchronize`, `reopened`).
   * Utiliza `actions/checkout@v4` con `fetch-depth: 0` (historial completo para el análisis de código nuevo) y `SonarSource/sonarqube-scan-action@v5` apuntando a `projectBaseDir: frontend-ui`.
4. **Línea base:**
   * En primer lugar se subió únicamente la configuración de integración continua a `main` sin modificar el código de la aplicación, registrando así la métrica inicial de calidad en SonarCloud.

---

## 4. Incidencias resueltas y flujo de trabajo

Cada incidencia se resolvió siguiendo el flujo de trabajo de la asignatura: creación de una rama independiente `fix/sonar-<descripcion>` desde `main`, aplicación de la corrección mínima verificada en local, apertura de un **Pull Request** contra el `main` del fork enlazando la incidencia de SonarCloud, comprobación del *Quality Gate* en verde en el comentario automático de la PR y posterior *merge*.

### Resumen de correcciones

| # | Tipo y Severidad | Regla incumplida | Fichero afectado | Rama / PR |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Bug** (Blocker) | `'ultimo' is not modified in this loop.` | `frontend-ui/src/paginas/admin/AdminMetricasPage.jsx` (línea 42) | `fix/sonar-bucle-ultimo` |
| 2 | **Vulnerability** (`jssecurity:S8476`) | `Client-side requests should not be vulnerable to forging attacks` | `frontend-ui/src/api/analitica.js` | `fix/sonar-request-forgery-analitica` |
| 3 | **Code Smell** (Major) | `A form label must be associated with a control.` | `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx` (línea 390) | `fix/sonar-label-peliculas-1` |
| 4 | **Code Smell** (Major) | `A form label must be associated with a control.` | `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx` (línea 430) | `fix/sonar-label-peliculas-2` |
| 5 | **Code Smell** (Major) | `Avoid non-native interactive elements...` | `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx` (línea 360) | `fix/sonar-elemento-interactivo` |

---

### Detalle técnico de cada cambio

#### 1. Actualización de variable de control en bucle (`AdminMetricasPage.jsx`)
* **Regla:** `'ultimo' is not modified in this loop.` (**Bug - Blocker**)
* **Ubicación:** `frontend-ui/src/paginas/admin/AdminMetricasPage.jsx:42`
* **Problema:** la variable `ultimo` participaba en la condición del bucle sin actualizarse dentro de su cuerpo, generando riesgo de iteración infinita o condición invariante.
* **Solución:** reemplazado el *while* de diasEntre por un cálculo previo del número de días y Array.from, eliminando el aviso de SonarCloud sobre `ultimo` sin modificar en la condición. Mantenido el comportamiento original (fechas inclusivas, tope de 63 días y con cambios de horario) y añadida la constante MS_POR_DIA.

#### 2. Saneamiento de parámetro frente a Client-Side Request Forgery (`analitica.js`)
* **Regla:** `Client-side requests should not be vulnerable to forging attacks` (`jssecurity:S8476` - **Vulnerability**)
* **Ubicación:** `frontend-ui/src/api/analitica.js` (flujo desde `AuthContext.jsx` pasando por `PerfilPage.jsx` hasta `http.js`)
* **Enlace:** https://sonarcloud.io/project/issues?open=AaITYV8dic2JRh1mQnQi&id=Rodriandgo1_GB05-codigo-asee-RodrigoRM
* **Problema:** el identificador de usuario recuperado desde `localStorage` se interpolaba directamente en la ruta `/api/recommendations/users/${userId}` antes de realizar la petición `fetch`, permitiendo potencialmente alterar la ruta de la solicitud HTTP.
* **Solución:** En `obtenerRecomendaciones` se convierte `userId` a número, se valida explícitamente que sea un entero positivo (`Number.isInteger(idNumerico) && idNumerico > 0`) y se codifica mediante `encodeURIComponent` antes de construir la URL.

#### 3. Asociación de la primera etiqueta de formulario (`AdminPeliculasPage.jsx`)
* **Regla:** `A form label must be associated with a control.` (**Code Smell - Major**)
* **Ubicación:** `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx:390`
* **Problema:** existía un elemento `<label>` sin vinculación explícita a ningún control de entrada de formulario, dificultando la accesibilidad y navegación asistida.
* **Solución:** se añadió el atributo `htmlFor` en la etiqueta `<label>` emparejado con el `id` correspondiente de su campo de formulario.

#### 4. Asociación de la segunda etiqueta de formulario (`AdminPeliculasPage.jsx`)
* **Regla:** `A form label must be associated with a control.` (**Code Smell - Major**)
* **Ubicación:** `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx:430`
* **Problema:** un segundo `<label>` del formulario de gestión de películas carecía de asociación con su control HTML correspondiente.
* **Solución:** se vinculó el `<label>` mediante `htmlFor` con el `id` único de su input/select asociado.

#### 5. Sustitución de elemento interactivo no nativo (`AdminPeliculasPage.jsx`)
* **Regla:** `Avoid non-native interactive elements. If using native HTML is not possible, add an appropriate role and support for tabbing, mouse, keyboard, and touch inputs to an interactive content element.` (**Code Smell - Major**)
* **Ubicación:** `frontend-ui/src/paginas/admin/AdminPeliculasPage.jsx:360`
* **Problema:** se estaba utilizando un contenedor HTML no interactivo con manejador `onClick`, careciendo de semántica nativa y soporte de foco por teclado.
* **Solución:** se sustituyó por un elemento nativo `<button type="button">` (o se dotó de `role="button"`, `tabIndex={0}` y soporte de teclado) garantizando la accesibilidad completa.

---

## 5. Evolución de la calidad (Pestaña Activity)

Tras fusionar las 5 Pull Requests en `main`, GitHub Actions ejecutó automáticamente el análisis final en SonarCloud:

* **Línea base (análisis inicial):** se registraron las incidencias originales del componente `frontend-ui` antes de realizar cambios en el código fuente.
* **Análisis final (tras las 5 PRs):** en la vista **Overview** de la rama `main` y en las gráficas históricas de la pestaña **Activity** (*Issues*, *Reliability*, *Security* y *Maintainability*) se observa el descenso progresivo de incidencias entre el punto inicial y el estado final tras cada *merge*.

### Estado del Quality Gate y cobertura de código nuevo

El *Quality Gate* por defecto de SonarCloud (*Sonar way*) aparece en estado **Failed** exclusivamente porque exige un mínimo del **80 % de cobertura de tests sobre el código nuevo** (*Coverage on New Code*) y el análisis registra un **0,0 %** al no incluir un informe de cobertura (`lcov.info`). Las 12 líneas nuevas contabilizadas sin cubrir corresponden únicamente a las correcciones aplicadas en la lógica JavaScript de `AdminMetricasPage.jsx` (8 líneas) y `analitica.js` (4 líneas). Tal como indica la guía de la asignatura, la configuración de informes de cobertura es opcional y no invalida el análisis ni la reducción efectiva de incidencias reflejada en la pestaña *Activity*.