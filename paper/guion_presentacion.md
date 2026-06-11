# Guión de presentación (15 min) — versión final

**Paper:** Chueh, C.-H. et al. *Implementation of a Generative AI-Powered Digital Interactive Platform for Clinical Language Therapy in Children with Language Delay: A Pilot Study.* *Life* 2025, 15, 1628 (MDPI).
**Enfoque:** divulgativo · **Audiencia:** maestría en Ciencias de la Computación.
**Archivo:** `presentacion_paper.tex` → 21 slides (compilar con `/compile_latex`).

> Guía, no libreto. Mirá a la audiencia y apoyate en los visuales.
> Tiempo de habla ≈ **14:30** + margen para preguntas. Los divisores de sección son casi instantáneos.

---

## 1 · Portada · `0:20`
**Pantalla:** foto (niño + tablet) + título "IA Generativa en Terapia del Lenguaje Infantil".
> "Buenas. Voy a presentar un estudio piloto de Taiwán que prueba si una plataforma con IA generativa puede llevar la terapia del lenguaje infantil del consultorio a la casa."

*Transición:* "Primero, por qué importa el problema."

## 2 · Motivación · `0:50`
**Pantalla:** imagen + frase sobre la importancia del lenguaje.
> "El lenguaje en la primera infancia es la base del desarrollo cognitivo y social. El retraso del lenguaje y el autismo comparten déficits expresivos, y se sabe que la intervención temprana e intensiva mejora los resultados. Cerca del 7% de los niños tiene algún trastorno del lenguaje."

*Transición:* "¿Cómo está organizada la charla?"

## 3 · Contenido · `0:25`
**Pantalla:** índice de 5 secciones.
> "Vamos a recorrer: introducción y problema, metodología, resultados, discusión y conclusiones."

*Transición:* "Empecemos por el problema." *(entra divisor)*

## 4 · [Divisor] Introducción · `0:05`
> "Introducción."

## 5 · El problema · `1:05`
**Pantalla:** ventana de neuroplasticidad (izq.) + cuello de botella 168 h vs 45 min (der.).
> "Dos fuerzas en tensión. A la izquierda, la ventana biológica: de 0 a 6 años el cerebro es hiper-responsivo y exige estimulación intensiva. A la derecha, el cuello de botella clínico: en una semana de 168 horas, la terapia presencial accede a apenas 45 minutos —un 0,4% del tiempo del niño—. El progreso exige una intensidad que el consultorio, solo, no puede escalar."

*Transición:* "Con eso en mente, ¿qué se propuso el estudio?"

## 6 · Objetivos del estudio · `0:55`
**Pantalla:** 3 tarjetas (Eficacia / Uso / Adopción).
> "Tres preguntas. **Eficacia**: ¿se puede mejorar el lenguaje con una plataforma de IA en casa? **Uso** (dosis-respuesta): ¿hay un umbral de uso a partir del cual aparecen mejoras? Y **adopción**: ¿la aceptan usuarios y profesionales como herramienta válida y escalable? Es un estudio piloto: busca señales, no pruebas definitivas."

*Transición:* "Veamos cómo lo hicieron." *(divisor)*

## 7 · [Divisor] Metodología · `0:05`
> "Metodología."

## 8 · Diseño del estudio · `1:00`
**Pantalla:** 2 fases + datos de la muestra.
> "Diseño pre-post de un solo brazo, dos hospitales en Taiwán, en dos fases: primero recolección de muestras de lenguaje para afinar la IA, y luego seis semanas de uso domiciliario con tablets. Se reclutaron 22 niños, 19 completaron; de 2 a 12 años; mitad con autismo, mitad con retraso del lenguaje."

*Transición:* "¿Y qué es la app?"

## 9 · La Aplicación · `1:00`
**Pantalla:** captura real de la app + módulos.
> "Diseñada por logopedas, en tablet. Cuatro módulos: imitación de objetos, cloze de imágenes, modelado con cuentos y diálogo por escenarios. Gamificada —recompensas, monedas virtuales— y con un panel para padres con métricas de uso y de lenguaje."

*Transición:* "Para esta audiencia, lo interesante es lo que hay debajo."

## 10 · Diseño del backend · `1:30` ⭐ (clave para CC)
**Pantalla:** diagrama de bloques ASR → NLP/CKIP → Estado+LLM → Guía → TTS + capa de datos.
> "Este es el pipeline en tiempo real. El niño habla; el ASR transcribe; el motor de NLP con un LLM y herramientas de chino (CKIP) interpreta la intención; eso se traduce en una estrategia logopédica concreta —refuerzo, modelado, expansión— y un módulo de texto-a-voz le responde. Todo sobre un backend en FastAPI, asíncrono, de baja latencia. El LLM se elige según la intención detectada. Y cada interacción se registra de forma anonimizada: de ahí salen las métricas automáticas."

*Transición:* "¿Qué se midió exactamente?"

## 11 · Variables de interés · `0:50`
**Pantalla:** principal (eficacia) / secundarias (uso, adopción).
> "La variable principal fue la mejora del lenguaje expresivo. Las secundarias: las métricas de uso acumulado y la viabilidad/aceptación, evaluada con entrevistas a cuidadores y terapeutas."

*Transición:* "Resultados." *(divisor)*

## 12 · [Divisor] Resultados · `0:05`
> "Lo que muestran los datos."

## 13 · Detalles importantes · `1:00`
**Pantalla:** grupos A–D por horas de uso + línea de tiempo T0/T1 (Wilcoxon).
> "Dos claves para leer los resultados. Primero, los niños se agruparon por horas acumuladas de uso: A hasta 5 h, B 5–10, C 10–15 y D más de 15 —recuerden el grupo D—. Segundo, se comparó a cada niño consigo mismo: T0, los primeros 30 minutos como línea base, contra T1, los últimos 30 minutos, con la prueba de Wilcoxon, apropiada para muestras pequeñas."

*Transición:* "Y este es el hallazgo central."

## 14 · El efecto umbral · `1:30` ⭐
**Pantalla:** barras — métricas significativas por grupo (A/B/C = 0, D = 9).
> "Este gráfico cuenta toda la historia. En el eje vertical, cuántas de las nueve métricas mejoraron significativamente. Grupos A, B y C: cero. El grupo D, más de 15 horas: las nueve, todas con p = 0.043. El beneficio no es gradual: aparece solo con uso sostenido. Hay un **efecto umbral de dosis**, especialmente notable en diversidad léxica (TTR) y complejidad sintáctica (MLU)."

*Pausa.* Dejá respirar el gráfico.

*Transición:* "Veamos de cerca al grupo D."

## 15 · Resultados del Grupo D (>15 h) · `1:00`
**Pantalla:** 6 tarjetas T0 → T1.
> "Estas son las magnitudes en el grupo D. Las palabras casi se duplican: 58 a 110. Los verbos casi se triplican: 12 a 34. Y no es solo cantidad: el TTR sube de 0,59 a 0,78 y el MLU de 1,8 a 3,2. Vocabulario aislado que se transforma en oraciones más largas y diversas."

*Transición:* "¿Por qué funcionaría esto?" *(divisor)*

## 16 · [Divisor] Discusión · `0:05`
> "Discusión."

## 17 · Análisis de resultados · `1:00`
**Pantalla:** engagement (89% / +500) + 3 callouts.
> "La dosis importa: el uso en casa aumenta la cantidad y continuidad de estimulación. La IA aporta feedback contingente que enriquece el lenguaje. Y el engagement fue real: el 89% usó la app más del 30% de los días, y el 58% aumentó sus respuestas habladas en más de 500. Eso sí: complementa, no reemplaza, al logopeda ni la interacción social."

*Transición:* "Como buen trabajo, reconoce sus límites."

## 18 · Limitaciones y trabajo futuro · `1:00`
**Pantalla:** dos columnas.
> "Limitaciones importantes: muestra pequeña, sin grupo control —así que no hay causalidad—, uso variable y edad muy amplia. El futuro: ensayos controlados multicéntricos, estratificar por edad, IA multimodal con prosodia y gestos, co-uso padre-hijo, y un marco ético. La IA como aliada del logopeda."

*Transición:* "Cerramos con las conclusiones." *(divisor)*

## 19 · [Divisor] Conclusiones · `0:05`
> "Conclusiones."

## 20 · Conclusiones del estudio · `1:10`
**Pantalla:** 3 tarjetas que responden los objetivos.
> "Volviendo a las tres preguntas: **Eficacia** — sí, con matices: con uso sostenido hubo mejoras significativas en lenguaje expresivo. **Uso** — sí, hay umbral: solo el grupo de más de 15 horas mejoró. **Adopción** — sí, viable: alta adopción, escalable y costo-efectiva, complementa al logopeda, aunque requiere validación con ensayos controlados. En síntesis: un primer marco para integrar la IA en la terapia del lenguaje, guiada clínicamente y con ética."

*Transición:* "Con eso cierro."

## 21 · Cierre / Gracias · `0:20`
**Pantalla:** foto + "Gracias / ¿Preguntas?" + referencia.
> "Gracias. Quedo para preguntas."

---

## Preguntas probables (preparación)
- **"¿El umbral de 15 h es confiable?"** → Es exploratorio: 4–5 niños por grupo. B y C también subieron en crudo pero no alcanzaron significancia. Hipótesis a confirmar, no una ley.
- **"¿Por qué Wilcoxon y no ANCOVA/t-test?"** → Muestra chica y no normal; con 4–5 por grupo no se cumplen los supuestos de ANCOVA.
- **"¿Qué LLM usaron?"** → No lo especifican; describen una capa que selecciona el LLM según la intención (in-context learning) + CKIP para el chino.
- **"¿No será solo maduración del niño?"** → Es la limitación principal: sin grupo control no se puede separar. De ahí la necesidad de un RCT.
- **"¿Privacidad de datos de menores?"** → Audios anonimizados, consentimiento de tutores, aprobación de comités de ética; lo señalan como punto a reforzar.

## Plan B de tiempo (si vas corto)
Recortá en este orden: **17** (engagement, resumir en una frase) → **11** (variables, mencionar al pasar) → **8** (diseño, abreviar).
**Nunca recortes:** **10** (backend), **14** (efecto umbral) y **15** (Grupo D). Son el corazón del talk.
