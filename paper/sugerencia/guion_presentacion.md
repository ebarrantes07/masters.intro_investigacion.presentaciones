# Guión de presentación (15 min)

**Paper:** *Implementation of a Generative AI-Powered Digital Interactive Platform for Clinical Language Therapy in Children with Language Delay: A Pilot Study* — *Life* 2025, 15, 1628 (MDPI).
**Enfoque:** divulgativo · **Audiencia:** maestría en Ciencias de la Computación.
**Archivo de slides:** `presentacion_paper.tex` (18 slides, compilar con `xelatex`, 2 pasadas).

> El guión es una **guía**, no un libreto para leer. Mirá a la audiencia, apoyate en los visuales.
> Tiempo de habla objetivo: **~14 min** + 1 min de margen para preguntas.

---

## Slide 1 — Portada · `0:30`

**En pantalla:** captura real de la app + título.

> "Buenas. Hoy traigo un estudio piloto de Taiwán que se hace una pregunta muy concreta: ¿se puede usar IA generativa para llevar la terapia del lenguaje infantil del consultorio a la casa? Lo que ven a la izquierda es la app real del estudio."

*Transición:* "Primero, por qué esto importa."

---

## Slide 2 — Motivación · `0:45`

**En pantalla:** frase grande sobre la ventana crítica.

> "El lenguaje en la primera infancia se construye en una ventana de neuroplasticidad que no vuelve a abrirse. Dos grupos clínicos frecuentes —retraso del lenguaje y trastorno del espectro autista— comparten déficits en el lenguaje expresivo. Y sabemos que intervenir temprano e intensivamente, antes de los seis años, mejora los resultados a largo plazo."

*Transición:* "El problema es que la terapia tradicional choca con un límite estructural."

---

## Slide 3 — El problema · `1:05`

**En pantalla:** comparación intensidad consultorio vs. casa + 3 callouts.

> "La terapia de consultorio son una o dos sesiones de media hora por semana. La intensidad y la frecuencia importan, pero el consultorio las limita por diseño. ¿Y por qué no se practica más en casa? Por barreras del cuidador: tiempo, falta de formación, y falta de una guía que le diga qué hacer. Ahí está la oportunidad: un modelo domiciliario, escalable y personalizado. Y aquí entra la IA generativa."

*Transición:* "El estudio se planteó tres objetivos."

---

## Slide 4 — Objetivos · `1:00`

**En pantalla:** 3 tarjetas (Principal / Secundario 1 / Secundario 2).

> "El objetivo principal: ¿mejora el lenguaje expresivo usando la app en casa durante seis semanas, comparando antes y después? Dos secundarios: si existe una relación dosis-respuesta —un umbral de uso—, y si la herramienta es viable y aceptada en el hogar. Y algo importante que verán repetirse: esto es un **estudio piloto de viabilidad**. Busca señales, no pruebas definitivas."

*Transición:* "Veamos cómo lo hicieron."

---

## Slide 5 — Divisor: Metodología · `0:10`

> "Metodología."

---

## Slide 6 — Diseño del estudio · `1:05`

**En pantalla:** 2 fases (pipecards) + 4 statcards.

> "Es un diseño pre-post de un solo brazo, en dos hospitales de Taiwán, en dos fases. En la Fase I, los logopedas recogieron muestras de lenguaje —2000 audios— para afinar el sistema de IA. En la Fase II, las familias se llevaron tablets con la app durante seis semanas, con capacitación y seguimiento semanal. Se reclutaron 22 niños, 19 completaron; de 2 a 12 años; cerca de la mitad con autismo y la otra mitad con retraso del lenguaje."

*Transición:* "¿Y qué es exactamente la app?"

---

## Slide 7 — La intervención: la app · `1:20`

**En pantalla:** captura real de la app + módulos + gamificación.

> "Esta es la app, diseñada por logopedas y desplegada en tablet. Tiene cuatro módulos: imitación de objetos, cloze de imágenes —que es lo que ven en pantalla, completar la frase con la imagen correcta—, modelado con cuentos y diálogo por escenarios. Está gamificada: animaciones, recompensas, monedas virtuales; e incluye un descanso forzado cada 30 minutos para controlar el tiempo de pantalla. Y hay un panel para padres con métricas de uso y de lenguaje."

*Transición:* "Para una audiencia de computación, lo interesante es lo que pasa por debajo."

---

## Slide 8 — Cómo funciona la IA · `1:30`  ⭐ (clave para CC)

**En pantalla:** diagrama de pipeline ASR → NLP/LLM → TTS.

> "Acá está el pipeline en tiempo real. El niño habla; un módulo de reconocimiento de voz —ASR— transcribe; el núcleo de NLP con un LLM y herramientas de chino (CKIP) interpreta la intención y genera la respuesta del diálogo; esa respuesta se convierte en una estrategia logopédica concreta —refuerzo positivo, modelado, expansión—; y un módulo de texto-a-voz le responde al niño. Todo en línea, sobre un backend en FastAPI. Y cada interacción se registra: de ahí salen automáticamente las métricas de lenguaje, sin que nadie las transcriba a mano."

*Nota:* si la audiencia es muy técnica, podés mencionar el "in-context learning" para elegir el LLM según la intención detectada.

*Transición:* "¿Y cómo midieron si funcionaba?"

---

## Slide 9 — Cómo se midió · `1:05`

**En pantalla:** grupos de uso A–D + métricas de lenguaje.

> "Dos cosas. Primero, estratificaron a los niños por horas de uso acumuladas: grupo A hasta 5 horas, B de 5 a 10, C de 10 a 15, y D más de 15 horas. Recuerden el grupo D. Segundo, las métricas de lenguaje: total de palabras, diversidad léxica con el TTR —la proporción de palabras distintas—, sustantivos y verbos, y el MLU, la longitud media del enunciado, que es un proxy de complejidad sintáctica. Compararon cada niño consigo mismo: primeros 30 minutos contra últimos 30 minutos, con un test no paramétrico apropiado para muestras chicas."

*Transición:* "Resultados."

---

## Slide 10 — Divisor: Resultados · `0:10`

> "Lo que muestran los datos."

---

## Slide 11 — Muestra y línea base · `0:45`

**En pantalla:** 4 statcards.

> "19 niños, edad media 5 años y medio, 4 o 5 por grupo. El dato importante de validez: en la línea base no había diferencias significativas entre grupos. Es decir, todos partían parejos, así que lo que veamos después no se explica por el punto de partida."

*Transición:* "Y este es el resultado central."

---

## Slide 12 — Resultado clave: el efecto umbral · `1:40`  ⭐

**En pantalla:** gráfico de barras — métricas significativas por grupo (A,B,C=0; D=9).

> "Este gráfico cuenta toda la historia. En el eje vertical: cuántas de las nueve métricas mejoraron de forma estadísticamente significativa. Grupos A, B y C: cero. Cero mejoras significativas. El grupo D, más de 15 horas de uso: las nueve, todas con p igual a 0.043. O sea, el beneficio no aparece poco a poco: aparece solo cuando el uso es sostenido. Hay un **efecto umbral de dosis**. Por debajo de 15 horas, no se detecta señal; por encima, mejora todo."

*Pausa.* Dejá respirar el gráfico un segundo.

*Transición:* "Miremos de cerca qué le pasó al grupo D."

---

## Slide 13 — Zoom al Grupo D: antes vs. después · `1:20`

**En pantalla:** barras T0/T1 (palabras, sustantivos, verbos) + TTR y MLU.

> "Estas son las medianas del grupo D, inicio contra final. Las palabras casi se duplican: de 58 a 110. Los verbos casi se triplican: de 12 a 34. Y no es solo cantidad: el TTR sube de 0.59 a 0.78 —vocabulario más diverso— y el MLU de 1.8 a 3.2 —frases más largas y complejas—. Mejora la cantidad, la diversidad y la estructura, a la vez."

*Transición:* "Si me tengo que llevar una sola frase…"

---

## Slide 14 — Hallazgo central (cita) · `0:35`

**En pantalla:** cita grande.

> "…es esta: solo los niños con uso sostenido, más de 15 horas, mostraron mejoras significativas. La herramienta sirve, pero la dosis es la que marca la diferencia."

*Transición:* "¿Por qué funcionaría el uso sostenido?"

---

## Slide 15 — Engagement y discusión · `1:00`

**En pantalla:** 2 statcards (89%, 58%) + callouts.

> "Dos datos de uso: el 89% de los niños usó la app más del 30% de los días, y el 58% aumentó sus respuestas habladas en más de 500. La hipótesis de los autores es que el feedback contingente y el diálogo adaptativo de la IA generan producción más rica. Un punto que recalcan, y me parece honesto: la plataforma **complementa**, no reemplaza, ni al logopeda ni a la interacción social del niño."

*Transición:* "Como buen trabajo, reconoce sus límites."

---

## Slide 16 — Limitaciones · `1:00`

**En pantalla:** 4 callouts + cierre.

> "Y son límites importantes. Muestra pequeña y desigual, 4 o 5 por grupo: poca potencia estadística. No hay grupo control, así que no se puede afirmar causalidad —el avance podría deberse en parte a la maduración natural del niño—. El rango de edad es enorme, de 2 a 12 años. Y no recogieron feedback cualitativo de las familias. Por eso los propios autores lo enmarcan como señal preliminar, y el siguiente paso lógico son ensayos controlados aleatorizados."

*Transición:* "Cerremos con las ideas para llevarse."

---

## Slide 17 — Conclusiones · `1:00`

**En pantalla:** 3 tarjetas.

> "Tres cosas. Uno: es viable —una plataforma con IA generativa puede extender la terapia del lenguaje al hogar—. Dos: la dosis importa, hay un efecto umbral en las 15 horas. Y tres: lo que sigue es validarlo con ensayos controlados y diseñar la app para sostener el uso en el tiempo. La idea de fondo: IA como aliada del logopeda y del cuidador, no como reemplazo."

*Transición:* "Con eso cierro."

---

## Slide 18 — Cierre / Q&A · `0:20`

**En pantalla:** Gracias + referencia.

> "Gracias. Quedo para preguntas."

---

## Preguntas probables (preparación)

- **"¿100% confiable el efecto umbral?"** → No. Con 5 niños por grupo, el umbral de 15 h es exploratorio; B y C también subieron en números crudos, pero no alcanzaron significancia. Es una hipótesis a confirmar, no una ley.
- **"¿Por qué Wilcoxon y no una t-test / ANCOVA?"** → Muestra chica y no normal; los autores descartan ANCOVA explícitamente porque sus supuestos no se sostienen con n=4–5.
- **"¿Qué LLM usaron?"** → No lo especifican; describen una capa que selecciona el LLM según la intención detectada (in-context learning) + CKIP para procesamiento del chino.
- **"¿No podría ser solo maduración del niño?"** → Exacto, es la limitación principal: sin grupo control no se puede separar el efecto de la app de la maduración. De ahí la necesidad de un RCT.
- **"¿Privacidad de datos de menores?"** → Audios anonimizados, consentimiento de tutores, aprobación de comités de ética; los autores lo señalan como tema a reforzar a futuro.

---

## Plan B de tiempo

Si vas corto de tiempo, recortá en este orden:
1. Slide 15 (engagement) — resumir en una frase.
2. Slide 9 (cómo se midió) — mencionar grupos A–D al pasar y saltar al resultado.
3. Slide 2 (motivación) — abreviar.

**Nunca recortes:** slides 8 (pipeline), 12 (efecto umbral) y 13 (zoom Grupo D). Son el corazón del talk.
