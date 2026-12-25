# Registro de uso: qué equipos usan qué

*Parte del [AI Enablement Toolkit](../../README.md). Versión en español del [usage tracker](../usage-tracker.md).*

Una fila por cada **equipo y herramienta**, en [`usage-tracker.csv`](../usage-tracker.csv). De un vistazo responde tres preguntas: dónde nunca empezó el uso, dónde se estancó y qué se está haciendo en cada caso. Actualice la fila después de cada entrevista, después de cada arreglo y en cada fecha de revisión (`review_date`).

El registro es por equipo. Mide la adopción, no a cada persona, y nunca lleva nombres.

> [!IMPORTANT]
> **Esta versión en español todavía no se ha probado con un equipo.** Los nombres de las columnas y los valores fijos del archivo CSV se dejan en inglés, porque el programa que lo revisa los espera así. Aquí se explica cada uno en español.

## Columnas

| Columna | Qué se escribe |
|---|---|
| `team` | El equipo descrito por su función, igual que en la hoja de diagnóstico ("equipo de soporte", no el nombre de la jefatura) |
| `tool` | Nombre de la herramienta |
| `access_given` | Fecha en que el equipo recibió acceso, `AAAA-MM-DD` |
| `users_with_access` | Cuántas personas del equipo tienen acceso |
| `first_real_use` | Fecha del primer uso para trabajo real, sin contar demostraciones ni pruebas. Vacía si no ha habido |
| `last_use` | Fecha del uso real más reciente que se conozca. Vacía si no ha habido |
| `users_regular` | Cuántas personas la usan para trabajo real al menos tantas veces como se presenta la tarea |
| `status` | Uno de los cinco valores de la tabla siguiente |
| `stall_class` | La causa según la hoja de diagnóstico: `tool`, `workflow`, `training`, `habit` o `undetermined`. Es **obligatoria** cuando `status` es `stalled` o `dropped`. En los demás casos puede ir vacía |
| `stall_ref` | Las filas de diagnóstico que lo respaldan, separadas por espacios, por ejemplo `S01 S04`. El resumen para dirección le da a cada una su propia línea |
| `next_action` | El siguiente paso concreto, por ejemplo "enviar feedback-02 al equipo de desarrollo" o "mostrar en 15 minutos la función de resumen" |
| `action_owner` | A quién le toca: `dev team` (equipo de desarrollo), `process owner` (responsable del proceso), `enablement` (quien da la capacitación y el apoyo) o `manager` (jefatura) |
| `review_date` | Cuándo volver a mirar la fila, `AAAA-MM-DD`. Déjela vacía si la revisión depende de que ocurra algo y no de una fecha, y diga en `next_action` qué se espera |
| `source` | De dónde salen las fechas y las cifras: `interview` (entrevista), `self-report` (lo que la persona reporta), `usage log` (el reporte de uso de la herramienta) o `estimate` (estimación). Si es una estimación, dígalo cada vez que repita la cifra. Para `usage log`, vea la [guía del reporte de uso](../usage-log-guide.md) (en inglés) |
| `synthetic` | `no` para equipos reales. `yes` solo para filas de ejemplo, que nunca se mezclan con resultados reales |

**Si solo se conoce el mes,** como pasa a menudo cuando la gente habla de memoria, escriba el primer día de ese mes. En ese caso `source` no puede ser `usage log`. Aclare "con precisión de mes" cada vez que repita la fecha.

## Valores de `status` (lista fija)

| Valor | Qué significa |
|---|---|
| `not started` · sin empezar | Tienen acceso y todavía no hay uso real |
| `trying` · probando | Hay algo de uso real, pero aún no es parte de cómo se hace la tarea |
| `regular` · habitual | Se usa casi siempre que se presenta la tarea |
| `stalled` · estancado | Se usaba y ahora se usa mucho menos, pero nadie ha decidido dejarla |
| `dropped` · abandonado | La gente la dejó y volvió a otra forma de hacerlo, o el equipo decidió no usarla |

El programa [`check_lists.py`](../../tools/check_lists.py) rechaza cualquier otro valor, así que una situación nueva obliga a decidir si cambia la lista, en vez de inventar una etiqueta para un solo caso. Si un caso real no calza, cambie a la vez la lista de esta página, la de la página en inglés y la del programa.

## Cómo leerlo

- **Cuente primero las filas `not started`.** Si nadie abrió la herramienta, el problema está en cómo se presentó (el acceso, el anuncio o la capacitación), y es el más barato de arreglar.
- **La adopción es `users_regular` de `users_with_access`.** Dé siempre los dos números y la fuente, por ejemplo "8 de 12, según entrevistas", y nunca un porcentaje solo.
- **Una fila no termina cuando sale el arreglo.** Termina cuando la siguiente revisión muestra que el estado cambió. Es el mismo seguimiento que pide el [reporte de un problema](reporte-de-problema.md).

*Los términos en español siguen el [glosario](../../literacy/glossary.md) del toolkit.*
