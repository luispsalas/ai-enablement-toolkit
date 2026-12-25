# Reporte de un problema: un problema, una página

*Parte del [AI Enablement Toolkit](../../README.md). Versión en español de la [feedback page](../feedback-template.md).*

Una página por cada problema, escrita para el equipo que puede arreglarlo. Debe bastar para actuar sin convocar una reunión y seguir entendiéndose tres meses después. Copie lo que está debajo de la línea en un archivo llamado `feedback-NN.md` (`feedback-01.md`, `feedback-02.md`…) y llene todas las secciones. Si no puede llenar alguna con honestidad, explique ahí mismo por qué, en vez de borrarla.

> [!IMPORTANT]
> **Esta versión en español todavía no se ha probado con un equipo.** El programa que arma el informe de estado ([`build_reports.py`](../../tools/build_reports.py)) lee algunas partes de esta página. Por eso el título, la primera columna de las tablas y los valores fijos se dejan en inglés, y la última columna los explica. Todo lo demás puede ir en español. El informe que arma el programa sale en inglés.

---

**Feedback NN — [título corto del problema]**

| | | En español |
|---|---|---|
| Tool | [nombre y versión o fecha, si se conoce] | Herramienta |
| Raised by / date | [iniciales] · AAAA-MM-DD | Quién lo reporta y cuándo |
| For (fix owner) | dev team · process owner · enablement · manager | A quién le toca: equipo de desarrollo, responsable del proceso, quien da la capacitación y el apoyo, o jefatura |
| Class | tool · workflow · training · habit (fila `S..` de la hoja de diagnóstico) | Causa: herramienta, flujo de trabajo, capacitación o costumbre |
| Reproduced by the person raising it | yes · no · not possible · not applicable | Si quien reporta pudo reproducirlo: sí, no, no se pudo o no corresponde |
| Status | open · fix planned · shipped · checked | Estado: abierto, arreglo planeado, arreglo publicado o arreglo comprobado |

## 1. Qué pasa

Qué hace la gente, dónde se detiene y qué hace en su lugar. De dos a cuatro oraciones sencillas, todavía sin interpretar.

## 2. A quién le pasa y cómo lo sabemos

- **n:** [número] de [número] personas entrevistadas (códigos: `P01 P03`), en [equipo].
- **Cómo se llegó a ellas:** [por ejemplo, entrevistas con todas las personas que recibieron acceso el primer mes, o con quienes respondieron a una invitación]. Diga si son pocas o si se ofrecieron por su cuenta.

## 3. Evidencia

- **Pasos para reproducirlo** (si falla la herramienta: cada paso, los datos que se usaron, qué se esperaba y qué pasó):
  1. …
- **Lo que dijo la gente:** con las palabras de usted. Una cita textual va entre comillas, solo con permiso de la persona, y debe coincidir exactamente con las notas de la entrevista.
- **Qué se descartó:** [por ejemplo, "no es capacitación: a P01 le mostraron la función y aun así le dio el error"].

## 4. Impacto

Lo que cuesta hoy: tiempo, trabajo repetido, una tarea que se sigue haciendo como antes, o un riesgo (por ejemplo, resultados que se usan sin revisar). Dé cifras solo si alguien las observó o las reportó, y diga cuál de las dos.

## 5. Cambio que se pide

Un solo cambio, tan concreto que se pueda calcular el esfuerzo. Si son varios, escriba una página para cada uno o póngalos aquí por orden de prioridad.

- **Cambio:** …
- **Responsable:** …
- **Cómo sabremos que funcionó:** una señal que se pueda ver, por ejemplo "P01 y P03 terminan la tarea en la herramienta sin pasarse a la hoja de cálculo", o "el equipo pasa de `stalled` a `regular` en el registro de uso en cuatro semanas".

**Prioridad** (para que quien arregla pueda comparar esta página con las demás):

| Input | Value | En español |
|---|---|---|
| Reach | [n] de [N] personas entrevistadas; [equipos] | Alcance, tomado de la sección 2 |
| Impact | high · medium · low | Impacto alto, medio o bajo, tomado de la sección 4. Diga si se observó, si alguien lo reportó o si es una estimación |
| Effort | small · medium · large · not estimated yet | Esfuerzo pequeño, mediano, grande o sin calcular. Lo calcula quien arregla, nunca quien entrevista |
| **Priority** | high · medium · low · not set | Prioridad alta, media, baja o sin definir, según la regla siguiente |

Ordene primero por impacto y después por alcance. Si hay empate, va antes lo que requiera menos esfuerzo. Un riesgo (resultados equivocados que se usan sin revisar, o datos que llegan a donde no deben) siempre es alto, sin importar a cuántas personas alcance. **Nunca ponga una prioridad sin los otros tres datos.** Déjela en `not set` mientras la causa sea `undetermined`, porque todavía no se sabe a quién le toca ni cuánto esfuerzo requiere.

## 6. Seguimiento (se llena cuando ya se publicó el arreglo)

| | | En español |
|---|---|---|
| Fix shipped on | AAAA-MM-DD (versión o referencia del cambio) | Fecha en que se publicó el arreglo |
| Checked on | AAAA-MM-DD, por [iniciales] | Fecha en que se comprobó y quién lo hizo |
| What was checked | [se repitieron los pasos de la sección 3, se pidió a P01 y P03 que hicieran la tarea, se leyó el registro de uso] | Qué se comprobó |
| Result | fixed · partly fixed · not fixed · could not check (diga por qué) | Resultado: arreglado, arreglado en parte, sin arreglar o no se pudo comprobar |
| Usage after | la fila del registro antes y después, con fechas y n | Uso después del arreglo |
| Next | close · reopen with a new page · watch until [fecha] | Qué sigue: cerrar, abrir una página nueva o seguir observando hasta una fecha |

Una página **se cierra solo cuando la sección 6 está llena**. Que el arreglo se haya publicado no quiere decir que el problema esté resuelto. El seguimiento comprueba que el cambio les llegó a las personas que estaban detenidas.
