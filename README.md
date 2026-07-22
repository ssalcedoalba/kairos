# Kairos ⏳

**Tu día de búsqueda de empleo, resuelto cada mañana — sin necesidad de saber programar.**

![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-green)
![Corre en Claude Cowork](https://img.shields.io/badge/Corre%20en-Claude%20Cowork-blue)
![Privado por diseño](https://img.shields.io/badge/Privacidad-Local-brightgreen)

Kairos nació del reto del curso de **Claude Code / Cowork para no programadores**. Mi objetivo era resolver algo que agota a cualquiera que busca trabajo: encontrar buenas vacantes y adaptar el CV y la carta una y otra vez. En vez de hacerlo a mano cada día, dejé que un asistente lo prepare por mí mientras duermo.

Es un buscador de oportunidades que cada madrugada te deja listo un lote de vacantes hechas a tu medida — y tú solo decides a cuáles aplicar.

---

## ¿Cómo funciona?

Cada noche a las **3 de la madrugada**, Kairos hace todo el trabajo pesado y cruza tu perfil con el mercado:

- 🔎 **Busca 5 vacantes frescas** (publicadas hace máximo 7 días) alineadas con tu perfil
- 🌎 **Con una mezcla fija de ubicación:** 2 en Colombia, 2 remotas globales y 1 en Europa
- 📝 **Escribe un CV y una carta de presentación a medida** para cada vacante, en el idioma del anuncio (inglés o español)
- 📂 **Organiza todo en carpetas por día**, una subcarpeta por empleo, con el CV y la carta en Word y PDF
- 📊 **Refresca un dashboard en vivo** con las 5 oportunidades: descripción, requisitos, enlace al anuncio y por qué encaja contigo

Cuando te levantas, abres el dashboard, revisas las 5, y **tú decides a cuáles aplicar.** Kairos nunca aplica por ti.

---

## ¿Por qué "Kairos"?

En griego hay dos palabras para el tiempo: *Chronos* (Χρόνος), el tiempo que corre en el reloj, y *Kairos* (καιρός), **el momento oportuno**, el instante justo para actuar. Buscar trabajo no es cuestión de mirar el reloj: es estar listo cuando aparece la oportunidad correcta. Kairos existe para que, cada mañana, ese momento ya esté preparado para ti.

---

## Lo que quería resolver bien

- 🔑 **Sin fricción:** corre en Claude Cowork con tu propia suscripción de Claude. Sin API keys, sin servidores, sin costos extra más allá de tu suscripción.
- 🔒 **Privado por diseño:** tu perfil, tus CV y tus cartas viven solo en tu computadora, no se suben a ningún lado.
- 🌅 **Automático de noche, listo de día:** se ejecuta solo a las 3 AM; si tu equipo estaba apagado, corre en cuanto abres la app.
- 🧹 **Ordenado por sí mismo:** guarda una ventana móvil de 7 días y borra solo las carpetas viejas con fecha, sin tocar nada que tú hayas puesto a mano.
- 📖 **Open source (MIT):** puedes revisarlo, usarlo o cambiarlo a tu gusto.

---

## Qué hay en este repo

| Archivo | Para qué sirve |
|---|---|
| `PROFILE.example.md` | Plantilla de tu perfil. Cópiala como `PROFILE.md`, rellénala y **déjala solo en tu computadora** (no la subas: tiene tus datos personales). |
| `nightly-job-hunt.md` | El "motor": el prompt que corre cada noche a las 3 AM. |
| `dashboard_template.html` | La plantilla del dashboard en vivo con tus 5 vacantes del día. |

## Cómo empezar

1. Ten una suscripción activa de Claude y la app de **Claude (Cowork)** instalada.
2. Conecta la carpeta donde vivirán tus postulaciones.
3. Copia `PROFILE.example.md` como `PROFILE.md` y rellénalo (roles objetivo, ubicaciones, mezcla de ubicación, idioma de los documentos).
4. Programa el prompt de `nightly-job-hunt.md` como tarea nocturna a las 3 AM.

A la mañana siguiente tendrás tu primer lote de 5 vacantes con CV y carta listos para revisar.

> Consejo: deja la app abierta de noche para que corra a las 3 AM, o simplemente ábrela en la mañana y la ejecución pendiente se pone al día.
>
> 🔒 **Privacidad:** tu `PROFILE.md` real, tus CV y tus cartas nunca deben subirse a un repo público. Este repositorio solo incluye plantillas.

---

## Contribuir

Lo dejo abierto para la comunidad. Si lo pruebas y se te ocurre una mejora, puedes abrir un **issue** o un **pull request** — me encantaría que crezca con ustedes.

Y si te resulta útil, **pásalo a alguien que esté buscando trabajo.** 🙌

---

## Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.
