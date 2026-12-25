# Tarjeta de prompts

*Parte del [AI Enablement Toolkit](../../README.md). Versión en español de la [prompt quick-reference card](../prompt-card.md).*

Una página para tener a mano junto a cualquier chat de IA: cómo pedir y qué hacer antes de confiar en la respuesta. Resume la sección de prompts de la [presentación de alfabetización en IA](../deck/) (diapositivas 14 y 15), donde los ejemplos están desarrollados.

## Antes de escribir

- **El modelo solo sabe lo que usted le dice.** Salvo que la herramienta tenga memoria o instrucciones guardadas, cada conversación empieza de cero. Antes de enviar, pregúntese si una persona capaz, que no conoce su trabajo, podría hacer la tarea solo con ese mensaje. Si tendría que preguntarle algo, agregue la respuesta.
- **Ponga solo los datos que esa herramienta puede recibir.** La página de [uso aceptable](../../governance/acceptable-use.md) (en inglés) dice qué datos van en cada tipo de herramienta. Si la tarea funciona sin nombres ni cifras reales, déjelos fuera.
- **Elija el modo según la tarea,** si la herramienta lo permite. Para reescribir, resumir o dar formato suele bastar un modo rápido. Pruebe un modo de razonamiento, más lento, cuando la tarea tenga varios pasos, información poco clara u opciones que comparar. Es lo que recomiendan dos proveedores para sus propios modelos ([OpenAI](https://developers.openai.com/api/docs/guides/reasoning-best-practices) y [Anthropic](https://platform.claude.com/docs/en/build-with-claude/effort), en inglés). Que tarde más no significa que haya comprobado la respuesta.

## Cómo pedir

Copie el modelo y llene solo los campos que eviten un malentendido. Cuanto más delicada sea la tarea, más explícito debe ser el contexto.

```
Contexto: Trabajo en [área / empresa / sector]. El objetivo es [propósito]. [Quién] usará el resultado para [decisión o siguiente paso].
Tarea: [una instrucción clara y específica]
Restricciones: [extensión, tono, formato, qué dejar fuera]
Resultado esperado: [tabla, lista, párrafos, borrador]. Está terminado cuando tenga [lo que debe contener].
Rol (opcional): Escribe como [perfil], para [público].
```

**Por qué el rol va al final.** Parece que pedirle al modelo que actúe como experto debería hacerlo más exacto. En una prueba controlada con seis modelos no fue así: los perfiles de experto no dieron una mejora constante en preguntas difíciles de opción múltiple sobre ciencia, ingeniería y derecho ([Basil et al., 2025](https://arxiv.org/abs/2512.05858), en inglés). Use el rol para el tono y el público. Lo que afecta la exactitud va en la tarea y en las restricciones.

**Antes y después** (de la presentación):

| Prompt débil | Con contexto |
|---|---|
| Resume esta reunión. | Resume esta transcripción para el equipo directivo. Incluye: decisiones, responsables y próximos pasos con fecha. Tres secciones con título. Máximo media página. |

## Tres costumbres

1. **Dé el contexto desde el principio.** No suponga que el modelo conoce su organización.
2. **Trate la primera respuesta como un borrador.** Pida cambios, como una versión más corta u otro tono. Si la respuesta defiende una postura, pida también el mejor argumento en contra. Eso le da más elementos para pensar, pero no comprueba los datos.
3. **Deje fuera los datos que la tarea no necesita.** Un ejemplo genérico o anonimizado suele servir igual.

## Antes de confiar en la respuesta

- **Marque los pocos datos, cifras o fuentes** de los que depende su siguiente paso.
- **Compruebe cada uno en su fuente.** Preguntarle a la misma IA si tenía razón no es comprobar.
- **Diga qué comprobó** y qué está dando por cierto cuando entregue el trabajo.

La rutina completa, y qué hacer cuando no puede comprobar algo por su cuenta, está en [Reviewing AI output](../reviewing-ai-output.md) (en inglés).

*Los términos en español siguen el [glosario](../glossary.md) del toolkit. Concepto relacionado, en inglés:* [Prompt Engineering](https://luispsalas.github.io/applied-ai-concepts/concepts/prompt-engineering.html)
