# Contributing to Paths To

[English](#english) · [Español](#español)

This guide applies to every repository in the [pathsto](https://github.com/pathsto) organization. A repository can add its own `CONTRIBUTING.md` with what is specific to it; when it does, read both.

---

## English

Thank you for wanting to help. Paths To is a set of open, free learning paths built from public repositories, and it grows one class, one fix and one translation at a time. You do not need permission to start: pick something, do it following these rules and propose it by pull request.

### Ways to help

| You want to… | Where | Start with |
|---|---|---|
| Write or review a class of a path | The path's repository, e.g. [ciberseguridad](https://github.com/pathsto/ciberseguridad); shared stages in [base](https://github.com/pathsto/base) | [How to build a class](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md) and [How to build a challenge](https://github.com/pathsto/ciberseguridad/blob/main/DESAFIOS.md) |
| Write or review a capsule | [capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento) | [How to write a capsule](https://github.com/pathsto/capsulas-pensamiento/blob/main/COMO-ESCRIBIR-UNA-CAPSULA.md) |
| Translate, or check a translation | The repository of the material | [Languages](https://github.com/pathsto/app/blob/main/docs/idiomas.md) and the section «En dos idiomas» of the class guide |
| Check sources | The repository of the material | [Where material comes from](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md#4-de-dónde-sale-el-material) |
| Fix a bug or improve the site or the API | [app](https://github.com/pathsto/app) | The app's [README](https://github.com/pathsto/app#desarrollo) and its `docs/` folder |
| Propose a new path | An issue in [app](https://github.com/pathsto/app/issues/new/choose), then a repository of its own | [Adding a path](https://github.com/pathsto/app#sumar-un-camino) and [the format](https://github.com/pathsto/app/blob/main/docs/formato.md) |

The guides are written in Spanish, the language the material starts from. If you only read English, open an issue and ask in English.

If you do not know where to start, the [first tasks list](https://github.com/pathsto/.github/blob/main/docs/primeras-tareas.md) has small, concrete tasks, and the issues labeled `good first issue` are meant for newcomers.

### Before you start

1. **Look for an issue**, or open one with the matching template: site bug, content error, class or path proposal, translation. For a typo or a broken link you can go straight to the pull request.
2. **Say you are taking it** with a comment on the issue, so two people do not do the same work. If you stop, say so too: someone else can pick it up.
3. **Keep it small.** One class, one capsule, one translation or one fix per pull request is easier to review and gets in sooner.

### Working locally

You need Git and Node 22.23.4 or newer. Docker is only needed to run labs that have a `Dockerfile`.

The app finds each content repository in the folder next to it, so clone them side by side (use your fork for the one you are changing):

```sh
mkdir pathsto && cd pathsto
git clone https://github.com/pathsto/app
git clone https://github.com/pathsto/base
git clone https://github.com/pathsto/ciberseguridad
git clone https://github.com/pathsto/capsulas-pensamiento
cd app && npm ci
npm run validar                        # every path, base and course in caminos.json
npm run validar -- ../capsulas-pensamiento   # a single repository
npm run traducir -- ../base            # what is missing or outdated in each language, with the fingerprint to record
npm run dev -w site                    # the site at http://localhost:4321, progress kept in the browser
```

The validator must end with `Contenido válido`. Warnings (`aviso`) do not stop it: they mark what still needs a person. For the app, also run its tests: `node --test tools/*.test.mjs` (the app's [README](https://github.com/pathsto/app#desarrollo) explains the API tests, which need Postgres).

### The pull request

- `main` is protected in every repository: every change goes in through a pull request that a maintainer reviews. Work on a branch of your fork.
- Say **what** it is (which class, capsule, file or bug) and **how you checked it**: the validator output, the sources you checked against, the browser you tried.
- For a translation, say which version of the original you started from and who reviewed it. The person who checks a translation cannot be the one who wrote it.
- GitHub Actions runs the repository's checks on each pull request. If something fails and you do not know why, ask in the pull request.

### Content rules

These hold in every repository. The guides explain each one in detail.

- **Built from existing, cited material.** Every verifiable fact (a date, a figure, an incident, a formal definition, an article of a law) has a source that exists and can be consulted, with author, link and license. If you cannot find the source, take the fact out. Nothing is made up: no data, figures, studies or quotes.
- **Respect licenses.** Public domain, CC BY and CC BY-SA can be adapted with attribution; material with NC, ND or no open license is only linked. Attribution goes at the end of each section that uses it: author, link, license and what changed.
- **Fictional cases say they are fictional**, where they appear, and do not use real people.
- **Spanish and English.** Spanish is the starting language; English is translated from it, faithfully, with the same sources. Each translation sits next to its original and records which version it comes from.
- **No AI inside the site.** The site and the server do not use models, agents or paid APIs. Whoever studies may use their own assistant when an activity allows it, and every activity can be done in full without paying or creating an account.
- **Practice comes first, by hand.** Classes ask for recall before rereading, spaced review and immediate feedback that explains. A class is judged by whether people learn from it.
- **Do not change published ids** of a path, stage, class, step, course, unit or capsule: people's progress is stored under them. When you change a class or a capsule, bump its `version`.
- **You answer for what you propose**, whatever tools you used: every fact checked against its source, every translation read in full by you.

### Labels

| Label | Meaning |
|---|---|
| `good first issue` | Small and well defined, for a first contribution. |
| `help wanted` | Needs someone with time or a specific skill. |
| `traducción` | Translating or checking a translation. |

### License

Content is published under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and the app's code under MIT, as stated in each repository's `LICENSE`. External resources keep their own license. By proposing a contribution you agree to publish it under the license of that repository.

### Conduct and security

Everyone taking part follows the [code of conduct](https://github.com/pathsto/.github/blob/main/CODE_OF_CONDUCT.md). To report a vulnerability, do not open a public issue: follow the [security policy](https://github.com/pathsto/.github/blob/main/SECURITY.md).

---

## Español

Gracias por querer ayudar. Paths To es un conjunto de caminos de aprendizaje abiertos y gratuitos hechos de repos públicos, y crece de a una clase, una corrección y una traducción por vez. No hace falta pedir permiso para empezar: elegí algo, hacelo siguiendo estas reglas y proponelo por pull request.

### Cómo ayudar

| Querés… | Dónde | Empezá por |
|---|---|---|
| Escribir o revisar una clase de un camino | El repo del camino, por ejemplo [ciberseguridad](https://github.com/pathsto/ciberseguridad); los tramos comunes, en [base](https://github.com/pathsto/base) | [Cómo armar una clase](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md) y [Cómo armar un desafío](https://github.com/pathsto/ciberseguridad/blob/main/DESAFIOS.md) |
| Escribir o revisar una cápsula | [capsulas-pensamiento](https://github.com/pathsto/capsulas-pensamiento) | [Cómo escribir una cápsula](https://github.com/pathsto/capsulas-pensamiento/blob/main/COMO-ESCRIBIR-UNA-CAPSULA.md) |
| Traducir, o verificar una traducción | El repo del material | [Idiomas](https://github.com/pathsto/app/blob/main/docs/idiomas.md) y la sección «En dos idiomas» de la guía de clases |
| Verificar fuentes | El repo del material | [De dónde sale el material](https://github.com/pathsto/ciberseguridad/blob/main/COMO-ARMAR-UNA-CLASE.md#4-de-dónde-sale-el-material) |
| Arreglar un error o mejorar el sitio o la API | [app](https://github.com/pathsto/app) | El [README](https://github.com/pathsto/app#desarrollo) de la app y su carpeta `docs/` |
| Proponer un camino nuevo | Un issue en [app](https://github.com/pathsto/app/issues/new/choose) y después un repo propio | [Sumar un camino](https://github.com/pathsto/app#sumar-un-camino) y [el formato](https://github.com/pathsto/app/blob/main/docs/formato.md) |

Si no sabés por dónde empezar, la [lista de primeras tareas](https://github.com/pathsto/.github/blob/main/docs/primeras-tareas.md) tiene tareas chicas y concretas, y los issues con la etiqueta `good first issue` están pensados para quien llega.

### Antes de empezar

1. **Buscá un issue**, o abrí uno con la plantilla que corresponda: error del sitio, error en el contenido, propuesta de clase o camino, traducción. Para una errata o un enlace roto podés ir directo al pull request.
2. **Avisá que lo tomás** con un comentario en el issue, así no hacen lo mismo dos personas. Si lo dejás, avisá también: lo puede seguir otra.
3. **Que sea chico.** Una clase, una cápsula, una traducción o un arreglo por pull request se revisa más fácil y entra antes.

### Trabajar en tu máquina

Necesitás Git y Node 22.23.4 o más nuevo. Docker hace falta solo para correr los laboratorios que tienen `Dockerfile`.

La app busca cada repo de contenido en la carpeta de al lado, así que clonalos uno al lado del otro (del que vas a cambiar, clonás tu fork):

```sh
mkdir pathsto && cd pathsto
git clone https://github.com/pathsto/app
git clone https://github.com/pathsto/base
git clone https://github.com/pathsto/ciberseguridad
git clone https://github.com/pathsto/capsulas-pensamiento
cd app && npm ci
npm run validar                        # cada camino, base y curso de caminos.json
npm run validar -- ../capsulas-pensamiento   # un solo repo
npm run traducir -- ../base            # qué falta o quedó viejo en cada idioma, con la huella a anotar
npm run dev -w site                    # el sitio en http://localhost:4321, con el avance en el navegador
```

El validador tiene que terminar en `Contenido válido`. Los avisos no lo frenan: marcan lo que todavía necesita una persona. En la app, corré también sus tests: `node --test tools/*.test.mjs` (el [README](https://github.com/pathsto/app#desarrollo) de la app explica los de la API, que piden Postgres).

### El pull request

- `main` está protegido en todos los repos: todo cambio entra por pull request y lo revisa quien mantiene el repo. Trabajá en una rama de tu fork.
- Contá **qué** es (qué clase, cápsula, archivo o error) y **cómo lo comprobaste**: la salida del validador, las fuentes contra las que verificaste, el navegador en el que probaste.
- En una traducción, decí de qué versión del original partiste y quién la revisó. Quien verifica una traducción no puede ser quien la escribió.
- GitHub Actions corre los controles del repo en cada pull request. Si algo falla y no sabés por qué, preguntá en el mismo pull request.

### Reglas del contenido

Valen en todos los repos. Las guías explican cada una en detalle.

- **Hecho con material que existe y se cita.** Todo dato verificable (una fecha, una cifra, un incidente, una definición formal, un artículo de una ley) lleva una fuente que existe y se puede consultar, con autor, enlace y licencia. Si no encontrás la fuente, sacá el dato. No se inventa nada: ni datos, ni cifras, ni estudios, ni citas.
- **Respetá las licencias.** Lo que es de dominio público, CC BY o CC BY-SA se puede adaptar con atribución; lo que tiene NC, ND o no tiene licencia abierta, solo se enlaza. La atribución va al final de cada sección que lo usa: autor, enlace, licencia y qué se cambió.
- **Los casos ficticios dicen que lo son**, donde aparecen, y no usan personas reales.
- **Español e inglés.** El español es el idioma de partida; el inglés se traduce de él, fiel y con las mismas fuentes. Cada traducción va al lado de su original y anota de qué versión sale.
- **Sin IA dentro del sitio.** El sitio y el servidor no usan modelos, agentes ni APIs pagas. Quien estudia puede usar su propio asistente cuando la actividad lo permite, y toda actividad se puede hacer completa sin pagar ni crear cuentas.
- **Primero la práctica, a mano.** Las clases piden recordar antes de releer, repasos espaciados y una devolución inmediata que explica. Una clase se juzga por si la gente aprende con ella.
- **No cambies los ids publicados** de un camino, tramo, clase, paso, curso, unidad o cápsula: el avance de cada persona se guarda con ellos. Si cambiás una clase o una cápsula, subí su `version`.
- **Respondés por lo que proponés**, con las herramientas que hayas usado: cada dato comprobado contra su fuente, cada traducción leída entera por vos.

### Etiquetas

| Etiqueta | Qué quiere decir |
|---|---|
| `good first issue` | Chica y bien definida, para una primera contribución. |
| `help wanted` | Necesita a alguien con tiempo o con un saber en particular. |
| `traducción` | Traducir o verificar una traducción. |

### Licencia

El contenido se publica con [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) y el código de la app con MIT, como dice el `LICENSE` de cada repo. Los recursos externos conservan su propia licencia. Al proponer una contribución aceptás publicarla con la licencia de ese repo.

### Conducta y seguridad

Todas las personas que participan siguen el [código de conducta](https://github.com/pathsto/.github/blob/main/CODE_OF_CONDUCT.md#código-de-conducta-convenido-para-contribuyentes). Para avisar de una vulnerabilidad, no abras un issue público: seguí la [política de seguridad](https://github.com/pathsto/.github/blob/main/SECURITY.md#español).
