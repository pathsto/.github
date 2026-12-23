# Primeras tareas · First tasks

Tareas chicas y concretas para una primera contribución, repartidas entre los repos. Cada una dice dónde se hace, qué hay que hacer, cómo saber que está bien y qué etiqueta lleva. Cada una se carga como issue en su repo; si ya tiene issue, comentá ahí que la tomás.

Small, concrete tasks for a first contribution. Each one says which repository, what to do, how to know it is done and its label. The tasks are written in Spanish, like the material they come from; if you only read English, tasks 12, 14 and 15 (in the app) do not need Spanish.

Antes de cualquiera: la [guía para contribuir](../CONTRIBUTING.md) explica cómo clonar los repos uno al lado del otro y correr el validador. Las rutas son relativas a la raíz de cada repo.

| # | Repo | Tarea | Etiqueta |
|---|---|---|---|
| 1 | .github | Probar la guía para contribuir de punta a punta | `good first issue` |
| 2 | base | Enlace a Wikipedia en el idioma de la traducción (Programación, clase 1) | `good first issue`, `traducción` |
| 3 | ciberseguridad | Verificar las fuentes de la clase 4 (ley y ética) | `good first issue` |
| 4 | ciberseguridad | Verificar las fuentes de la clase 5 (autenticación) | `good first issue` |
| 5 | ciberseguridad | Traducir al inglés el README del laboratorio 05-autenticacion | `good first issue`, `traducción` |
| 6 | ciberseguridad | Verificar la traducción al inglés de la clase 7 (ataques web) | `traducción`, `help wanted` |
| 7 | ciberseguridad | Revisar el borrador de la clase 6 (redes y TLS) | `help wanted` |
| 8 | base | Revisar el borrador de la clase 5 de Programación (el robot) | `help wanted` |
| 9 | capsulas-pensamiento | Escribir la cápsula planeada 5.1, «Afirmación, evidencia y fuente» | `help wanted` |
| 10 | capsulas-pensamiento | Revisar la cápsula 3.4, «El falso dilema», contra sus fuentes | `good first issue` |
| 11 | capsulas-pensamiento | Verificar la traducción al inglés de la cápsula 2.5, «Dos trampas del «si… entonces»» | `good first issue`, `traducción` |
| 12 | app | Sumar una prueba de `tools/traer-carreras.mjs` con copias locales | `good first issue` |
| 13 | app | Revisar los textos en inglés de la interfaz | `good first issue`, `traducción` |
| 14 | app | Que «avisar un error» abra el formulario de error en el contenido | `help wanted` |
| 15 | app | Recorrer una unidad de cápsulas con teclado y lector de pantalla | `help wanted` |

---

### 1. Probar la guía para contribuir de punta a punta

- **Repo:** [pathsto/.github](https://github.com/pathsto/.github)
- **Qué hacer:** seguí la sección «Trabajar en tu máquina» de [CONTRIBUTING.md](../CONTRIBUTING.md) en una máquina donde nunca corriste Paths To: clonar los cuatro repos, `npm ci`, `npm run validar` y `npm run dev -w site`. Anotá cada paso donde te trabaste, qué te faltaba instalar y qué mensaje no se entendía. Proponé por pull request los arreglos a la guía.
- **Cómo saber que está bien:** el pull request cambia solo la guía, dice en qué sistema y con qué versión de Node probaste, y otra persona puede seguir la guía corregida sin preguntar nada.
- **Etiqueta:** `good first issue`

### 2. Enlace a Wikipedia en el idioma de la traducción (Programación, clase 1)

- **Repo:** [pathsto/base](https://github.com/pathsto/base)
- **Qué hacer:** el validador avisa que `tramos/programacion/clases/01-cuatro-pasos/apertura.en.md` enlaza el artículo «Acertijo del puente y la antorcha» de la Wikipedia en español desde un archivo en inglés. Compará ese artículo con el de la Wikipedia en inglés sobre el mismo acertijo. Si dice lo mismo en lo que la clase usa (la consigna y los tiempos), cambiá el enlace y la atribución por el artículo en inglés. Si no, dejá el enlace y explicá en el issue qué cambia.
- **Cómo saber que está bien:** `npm run validar -- ../base` ya no muestra ese aviso (o el issue explica por qué se queda), la atribución sigue diciendo autor, enlace, licencia y cambios, y el archivo en español no cambió.
- **Etiqueta:** `good first issue`, `traducción`

### 3. Verificar las fuentes de la clase 4 (ley y ética)

- **Repo:** [pathsto/ciberseguridad](https://github.com/pathsto/ciberseguridad)
- **Qué hacer:** en `tramos/intro-seguridad/recursos.json`, las fichas `penal-153-bis`, `ley-26388` y `limites-nist` tienen `"revisado": null`, y las cita la clase `04-ley-etica`. Para cada una: abrí el enlace, confirmá que el título, el autor, la licencia y el idioma de la ficha son los de la fuente, y buscá cada frase de la clase que se apoya en ella para confirmar que la fuente la dice. Si todo coincide, poné en `revisado` la fecha del día (`AAAA-MM-DD`). Si algo no coincide, no la marques: abrí un issue con «Error en el contenido».
- **Cómo saber que está bien:** el validador ya no avisa «todavía no lo revisó una persona» para esas fichas, y el pull request dice, para cada ficha, qué frase de la clase comprobaste y en qué parte de la fuente está.
- **Etiqueta:** `good first issue`

### 4. Verificar las fuentes de la clase 5 (autenticación)

- **Repo:** [pathsto/ciberseguridad](https://github.com/pathsto/ciberseguridad)
- **Qué hacer:** lo mismo que la tarea 3, con las fichas `identidad-nist`, `factores-owasp`, `recuperacion-owasp` y `gestor-eff` de `tramos/intro-seguridad/recursos.json`, que cita la clase `05-autenticacion`.
- **Cómo saber que está bien:** igual que la tarea 3.
- **Etiqueta:** `good first issue`

### 5. Traducir al inglés el README del laboratorio 05-autenticacion

- **Repo:** [pathsto/ciberseguridad](https://github.com/pathsto/ciberseguridad)
- **Qué hacer:** los laboratorios 01 a 04 tienen su `README.en.md`; el 05 no. Desde la app, `npm run traducir -- --plantilla ../ciberseguridad/tramos/intro-seguridad/labs/05-autenticacion/README.md > ../ciberseguridad/tramos/intro-seguridad/labs/05-autenticacion/README.en.md` arma el archivo con la huella del original. Traducí el texto con las reglas de «En dos idiomas» de [COMO-ARMAR-UNA-CLASE.md](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md#en-dos-idiomas): fiel, sin agregar nada, con los comandos, nombres de archivo y salidas sin traducir. Mirá `labs/04-ley-etica/README.en.md` como modelo. Los README de 06-redes-tls, 07-ataques-web y 08-phishing también faltan: cada uno puede ser un issue aparte con esta misma tarea.
- **Cómo saber que está bien:** el archivo empieza con `original:` y la huella que dio la plantilla, cada sección del español tiene la suya, los comandos son idénticos, y otra persona que lee los dos idiomas lo comparó párrafo por párrafo (nombrala en el pull request).
- **Etiqueta:** `good first issue`, `traducción`

### 6. Verificar la traducción al inglés de la clase 7 (ataques web)

- **Repo:** [pathsto/ciberseguridad](https://github.com/pathsto/ciberseguridad)
- **Qué hacer:** la clase `tramos/intro-seguridad/clases/07-ataques-web` está traducida, pero una traducción necesita que la verifique alguien que no la escribió. Compará cada `.en.md` y `.en.json` con su original, párrafo por párrafo: que no falte ni sobre nada, que los términos sean los del oficio, que las cifras, las fuentes y las respuestas correctas coincidan y que las opciones estén en el mismo orden. Corregí lo que encuentres; si el error está en el español, abrí un issue aparte.
- **Cómo saber que está bien:** el pull request (o el issue, si no hubo nada que cambiar) lista los archivos que comparaste y cada diferencia con cómo la resolviste, y `npm run traducir -- ../ciberseguridad` sigue mostrando la clase al día.
- **Etiqueta:** `traducción`, `help wanted`

### 7. Revisar el borrador de la clase 6 (redes y TLS)

- **Repo:** [pathsto/ciberseguridad](https://github.com/pathsto/ciberseguridad)
- **Qué hacer:** la clase `tramos/intro-seguridad/clases/06-redes-tls` está en `borrador`. Hacela entera en el sitio local (`npm run dev -w site`), incluido su laboratorio, como lo haría alguien que estudia, y después recorré la lista «Qué mira una persona» de [COMO-ARMAR-UNA-CLASE.md](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md#qué-mira-una-persona).
- **Cómo saber que está bien:** un issue con la lista copiada, cada casilla marcada o con lo que falta y dónde (archivo y párrafo), cuánto tardaste comparado con los `minutos` de la clase y qué te costó resolver sin ver la solución.
- **Etiqueta:** `help wanted`

### 8. Revisar el borrador de la clase 5 de Programación (el robot)

- **Repo:** [pathsto/base](https://github.com/pathsto/base)
- **Qué hacer:** lo mismo que la tarea 7, con `tramos/programacion/clases/05-robot`, que está en `borrador`. Esta clase sirve a varios caminos: fijate también que no dé por hecho que quien estudia sigue uno en particular (reglas de la base, en su [README](https://github.com/pathsto/base#reglas-de-la-base)).
- **Cómo saber que está bien:** igual que la tarea 7.
- **Etiqueta:** `help wanted`

### 9. Escribir la cápsula planeada 5.1, «Afirmación, evidencia y fuente»

- **Repo:** [pathsto/capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento)
- **Qué hacer:** la unidad 5, «Evidencia y fuentes», está planeada en `capsulas.json` y su bibliografía prevista es Caulfield, *Web Literacy for Student Fact-Checkers* (2017). Leé [COMO-ESCRIBIR-UNA-CAPSULA.md](https://github.com/pathsto/capsulas-pensamiento/blob/main/COMO-ESCRIBIR-UNA-CAPSULA.md), consultá el libro, confirmá su licencia y sumalo a `recursos.json`. Escribí la cápsula en `unidades/05-evidencia/01-afirmacion-evidencia-fuente/` (`capsula.json` y `texto.md`) y ponele `carpeta` en `capsulas.json`. La traducción al inglés puede ir en el mismo pull request o en otro.
- **Cómo saber que está bien:** `npm run validar -- ../capsulas-pensamiento` termina en `Contenido válido`; la cápsula tiene una sola idea con un ejemplo inventado que lo dice, una o dos preguntas con un caso nuevo y una de repaso distinta; cada afirmación está en la fuente citada, y el pull request dice en qué parte del libro.
- **Etiqueta:** `help wanted`

### 10. Revisar la cápsula 3.4, «El falso dilema», contra sus fuentes

- **Repo:** [pathsto/capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento)
- **Qué hacer:** la cápsula `unidades/03-falacias/04-falso-dilema` está en `borrador`. Leé `texto.md` y `capsula.json`, abrí cada fuente que cita en `recursos.json` y comprobá que dice lo que la cápsula afirma. Contestá las preguntas antes de leer la respuesta y fijate si la correcta se nota por la forma (el largo, la posición) y si las equivocadas son errores que alguien cometería.
- **Cómo saber que está bien:** un issue o un pull request que, por cada afirmación de la cápsula, dice en qué parte de qué fuente está, o que no la encontraste; y, por cada pregunta, si hace pensar o se contesta reconociendo el ejemplo.
- **Etiqueta:** `good first issue`

### 11. Verificar la traducción al inglés de la cápsula 2.5, «Dos trampas del «si… entonces»»

- **Repo:** [pathsto/capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento)
- **Qué hacer:** compará `unidades/02-inferencias/05-trampas-del-condicional/texto.en.md` y `capsula.en.json` con sus originales en español, frase por frase. Fijate en especial en los ejemplos con «si… entonces»: que la estructura lógica sea la misma en inglés y que la respuesta correcta siga siendo correcta.
- **Cómo saber que está bien:** el pull request (o el issue, si no hubo nada que cambiar) lista cada diferencia y cómo la resolviste, el validador sigue terminando en `Contenido válido` y `npm run traducir -- ../capsulas-pensamiento` muestra la cápsula al día.
- **Etiqueta:** `good first issue`, `traducción`

### 12. Sumar una prueba de `tools/traer-carreras.mjs` con copias locales

- **Repo:** [pathsto/app](https://github.com/pathsto/app)
- **Qué hacer:** `tools/traer-carreras.mjs` junta los caminos, bases y cursos de `caminos.json` para el build de Docker y el CI, y no tiene prueba. Escribí `tools/traer-carreras.test.mjs` que, sin red, use `CAMINOS_JSON` con un archivo de prueba que nombre el camino, la base y el curso de ejemplo (`tools/ejemplo`, `tools/ejemplo-base`, `tools/ejemplo-capsulas`), corra el script con `--local tools` hacia una carpeta temporal y compruebe que copia cada uno sin su `.git` y escribe las tres líneas `CAMINOS=`, `BASES=` y `CAPSULAS=`.
- **Cómo saber que está bien:** `node --test tools/traer-carreras.test.mjs` pasa sin conexión, `node --test tools/*.test.mjs` sigue pasando, y la prueba falla si se rompe la copia local (probalo cambiando el script a mano).
- **Etiqueta:** `good first issue`

### 13. Revisar los textos en inglés de la interfaz

- **Repo:** [pathsto/app](https://github.com/pathsto/app)
- **Qué hacer:** los textos del sitio que no son de ningún camino (portada, menús, botones, avisos) están en `site/src/textos/es.json` y `en.json`, y «Cómo funciona» en `site/src/textos/acerca/`. Leé el inglés al lado del español y corregí lo que no suene natural o no diga lo mismo, sin cambiar las claves. Mirá cómo queda en `/en/` con `npm run dev -w site`.
- **Cómo saber que está bien:** las claves de `en.json` son las mismas que antes, `node --test tools/*.test.mjs` pasa, y el pull request lista cada texto cambiado con el motivo.
- **Etiqueta:** `good first issue`, `traducción`

### 14. Que «avisar un error» abra el formulario de error en el contenido

- **Repo:** [pathsto/app](https://github.com/pathsto/app)
- **Qué hacer:** `linkError` en `site/src/lib/contenido.ts` arma un enlace a un issue en blanco con la página y el archivo en el cuerpo. La organización ahora tiene la plantilla «Error en el contenido» (`2-error-contenido.yml` en [pathsto/.github](https://github.com/pathsto/.github/tree/main/.github/ISSUE_TEMPLATE)), con los campos `pagina` y `que`. Cambiá el enlace para que abra esa plantilla con los campos ya cargados (`?template=2-error-contenido.yml&pagina=…`), y sumá una prueba de la función.
- **Cómo saber que está bien:** desde una clase del sitio local, «avisar un error» abre en GitHub el formulario con la página y el archivo ya escritos; hay una prueba nueva que pasa; y un repo sin `repo` en su config sigue sin enlace.
- **Etiqueta:** `help wanted`

### 15. Recorrer una unidad de cápsulas con teclado y lector de pantalla

- **Repo:** [pathsto/app](https://github.com/pathsto/app)
- **Qué hacer:** armá el sitio con el curso de ejemplo (`CAPSULAS=tools/ejemplo-capsulas npm run dev -w site`) o con `capsulas-pensamiento` y recorré una unidad entera solo con el teclado, y después con un lector de pantalla (NVDA, VoiceOver o TalkBack). Contestá las preguntas, abrí y cerrá el texto plegado, y probá también con «reducir movimiento» activado en el sistema. Anotá todo lo que no se pueda hacer, no se anuncie o pierda el foco.
- **Cómo saber que está bien:** un issue con el navegador, el lector y el sistema que usaste, y cada problema con la tarjeta donde pasa, qué esperabas y qué pasó. Si arreglás alguno, el pull request dice cómo lo comprobaste con el mismo lector.
- **Etiqueta:** `help wanted`
