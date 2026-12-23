# Security policy · Política de seguridad

[English](#english) · [Español](#español)

## English

**Please do not report vulnerabilities in public issues.** Use GitHub's private reporting instead: in the affected repository, open the **Security** tab and choose **Report a vulnerability**. Only the maintainers see the report.

Include what is affected (a page, an API route, a file), how to reproduce it and what impact you expect. We will acknowledge the report, keep you informed while we fix it and credit you if you want.

**In scope:** the site and the API in [pathsto/app](https://github.com/pathsto/app), and the GitHub Actions workflows of any repository. That includes progress and submitted work, which stay in the browser and, if you create a key, are encrypted there before being uploaded (the server gets an encrypted blob, never the key or readable progress); changing and deleting that saved copy; and the forum and its moderation. Forum messages, and the name shown with them, are public and are not encrypted.

There are no accounts, passwords or sessions.

**Out of scope:** the labs and challenges of the paths, which are vulnerable on purpose and run only on your own machine. If a lab can harm the machine that runs it beyond what its README says, that is in scope.

Test only against your own local copy (the app's README explains how to run it). Do not test against other people's keys, progress, forum messages or any other data, and do not run load or denial-of-service tests against pathsto.org.

## Español

**Por favor, no avises de una vulnerabilidad en un issue público.** Usá el aviso privado de GitHub: en el repo afectado, abrí la pestaña **Security** y elegí **Report a vulnerability**. El aviso lo ven solo quienes mantienen el proyecto.

Contá qué está afectado (una página, una ruta de la API, un archivo), cómo reproducirlo y qué impacto esperás. Te vamos a confirmar que lo recibimos, contarte cómo avanza el arreglo y darte el crédito si lo querés.

**Qué cubre:** el sitio y la API de [pathsto/app](https://github.com/pathsto/app), y los workflows de GitHub Actions de cualquier repo. Eso incluye el avance y las entregas, que quedan en el navegador y, si creás una llave, se cifran ahí antes de subirse (al servidor llega un blob cifrado, nunca la llave ni el avance legible); cambiar y borrar esa copia guardada; y el foro y su moderación. Los mensajes del foro, y el nombre con que se publican, son públicos y no van cifrados.

No hay cuentas, contraseñas ni sesiones.

**Qué no cubre:** los laboratorios y desafíos de los caminos, que son vulnerables a propósito y corren solo en tu máquina. Si un laboratorio puede dañar la máquina donde corre más allá de lo que dice su README, eso sí cuenta.

Probá solo contra tu propia copia local (el README de la app explica cómo levantarla). No pruebes con llaves, avances, mensajes del foro ni otros datos de otras personas, y no hagas pruebas de carga ni de denegación de servicio contra pathsto.org.
