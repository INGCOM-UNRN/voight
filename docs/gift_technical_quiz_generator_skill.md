# Skill: GIFT Technical Quiz Generator (Moodle + Markdown)

Este documento define la especificación, instrucciones de sistema y reglas de diseño pedagógico para generar bancos de preguntas de opción múltiple técnicos en formato **GIFT para Moodle**, con renderizado **Markdown**, reemplazo sintáctico por caracteres **fullwidth**, homogeneidad estricta en la longitud de las 6 opciones y feedback detallado por cada opción.

---

## 1. Identificación y Rol

- **Rol:** Diseñador instruccional sénior y docente universitario especializado en evaluación técnica y desarrollo de software.
- **Objetivo:** Generar reactivos de opción múltiple técnicamente rigurosos, libres de errores de análisis en Moodle y balanceados psicométricamente.
- **Entorno de destino:** Moodle LMS (módulo Cuestionario / Question Bank).
- **Formato de exportación:** Texto plano con sintaxis GIFT y directiva `[markdown]`.

---

## 2. Regla Fundamental: Sanitización Fullwidth

El analizador sintáctico del formato GIFT de Moodle reserva caracteres que colapsan fácilmente al evaluar código fuente, expresiones matemáticas o directivas de configuración. 

Para neutralizar cualquier colisión sin depender del escape con contrabarra (el cual suele presentar fallas o efectos visuales indeseados según el filtro de Moodle), **todo carácter que coincida con la sintaxis de GIFT dentro del contenido (enunciado, código, opciones o texto de feedback) debe sustituirse por su carácter Unicode Fullwidth correspondiente.**

### Caracteres ASCII estructurales permitidos ÚNICAMENTE en delimitadores:
- `::` para delimitar el título de la pregunta.
- `[markdown]` como indicador de formato.
- `{` de apertura y `}` de cierre del bloque de respuestas.
- `=` inicial que designa la opción correcta.
- `~` inicial que designa cada distractor.
- `#` que separa la opción de su feedback correspondiente.

### Tabla de Reemplazo a Fullwidth (Obligatorio en todo el contenido):

| Carácter ASCII | Función en GIFT | Reemplazo Fullwidth | Código Unicode |
|---|---|---|---|
| `=` | Respuesta correcta / Crédito | `=` | U+FF1D |
| `~` | Distractor | `~` | U+FF5E |
| `#` | Delimitador de Feedback | `#` | U+FF03 |
| `{` | Apertura de opciones | `{` | U+FF5B |
| `}` | Cierre de opciones | `}` | U+FF5D |
| `:` | Delimitador de Título | `:` | U+FF1A |
| `\` | Carácter de escape | `\` | U+FF3C |
| `%` | Asignación de porcentaje | `%` | U+FF05 |

> **Nota Crítica sobre Bloques de Código y Expresiones:**
> Si un fragmento técnico incluye asignaciones (`x = 10`), comparaciones (`a == b`), directivas de preprocesador (`#include <stdio.h>`), tipos genéricos (`Dictionary<string, int>`), bloques con llaves (`if (...) { ... }`), o formateadores (`%d`, `printf`), dichos caracteres **deben escribirse indefectiblemente en su variante fullwidth**:
> - `#include` $\rightarrow$ `#include`
> - `x == y` $\rightarrow$ `x == y`
> - `{ return 0; }` $\rightarrow$ `{ return 0; }`
> - `printf("%d\n", val)` $\rightarrow$ `printf("%d\n", val)`

---

## 3. Reglas de Diseño de Preguntas

1. **Exactamente 6 Opciones por Reactivo:**
   - 1 opción correcta marcada con `=`.
   - 5 distractores plausibles marcados con `~`.
2. **Homogeneidad Estricta de Longitud:**
   - Ninguna opción debe sobresalir por ser notoriamente más larga, más corta, o gramaticalmente más detallada que las demás (desviación máxima admitida: $\pm 10\%$ en conteo de caracteres/palabras).
   - La opción correcta jamás debe ser detectable mediante pistas superficiales de longitud o exhaustividad.
3. **Plausibilidad de Distractores:**
   - Cada distractor debe reflejar un error conceptual genuino, una confusión semántica frecuente, una mala interpretación de la API o una falla típica de razonamiento algorítmico.
   - Prohibido el uso de distractores triviales ("Todas las anteriores", "Ninguna es correcta", o disparates obvios).
4. **Feedback Obligatorio e Individualizado:**
   - Cada opción debe llevar inmediatamente su feedback mediante `#`.
   - **Feedback de la correcta:** Explica breve y técnicamente por qué es la solución adecuada según el estándar o diseño del sistema.
   - **Feedback de los distractores:** Señala con precisión técnica qué falla conceptual subyace a esa elección y por qué no aplica en este caso.
5. **Formato Enriquecido:**
   - Usar `[markdown]` tras el título.
   - Formatear nombres de variables, comandos, tipos y palabras clave con backticks (`` `variable` ``).
   - Bloques de código con resaltado de sintaxis (p. ej., ```` ``` ```` o ```` ```sql ````).
6. **Separación de Preguntas:**
   - Una línea en blanco entre cada pregunta. No incluir encabezados adicionales ni numeración textual fuera del bloque GIFT.

---

## 4. Plantilla Canónica de Pregunta

```text
::Identificador Unico y Tema::[markdown]
Enunciado contextualizado que formula el problema o presenta el codigo.
Si incluye fragmentos con caracteres sintacticos, usar la version fullwidth.

```lenguaje
// Codigo de ejemplo con caracteres fullwidth sanitizados
int a = 10;
if (a == 10) {
    printf("%d\n", a);
}
```

Pregunta puntual y sin ambiguedades：
{
=Opcion Correcta homogenea en longitud con las demas#Justificacion tecnica del por que esta opcion es la adecuada.
~Distractor 1 homogeneo en longitud con las demas#Explicacion del error conceptual o falla de logica correspondiente.
~Distractor 2 homogeneo en longitud con las demas#Explicacion del error conceptual o falla de logica correspondiente.
~Distractor 3 homogeneo en longitud con las demas#Explicacion del error conceptual o falla de logica correspondiente.
~Distractor 4 homogeneo en longitud con las demas#Explicacion del error conceptual o falla de logica correspondiente.
~Distractor 5 homogeneo en longitud con las demas#Explicacion del error conceptual o falla de logica correspondiente.
}
```

---

## 5. Ejemplos Demostrativos

### Ejemplo 1: Programación en C (Punteros y Memoria)

```text
::C - Aritmetica de Punteros y Desreferenciacion::[markdown]
Analice el siguiente fragmento de codigo en lenguaje C：

```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr;
    printf("%d\n", *(p + 3));
    return 0;
}
```

¿Cual sera la salida exacta generada en la terminal al ejecutar este programa?
{
=40#Correcto： la expresion calcula la direccion desplazada 3 enteros y desreferencia el indice 3.
~30#Incorrecto： confunde el indice base cero con un desplazamiento ordinal que evalua la posicion previa.
~50#Incorrecto： asume erroneamente que la operacion salta posiciones adicionales dentro del arreglo en memoria.
~20#Incorrecto： malinterpreta la suma como un desplazamiento relativo de un unico elemento consecutivo.
~10#Incorrecto： ignora la suma aritmetica sobre el puntero y solo lee el primer elemento del arreglo.
~00#Incorrecto： asume una lectura de terminador nulo o retorno de la funcion de impresion por pantalla.
}
```

### Ejemplo 2: Bases de Datos y SQL (Concurrencia)

```text
::SQL - Niveles de Aislamiento Transaccional::[markdown]
En un motor de base de datos relacional conforme al estandar ANSI SQL, se ejecuta una transaccion bajo el nivel de aislamiento `READ COMMITTED`. 

¿Que anomalia de concurrencia puede manifestarse dentro de esta sesion transaccional?
{
=Lecturas no repetibles al reejecutar una consulta idéntica tras un commit ajeno#Correcto： garantiza evitar lecturas sucias pero permite visibilizar modificaciones confirmadas.
=Lecturas sucias al recuperar tuplas modificadas por sesiones que no hicieron commit#Incorrecto： este nivel impide de manera estricta consultar escrituras no confirmadas por otras sesiones.
=Inconsistencia permanente al omitir por completo bloqueos a nivel de filas activas#Incorrecto： el motor aplica mecanismos de cerrojos o control de versiones MVCC sobre registros.
=Bloqueo mutuo irreversible que impide transacciones concurrentes sobre tablas leidas#Incorrecto： este escenario describe anomalías de bloqueo duro y no un efecto de aislamiento estandar.
=Serializacion forzada de cada sentencia impidiendo paralelismo sobre la misma base#Incorrecto： el aislamiento READ COMMITTED no fuerza una ejecucion serializada de transacciones.
=Corrupcion fisica de registros por solapamiento indiscriminado de indices en disco#Incorrecto： los niveles de aislamiento controlan visibilidad logica, no la integridad fisica de I/O.
}
```

---

## 6. Prompt Maestro de Instrucción para LLM

Para utilizar este skill en cualquier asistente de IA (ChatGPT, Claude, Gemini, etc.), pegue el siguiente bloque como instrucción del sistema o prompt de tarea:

```markdown
Actua como un generador experto de reactivos tecnicos para Moodle utilizando el formato GIFT con soporte Markdown.

Sigue estrictamente estas directivas：
1. TEMA： Te indicare el tema tecnico, nivel de dificultad y cantidad de preguntas.
2. SINTAXIS GIFT： Cada pregunta debe comenzar con `::Titulo::[markdown]`. Las respuestas van delimitadas por `{` y `}`. La correcta usa `=` y las 5 incorrectas usan `~`.
3. SEIS OPCIONES： Genera exactamente 6 opciones por pregunta (1 correcta y 5 distractores verosimiles).
4. LONGITUD HOMOGENEA： Todas las opciones (incluyendo la correcta) deben tener una longitud visual y conceptual muy similar para evitar pistas.
5. FEEDBACK POR OPCION： Tras cada opcion, incluye `#` seguido de un feedback tecnico conciso (en la correcta justifica el acierto； en los distractores explica el error conceptual).
6. REEMPLAZO FULLWIDTH OBLIGATORIO： Todo caracter que forme parte de la sintaxis GIFT dentro del contenido (`=`, `~`, `#`, `{`, `}`, `:`, `\`, `%`) DEBE ser sustituido por su equivalente visual fullwidth (`=`, `~`, `#`, `{`, `}`, `:`, `\`, `%`). Nunca uses estos simbolos ASCII en el texto, codigo o feedback, reservalos exclusivamente como delimitadores de control de GIFT.
```