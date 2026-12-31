# OráculoQIR

Qué asignaturas caerán en el QIR 2027 (Química, sábado 23 de enero de 2027), estimado a partir de los exámenes QIR oficiales, con simulacros de preguntas oficiales y un generador de preguntas nuevas revisadas por varios agentes de IA. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/oraculoqir/
**Idiomas:** español (por defecto), inglés y portugués. Se cambia en el selector de la barra superior o con `?lang=en` / `?lang=pt` en la URL. Las preguntas del QIR se muestran siempre en español.

Forma parte de la familia [Oráculo](https://fborrasumh.github.io/oraculo/) (MIR, EIR, FIR, PIR, BIR, QIR y RFIR). Es la misma app que [OráculoFIR](https://github.com/fborrasumh/oraculofir), adaptada a la titulación de Química: asignaturas, palabras clave, prompts de los agentes y preguntas de demostración propias.

## Qué hace

1. **Predicción por asignatura** (Química general, Química inorgánica, Química orgánica, Fisicoquímica y Termodinámica, Química analítica, Técnicas instrumentales…): cuántas preguntas tendrá cada una en 2027 sobre 200, con un intervalo del 80 %. Media ponderada en la que los años recientes pesan más (semivida de 4 años), más la mitad de la tendencia lineal.
2. **Cuánto fiarse:** validación a ciegas en los tres últimos QIR, frente a dos referencias sencillas (repetir el año anterior y la media de todos los años).
3. **Simulacro probable** con preguntas oficiales en la proporción prevista, puntuado como el QIR (+3, −1, 0) y con reloj opcional (270 minutos para 210 preguntas).
4. **Reto diario**, igual para todo el mundo, con racha y resultado en emojis.
5. **Generador con un panel de cinco agentes** (redactor, dos resolutores a ciegas, Contradictor y Lista de control) con la clave de IA de cada persona; exporta a Word, CSV y Moodle (GIFT).
6. **Examen QIR 2027 completo con IA**, «¿Por qué?» en cada pregunta corregida, repaso espaciado de fallos, banco por año y buscador, instalable y sin conexión.

7. **Al corregir**, el hecho del temario que se preguntaba y enlace a la ficha. «Practicar este tema».
8. **Mi estudio:** repaso espaciado de fallos y aciertos, tarjetas del temario, neta prevista por día, temas donde más puntos se ganan, cuándo contestar y cuándo dejar en blanco, y copia de seguridad.
9. **Temario deducido de los exámenes** ([`temario/`](https://fborrasumh.github.io/oraculoqir/temario/)): 192 temas en 15 asignaturas, con 1.938 hechos que citan las preguntas oficiales de 2014 a 2026 de las que salen, desarrollo, novedades con su fuente y 1.075 tarjetas. Está redactado con IA, sin revisión de especialistas.
10. **Infografías por tema** ([`infografias/`](https://fborrasumh.github.io/oraculoqir/infografias/)): 192 mapas de relaciones y [PDF completo](https://fborrasumh.github.io/oraculoqir/infografias/infografias_oraculoqir.pdf).
11. **OráculoQIR en una página** ([`flyer/`](https://fborrasumh.github.io/oraculoqir/flyer/)).
12. **Notas de vigencia** (`data/notas.json`): aviso al corregir cuando el criterio ha cambiado; nunca cambia la respuesta oficial. El paso `vigencia` de Actions hace la criba con IA.

## Lo que no hace

- **No predice preguntas concretas**, solo cuántas tendrá cada asignatura.
- **La clasificación por asignatura es automática** (IA con el secreto `OPENAI_API_KEY`, o palabras clave de `data/asignaturas.json` si no hay clave) y se equivoca en algunas preguntas.
- **Que el panel apruebe una pregunta no garantiza que sea correcta.** Las únicas respuestas con respaldo oficial son las de las preguntas oficiales.
- Herramienta independiente, sin relación con el Ministerio de Sanidad.

## Datos

Hay **13 exámenes QIR** (2014–2026), **13 con su respuesta oficial**; en total 2.818 preguntas.
Los años sin plantilla cuentan para la predicción (cuántas preguntas tiene cada asignatura), pero no entran en los simulacros.

| Año del examen | Preguntas | Con respuesta | Cuaderno | Respuestas |
|---|---|---|---|---|
| 2014 | 235 | 228 | HEAD-QA | HEAD-QA |
| 2015 | 235 | 228 | HEAD-QA | HEAD-QA |
| 2016 | 235 | 228 | HEAD-QA | HEAD-QA |
| 2017 | 235 | 231 | HEAD-QA | HEAD-QA |
| 2018 | 235 | 227 | HEAD-QA | HEAD-QA |
| 2019 | 229 | 229 | HEAD-QA (preguntas y respuesta oficial) | HEAD-QA (preguntas y respuesta oficial) |
| 2020 | 185 | 178 | consalud.es | consalud.es |
| 2021 | 179 | 179 | HEAD-QA (preguntas y respuesta oficial) | HEAD-QA (preguntas y respuesta oficial) |
| 2022 | 210 | 205 | Portal FSE del Ministerio | Portal FSE del Ministerio |
| 2023 | 210 | 205 | Portal FSE del Ministerio | Portal FSE del Ministerio |
| 2024 | 210 | 208 | Portal FSE del Ministerio | Portal FSE del Ministerio |
| 2025 | 210 | 205 | Portal FSE del Ministerio | Portal FSE del Ministerio |
| 2026 | 210 | 206 | Portal FSE del Ministerio | Portal FSE del Ministerio |

**De dónde sale cada cosa**

- **Portal FSE del Ministerio de Sanidad** (2022 en adelante): `scripts/qir_fetch.py` pide a la API de su web el cuaderno de la versión 0 y la hoja de respuestas definitiva.
- **Años anteriores**: el Ministerio ya no los publica. `scripts/qir_cosecha.py` recorre las fuentes de `data/fuentes_externas.json` (`_cosecha`): webs, noticias, paquetes .zip y copias archivadas en la Wayback Machine. Mira dentro de cada PDF si es un cuaderno o una plantilla, de qué titulación y de qué año.
- **HEAD-QA** (Vilares y Gómez-Rodríguez, ACL 2019; v2: Correa-Guillén, Gómez-Rodríguez y Vilares, 2025; licencia MIT) guarda los cuadernos oficiales y su respuesta correcta. Se usa de dos formas: sus PDF originales pasan por las mismas comprobaciones, y sus respuestas solo se toman si el cuaderno es el mismo, pregunta a pregunta (`scripts/qir_headqa.py`).

**Comprobaciones antes de aceptar un año copiado** (`scripts/qir_externos.py`)

- El año del examen se lee en el propio cuaderno: «PRUEBAS SELECTIVAS 2012» es el examen de enero de 2013.
- La titulación se comprueba en la portada.
- Se prefiere la versión 0. Si solo hay otra versión, la plantilla tiene que ser de esa misma versión.
- Deben salir al menos el 90 % de las preguntas que anuncia la portada.
- La plantilla debe cubrir el 90 % de las preguntas.
- No se acepta una plantilla provisional ni una que ya se haya usado para otro año.
- **La IA resuelve 30 preguntas del cuaderno y debe coincidir con la plantilla en al menos el 60 %.** Con la plantilla de ese examen coinciden casi todas (80–100 %); con la de otro año, solo las que acierta el azar (en torno al 25 %). Así se evita emparejar una plantilla con el año equivocado cuando su nombre o su texto no lo dejan claro.

Los años copiados se marcan en la app como «tomada de una copia del cuaderno oficial».

**Revisa a mano al menos 20 preguntas por año contra el PDF antes de dar los datos por buenos.**

Mientras no exista `data/qir.json`, la app funciona en **modo demostración**: recuentos ficticios y 12 preguntas escritas para la demo, ambos marcados como tales.

El flujo **Actions → «Datos QIR»** (`.github/workflows/datos-qir.yml`) lo hace todo:

- **todo**: portal, cosecha, validación, HEAD-QA, extracción y clasificación con IA.
- **cosecha**: solo los años antiguos.
- **calibrar**: mide el panel de agentes.
- **imagenes**: baja los cuadernillos de imágenes.

`scripts/qir_clasifica_ia.py` asigna con IA la asignatura de cada pregunta (secreto `OPENAI_API_KEY`).

## Desarrollo y pruebas

```bash
python3 scripts/i18n_fuente.py     # regenera src/i18n.js (diccionarios en/pt)
python3 build.py                   # monta index.html
node tests/test_nucleo.js          # lógica pura
python3 tests/test_datos.py        # extractor de PDF
python3 tests/smoke_test.py        # la app en Chromium con IA simulada
python3 scripts/temario_build.py       # temario/ desde temario/fuente/*.json
python3 scripts/infografias_build.py   # infografías desde infografias/fuente/*.txt
python3 scripts/infografias_pdf.py     # PDF completo
python3 scripts/flyer_build.py         # flyer/index.html; imagen y PDF con scripts/flyer_render.py
```

## Autoría

- Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

El autor acepta la licencia MIT.
