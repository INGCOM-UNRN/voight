# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Incompatible

- **gift**: etiquetas en un comentario, `// [tag, a, b]` (`0ae3036`)

### Agregado

- **convert**: expone subcomando gift-to-json con contrato canónico (`0b7c51b`)
- **backup-quiz**: incrustar los diagramas de las preguntas XML en el MBZ (`a9fef8e`)
- **incrustar**: dibujar los diagramas de dibu con el binario dibu (`acc55ca`)
- **gift**: leer y escribir los GIFT de alucarD, y `fix moodle` (`13f75ce`)
- **unify**: fórmulas, tablas y PlantUML de alucarD como imágenes y tablas de Moodle (`6647192`)
- **unify**: incrustar diagramas de estructuras como imagen al fusionar Moodle XML (`ecc61ab`)
- **ui**: botones para agregar y quitar las marcas · y ↵ del código (`ad84696`)
- **docente**: exponer catalogo muestreo y accesibilidad en CLI (`3a53f25`)
- **moodle**: inspeccionar MBZ y planificar cupos de cuestionarios (`8e045b7`)
- **highlight**: fix highlight resalta el C de un Moodle XML con HTML y CSS en línea (Ola 14, QoL #628) (`c34bf5f`)
- **compilar**: health --compilar certifica el código C de las preguntas con daedalus (Ola 14, N-MOODLE-03, Decisión 4) (`47003c1`)
- **convert**: html-to-md, xml-to-gift y gift-to-xml recorren directorios recursivamente (`8dac2fa`)
- **format**: configuración completa en el .voight.toml de la raíz y fix format-init (`032cbe5`)
- **unify**: incrusta diagramas mermaid e imágenes relativas al fusionar Moodle XML (`1223ae8`)
- **ai**: vistas parciales: cada modo envía y recibe sólo lo que necesita (`1026d6e`)
- **ai**: proveedor de IA con yutani.ia: Gemini, servidor local, OpenCode o Claude (N-ECO-26) (`5da9066`)
- **cli**: comando moodle backup-quiz para exportación de cuestionarios (`b505d15`)
- **backup**: generador de paquetes MBZ para cuestionarios Moodle (`acc2cb1`)
- **format**: --gaff formatea el código C de los bloques con gaff y lo vuelve a proteger (`a993214`)
- **codigo**: en los bloques ``` la última línea de código también lleva ↵ (`e96b11f`)
- **format**: en Moodle XML cada guarda ``` queda sola en su línea (`76c9ff5`)
- **ui**: editar todos los tipos de pregunta de Moodle en el visor web (`6c2f413`)
- **ui**: filtrar por cantidad de opciones en el visor web (`c6cc272`)
- **fix**: renombrar la extensión según el contenido (fix extension) (`29a4e61`)
- **format**: --json con los archivos que cambian y los errores (`9853b67`)
- **classify**: TUI para revisar las clasificaciones con poca confianza (--revisar) (`9210098`)
- **metadatos**: leer la confianza del clasificador y adjuntar la clasificación al leer (`b31bf29`)
- **health**: TUI para recorrer los hallazgos y aplicar los arreglos (--tui) (`f7664dd`)
- **dedup**: respaldo de los originales y --restaurar para deshacer (`f009069`)
- **cli**: barra de progreso en health, classify, calibración y verify (`0f50e92`)
- **cli**: alias en inglés para las opciones en castellano (`817be3c`)
- **cli**: -n/--dry-run en todos los comandos que escriben (`80dd4eb`)
- **moodle**: subir preguntas a un curso por servicio web (moodle subir) (`d7bc983`)
- **health**: --json y --md juntos escriben ambos (`ef3eabc`)
- **cli**: --desde para procesar sólo lo cambiado desde una revisión git (`9dd9c9b`)
- **config**: .questions.toml con los valores por defecto de cada banco (`b6cda61`)
- **ai**: proveedor configurable, Gemini o Claude (--proveedor) (`493f145`)
- **ai**: calibrar classify contra una clasificación de referencia (`1fcd72c`)
- **ai**: modo distractors que agrega distractores donde faltan (`56a0aeb`)
- **ai**: estimar tokens y costo antes de llamar al modelo (`27205fc`)
- **ai**: caché de respuestas por contenido para Gemini y Jev (`da4ee6c`)
- **verify**: revisar el código C con las reglas de estilo de la cátedra (--estilo) (`31221f8`)
- **fix**: code-format formatea el código C y Java con clang-format (`e75c5c5`)
- **fix**: code-lang agrega la etiqueta de lenguaje a los bloques de código (`23c6767`)
- **health**: líneas // que se pierden y bloques de código sin lenguaje (`a28a968`)
- **health**: exportar una fila por pregunta con todas las señales (--csv) (`5048ca0`)
- **health**: campos de Moodle inconsistentes dentro de una categoría (`fedc381`)
- **health**: señales de redacción de opción múltiple (`fecc6a0`)
- **health**: distribución de Bloom, dificultad y blueprint categoría × Bloom (`40a15f9`)
- **modelo**: leer la clasificación de cada pregunta en metadata (`0253647`)
- **verify**: compilar y ejecutar el código de las preguntas para verificar su clave (`7bbd12b`)
- **ai**: modo feedback que completa sólo la retroalimentación que falta (`09d7fc9`)
- **dedup**: confirmar los duplicados con Jev (--confirmar-jev) (`6b5c024`)
- **pre-commit**: hooks para los repositorios de bancos de preguntas (`3305294`)
- **format**: --check y --diff para verificar el formato sin escribir (`69aa1ff`)
- **dedup**: interfaz de terminal para revisar duplicados y decidir cuáles eliminar (`341a1ff`)
- **dedup**: eliminar preguntas duplicadas según un umbral de similitud (`23d85f7`)
- **ai**: clasificar preguntas por Bloom y dificultad con Jev (`84ca8bc`)
- **config**: guardar la TYPESAFE_API_KEY con set-typesafe-key (`e1ec1b5`)
- **ai**: procesar GIFT y Moodle XML enviando GIFT compacto al modelo (`25414a7`)
- **converter**: serializar una pregunta del modelo unificado a GIFT (`2a51c80`)
- **codigo**: proteger código crudo y detectar la convención de un texto (`f6d85b3`)
- **health**: el mismo diagnóstico para GIFT y Moodle XML (`1c431c0`)
- **split**: dividir archivos Moodle XML en un archivo por pregunta (`48db8ad`)
- **format**: formato de Moodle XML y código protegido en ambos formatos (`f710d7e`)
- **analyze**: validate y analyze sobre repositorios GIFT y XML (`a868813`)
- **xml**: parser de Moodle XML al modelo unificado de preguntas (`85a9264`)
- **codigo**: símbolos fullwidth y marcas · y ↵ comunes a GIFT y XML (`30646ef`)

### Cambiado

- **config**: un solo juego de comandos para la configuración global (`43c7528`)
- **cli**: health es el diagnóstico y cada operación tiene un solo comando (`42557e7`)
- **nombre**: se retiran los nombres questions y moodle-toolbox (`6357deb`)
- **cli**: grammar pasa a fix grammar (`0b1cf6c`)
- **cli**: health absorbe validate y analyze, grammar a spellcheck y languagetool, fix a format y xml (`12098f2`)
- **nombre**: moodle-toolbox pasa a llamarse voight (`d9d56d5`)
- **health**: leer y resolver cada archivo una sola vez (`9c5a0e9`)
- **validator**: GiftAnalyzer pasa a llamarse AnalizadorBanco (`41a74fb`)
- quitar los main() con argparse de parser y validator, y estandarizar_nombre_pregunta (`360929c`)
- **lector**: sacar el lector de unidades de ai.py a core/lector.py (`17f3f5e`)
- **converter**: xml_to_gift sobre el modelo unificado y sin pérdidas (`4a8d8ee`)
- **analyze**: filtrado por prefijos en la búsqueda de duplicados (`40df352`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`f621315`)

### Corregido

- **codigo**: no transformar los bloques de diagramas de dibu y PlantUML (`2af0a9f`)
- **core,cli**: rechazar --desde vacío y registrar NullHandler en voight (`944f006`)
- **core,cli**: manejar rutas no-ASCII y validar revisión en --desde (`589ce64`)
- **cli**: normalizar rutas en --desde y unificar salida --json (`2d82590`)
- **cli**: garantizar salida JSON pura en split --json y verify --desde --json (`14b3341`)
- **cli,core**: limpiar prints de core/, aislar dotenv en doctor --json y fijar yutani (`ff0c13c`)
- **cli**: reemplazar click_type por Literal para compatibilidad con typer 0.29+ (`a9b4770`)
- **grammar**: no revisar archivos .txt (`11e5654`)
- **mensajes**: voseo y advertencia en lugar de warning (Ola 43) (`a84300d`)
- **ui**: aplicar y deshacer fullwidth convierten el código con el motor de code-chars (`f0ef754`)
- **ci**: actualizar certifi y sanitizar secuencias ANSI en tests de ayuda cli (`3b2f9e8`)
- **code-chars**: volver a normal conserva las marcas de code-indent (`2ef57b6`)
- **deps**: upgrade werkzeug to 3.1.9 to resolve PYSEC-2026-4312 (`37d325b`)
- **moodle_backup**: remove unused Optional import and prefix unused loop var (`17b66a5`)
- **code-format**: --estilo allman aplica esas llaves y un estilo inválido da error (`f4b5e93`)
- **format**: la palabra pegada a la guarda de apertura es siempre la marca de lenguaje (`bfd47c5`)
- **health**: emparejar los ``` de apertura y cierre al revisar y etiquetar código (`08ada43`)
- **parser**: formato «palabra faltante» y respuestas numéricas con rango (`98fbca3`)
- **convert**: proteger también el enunciado de los cloze al pasar a GIFT (`8bc37b3`)
- **unify**: proteger las barras del código respetando los escapes de GIFT (`0622079`)
- **tree**: exportar y unificar GIFT separando las preguntas como el parser (`fe55b39`)
- **parser**: una pregunta sin cerrar ya no se traga las siguientes (`2818735`)
- **analyze**: IDF suavizado para no perder duplicados idénticos en conjuntos chicos (`8803e04`)
- **convert**: html-to-md cambia el formato sólo de los campos que convierte (`edfd27e`)
- **split**: cada archivo GIFT lleva su $CATEGORY (`bf9d5ee`)
- **cli**: validate y analyze salen con código 1 ante hallazgos (`500631c`)
- **parser**: leer la retroalimentación de verdadero/falso en el orden de Moodle (`1e99d3e`)
- **converter**: serializar el XML sin desescapar el documento ni borrar líneas en blanco (`9258218`)
- **converter**: conservar el crédito parcial de las respuestas cortas (`0269f64`)
- **parser**: respetar escapes en preguntas numéricas y de emparejamiento (`19bf26d`)
- **ai**: conservar los comentarios del XML (`9796b68`)
- **health**: separar errores de advertencias y salir con código 1 ante errores (`0396ba8`)
- **parser**: desescapar los títulos GIFT (`33692fe`)
- **tree**: exportar y unificar Moodle XML con código produce XML válido (`1ad09c8`)
- **parser**: no partir opciones con \=, \~ o \# escapados (`1a57769`)
- **xml**: un <text/> vacío no extiende el contenido hasta el próximo </text> (`b7945de`)
- **cli**: LanguageTool y la síntesis como extras opcionales; la CLI arranca sin myst-tools ni alucarD (N-MOODLE-01, N-ECO-01) (`4d42b6a`)

### Documentación

- incorpora skill de generación de cuestionarios GIFT (`32d7bf6`)
- **readme**: actualizar información de contacto (`5aa1504`)
- **voight**: documentar planificacion MBZ y revision docente (`22c6e41`)
- **manual**: --estilo allman en fix code-format (`5ea7be8`)
- **nombre**: el repositorio se llama voight; URLs y textos actualizados (`23cd79f`)
- **readme**: regenerar la referencia de comandos (dedup, verify y descripciones nuevas) (`c892457`)
- **changelog**: emparejamiento de los bloques de código en health y code-lang (`613b3e5`)
- tipos de pregunta del visor web y correcciones del parser (`cb0c476`)
- filtro por cantidad de opciones del visor web (`145b225`)
- fix extension en README, manual y changelog (`684fba0`)
- **llm**: fix extension en las instrucciones de fix (`4aaa662`)
- **llm**: instrucciones de --llm para verify, moodle y lo nuevo de cada comando (`288eb3e`)
- verify, moodle subir, configuración por banco e integración en README y manual (`0b3d47c`)
- **changelog**: mejoras de la fase de calidad, integración y arquitectura (`d3e1ed0`)
- dedup y su TUI en README, manual y changelog (`e9b4747`)
- modo classify con Jev en README, manual y changelog (`c1c23d3`)
- ai sobre GIFT y XML y códigos de salida de health en README, manual y changelog (`c01fd93`)
- paridad GIFT/XML en README, manual, changelog e instrucciones para LLM (`85a9905`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`60117b9`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`2e8231e`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`779e0e1`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`33378df`)
- **lint**: quitar imports sin usar y agregar strict=True a zip() (`d99960f`)
- **deps**: subir pyasn1 a 0.6.5 por cuatro CVE (`3f2bd7a`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`b0ad525`)
- **deps**: subir yutani a cf49348 (N-ECO-14) (`16dc73d`)
- **backup**: tests unitarios y de integración para moodle backup-quiz (`a5934a4`)
- **imports**: quitar el import re sin usar de file_navigator (F401 del CI) (`d0780d4`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`81a5a02`)
- **corpus**: corpus sintético e invariantes, también sobre bancos reales (`d7367ad`)
- **tipos**: mypy sobre src/questions/core y corrección de sus errores (`5c1a20d`)
- **accion**: acción de GitHub para revisar la salud de los bancos de preguntas (`87e09f6`)
- **dependencias**: verificar el import sin google-genai sobre una copia aislada (`ebf44fe`)
- **calidad**: exigir también F401 y F841 en el chequeo de ruff (`89e1ae6`)
- **lint**: quitar importaciones y variables sin uso (F401, F841) (`f986150`)
- **deps**: extra opcional tui con textual (`de3f072`)
- **pyproject**: apuntar las URLs al repositorio real (N-ECO-11) (`5bc25d3`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`f7741c6`)

## [Sin publicar]

### Agregado

- **moodle backup-quiz**: las preguntas Moodle XML llevan sus diagramas (```` ```dibu ````/```` ```estructura ````, ```` ```mermaid ````, ```` ```plantuml ````/```` ```puml ````), fórmulas, tablas e imágenes relativas como imágenes incrustadas en el MBZ (`files/` y `files.xml`), como `unify`. `--no-incrustar` y `--diagramas png|svg`. GIFT no lleva archivos: el comando advierte qué archivos GIFT tienen diagramas y que hay que convertirlos a XML para que el backup los contenga. Los textos de retroalimentación conservan su formato (markdown o HTML).
- **unify, backup-quiz**: los diagramas de dibu se dibujan con el binario `dibu` (`dibu render`), sin pasar por alucarD; se reconoce también ```` ```dibu ```` (y `class="dibu"`). El binario se busca en `VOIGHT_DIBU`/`DIBU_BIN`, junto al Python de voight y en el `PATH`, y los renders van a la caché. `doctor` informa dónde está. ```` ```puml ```` se dibuja como ```` ```plantuml ````.
- **unify**: al fusionar Moodle XML, los bloques ```` ```plantuml ```` (o `class="plantuml"`) pasan a imágenes con las opciones de alucarD: posición, medidas, escala, letra, color, tema y texto alternativo. `doctor` dice qué PlantUML encontró; `health`, `convert gift-to-xml` y `moodle subir` los advierten como a los demás diagramas.
- **fix moodle**: comando nuevo con las reglas de `alucard lint-gift`. `health` avisa qué GIFT lo necesitan, y `unify` a GIFT y `convert xml-to-gift` escriben así.
- **convert**: las etiquetas `desarrollo-cero`, `-chico` y `-pagina` de alucarD dan 5, 5 y 40 renglones en el XML.
- **unify, tree collect**: la salida no lleva las marcas `// [corte]`, `// [numerar]` ni `// [sin-numerar]`, que `convert` conserva.
- **convert**: `// [corte]` viaja como `<!--corte-->` y vuelve; `// [category, ruta]` es un cambio de categoría sólo para esa pregunta; `desarrollo-pequeno` y `-grande` dan 5 y 20 renglones en el XML.
- **parser**: lee la sintaxis anterior de alucarD: `[tags: a]`, `[category: b]` y `{desarrollo:grande}`, que antes quedaban como texto o como respuesta corta.
- **unify**: al fusionar Moodle XML, los bloques ```` ```tabla ```` de alucarD pasan a tablas HTML con sus bordes en línea, y las fórmulas de sus celdas a imágenes.
- **fix format**: alinea los `|` de los bloques ```` ```tabla ````, en GIFT y en Moodle XML. `fix code-chars` y `--fullwidth` no los tocan: no son código.
- **unify**: al fusionar Moodle XML, las fórmulas `$...$` y `$$...$$` (en HTML, también `\(...\)` y `\[...\]`) se dibujan como SVG con alucarD y se incrustan como imagen `@@PLUGINFILE@@` en el renglón, con el LaTeX como texto alternativo. Las respuestas que no son de opción múltiple quedan como texto, porque se comparan al calificar. `doctor` informa si está el renderizador.
- **health, unify, convert gift-to-xml, moodle subir**: advierten qué archivos GIFT tienen diagramas, tablas o fórmulas, que Moodle no dibuja.
- **unify / tree collect**: al fusionar Moodle XML, los diagramas de estructuras de datos (bloques ```` ```estructura ````/```` ```statics ```` con el formato de statics, o `<pre><code class="language-estructura">`) se dibujan como SVG con el renderizador de alucarD y se incrustan como imagen `@@PLUGINFILE@@`, igual que los mermaid. Los mermaid también se reconocen como `<pre><code class="language-mermaid">` y con vallas `~~~` o de más de tres comillas. Sin alucarD, la fusión avisa cómo instalarlo; `doctor` informa si está.
- **ui**: botones «Agregar marcas ↵» y «Quitar marcas» en el editor: marcan la indentación del código con `·` y los saltos con `↵`, o los sacan sin tocar los símbolos (en GIFT una línea en blanco del código conserva su `↵`). `core.codigo.quitar_marcas`.
- `moodle inspeccionar`: inventario de MBZ tar/ZIP sin extracción, con versiones de
  preguntas, categorías, tipos, cupos y configuración de cuestionarios.
- `moodle backup-quiz --plan`: revisión de cupos y tipos exportables sin generar
  archivos; la generación comparte la validación y conserva preguntas de bancos
  mixtos GIFT/XML mediante un lector común.
- `catalogo`, `muestra --semilla` y `health accesibilidad`: catálogo docente con
  claves y referencias de origen, muestreo uniforme reproducible y revisión del
  texto alternativo en imágenes HTML/Markdown. Salidas JSON versionadas y tests.

### Corregido

- **fix code-indent, fix code-chars, fix format --fullwidth**: ya no tocan los bloques de diagramas de dibu (```` ```estructura ````, ```` ```statics ````, ```` ```dibu ````) ni ```` ```puml ````, como ya pasaba con ```` ```plantuml ````. La sangría con `·` dejaba inválido el YAML de los diagramas de dibu y alucarD no los dibujaba. Al parsear y convertir, esos bloques van crudos, y `health` no los cuenta como código.
- **convert gift-to-xml**: se perdían las opciones `// […]` de los bloques ```` ```tabla ````.
- **fix format**: `{}` quedaba en dos renglones.
- **health**: los bloques ```` ```tabla ```` contaban como código sin proteger.
- **fix grammar**: ya no acepta archivos `.txt`.
- **convert gift-to-xml**: las etiquetas se perdían; ahora viajan como `<tags>`.
- **GIFT**: las llaves y escapes de una fórmula rompían la pregunta: `$\sum_{i=1}^{4} i$` se leía como el comienzo de las respuestas y `\neq`, como un salto de línea. Ahora las fórmulas llegan intactas a `convert gift-to-xml`, `health` y el resto de los comandos.

### Cambiado

- **etiquetas**: se escriben `// [tag, a, b]`, sin `:`. `[tag:x]`, el formato que exporta Moodle, se sigue leyendo. Moodle ignora la forma nueva: un GIFT importado directo llega sin etiquetas, y `convert gift-to-xml` las pasa al XML.

- **config**: un solo juego de comandos sobre `~/.voight/.env`: `config set|get|unset CLAVE`, `config show` y `config models`, con las claves `gemini-key`, `anthropic-key`, `typesafe-key`, `moodle-token`, `moodle-url` (nueva), `proveedor` (acepta todos los de yutani.ia, no sólo gemini o claude) y `modelo` (`VOIGHT_MODELO`, para cualquier proveedor). `set` sin valor lo pide sin mostrarlo; `show` oculta los secretos, dice cuáles vienen del entorno y muestra la IA efectiva con su origen. Lo guardado llega al entorno de todos los comandos (antes `MOODLE_URL` no se leía del archivo). Los nueve comandos anteriores (`set-key`, `set-anthropic-key`, `set-typesafe-key`, `set-moodle-token`, `set-provider`, `set-model`, `show-key`, `unset-key`, `list-models`) avisan y siguen funcionando.
- **interfaz**: una sola forma de hacer cada cosa. `voight health` es el diagnóstico (su ayuda muestra sus opciones, con `stats` y `similar` como subcomandos); `health check` y `health validate` (que daba el mismo informe que `health stats`) quedan como nombres anteriores, y `health` suma lo que sólo detectaba validate: respuesta corta o numérica sin respuestas y emparejamiento con menos de 2 pares (errores) y archivos sin preguntas (advertencia). `health` ya no escribe: `--clean-html` pasa a `fix clean-html`. `split -o DIR` reemplaza a `tree export` y `unify` (ahora con `--json`) a `tree collect`. `fix xml cdata` pasa a `fix format`, `fix xml rename` a `fix name-from-title` y `fix xml clean-tags` a `fix clean-tags`. Los nombres anteriores siguen funcionando, avisan por stderr y se van a retirar; el hook `voight-validate` queda igual a `voight-health`.
- **fix format-init**: la ayuda mostraba «la plantilla de  en» (rich se comía `[format]` como marcado).
- **code-chars**: ya no excluye a `code-indent`: `--to-normal` cambia sólo los símbolos y conserva la indentación `·` y los `↵`; `--sin-marcas` los quita como antes.
- **nombres anteriores retirados**: ya no se instalan los comandos `questions` ni `moodle-toolbox`, ni se leen `.questions.toml`, `~/.questions`, `QUESTIONS_DEBUG`, `QUESTIONS_PROVEEDOR`, `QUESTIONS_SIN_CACHE` ni `QUESTIONS_SIN_PROGRESO` (ahora `VOIGHT_*`); la caché pasa a `~/.cache/voight` y los hooks `questions-*` se quitaron. Se quitó `manual/plugins.md`, que describía un sistema de plugins que voight no tiene.
- **comandos**: sin duplicados. `health` absorbe `validate` y `analyze` (`health check`, predeterminado: `voight health RUTAS` funciona igual; `health validate`, `health stats`, `health similar`); `fix` absorbe `format`, `xml` y la revisión ortográfica (`fix format`, `fix xml cdata|clean-tags|rename`, `fix grammar`, antes `spellcheck`, `languagetool` y `grammar`). Los nombres anteriores quedan ocultos, avisan y se van a retirar. Los hooks de pre-commit usan los nombres nuevos.
- **format**: `--gaff` formatea el código C con gaff y lo vuelve a proteger; en los bloques ``` la última línea de código también lleva `↵`; en Moodle XML cada guarda ``` queda sola en su línea.
- **repositorio**: `INGCOM-UNRN/moodle-toolbox` pasa a `INGCOM-UNRN/voight` (GitHub redirige la URL vieja): instalación, hooks de pre-commit, acción de GitHub y documentación usan la URL nueva; el JSON de `--json` dice `"herramienta": "voight"`.
- **nombre**: la herramienta se llama **voight** (por el test Voight-Kampff): paquete `voight`, comando `voight`, configuración `.voight.toml` y `~/.voight/.env`, variables `VOIGHT_DEBUG` y `VOIGHT_PROVEEDOR`, hooks `voight-*`. Los nombres anteriores siguen funcionando: los comandos `questions` y `moodle-toolbox` avisan que se van a retirar; `.questions.toml`, `~/.questions`, `QUESTIONS_DEBUG`, `QUESTIONS_PROVEEDOR` y los hooks `questions-*` se siguen leyendo.

### Agregado

- **convert**: `html-to-md`, `xml-to-gift` y `gift-to-xml` recorren directorios recursivamente por defecto (`--no-recursive` para un nivel). Con un directorio o varias rutas, los conversores escriben cada archivo al lado del original o, con `-o DIR`, replicando el árbol; no pisan archivos existentes salvo `--forzar` y `-n` simula. `html-to-md` ya no marca como modificado (ni le quita el salto final a) un GIFT o Markdown sin HTML.
- **format**: toma todas sus opciones (`fullwidth`, `normal`, `marcas`, `indentacion`, `gaff`, `correct_first`) de la sección `[format]` del `.voight.toml` de la raíz del árbol, que ahora también puede llamarse `.voight`; `voight fix format-init [DIR]` crea la plantilla (o la agrega a un archivo existente sin `[format]`). Una opción explícita gana; un valor que no es booleano o `fullwidth` y `normal` juntos en el archivo son error.
- **unify / tree collect**: al fusionar Moodle XML, los diagramas mermaid (bloques ```` ```mermaid ````, `<pre class="mermaid">`) se renderizan con mermaid-cli y las imágenes con ruta relativa al archivo de la pregunta se incrustan como `<file>` base64 con referencias `@@PLUGINFILE@@`; los archivos fuente no cambian. `--no-incrustar` lo desactiva y `--diagramas svg` cambia el formato (PNG por defecto); `doctor` informa si está `mmdc`.
- **paridad GIFT/XML**: `validate`, `analyze stats` y `analyze similar` recorren repositorios con archivos `.gift` y `.xml` (y mezclados) sobre un parser de Moodle XML al modelo unificado; los duplicados se detectan también entre formatos.
- **health**: acepta archivos y directorios (`-r`) de ambos formatos con el mismo diagnóstico; agrega fracciones que Moodle rechaza al importar, respuesta única/múltiple, feedback por opción, cantidad de opciones y opciones repetidas, longitud relativa de las respuestas (correcta vs. distractores y sesgo a nivel banco), código sin proteger, backticks sin cerrar; `--clean-html` también en XML; `--min-opciones`, `--umbral-longitud`, `--max-items`.
- **format**: formatea Moodle XML (sangría, CDATA, comentarios) y `--correct-first` ordena por porcentaje en ambos formatos; `--fullwidth` agrega las marcas `·` (indentación) y `↵` (fin de línea), con `--sin-marcas` para omitirlas.
- **split**: divide archivos Moodle XML (un archivo por pregunta, con su categoría).
- **ai**: procesa GIFT y Moodle XML. El modelo recibe GIFT compacto (sin comentarios, categorías, estructura XML ni marcas `·`/`↵`, con el código en ASCII) y la respuesta se aplica sobre el original: en XML se conservan penalización, tags, `idnumber` y formatos. Valida cada respuesta (GIFT válido, mismo tipo y, en `improve`, misma cantidad de opciones) y si no, conserva el original. `--dry-run` muestra el prompt y el ahorro sin llamar a la API.
- **dedup**: elimina preguntas duplicadas (GIFT y XML) según un umbral configurable (`-s`, 0.95 por defecto). Sólo son duplicadas las del mismo tipo, con la misma respuesta correcta y con enunciados que también superan el umbral; conserva la más completa (o la primera) sin encadenar parecidos. Simula salvo `--aplicar`, que registra cada eliminación con las rutas completas en `--log` (TSV). `--tui` (extra `tui`, Textual) permite revisar los grupos lado a lado, con las diferencias resaltadas, y decidir cuáles eliminar.
- **ai --mode classify**: clasifica cada pregunta (GIFT o XML) con Jev de TypeSafe: nivel de Bloom (choice B1–B6) y dificultad del enunciado y de las respuestas (scores 1–5), en una solicitud por pregunta sin la retroalimentación. Escribe un comentario por pregunta (`// [bloom:B3-aplicar] [dificultad-enunciado:3.7/5] …` o `<!-- … -->`), saltea las ya clasificadas salvo `--reclasificar`, `--tags` agrega tags de Moodle y `config set-typesafe-key` guarda la clave.
- **health**: separa errores (lo que Moodle no importaría o importaría mal) de advertencias; sale con código 1 si hay errores y `--estricto` también falla con advertencias.
- **código**: un único módulo (`voight.core.codigo`) para fullwidth y marcas en GIFT y XML, con la forma normal de GIFT escapada y las variantes históricas (U+2007, U+037E) llevadas a `·` y `；`.
- **verify**: compila y ejecuta el código C y Java de las preguntas (gcc, javac) y compara la salida con la clave: avisa si la salida coincide con un distractor, si el código no compila, falla, no termina o tiene comportamiento indefinido (`--sanitizar`). `--estilo` revisa el código C con las reglas de la cátedra (ripley).
- **health**: distribución de Bloom y dificultad, blueprint categoría × Bloom y categorías sin niveles altos (de los comentarios de `classify`); señales de redacción (posición de la correcta, «todas/ninguna de las anteriores», negaciones sin resaltar, distractores débiles); campos de Moodle inconsistentes en una categoría (penalización, puntaje, numeración, mezcla); líneas `//` que GIFT descarta y bloques ``` sin lenguaje; `--csv` con una fila por pregunta y todas sus señales; `--json` y `--md` juntos escriben ambos.
- **health --tui**: interfaz de terminal para recorrer los hallazgos, ver cada pregunta en su archivo, abrirla en `$EDITOR` y aplicar los arreglos automáticos (proteger el código, etiquetar el lenguaje, limpiar HTML) a un archivo o a todos los del hallazgo.
- **ai**: modos `feedback` (completa sólo la retroalimentación que falta) y `distractors` (agrega distractores hasta `--opciones`, también cuando la correcta delata por su largo); proveedor configurable entre Gemini y Claude (`--proveedor`, `config set-provider`, `config set-anthropic-key`); estimación de tokens y costo (`--precio-entrada`, `--precio-salida`); caché de respuestas por contenido (`--sin-cache`).
- **ai --mode classify**: `--calibrar referencias.csv` mide la concordancia con una clasificación hecha por docentes (exacta, ±1 nivel, kappa, matriz, error de dificultad) sin escribir nada; `--revisar` abre una interfaz de terminal para corregir las clasificaciones con poca confianza (1–6 Bloom, +/- dificultad), que quedan como `manual` (reclasificar no las pisa) y se agregan a `--referencias`.
- **dedup**: `--confirmar-jev` confirma cada par con Jev y descarta los que no evalúan lo mismo; `--aplicar` guarda una copia completa de cada archivo modificado o borrado en `--respaldo` y `--restaurar ultimo` lo deshace sin pisar ediciones posteriores.
- **fix**: `code-lang` etiqueta el lenguaje de los bloques ``` (C o Java); `code-format` formatea el código C y Java con clang-format.
- **ui**: editor propio para cada tipo de pregunta de Moodle (numérica y calculadas con tolerancia, verdadero/falso, emparejamiento, ordenamiento, huecos por grupo; campos comunes y opciones en ensayo, cloze, arrastrar sobre imagen y emparejamiento aleatorio); al guardar se conserva lo que el editor no muestra.
- **ui**: filtro por cantidad de opciones (menos de / exactamente / más de N) en el árbol del visor web, con la cantidad de cada pregunta al lado de su nombre; la navegación recorre sólo las filtradas.
- **fix extension**: renombra `.xml` ↔ `.gift` según el contenido de cada archivo, sin pisar los existentes; `--json`.
- **format**: `--check` (sale con 1 si algo cambiaría) y `--diff`, para CI y pre-commit; `--json`.
- **moodle subir**: sube un banco a un curso de Moodle por servicio web (requiere el plugin `local_questions_importer_ws` en el sitio): convierte y unifica GIFT/XML, lo sube al área de borradores e importa con sus categorías.
- **configuración por banco**: `.questions.toml` en la raíz del repositorio con los valores por defecto de `health`, `format`, `dedup` y `ai`, y `[general] ignorar` para excluir rutas; las opciones de la línea de comandos tienen prioridad.
- **integración**: `.pre-commit-hooks.yaml` (format, health, validate) y una acción de GitHub (`uses: INGCOM-UNRN/moodle-toolbox@main`) que revisa la salud de lo que cambia en un PR, publica el informe en el resumen y en el PR, y falla ante errores.
- **cli**: `--desde <rev>` en `health`, `format`, `validate`, `verify` y `dedup` para procesar sólo lo cambiado desde una revisión git; `-n/--dry-run` en todos los comandos que escriben; alias en inglés de las opciones en castellano (`--apply`, `--keep`, `--strict`, `--since`…); barra de progreso en `health`, `classify` y `verify` cuando la salida es una terminal.

### Corregido

- **ui**: «Aplicar Fullwidth» y «Deshacer Fullwidth» convierten el código (antes protegían los bloques de código y cambiaban el texto de alrededor) con el mismo motor que `fix code-chars` (`f0ef754`).
- **config unset-key** borraba todo `~/.voight/.env` (también las claves de Claude, Jev y Moodle), y `tests/test_coverage_boost.py` lo ejecutaba sobre el directorio real del usuario en cada corrida de la suite. Ahora quita sólo la clave de Gemini y los tests usan un `VOIGHT_CONFIG_DIR` temporal.
- **fix code-format**: `--estilo allman` (u otro estilo de llaves) no cambiaba nada: clang-format no lo acepta como estilo y cada bloque fallaba en silencio. Ahora se aplica como `BreakBeforeBraces` sobre el estilo por defecto, y un estilo inválido termina con error.
- **health / fix code-lang**: con varios bloques ``` seguidos, el cierre de uno se tomaba por la apertura de otro (y se etiquetaba con un lenguaje equivocado); «código sin cerrar» ya no marca los backticks que están dentro de un bloque.
- **parser**: el formato «palabra faltante» (`El {=gato ~perro} maúlla.`) se leía como descripción y el rango numérico `{#1..5}` perdía la respuesta; al pasar a XML el rango se escribe como valor ± tolerancia.
- **ui**: guardar un XML desde el visor rompía el emparejamiento, perdía la tolerancia de las numéricas y calculadas y convertía los `<` del código en `&lt;`.
- **formatter**: el formato GIFT ya no corta preguntas con líneas en blanco en el código, no mezcla el código del enunciado con el bloque de respuestas ni une las líneas del código de una opción; `--correct-first` mueve el feedback junto a su opción.
- **code-chars**: el mapa de caracteres había perdido el NBSP y el `;` griego (entradas `" " → " "`), cada pasada agregaba una línea en blanco antes del cierre del bloque y en XML sólo se procesaba el CDATA.
- **parser**: las opciones con `\=`, `\~` o `\#` escapados ya no se parten.
- **xml cdata**: un `<text/>` vacío hacía que el contenido se extendiera hasta el próximo `</text>` y el XML quedaba inválido.
- **tree/unify (XML)**: el código con `<` o `&` producía XML inválido al exportar.
- **validate --json**: el progreso del escaneo de directorios ya no ensucia la salida.
- **health**: salía siempre con código 0; un banco vacío mostraba 100 % de cobertura; un directorio sin `-r` fallaba sin sugerir la opción.
- **ai**: con `--output`, los archivos de carpetas distintas con el mismo nombre se pisaban; los separadores `---` cortaban preguntas que los contenían.
- **ai**: los comentarios del XML (`<!-- question: … -->`) se perdían al escribir.
- **parser**: los títulos GIFT se desescapan (`::C\\: punteros::`).
- **analyze similar**: filtrado por prefijos exacto; un repositorio de 10 mil preguntas pasa de más de una hora a segundos.
- **parser**: una pregunta sin su `}` (o con llaves sin proteger en el código) ya no se traga las preguntas siguientes: la línea en blanco corta igual si lo que sigue es otra pregunta o una `$CATEGORY`.
- **parser**: escapes en preguntas numéricas y de emparejamiento; la retroalimentación de verdadero/falso se lee en el orden de Moodle (`{T#si-responde-mal#si-responde-bien}`).
- **convert**: conserva el crédito parcial de las respuestas cortas; serializa el XML sin desescapar el documento ni borrar líneas en blanco; `xml-to-gift` pasa por el modelo unificado sin pérdidas y protege también el enunciado de los cloze (antes una línea en blanco de un `<pre>` partía la pregunta); `html-to-md` cambia el formato sólo de los campos que convierte.
- **tree export / unify**: separan las preguntas como el parser (antes partían las que tenían líneas en blanco en el código), export toma el título del parser (un comentario `// CAT: …::` lo confundía), conserva los comentarios y exporta las preguntas sin título; unify protege las barras del código respetando los escapes de GIFT (`\\0` quedaba como dos barras).
- **split**: cada archivo GIFT resultante lleva su `$CATEGORY`.
- **analyze similar / dedup**: IDF suavizado; dos preguntas idénticas en un conjunto chico ya no quedan con similitud 0.
- **validate / analyze**: salen con código 1 cuando hay hallazgos.

### Cambiado

- `GiftAnalyzer` pasa a llamarse `AnalizadorBanco` (queda el alias); el lector de unidades vive en `voight.core.lector` (reexportado desde `voight.core.ai`).
- El contrato del modelo de preguntas pasa a 1.1.0: claves `metadata` (clasificación, con su `confianza`) y `moodle` (penalización, puntaje, mezcla, numeración, respuesta única).
- `health` lee y resuelve cada archivo una sola vez (≈13 % más rápido en bancos de miles de archivos).
- Se quitan los `main()` con argparse de `parser.py` y `validator.py` y `estandarizar_nombre_pregunta`, que no usaba ningún comando.

### Mantenimiento

- **ci**: ruff exige también F401 y F841; mypy sobre `src/questions/core`.
- **tests**: corpus sintético (`tests/data/corpus`) con invariantes de formato, conversión, unificación/exportación y salud; las mismas verificaciones corren sobre bancos reales con `QUESTIONS_BANCOS=/banco1:/banco2` (sólo lectura).

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`af62923`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`703388b`)
- **archivo**: quitar enlaces a scripts y documentos que ya no existen (N-ECO-17) (`ac4779e`)
- **instalacion**: instalar desde el repositorio y no con pip install questions (N-MOODLE-03) (`430349a`)
- incorporar manual de uso integral y referencia tecnica (moodle-toolbox) (`7c4a32f`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`e2d396b`)
- **deps**: mover google-genai al extra opcional ai y actualizar dependencias vulnerables (N-MOODLE-02) (`9bb92c4`)
