# PC-Assistant # # PC Assistant: ayudante de IA para problemas del ordenador

## Resumen (Summary)

PC Assistant es una idea de asistente de IA que ayudaría a detectar problemas comunes del ordenador y explicaría cómo solucionarlos paso a paso, con lenguaje sencillo. Es solo una propuesta, no está programada. Construir un proyecto de curso de IA.

## Contexto (Background)

Casi todo el mundo ha tenido alguna vez un ordenador que va lento, que no se conecta al wifi, que no enciende la impresora o que muestra un error que no se entiende. Estos problemas ocurren con mucha frecuencia, sobre todo en casas, institutos y pequeñas empresas donde no hay un técnico informático siempre disponible.

El problema es que muchas personas no saben qué buscar ni qué pasos seguir. Buscan en internet, encuentran respuestas muy técnicas o contradictorias y acaban probando cosas al azar, lo que a veces empeora la situación. Por eso es importante tener ayuda clara y ordenada.

Mi motivación personal es que estudio Sistemas Microinformáticos y Redes y quiero dedicarme a arreglar y mantener equipos. Familiares y amigos me preguntan muchas veces qué le pasa a su ordenador, y pensé que una herramienta de IA podría ayudar a explicar las soluciones de forma sencilla, y también a aprender a mí.

## Cómo se utiliza (How is it used?)

La idea es que la persona describa su problema con sus propias palabras, por ejemplo: "mi portátil tarda mucho en arrancar" o "no tengo internet pero el móvil sí se conecta". PC Assistant haría unas preguntas cortas para entender mejor el caso y después:

1. Propondría las causas más probables, de la más común a la menos común.
2. Daría una solución paso a paso, con instrucciones sencillas.
3. Avisaría cuando el problema parezca grave (por ejemplo, un posible fallo del disco duro) y recomendaría acudir a un técnico.
4. Explicaría brevemente por qué ocurre el problema para que la persona aprenda.

Podrían usarlo:

- Personas mayores o principiantes que no saben de informática.
- Estudiantes y familias que usan el ordenador en casa.
- Pequeños negocios sin servicio técnico.
- Alumnos de informática que quieran practicar el diagnóstico de averías.

Algunos ejemplos de situaciones son el ordenador lento, la falta de conexión a internet, programas que se cierran solos, pantallas que no dan imagen o dispositivos USB que no se reconocen.

## Fuentes de datos y técnicas de IA (Data sources and AI methods)

Este proyecto es solo una idea. No tengo ninguna base de datos propia ni una herramienta funcionando. Esto es lo que se necesitaría para hacerla realidad:

**Datos necesarios**

- Descripciones de problemas informáticos escritos por usuarios, con su causa y su solución.
- Guías oficiales de ayuda de fabricantes y sistemas operativos.
- Listas de mensajes de error y su significado.
- Preguntas y respuestas de foros técnicos, usadas solo si su licencia lo permite.

**De dónde podrían obtenerse**

- Documentación oficial pública de Microsoft, de fabricantes de equipos y de proyectos de software libre, respetando sus condiciones de uso.
- Casos reales aportados con permiso por técnicos o por el profesorado.
- Casos creados por mí y revisados por un profesor o profesional.

**Técnicas de IA que se podrían utilizar**

- **Procesamiento del lenguaje natural:** para entender lo que el usuario escribe con sus propias palabras.
- **Clasificación:** para decidir a qué tipo de problema se parece el caso (red, rendimiento, hardware, software...).
- **Modelos de lenguaje:** para redactar explicaciones claras paso a paso.
- **Sistema basado en reglas:** para que las respuestas sobre seguridad sean fijas y revisadas por una persona, y no inventadas por la IA.

## Desafíos (Challenges)

- **Errores del diagnóstico:** muchos problemas se parecen entre sí y la IA podría proponer una causa equivocada.
- **Falta de información:** la herramienta no puede ver el ordenador. Solo conoce lo que el usuario cuenta, y a veces lo cuenta mal o incompleto.
- **Respuestas inventadas:** los modelos de lenguaje pueden dar instrucciones que suenan bien pero son falsas, por lo que habría que revisarlas.
- **Riesgo de seguridad:** un consejo equivocado podría borrar archivos o dejar el equipo desprotegido. Siempre se debería avisar de hacer una copia de seguridad antes.
- **Privacidad:** el usuario no debería escribir contraseñas ni datos personales, y los datos que se recojan tendrían que tratarse con cuidado.
- **Datos que cambian:** los sistemas y programas se actualizan, así que las soluciones pueden quedarse anticuadas.
- **Lo que no puede solucionar:** averías físicas (componentes rotos), problemas que necesitan abrir el equipo o ataques graves de virus, que requieren un técnico.

## Qué sigue (What next?)

Si algún día se quisiera desarrollar, los pasos podrían ser:

1. Aprender más sobre IA y programación (por ejemplo, Python) durante mis estudios.
2. Hacer una versión muy sencilla con un árbol de preguntas y respuestas, sin IA, para probar la idea.
3. Reunir un conjunto de problemas frecuentes con la ayuda de profesores y técnicos.
4. Probar con personas reales y mejorar las respuestas según sus opiniones.
5. Añadir después técnicas de IA, como el procesamiento del lenguaje natural.
6. Ampliarlo a más sistemas (Windows, Linux, móviles) y a problemas de redes.

Para ello necesitaría tiempo, más conocimientos, datos fiables y la ayuda de personas con experiencia.

## Agradecimientos (Acknowledgments)

- Este proyecto es el trabajo final del curso gratuito **Building AI**, creado por la Universidad de Helsinki y Reaktor.
- La idea nace de mis estudios de Sistemas Microinformáticos y Redes y de problemas informáticos cotidianos que he visto en mi entorno.
- Agradezco a mi profesorado el apoyo recibido.
- No se ha utilizado código, imágenes ni datos de otras personas. Este documento se ha preparado con ayuda de un asistente de IA (Claude, de Anthropic) y lo he revisado yo.
