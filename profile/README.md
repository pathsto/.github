# Paths To

**Open, free learning paths made of public repositories.** · [Español más abajo](#paths-to-en-español)

## What it is

Paths To is a set of learning paths you can study on your own, for free, without an account. Each path lives in its own public GitHub repository, and the site at [pathsto.org](https://pathsto.org) reads those repositories and shows them one step at a time.

A path is built like this: **path → stage → class → step**. A path (for example, cybersecurity) is a sequence of stages, with prerequisites between them. A stage (for example, critical thinking) is a sequence of classes. A class is a sequence of steps, one screen each: a question to think about before reading, short readings with checks after each block, a hands-on exercise, a planted error to find, a self-assessment and a final deliverable. Stages that serve several paths, such as programming or logic, live in a shared repository, and your progress in them counts in every path that uses them.

There are also courses in capsules: one idea a day, two or three minutes to read, one or two questions to answer from memory, and a review question that comes back after a day, three days, a week and three weeks.

## Why it exists

Good study material already exists, scattered and under open licenses. What is missing is a clear order, practice that makes you think, and a way to know whether you actually learned. Paths To puts that together:

- **It is measured by whether people really learn.** Every class asks you to recall before you reread, spaces reviews over time and gives immediate feedback with an explanation. Reading is not the goal; being able to do it on your own is.
- **Built from existing, cited material.** Classes adapt or link sources that exist and can be checked, with author, link and license. Nothing is made up: no data, figures or quotes without a source.
- **No AI inside the site.** The site does not generate, translate, grade or answer anything with a model. Whoever studies may use their own assistant when an activity allows it, and every activity can be done without paying or creating an account.
- **Everything in Spanish and English.** Every class is written and reviewed by people in both languages. Other languages are welcome.
- **Open.** Content is CC BY-SA 4.0 and the app is MIT. Anyone can propose a class, a fix or a translation by pull request.

## Repositories

| Repository | What it holds |
|---|---|
| [app](https://github.com/pathsto/app) | The site (Astro), the API (Hono), the JSON schemas and the validator that every content repository must pass. |
| [ciberseguridad](https://github.com/pathsto/ciberseguridad) | The path *Cybersecurity for a world of agents*: its plan, stages, classes, labs and challenges. |
| [base](https://github.com/pathsto/base) | Shared stages used by several paths: critical thinking, programming, logic and writing. |
| [capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento) | *Critical thinking in capsules*: a pilot course, one idea a day with spaced review. |
| [.github](https://github.com/pathsto/.github) | This profile, the contribution guide, the code of conduct and the issue templates shared by every repository. |

## How to help

You do not need to be a programmer. Pick whatever fits you:

- **Write or review a class.** Write a planned class or capsule from open sources, or review a draft with the reviewer checklist. Guides: [how to build a class](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md), [how to write a capsule](https://github.com/pathsto/capsulas-pensamiento/blob/main/COMO-ESCRIBIR-UNA-CAPSULA.md).
- **Translate.** Translate a class from Spanish into English, or check an existing translation paragraph by paragraph. Other languages are welcome too.
- **Check sources.** Open a cited source, confirm that it says what the class attributes to it and that its license allows the use, and record the date you checked it.
- **Improve the app.** Tests, accessibility, performance and bugs in the site or the API.
- **Propose a new path.** Adding a path means adding a repository: if it follows the format and passes the validator, the site shows it with a single line in the app's configuration.

Start with the [contribution guide](https://github.com/pathsto/.github/blob/main/CONTRIBUTING.md) and the [first tasks list](https://github.com/pathsto/.github/blob/main/docs/primeras-tareas.md), or look for issues labeled [`good first issue`](https://github.com/search?q=org%3Apathsto+label%3A%22good+first+issue%22+state%3Aopen&type=issues). Everyone taking part follows the [code of conduct](https://github.com/pathsto/.github/blob/main/CODE_OF_CONDUCT.md).

---

# Paths To en español

**Caminos de aprendizaje abiertos y gratuitos, hechos de repos públicos.**

## Qué es

Paths To es un conjunto de caminos para estudiar por tu cuenta, gratis y sin crear una cuenta. Cada camino vive en su propio repo público de GitHub, y el sitio, en [pathsto.org](https://pathsto.org), lee esos repos y los muestra de a un paso.

Un camino se arma así: **camino → tramo → clase → paso**. Un camino (por ejemplo, ciberseguridad) es una sucesión de tramos, con correlativas entre ellos. Un tramo (por ejemplo, pensamiento crítico) es una sucesión de clases. Una clase es una sucesión de pasos, uno por pantalla: una pregunta para pensar antes de leer, lecturas cortas con un chequeo después de cada bloque, una práctica a mano, un error plantado para encontrar, una autoevaluación y una entrega. Los tramos que sirven para varios caminos, como programación o lógica, viven en un repo común, y lo que avanzás en ellos cuenta en todos los caminos que los usan.

También hay cursos en cápsulas: una idea por día, que se lee en dos o tres minutos, una o dos preguntas para contestar de memoria y una pregunta de repaso que vuelve al día, a los tres días, a la semana y a las tres semanas.

## Por qué existe

El buen material para estudiar ya existe, disperso y con licencias abiertas. Lo que falta es un orden claro, práctica que haga pensar y una forma de saber si aprendiste de verdad. Paths To junta eso:

- **Se mide por si la gente aprende de verdad.** Cada clase te pide recordar antes de releer, espacia los repasos en el tiempo y te devuelve enseguida si estabas bien y por qué. Leer no es la meta; poder hacerlo solo, sí.
- **Hecho con material que existe y se cita.** Las clases adaptan o enlazan fuentes que existen y se pueden consultar, con autor, enlace y licencia. No se inventa nada: ni datos, ni cifras, ni citas sin fuente.
- **Sin IA dentro del sitio.** El sitio no genera, traduce, corrige ni responde nada con un modelo. Quien estudia puede usar su propio asistente cuando la actividad lo permite, y toda actividad se puede hacer sin pagar ni crear cuentas.
- **Todo en español y en inglés.** Cada clase la escriben y la revisan personas, en los dos idiomas. Otros idiomas son bienvenidos.
- **Abierto.** El contenido es CC BY-SA 4.0 y la app, MIT. Cualquiera puede proponer una clase, una corrección o una traducción por pull request.

## Los repos

| Repo | Qué tiene |
|---|---|
| [app](https://github.com/pathsto/app) | El sitio (Astro), la API (Hono), los esquemas JSON y el validador que tiene que pasar cada repo de contenido. |
| [ciberseguridad](https://github.com/pathsto/ciberseguridad) | El camino *Ciberseguridad para un mundo de agentes*: su plan, tramos, clases, laboratorios y desafíos. |
| [base](https://github.com/pathsto/base) | Los tramos comunes a varios caminos: pensamiento crítico, programación, lógica y escritura. |
| [capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento) | *Pensamiento crítico en cápsulas*: un curso piloto, una idea por día con repaso espaciado. |
| [.github](https://github.com/pathsto/.github) | Este perfil, la guía para contribuir, el código de conducta y las plantillas de issues que comparten todos los repos. |

## Cómo ayudar

No hace falta programar. Elegí lo que te quede mejor:

- **Escribir o revisar una clase.** Escribí una clase o una cápsula planeada a partir de fuentes abiertas, o revisá un borrador con la lista de quien revisa. Guías: [cómo armar una clase](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md), [cómo escribir una cápsula](https://github.com/pathsto/capsulas-pensamiento/blob/main/COMO-ESCRIBIR-UNA-CAPSULA.md).
- **Traducir.** Traducí una clase del español al inglés, o verificá una traducción que ya existe, párrafo por párrafo. Otros idiomas también suman.
- **Verificar fuentes.** Abrí una fuente citada, confirmá que dice lo que la clase le atribuye y que su licencia permite usarla, y anotá la fecha en que la revisaste.
- **Mejorar la app.** Pruebas, accesibilidad, rendimiento y errores del sitio o de la API.
- **Proponer un camino nuevo.** Sumar un camino es sumar un repo: si sigue el formato y pasa el validador, el sitio lo muestra con una línea en la configuración de la app.

Empezá por la [guía para contribuir](https://github.com/pathsto/.github/blob/main/CONTRIBUTING.md#español) y la [lista de primeras tareas](https://github.com/pathsto/.github/blob/main/docs/primeras-tareas.md), o buscá issues con la etiqueta [`good first issue`](https://github.com/search?q=org%3Apathsto+label%3A%22good+first+issue%22+state%3Aopen&type=issues). Todas las personas que participan siguen el [código de conducta](https://github.com/pathsto/.github/blob/main/CODE_OF_CONDUCT.md#código-de-conducta-convenido-para-contribuyentes).
