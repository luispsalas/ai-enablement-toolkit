# Hoja de diagnóstico: ¿por qué se estancó el uso?

*Parte del [AI Enablement Toolkit](../../README.md). Versión en español de la [diagnosis sheet](../diagnosis-sheet.md).*

Cuando una herramienta de IA nueva se usa poco, suele haber una de cuatro causas. Cada una se arregla de forma distinta y le toca a una persona distinta, así que importa más dar con la causa que describir el síntoma. Esta hoja convierte las notas de las entrevistas en filas clasificadas dentro de [`diagnosis-sheet.csv`](../diagnosis-sheet.csv).

**Una fila = un punto donde el uso se detuvo,** es decir, donde una o varias personas dejaron de usar la herramienta, nunca empezaron o volvieron a la forma de antes. También lleva fila lo que parecía un problema y no lo era (vea *No era un problema*, más abajo). De una conversación pueden salir varias filas. Si el mismo punto aparece en varias conversaciones, sigue siendo una sola fila, y `users_affected` cuenta a las personas.

> [!IMPORTANT]
> **Esta versión en español todavía no se ha probado con un equipo.** Los nombres de las columnas y los valores fijos del archivo CSV se dejan en inglés, porque el programa que lo revisa los espera así. Aquí se explica cada uno en español.

---

## Las cuatro causas

| Causa (valor en el CSV) | Qué significa | Qué la indica | Qué la descarta | A quién le suele tocar |
|---|---|---|---|---|
| **Herramienta** (`tool`) | La herramienta falla: da un error, se cierra, entrega algo equivocado o inservible, es demasiado lenta para la tarea, o faltan permisos | Usted puede **reproducir** la falla con los mismos pasos (prueba T1). Varias personas se topan con ella en el mismo punto. Se puede mostrar el mensaje de error o el resultado equivocado | A usted le funciona. O les funciona a unas personas y a otras no, con los mismos pasos, lo que suele indicar capacitación o permisos | **Equipo de desarrollo** (`dev team`), o el proveedor por medio de ese equipo |
| **Flujo de trabajo** (`workflow`) | La herramienta funciona, pero no calza con el trabajo: llega en el momento equivocado, obliga a pasarle algo a otra persona, entrega el resultado en otro formato o en otro lugar, o no cubre un paso | La persona sabe usarla y la usó, pero tiene que copiar, dar formato o volver a revisar para seguir con el paso siguiente. La forma de antes tiene menos pasos. La tarea pocas veces coincide con lo que la herramienta hace | Calza bien cuando alguien le muestra cómo (entonces es **capacitación**). Falla del todo (entonces es **herramienta**) | **Responsable del proceso** (`process owner`) |
| **Capacitación** (`training`) | La gente no sabe cómo usarla o cuándo: nunca se la mostraron, se la mostraron una sola vez o con otra tarea | "No sabía que podía…" (pregunta 9 de la entrevista). La usan quienes recibieron una demostración, y los demás no. Los errores vienen de usarla mal y desaparecen cuando alguien les muestra cómo | Saben usarla, lo dicen, y aun así no la usan (entonces es **costumbre** o **flujo de trabajo**). Les falla incluso a quienes saben (entonces es **herramienta**) | **Quien da la capacitación y el apoyo** (`enablement`) |
| **Costumbre** (`habit`) | Saben usarla y funciona, pero la forma de antes es más fácil o más conocida, y nada en el día les recuerda la nueva | "Lo hago como siempre". Ningún paso del proceso la pide (pregunta 15 de la entrevista). El uso subió después de la capacitación y luego fue bajando. Cuando la usan, les va bien | Usarla de verdad cuesta más o tarda más que la forma de antes (entonces es **flujo de trabajo**). No saben cómo (entonces es **capacitación**) | **Jefatura** (`manager`), que puede cambiar lo que se espera, junto con el **responsable del proceso** |

**Cuando la evidencia no alcanza para elegir,** escriba `undetermined` (sin determinar) y anote en `next_check` qué lo resolvería, por ejemplo "ver a P02 hacer la tarea" o "preguntarle a P04 si le mostraron la función de resumen". Una fila así es una pregunta abierta y no una quinta causa. El programa de revisión la rechaza si `next_check` está vacío.

**No era un problema** (`not a stall`). Hay cosas que parecen un tropiezo y no lo son. Quien cambia el plan varias veces después de revisar resultados reales está afinando su trabajo. Quien dejó un complemento genérico por otro que le sirve más tomó una decisión. Anótelo como `not a stall`, con los casos que lo muestran en `evidence` y lo que usted comprobó en `ruled_out`. Deje vacías `class_secondary` y `fix_owner`, porque no hay nada que arreglar. La fila existe para conservar el hallazgo y para que nadie vuelva a plantearlo. El programa rechaza una fila `not a stall` que nombre un responsable o una segunda causa.

**Puede haber dos causas a la vez.** Ponga en `class_primary` la que arreglaría primero y en `class_secondary` la otra. Una pareja frecuente es **capacitación y costumbre**: se lo mostraron una vez, nada se lo recuerda y el uso se fue perdiendo.

## Las pruebas

**T1. ¿Está dañada o resulta confusa? Reprodúzcalo antes de reportarlo.** Antes de escribir `tool` en una fila:

1. Siga usted los pasos de la persona, en la misma herramienta y con datos parecidos.
2. Si **también le falla**, es un problema de la herramienta. Escriba los pasos y el resultado, y ponga `reproduced = yes`.
3. Si **le funciona**, por ahora no es un problema de la herramienta. La persona hizo algo distinto, no conocía un paso o la herramienta confunde. Clasifíquelo como **capacitación** o **flujo de trabajo** y anote cuál fue la diferencia. Si la pantalla o el texto la llevaron a equivocarse, dígalo en `observation`. Que una herramienta *confunda* es un hallazgo válido para el equipo de desarrollo, pero se reporta como cambio de diseño y no como defecto.
4. Si **no puede** probarlo (no tiene acceso ni datos parecidos), ponga `reproduced = not possible` y use `undetermined` hasta que alguien pueda.

El programa rechaza una fila `tool` si `reproduced` no dice `yes`. Esa regla evita que una herramienta confusa se reporte como dañada.

**T2. Pregunte por la última vez y no por lo que pasa "normalmente".** Clasifique a partir de lo que la gente *hizo* (sección 2 de la entrevista) y no de lo que opina. "No sirve para nada" no demuestra nada. "Me dio los números del trimestre pasado, así que la dejé" sí.

**T3. Cuente personas, no menciones.** `users_affected` es el número de códigos de entrevista distintos que se toparon con ese punto, y `sources` los enumera. Léalo siempre como *n de las N personas entrevistadas*.

**T4. Fíjese en quién sí la usa.** Si algunas personas del mismo equipo la usan con frecuencia, pregúnteles qué hacen distinto. Ahí suele estar el arreglo.

## Columnas de `diagnosis-sheet.csv`

| Columna | Qué se escribe |
|---|---|
| `stall_id` | Número de la fila: `S01`, `S02`… en orden |
| `date` | Fecha en que se escribió la fila, `AAAA-MM-DD` |
| `tool` | Nombre de la herramienta |
| `team` | El equipo descrito por su función, igual que en el registro de uso |
| `observation` | Qué pasó, en una o dos oraciones sencillas: en qué paso se detuvieron y qué hicieron después |
| `evidence` | Lo que se dijo o se vio y apoya la causa. Con sus palabras, o textual solo con permiso y tal como está en las notas |
| `ruled_out` | Qué otra causa consideró y por qué la evidencia la descarta |
| `class_primary` | `tool`, `workflow`, `training`, `habit`, `undetermined` o `not a stall` |
| `class_secondary` | `tool`, `workflow`, `training`, `habit` o `undetermined`, o vacía. Siempre vacía con `not a stall` |
| `reproduced` | `yes` (sí), `no`, `not possible` (no se pudo) o `not applicable` (no corresponde), según la prueba T1. Tiene que ser `yes` cuando `class_primary` es `tool` |
| `users_affected` | Cuántas personas distintas se toparon con ese punto |
| `sources` | Sus códigos de entrevista, separados por espacios: `P01 P03` |
| `fix_owner` | `dev team`, `process owner`, `enablement` o `manager`. Vacía solo con `not a stall` |
| `next_check` | Qué resolvería una fila `undetermined`, o cómo sabrá que el arreglo funcionó |
| `feedback_ref` | El reporte donde se incluyó, si lo hay (por ejemplo, `feedback-01.md`) |
| `synthetic` | `no` para entrevistas reales. `yes` solo para filas de ejemplo inventadas, que nunca se mezclan con resultados reales |

El texto libre (`observation`, `evidence`, `ruled_out`, `next_check`) puede ir en español. El programa [`check_lists.py`](../../tools/check_lists.py) revisa todos los valores fijos. Ejecútelo antes de enviar algo.

*Sigue el [reporte de un problema](reporte-de-problema.md), una página por cada punto que alguien debe arreglar. Los términos en español siguen el [glosario](../../literacy/glossary.md) del toolkit.*
