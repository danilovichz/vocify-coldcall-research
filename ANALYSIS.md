# Vocify — Análisis de las 276 cold calls

*Fuente: `~/dani/vocify-calls/raw_for_llm/`. Todo lo que sigue está sacado de los transcripts completos (275 de 276 llamadas) y de recuentos que he vuelto a calcular yo mismo sobre esos transcripts — no de la síntesis previa.*

---

## 0. Resumen

El dolor (fricción de actualizar el CRM después de una reunión o llamada) está confirmado de forma consistente en todos los sectores — nadie lo niega cuando se le plantea, y una parte relevante de la gente añade detalle propio no pedido (rotación de equipo, presión de dirección, CRM usado como archivo muerto en vez de herramienta activa). Eso es señal fuerte.

Lo que de verdad separa una llamada que avanza de una que no, no es si existe el dolor — existe casi siempre — sino **cuánto se engancha el prospecto a hablar del tema** y **si el ticket/volumen de su operación encaja** con un producto que da valor por volumen de interacciones comerciales. Estructura corporativa grande (grupo, matriz en el extranjero) aparece en 1 de cada 12 llamadas aproximadamente y ahí el ciclo es distinto (hay que llegar a IT/central), pero no es una señal de que no haya fit de producto — simplemente cambia quién firma.

El opener que mejor ha funcionado para conseguir seguir hablando no fue plantear el dolor de entrada, fue pedir feedback de experto sin intención de venta percibida.

---

## 1. Qué tan sólida es la base

- 275 de 276 llamadas tienen transcript completo — se puede trabajar con el texto real, no con resúmenes.
- El sector de cada empresa viene del campo `industry` de HubSpot en la mayoría de casos, no de análisis propio — para 3 llamadas ni siquiera hay sector reconocible.
- Solo 118 de 276 (43%) tienen dominio web asociado, así que para el 57% restante no hay forma de verificar tamaño o actividad real de la empresa desde fuera.
- No hay dato de plantilla/empleados en ningún sitio del pack — no puedo cortar el análisis por tamaño de empresa, solo por sector y por el cargo de la persona llamada.
- Los cargos llamados son casi todos Director Comercial / Sales Director / Head of Sales — el targeting de la lista está bien apuntado a quien sufre el problema en el día a día, independientemente de si decide la compra.
- Sí hay que tener cuidado con una cosa: cuando el dolor se confirma con un "sí, es un problema" corto, eso es exactamente lo que se espera en una llamada en frío — no se puede preguntar "¿qué problema tenéis?" en frío, tiene sentido plantear la hipótesis y ver la reacción. La distinción que sí importa no es "confirmó o no confirmó", sino **si además de confirmar, añadió algo suyo** (una causa, un número, un caso concreto) — eso es lo que indica que el tema le toca de verdad y no que solo está siendo educado.

---

## 2. El dolor — cómo se confirma y cuándo se vuelve real

En casi todas las llamadas donde se plantea el problema, la reacción es afirmativa. Ejemplos de confirmación simple, sin más:

> *"Sí, es un problema que hemos visto."* (financial_insurance, no siguió)
> *"Sí, sí, és algo habitual, sí, sí."* (healthcare_pharma, reunión conseguida)
> *"Pudiera sonarme, sí."* (energy_renewables, redirigido)

Y luego está el grupo que importa de verdad: gente que, sin que se le pida, añade su propia razón o contexto:

> *"El equipo comercial está bajo presión por parte de la nueva dirección para mejorar la actualización del CRM."* (it_saas_consulting, reunión conseguida)
> *"Dificultad para mantener los datos actualizados debido a la alta rotación de personal y cambios constantes en los concesionarios del grupo."* (it_saas_consulting, reunión conseguida)
> *"El CRM se utiliza como repositorio pasivo, en lugar de herramienta de gestión activa."* (manufacturing_industrial, reunión conseguida)
> *"Tenemos un controller comercial en plantilla que se dedica con reuniones estructuradas a verificar con los comerciales que se hace."* (manufacturing_industrial)
> *"Concatenan ellos tres reuniones seguidas y a lo mejor cuando van a hacer el debrief de la primera, ya no lo tienen fresca la información."* (education_training)

Esto último — dolor con causa propia, no solo un "sí" — aparece muchísimo más en las llamadas que terminan en reunión o en evaluación activa que en las que terminan en "no interesa". Es la señal de más calidad de todo el corpus, y confirma que el mensaje ("los comerciales pierden tiempo actualizando el CRM") está bien calibrado — solo hace falta dejar hablar un poco más después del "sí" para que salga el detalle.

---

## 3. Estructura corporativa (grupo / matriz fuera de España) — contexto, no bloqueo

Conté cuántas de las 276 llamadas mencionan explícitamente pertenecer a un grupo grande o tener la decisión en una sede central fuera de la filial local (matriz, HQ, "se decide en Alemania/Chile/Canadá/Reino Unido/Dinamarca", etc.): **22 de 276, un 8%**.

> *"Nosotros somos una empresa dentro del grupo Telefónica. Todo lo que es la parte comercial está delegada en Telefónica España."*
> *"La empresa tiene headquarters en Canadá y todo el tema de tooling se genera ahí."*
> *"Pertenecemos a una multinacional en Asia, ahí yo no puedo meter mano."*

En estas llamadas el interlocutor sigue validando el problema con normalidad — lo que cambia es que la compra pasa por IT central o por la sede, no que no haya producto que encaje. Es simplemente una empresa con más capas: el ciclo es más largo y hay que identificar quién firma realmente, pero no es un motivo para descartar el sector ni la cuenta. El dato relevante aquí es logístico (a quién hay que llegar), no de producto.

---

## 4. Quién de verdad no es tu cliente (fit real, no evasivas)

Separando las evasivas de los descalificadores genuinos, esto es lo que aparece con sustancia real cuando alguien dice que no encaja:

- **Contacto obsoleto en la lista**: jubilación reciente, baja médica, ha dejado la empresa o está en búsqueda activa de empleo — una parte notable de los "no encaja" es simplemente esto, ruido de base de datos, no señal de mercado.
- **Volumen bajo de interacciones comerciales / venta consultiva de ticket alto**: *"nuestra venta es totalmente diferente, no hacemos venta masiva de nada"*, *"son muy pocos proyectos de importe muy grande"*, *"no tenemos una cantidad de visitas tan relevante"*. Este es el descalificador de producto más consistente: si el equipo hace pocas interacciones al mes, el ahorro de tiempo no justifica la herramienta.
- **Marca de coche impone un CRM cerrado sin ninguna integración permitida** (specific de concesionarios de automoción): *"trabajo con Mercedes, Mercedes impone su propio CRM, es totalmente opaco, no se permiten las integraciones."* Esto no es "aún no soportamos ese CRM" — es una prohibición de la marca sobre cualquier acceso externo al sistema, algo que ninguna integración futura resuelve porque no depende del concesionario.
- **Sistema recién implantado**: *"es muy reciente el sistema que utilizamos, no podemos estar haciendo cambios permanentemente"* — esto es timing, no rechazo de fondo; vale la pena volver a llamar más adelante.

---

## 5. Qué pregunta la gente que sí se está imaginando comprar

Las preguntas de gente enganchada (no despidiendo la llamada) se agrupan así:

1. **Cómo encaja con lo que ya usan** — la mayoría, preguntas concretas sobre su propio sistema (Salesforce, HubSpot, Odoo muy personalizado, Dynamics, Vtiger, MicroStrategy). No hay que leer esto como "hay que priorizar tal CRM" — es simplemente la pregunta natural de quien ya se imagina usándolo con su herramienta actual.
2. **Confianza en que la IA no meta la pata en el CRM**: *"¿Hay manera de que esto funcione sin errores?"*, *"¿Cómo se gestiona la revisión del trabajo hecho por la IA antes de volcarlo al CRM?"* — piden control/revisión antes de que algo se escriba solo, no un producto de escritura automática ciega.
3. **Comparación con Gong** aparece una sola vez, en una llamada de it_saas_consulting con reunión conseguida (*"¿Cómo se integra Vocify con Gong? ¿Qué valor diferencial aporta frente a Gong?"*). Gong es una categoría distinta (grabación/análisis de llamadas, no volcado a CRM por voz), así que esto es solo una persona ya usando una herramienta adyacente que quiere entender la diferencia — no evidencia de que Gong compita de verdad por este presupuesto.
4. **Seguridad y separación de datos entre marcas dentro de un mismo grupo** (auto_mobility): *"¿Cómo garantiza la herramienta la segregación de datos entre diferentes marcas dentro de un mismo grupo empresarial?"*
5. **Precio**: *"¿Cuál es el modelo de precios?"*, *"¿esto tiene coste?"* — se pregunta, pero nunca queda registrada una cifra de referencia del prospecto ni su reacción a un número concreto.
6. **Si ya tienen algo nativo parecido**: *"¿Qué valor añadido aporta Vocify si ya tenemos registro de voz dentro de Salesforce?"* — objeción real de "esto ya lo hace mi sistema", conviene tener respuesta lista.

---

## 6. Cuándo un "no" es evasiva y cuándo es información

Patrón que se repite y es útil como técnica de calificación en la propia llamada: cuando alguien corta con una defensa genérica ("estamos bien", "somos disciplinados", "esto ya funciona perfecto") y se le hace una pregunta concreta de seguimiento (¿cuánto tiempo tarda cada comercial en rellenar el CRM?), quien está solo protegiendo la imagen no da un número. Ejemplo verificado en el transcript completo:

> Prospecto: *"Tenemos una plataforma de CRM implantada, esto está todo perfectamente funcionando."*
> Caller: *"¿Tenéis calculado cuánto tardaría cada comercial en rellenar el CRM al final de una llamada?"*
> Prospecto: *"No, es que no, no trabajamos así. Por eso no me hace falta nada."*

La falta de un número concreto ante una pregunta directa y simple es la señal de que la objeción es defensiva, no informada. Vale la pena incorporar esa pregunta de seguimiento como filtro estándar: si contestan con un número o un proceso concreto, hay sustancia; si esquivan, es solo la reacción automática a una llamada en frío.

También hay que separar la logística real de la objeción de producto. La mayoría de "no sé si es buen momento" es agenda, no rechazo — de hecho una parte grande de las llamadas que terminan con "te llamo yo" o "mándame la demo" no llegan a tocar el dolor en profundidad porque el objetivo de esa llamada era simplemente conseguir el siguiente contacto, no vender ahí mismo.

Un caso claro de esto: una llamada de it_saas_consulting terminó en reunión conseguida sin que el caller llegara a plantear el dolor en ningún momento del transcript — el interlocutor aceptó 15 minutos solo con el marco de "quiero tu feedback como experto en el sector, no te vendo nada". Esto es coherente con lo que se ve en los tiempos de conversación: las llamadas que terminan en "no interesa" son, de media, mucho más largas (casi 3 veces más) que las que terminan en "te llamo en otro momento" — es decir, cuando alguien va a decir que no de verdad, lo explica; cuando solo está posponiendo, corta rápido y sin dar razones. Eso encaja con que abrir pidiendo feedback en vez de vendiendo consigue arrancar la conversación antes de que se cierre en automático.

---

## 7. Por sector (con volumen suficiente para sacar algo, n≥8 llamadas)

| Sector | n | % corte en seco | % en evaluación activa | % reunión conseguida |
|---|---|---|---|---|
| it_saas_consulting | 107 | 16% | 11% | 7% |
| manufacturing_industrial | 57 | 16% | 14% | 4% |
| energy_renewables | 28 | 11% | 11% | 7% |
| auto_mobility | 21 | 43% | 14% | 0% |
| real_estate | 18 | 39% | 6% | 0% |
| education_training | 16 | 38% | 6% | 0% |
| financial_insurance | 11 | 36% | 0% | 0% |
| travel_leisure | 9 | 44% | 0% | 0% |

it_saas_consulting, manufacturing_industrial y energy_renewables son los tres con mejor combinación de volumen, conversaciones sustanciosas y conversión — ahí es donde hay más evidencia de que el producto encaja bien.

auto_mobility, real_estate y education_training tienen el corte en seco más alto y cero reuniones pese a tener volumen suficiente para no ser ruido. En auto_mobility hay una razón concreta y verificada (CRM de marca cerrado sin integración posible en concesionarios). En real_estate aparece un patrón de modelo de negocio "todo online, sin comerciales en calle" que reduce el volumen de interacciones que el producto necesita para dar valor. Financial_insurance y travel_leisure tienen n bajo (9-11) — la dirección apunta a bajo encaje pero conviene tratarlo como pista, no como conclusión cerrada.

---

## 8. Vocabulario del prospecto — para usar en el mensaje

- *"el pan nuestro de cada día"* — carga administrativa habitual
- *"pereza"* / *"por pereza"* — la razón #1 que dan ellos mismos para no actualizar el CRM
- *"clásico modus operandi de los comerciales"*
- *"repositorio pasivo"* vs herramienta de gestión activa
- *"estar encima de la gente"* — el rol de supervisión que hoy hace el director
- *"controller comercial"* — el rol interno que en la práctica hace lo que Vocify automatiza
- *"prehistoria"* — así describen tener solo Excel
- *"mal endémico del sector"*

Para el opener: el que mejor funcionó fue pedir feedback de experto, sin venta percibida, en vez de abrir con el dolor de entrada.

---

*Metodología: lectura completa de los 5 bancos de citas (791 items), recuento propio hecho directamente sobre `calls_catalog.json` y sobre los 275 transcripts completos en `by_call/` (búsqueda de menciones de estructura corporativa, comparación de duración de llamada por resultado), y verificación cruzada de varios casos contra el transcript íntegro.*
