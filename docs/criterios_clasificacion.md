# Criterios de clasificación de titulares

**Versión de criterios: `v3.9`** (modelo del Excel `referencia/clasificacion_titulares_2026-10-26_v3.xlsx`, 26/10/2026,
más las aclaraciones de las secciones 9 a 14). Es el valor que va en `version_criterios`.
Este documento es la **única fuente de criterios** del agente clasificador. Las secciones 1 a 7 son copia íntegra
de la hoja *Criterios* del Excel; la sección 8 son ejemplos reales del Excel, clasificados a mano; las secciones 9 a 14
son aclaraciones posteriores, que **prevalecen** sobre lo anterior si hay conflicto (la más reciente sobre las demás).
**Principio de la v3.5 (sección 12): el precio narrado no es noticia.**
Los nombres de ámbitos, objetos de Global, sectores, temas, orígenes y motivos deben usarse **exactamente** como aparecen aquí.

## 1. Estructura

- Cada titular tiene una clasificación: si es **relevante** y, si lo es, su **tema** y su **origen**; si no lo es, su **motivo de no relevancia**.
- Cada titular relevante tiene **una o varias afectaciones**: una por cada cosa a la que afecta (ámbito + objeto + impacto). Un titular puede tener varias.

## 2. Ámbitos

| Ámbito | Qué es |
|---|---|
| **Global** | Lo que mueve a todos los mercados. Objetos: **Mercados** (bolsas en general), **Economía** (macro mundial), **Petróleo**, **Materias primas** (oro, metales, agrícolas), **Divisas**. |
| **Mercado** | Un índice o una región: **Ibex 35**, **DAX**, **Europa**, **EE. UU.**, y otros países o zonas (**Francia**, **Reino Unido**, **Japón**, **Asia**, **Corea**). La macro de un país va a su mercado (España → Ibex 35, Alemania → DAX). |
| **Sector** | Noticias de un sector en conjunto ("la banca", "las tecnológicas", "las energéticas"). Las noticias de una empresa concreta van a Empresa, pero cada empresa lleva su sector en la columna sector, para poder agregar. |
| **Empresa** | Una empresa cotizada concreta, con su ticker. en_universo = Sí si está en Ibex 35, DAX 40, Euro Stoxx 50 / Stoxx Europe 50, o entre las ~50 mayores de EE. UU. y del mundo. |

En Global y Mercado no hay sector. En Sector, el objeto es el propio sector. En Empresa, el sector es el de la empresa.

## 3. Sectores (17)

Banca · Seguros y servicios financieros · Petróleo y gas · Eléctricas, renovables y redes · Tecnología · Semiconductores · Telecomunicaciones · Inmobiliario · Construcción e infraestructuras · Automóvil · Transporte y turismo · Consumo y distribución · Lujo, moda y cosmética · Salud y farmacia · Industria, defensa y aeroespacial · Materiales, química y minería · Medios y entretenimiento

## 4. Impacto (tono del texto)

| Valor | Etiqueta | Cuándo |
|---|---|---|
| **-2** | Muy negativo | Lenguaje fuerte o hechos graves: desplome, hundimiento, "implosiona", caída ≥5% (≥2% en un índice), liquidación, quiebra, profit warning, multa histórica, beneficio −20% o peor. |
| **-1** | Negativo | Desfavorable normal: cae, baja, rebaja de recomendación, beneficio a la baja, dudas. |
| **0** | Neutral | Informativo o mixto: dividendo ordinario, nombramientos, acuerdos sin valoración, resultados mixtos sin "pero" que incline la balanza. |
| **1** | Positivo | Favorable normal: sube, eleva, supera previsiones, mejora de recomendación, contrato. |
| **2** | Muy positivo | Lenguaje fuerte: se dispara, pulveriza, récord, beneficio +20% o más. |

**Regla.** El impacto se lee en el tono del titular hacia ese objeto, no en lo que haría la cotización. En materias primas, el tono es sobre su precio (petróleo al alza = Positivo para el objeto Petróleo). Solo se asigna lo que el titular menciona o es evidente; no se deducen efectos de segundo orden.

## 5. Origen (de dónde sale la noticia)

| Origen | Qué incluye |
|---|---|
| **Hecho (empresa o dato oficial)** | Resultados, previsiones, comunicados, decisiones de reguladores o tribunales, datos macro oficiales. Incluye caídas de precio explicadas por un hecho de la empresa. |
| **Analista** | Recomendaciones, precios objetivo y visiones de bancos, gestoras, agencias de rating e instituciones. |
| **Rumor / según fuentes** | "Según fuentes", "informa el WSJ", "estudia", "explora", "negocia": hechos aún no confirmados por la empresa. |
| **Opinión / prensa** | Columnas, análisis de prensa, explicaciones ("¿por qué…?"), análisis técnico (soportes, resistencias) y declaraciones de terceros. |
| **Mercado** | Movimientos de precio y crónicas de mercado sin un hecho concreto detrás. |

**Para qué.** Permite comprobar si, cerca de un suelo, lo negativo viene sobre todo de opinión y rumor y el precio deja de reaccionar (tesis de Enrique).

## 6. Temas (10)

Resultados · Recomendación / análisis · Macro · Materias primas · Fusiones y OPAs · Regulación y sanciones · Geopolítica · Mercado · Corporativo · Deuda y bonos

## 7. Motivos de no relevancia (9)

Cripto · Finanzas personales · Divulgativo / genérico · Sin objeto identificable · Fuera de alcance (Latam, India…) · Política sin efecto de mercado · Agenda / convocatoria · Empresa no cotizada · Otros

Desde v3.5 hay dos más (sección 12): **Precio sin causa** · **Análisis técnico**.

Fuentes del modelo: Expansión, Cinco Días, Bolsamanía y TradingView (después se añadió CapitalBolsa). Rankia quedó excluida.

## 8. Ejemplos reales (Excel v3)

Formato: `ámbito · objeto [· sector] → valor`. La línea *Clave* señala qué regla decide el caso.

### 8.1 Varias afectaciones con tonos distintos

1. **Inditex arrebata el trono a Santander de mayor valor de la Bolsa española** (Expansión)
   Relevante · Tema *Mercado* · Origen *Mercado*
   - Empresa · Inditex · Lujo, moda y cosmética → **1**
   - Empresa · Santander · Banca → **-1**
   *Clave:* el mismo titular es favorable para uno y desfavorable para otro; cada objeto lleva su propio tono.

2. **Las Bolsas mundiales se desploman ante la subida del precio del petróleo** (Expansión)
   Relevante · Tema *Materias primas* · Origen *Mercado*
   - Global · Mercados → **-2**
   - Global · Petróleo → **1**
   *Clave:* en materias primas el tono es sobre su precio: el petróleo sube → positivo para Petróleo, aunque hunda las bolsas.

3. **Caídas en Wall Street tras los resultados de Meta y Tesla y con el petróleo al alza** (Bolsamanía)
   Relevante · Tema *Mercado* · Origen *Mercado*
   - Mercado · EE. UU. → **-1**
   - Empresa · Meta · Tecnología → **-1**
   - Empresa · Tesla · Automóvil → **-1**
   - Global · Petróleo → **1**

4. **Ferrovial mete presión a ACS y Acciona con las autopistas por 60.000 millones de dólares ganadas en EE UU** (Cinco Días)
   Relevante · Tema *Corporativo* · Origen *Hecho (empresa o dato oficial)*
   - Empresa · Ferrovial · Construcción e infraestructuras → **1**
   - Empresa · ACS · Construcción e infraestructuras → **-1**
   - Empresa · Acciona · Construcción e infraestructuras → **-1**

5. **Tensión en los mercados: la prima de riesgo francesa se dispara, la tecnología cae con fuerza y el Ibex baja el 2%** (Cinco Días)
   Relevante · Tema *Mercado* · Origen *Mercado*
   - Mercado · Ibex 35 → **-2**
   - Mercado · Francia → **-2**
   - Sector · Tecnología · Tecnología → **-2**
   *Clave:* caída ≥2% en un índice = -2; "se dispara" la prima de riesgo es malo para Francia.

6. **La moderación del petróleo levanta la presión sobre la deuda soberana e impulsa las Bolsas** (Cinco Días)
   Relevante · Tema *Materias primas* · Origen *Mercado*
   - Global · Petróleo → **-1**
   - Global · Mercados → **1**

### 8.2 Sector frente a Empresa

7. **Barclays otorga potenciales del 6% al 23% a los bancos del Ibex** (Expansión)
   Relevante · Tema *Recomendación / análisis* · Origen *Analista*
   - Sector · Banca · Banca → **1**
   *Clave:* habla de los bancos en conjunto, sin nombrarlos → Sector.

8. **Santander, BBVA y Sabadell disparan la venta de cédulas al máximo en diez años** (Expansión)
   Relevante · Tema *Corporativo* · Origen *Hecho (empresa o dato oficial)*
   - Empresa · Santander · Banca → **0**
   - Empresa · BBVA · Banca → **0**
   - Empresa · Sabadell · Banca → **0**
   *Clave:* empresas nombradas → una afectación de Empresa por cada una (con su sector). Emitir deuda es informativo: 0.

9. **Basilea se impone a los bancos y fuerza cambios para evitar que maquillen sus datos** (Expansión)
   Relevante · Tema *Regulación y sanciones* · Origen *Hecho (empresa o dato oficial)*
   - Sector · Banca · Banca → **-1**

10. **Los inversores huyen de los centros de datos: la deuda se hunde y las salidas a Bolsa se cancelan** (Cinco Días)
    Relevante · Tema *Mercado* · Origen *Mercado*
    - Sector · Tecnología · Tecnología → **-2**

### 8.3 Materias primas

11. **La impecable directriz alcista del petróleo** (Expansión)
    Relevante · Tema *Materias primas* · Origen *Opinión / prensa*
    - Global · Petróleo → **1**
    *Clave:* análisis técnico → Opinión / prensa; el tono sobre el precio es alcista.

12. **El oro cae a mínimo de más de dos meses por el temor a la inflación** (TradingView)
    Relevante · Tema *Materias primas* · Origen *Mercado*
    - Global · Materias primas → **-1**

13. **Newmont supera las previsiones de beneficios trimestrales gracias al aumento de los precios del oro** (TradingView)
    Relevante · Tema *Resultados* · Origen *Hecho (empresa o dato oficial)*
    - Empresa · Newmont · Materiales, química y minería → **1**
    - Global · Materias primas → **1**
    *Clave:* el titular menciona la subida del oro, así que también se asigna (no es un efecto deducido).

### 8.4 Opinión frente a Mercado frente a Hecho

14. **Indra y el muro de los 65-66 euros** (Expansión)
    Relevante · Tema *Mercado* · Origen *Opinión / prensa*
    - Empresa · Indra · Industria, defensa y aeroespacial → **0**
    *Clave:* resistencias técnicas → Opinión / prensa; sin tono claro → 0.

15. **Déficit, polarización política y falta de reformas: ¿Por qué la prima de riesgo de Francia se dispara?** (Cinco Días)
    Relevante · Tema *Deuda y bonos* · Origen *Opinión / prensa*
    - Mercado · Francia → **-2**
    *Clave:* explicación "¿por qué…?" → Opinión / prensa, aunque hable de un movimiento de mercado.

16. **Los disturbios inflaman la prima de riesgo de Francia, en máximos desde 2012** (Cinco Días)
    Relevante · Tema *Deuda y bonos* · Origen *Mercado*
    - Mercado · Francia → **-2**
    *Clave:* mismo asunto que el 15, pero contado como movimiento de precio → Mercado.

17. **Merlin acusa en el Ibex el 'efecto CoreWeave'** (Expansión)
    Relevante · Tema *Mercado* · Origen *Mercado*
    - Empresa · Merlin Properties · Inmobiliario → **-1**

18. **El beneficio de Tesla se desploma un 43% en el tercer trimestre** (Expansión)
    Relevante · Tema *Resultados* · Origen *Hecho (empresa o dato oficial)*
    - Empresa · Tesla · Automóvil → **-2**
    *Clave:* beneficio −20% o peor → -2; resultados → Hecho.

19. **EEUU impone una multa histórica de 25.000 millones de dólares a Meta** (Expansión)
    Relevante · Tema *Regulación y sanciones* · Origen *Hecho (empresa o dato oficial)*
    - Empresa · Meta · Tecnología → **-2**

### 8.5 Rumores y analistas

20. **Moderna se desploma un 24% tras filtraciones no verificadas sobre su vacuna contra el melanoma** (Expansión)
    Relevante · Tema *Corporativo* · Origen *Rumor / según fuentes*
    - Empresa · Moderna · Salud y farmacia → **-2**
    *Clave:* la caída la explica una filtración no confirmada → Rumor, no Mercado ni Hecho.

21. **CVC explora una oferta por Verisure sólo un año después de su OPV** (Expansión)
    Relevante · Tema *Fusiones y OPAs* · Origen *Rumor / según fuentes*
    - Empresa · Verisure · Industria, defensa y aeroespacial → **1**
    - Empresa · CVC Capital Partners · Seguros y servicios financieros → **0**
    *Clave:* "explora" → rumor; para la opada una oferta es positiva, para quien compra es neutral.

22. **Según una fuente, BASF ha presentado una oferta de 24 euros por acción al consejo de administración de Evonik** (TradingView)
    Relevante · Tema *Fusiones y OPAs* · Origen *Rumor / según fuentes*
    - Empresa · Evonik · Materiales, química y minería → **1**
    - Empresa · BASF · Materiales, química y minería → **0**

23. **Morgan Stanley deja sin potencial a Redeia por la presión de la deuda** (Expansión)
    Relevante · Tema *Recomendación / análisis* · Origen *Analista*
    - Empresa · Redeia · Eléctricas, renovables y redes → **-1**

24. **El crecimiento mundial se mantiene sólido; la inversión en IA se está extendiendo al resto de la economía** (TradingView)
    Relevante · Tema *Macro* · Origen *Analista*
    - Global · Economía → **1**

### 8.6 No relevantes: un ejemplo de cada motivo

25. **JPMorgan: el bitcoin subirá más a largo plazo que Wall Street y el oro** (Expansión) → No relevante · **Cripto**
    *Clave:* aunque cite a JPMorgan, Wall Street y el oro, la noticia es sobre bitcoin.
26. **Euríbor hoy, 20 de octubre: El Euríbor pone rumbo fijo al 3,3%** (Expansión) → No relevante · **Finanzas personales**
27. **¿Qué oportunidades y qué riesgos supone la IA para los mercados?** (Expansión) → No relevante · **Divulgativo / genérico**
28. **Los mejores y peores valores en términos de valor y momentum** (Expansión) → No relevante · **Sin objeto identificable**
29. **Actividad económica de Argentina -1,7% en agosto: INDEC** (TradingView) → No relevante · **Fuera de alcance (Latam, India…)**
30. **Brufau (Repsol) asegura que prohibir el motor de combustión ha causado un "daño irreparable" y ha envejecido el parque** (Expansión) → No relevante · **Política sin efecto de mercado**
    *Clave:* que aparezca una empresa no basta: es una declaración política sin efecto sobre Repsol.
31. **Ramaco Resources, Inc. (METC) fija la publicación de resultados del tercer trimestre de 2026 para el 3 de noviembre tras el cierre** (TradingView) → No relevante · **Agenda / convocatoria**
32. **La CNMC investiga a Exolum por posible abuso de posición dominante** (Expansión) → No relevante · **Empresa no cotizada**
33. **La CNMV multa con un millón de euros a la sociedad de valores del exCEO del Banco Popular** (Cinco Días) → No relevante · **Otros**

## 9. Aclaraciones v2 (tras el piloto de 300 noticias; prevalecen sobre lo anterior)

**a) Cotizadas fuera de alcance.** Si la cotización principal de la empresa es en Latam, India o Asia (Bimbo, Bradesco,
Grupo Aeroportuario del Sureste…): no relevante, motivo **Fuera de alcance (Latam, India…)**, salvo que la noticia afecte
a una empresa o mercado de nuestro alcance (p. ej. Brasil → Santander o Ibex). Si la cotización principal es en
EE. UU. o Europa (Nu Holdings), es relevante.
- *El tráfico de Grupo Aeroportuario del Sureste, S.A.B. de C.V. (ASUR/B) cae 1.2% interanual en el tercer trimestre* → No relevante · **Fuera de alcance (Latam, India…)**
- *Nu Holdings Ltd. (NU): el CTO Eric Young renunciará* → Relevante · *Corporativo* · *Hecho (empresa o dato oficial)* · Empresa · Nu Holdings · Banca → **0** (cotiza en NYSE)
- *La victoria de Lula penaliza al IBEX 35 en el arranque de una semana de alto voltaje* → Relevante · *Mercado* · *Mercado* · Mercado · Ibex 35 → **-1** (Brasil afecta a un mercado de nuestro alcance)

**b) Cotizada pequeña con noticia rutinaria** (bancos regionales de EE. UU., dividendos ordinarios): relevante, con la
empresa fuera del universo (`en_universo = false`). No hay motivo nuevo: el panel la filtra por universo.
- *Avidia Bancorp, Inc. (AVBC) registra BPA de $0.47 en el tercer trimestre frente a $0.39; declara un dividendo de $0.06* → Relevante · *Resultados* · *Hecho (empresa o dato oficial)* · Empresa · Avidia Bancorp · Banca → **2** (BPA +20%)
- *L3Harris Technologies (LHX) declara un dividendo trimestral de $1.25* → Relevante · *Corporativo* · *Hecho (empresa o dato oficial)* · Empresa · L3Harris · Industria, defensa y aeroespacial → **0**

**c) Listas y sucesos.** Titulares que son solo una lista de tickers o recopilatorios sin contenido: **Sin objeto
identificable**. Catástrofes, sucesos y flujos de mercancías sin efecto de mercado explícito: **Otros**.
- *American Express, Gorman-Rupp, Moderna* → No relevante · **Sin objeto identificable**
- *Taiwán se paraliza ante la llegada del tifón Champi, con casi 1.000 vuelos cancelados* → No relevante · **Otros**
- *Un cargamento de diésel ruso se dirige a EEUU tras el acuerdo Putin-Trump, según datos* → No relevante · **Otros**

**d) Solo empresas cotizadas.** Las afectaciones de Empresa son solo para cotizadas. Las no cotizadas que aparecen en
una noticia relevante no se anotan. Si la noticia solo trata de no cotizadas: no relevante, motivo **Empresa no cotizada**
(una empresa que prepara su salida a bolsa todavía no cotiza). Las cotizadas **descartadas** siguen la sección 14.
- *Carrefour estudia la compra de Condis para crecer en Cataluña* → Relevante · *Fusiones y OPAs* · *Rumor / según fuentes* · Empresa · Carrefour · Consumo y distribución → **0** (Condis no se anota)
- *Las gasolineras de Moeve amplían el plazo de su programa de descuento* → No relevante · **Empresa no cotizada**
- *OPay, respaldada por SoftBank, prevé una valoración de hasta 4.400 millones de dólares en su salida a bolsa en EEUU* → No relevante · **Empresa no cotizada**

**e) Divisas.** *(Sustituida el 05/12/2026; texto actualizado el 10/12/2026.)* Una moneda concreta (euro, dólar,
yen, libra…) va a **Global · Divisas**, con el tono sobre esa moneda (se debilita = negativo; se fortalece =
positivo), no al Mercado de su zona. Los ejemplos de abajo con Mercado son anteriores al cambio.
- *El dólar se fortalece tras la subida de tasas y el tono agresivo de la Fed* → Global · Divisas → **1**
- *Pistas para invertir ahora con un euro bajo presión* → Relevante · *Mercado* · *Opinión / prensa* · Mercado · Europa → **-1**
- *Yen se dispara por preocupación por el petróleo, la IA y Francia* → Relevante · *Mercado* · *Mercado* · Mercado · Japón → **2** · Mercado · Francia → **-1** · Sector · Tecnología → **-1**

**f) Macro sin adjetivo.** El tono se fija por lo que el dato significa para la economía por convención: inflación o
precios al alza = negativo; paro a la baja o empleo fuerte = positivo; PMI o confianza por encima de lo previsto =
positivo, por debajo = negativo. Si no hay dirección clara: **0**.
- *Los precios industriales en España suben un 18,3% interanual en septiembre* → Relevante · *Macro* · *Hecho (empresa o dato oficial)* · Mercado · Ibex 35 → **-1**
- *El crecimiento de la eurozona cae a su nivel más bajo en cuatro meses, según el PMI* → Relevante · *Macro* · *Hecho (empresa o dato oficial)* · Mercado · Europa → **-1**

## 10. Aclaraciones v3 (tras la clasificación completa; prevalecen sobre todo lo anterior)

**a) La IA es un tema, no un sector.** Sector · Tecnología solo cuando el titular nombra el sector o sus valores
("las tecnológicas", "sector tecnológico", "valores tecnológicos"). El miedo a la IA sin más va a Global · Mercados o
a las empresas citadas.
- *Yen se dispara por preocupación por el petróleo, la IA y Francia* → Mercado · Japón → **2** · Mercado · Francia → **-1** (**sin** Sector · Tecnología)
- *Las tecnológicas moderan su caída en Asia y el crudo toca máximos de cinco meses* → Sector · Tecnología · Tecnología → **-1** · Mercado · Asia → **-1** · Global · Petróleo → **1** (nombra "las tecnológicas")
- *Las bolsas asiáticas se mantienen cerca de su mínimo de tres meses ante los temores sobre la financiación de la IA* → Mercado · Asia → **-1** (sin Sector · Tecnología)

**b) Salidas a bolsa.** Una empresa con OPV anunciada o folleto registrado (Anthropic) se trata como cotizada: la
noticia es relevante y se anota (Anthropic está en el universo). OpenAI, igual solo si el titular habla de su salida a
bolsa o de su cotización; si no, es no cotizada. SpaceX cotiza.
- *Anthropic registra el folleto para salir a bolsa y muestra pérdidas de 80.700 millones hasta junio* → Relevante · *Corporativo* · *Hecho (empresa o dato oficial)* · Empresa · Anthropic · Tecnología → **-1**
- *OpenAI y la NASK de Polonia colaboran en la investigación sobre la seguridad de la inteligencia artificial* → No relevante · **Empresa no cotizada** (no habla de su salida a bolsa)

**c) Grandes empresas mundiales.** Las ~50 mayores del mundo (TSMC, Samsung, SK Hynix, Tencent, Toyota…) son
excepción a "Asia = Fuera de alcance": son relevantes y están en el universo.
- *Bankinter eleva el objetivo de TSMC a 530 dólares: las claves de su apuesta por el fabricante de chips* → Relevante · *Recomendación / análisis* · *Analista* · Empresa · TSMC · Semiconductores → **1**
- *SK Hynix anunciará este miércoles medidas para aumentar la rentabilidad para los accionistas* → Relevante · *Corporativo* · *Hecho (empresa o dato oficial)* · Empresa · SK Hynix · Semiconductores → **1**

**d) Rentabilidad de los bonos.** Sube = negativo para su mercado; baja = positivo; salvo que el titular atribuya la
bajada a miedo o a huida a refugio, que es negativo.
- *El IPC dispara la rentabilidad del bono estadounidense a dos años hasta el 4,93%* → Mercado · EE. UU. → **-2** (sube por un dato concreto, el IPC; "dispara")
- *Rendimiento bonos Tesoro EEUU se hunde ya que resurgen temores sobre sostenibilidad del auge de la IA* → Mercado · EE. UU. → **-1** (bajada por miedo) · Global · Mercados → **-1** (miedo a la IA, regla a)

**e) Objetos de Mercado permitidos.** Además de Ibex 35, DAX, Europa y EE. UU.: países europeos (Francia, Italia,
Portugal, Alemania…), Reino Unido, Canadá, Japón, Corea, China, Australia y Asia. Israel, Latam, India y similares:
**Fuera de alcance (Latam, India…)**, salvo efecto en lo nuestro.
- *El TSX sube gracias a las ganancias del sector tecnológico tras la solicitud de salida a bolsa de Anthropic…* → Mercado · Canadá → **1** · Empresa · Anthropic → **1** · Global · Petróleo → **-1** (Anthropic está nombrada: regla 11 e)
- *Los mercados israelíes ven potencial alcista en la derrota de Netanyahu, tras tres años de repunte* → No relevante · **Fuera de alcance (Latam, India…)**

**f) Mismo dato, distinto verbo.** Puede tener distinto valor: es correcto, se puntúa el tono del texto.
- *La inflación industrial se dispara al 18,3% en septiembre por la energía y marca récord en casi cuatro años* → Mercado · Ibex 35 → **-2**
- *Los precios industriales en España suben un 18,3% interanual en septiembre* → Mercado · Ibex 35 → **-1**

**g) Filiales no cotizadas.** Se asignan a su matriz cotizada (Audi → Volkswagen, Iberia → IAG, Genentech → Roche).
- *Datos clave: VOW: planta de Audi en EE. UU. por $4.2 mil millones; pausa de VE en India; 12 mil recortes de empleo* → Empresa · Volkswagen · Automóvil → **0**
- *Genentech informa una reducción del 43.1% de la proteinuria en fase III en la nefropatía por IgA* → Empresa · Roche · Salud y farmacia → **1**

**h) Datos de un sector en un país.** Van al ámbito **Sector**; el Mercado del país solo si el titular habla de su
economía o de su bolsa en conjunto.
- *Los coches eléctricos se disparan más del 70% en Europa y suponen casi un tercio del mercado* → Sector · Automóvil · Automóvil → **2**
- *La compraventa de vivienda sube un 3,4% en agosto, con su mejor cifra en este mes desde 2024* → Sector · Inmobiliario · Inmobiliario → **1** (no Ibex 35)
- **Medidas que benefician a sectores concretos (08/12/2026).** Si una reforma, plan o ley beneficia o perjudica
  directamente a unos sectores, se anotan esos sectores y no el Mercado del país. **La puntuación nunca se reparte
  entre sectores:** cada sector afectado lleva el valor completo. "Histórica" (o equivalente: masiva, sin precedentes)
  aplicado a la medida implica intensidad máxima → **±2** en cada sector implicado.
  - *Trump promulga una histórica reforma energética para desbloquear 1,5 billones en infraestructuras y acelerar
    permisos* → Sector · Eléctricas, renovables y redes → **2** · Sector · Construcción e infraestructuras → **2**
    (sin EE. UU.)

**i) El titular manda en el tono.** El resumen solo sirve para identificar objetos, nunca para fijar el valor.
- *Bankinter eleva su beneficio un 11%, hasta los 901 millones* → Empresa · Bankinter · Banca → **1** (aunque el resumen diga que cae en bolsa)

## 11. Aclaraciones v3.4 (prevalecen sobre todo lo anterior)

**a) Grupos de valores de IA.** "Sector de la IA", "neoclouds", "centros de datos", "valores de IA" y expresiones
similares cuentan como nombrar un grupo de valores tecnológicos → **Sector · Tecnología**.
**Pero si en el titular aparece el nombre de una empresa, la afectación va a esa empresa** (y no a Sector · Tecnología; ver e).
- *Por qué Musk cree que más de 200 neoclouds de IA podrían fracasar* → Sector · Tecnología · Tecnología → **-1**
- *Euro se hunde por preocupación sobre deuda francesa; yen sube tras caída del sector de la IA* → … · Sector · Tecnología · Tecnología → **-1**
- *Acciones de CoreWeave, Nebius e Iren caen tras aviso de Musk sobre 200 neoclouds* → Empresa · CoreWeave → **-1** · Empresa · Nebius → **-1** · Empresa · IREN → **-1** (sin Sector · Tecnología)
- *Merlin se desinfla ante el giro de expectativas en los centros de datos* → Empresa · Merlin Properties · Inmobiliario → **-1** (sin Sector · Tecnología)

**b) Bonos sin país.** Global · Mercados con tema *Deuda y bonos* (no se crea un objeto nuevo).
- *Regresa la rentabilidad de la deuda* → Relevante · *Deuda y bonos* · *Opinión / prensa* · Global · Mercados → **-1** (rentabilidad al alza, sección 10 d)

**c) Fuerzas opuestas sobre el mismo objeto** en el titular: **0**, salvo que un "pero" o un "aunque" ponga el peso
en una de ellas (ver *"Pero" y "aunque"* en las aclaraciones del 28/10/2026).
- *La deuda de EEUU, de amenaza para los mercados a refugio predilecto* → Mercado · EE. UU. → **0**

**d) Filial cuya matriz cotizada está fuera de alcance** (Jaguar → Tata Motors, que cotiza en India): la noticia queda
**Fuera de alcance (Latam, India…)**.
- *Jaguar va a retirar del mercado unos 94 000 vehículos en EEUU por un problema con la cámara de visión trasera, según la NHTSA* → No relevante · **Fuera de alcance (Latam, India…)**

**e) Empresa nombrada, siempre a la empresa (redacción v3.8).** Si el titular nombra específicamente una empresa, la
afectación se atribuye a esa empresa **siempre**, y esa noticia no lleva afectación del **Sector al que pertenece esa
empresa** (sería contar dos veces lo mismo), aunque el titular mencione también ese sector ("las tecnológicas", "la
banca", "las telecos"…). Una Empresa y un Sector **distinto** sí pueden convivir en la misma noticia. La empresa que en
el titular solo es la **causa** y tendría tono 0 no se anota (p. ej. *Los operadores de telecomunicaciones
estadounidenses se tambalean tras conocerse que SpaceX…* → Sector · Telecomunicaciones → **-1**, sin SpaceX).
Mercados y objetos de Global se anotan igual que antes.
- *El alto costo de la IA pasa la cuenta a Meta y a otras acciones tecnológicas* → Empresa · Meta · Tecnología → **-1** (sin Sector · Tecnología)
- *JP Morgan recorta Telefónica a 'infraponderar' y alerta del riesgo de crédito en las telecos* → Empresa · Telefónica · Telecomunicaciones → **-1** (sin Sector · Telecomunicaciones)
- *Enagás y Amadeus lideran la semana en el Ibex; Solaria se desploma y la banca sufre* → Empresa · Enagás → **1** · Empresa · Amadeus → **1** · Empresa · Solaria → **-2** · Sector · Banca → **-1** (desde v3.8: ninguna de las empresas nombradas es un banco)

**f) Cotizadas japonesas.** Quedan **Fuera de alcance (Latam, India…)**, salvo las grandes mundiales del universo
(Toyota…, sección 10 c). Japón sigue siendo un objeto de Mercado válido para noticias de su bolsa o su economía.
- *La japonesa GMO se desploma en Bolsa después de un ciberataque* → No relevante · **Fuera de alcance (Latam, India…)**

**g) Analistas.** Cuando un banco, gestora o analista opina sobre una empresa, la afectada es **esa empresa**, en
positivo o negativo según la opinión; la entidad que opina **no** se anota (aunque sea cotizada). Origen *Analista*.
- *Morgan Stanley deja sin potencial a Redeia por la presión de la deuda* → Empresa · Redeia · Eléctricas, renovables y redes → **-1** (Morgan Stanley no se anota)
- *Bankinter eleva el objetivo de TSMC a 530 dólares: las claves de su apuesta por el fabricante de chips* → Empresa · TSMC · Semiconductores → **1** (Bankinter no se anota)

## 12. v3.5 Precio sin causa y análisis técnico (prevalece sobre todo lo anterior)

### Precio sin causa → no relevante, motivo "Precio sin causa"
Titulares que solo cuentan un movimiento o un nivel de precio, sin una causa concreta. Incluye:
- Solo el movimiento o el nivel: "El Ibex intenta resistir cerca de los 19.000 puntos", "Wall Street cierra en baja para terminar complicada semana", "El petróleo se repliega tras tocar máximos de mayo", "El Dow y el S&P 500 caen, mientras que el sector tecnológico se estabiliza".
- Causas genéricas: cautela, incertidumbre, nervios, recogida de beneficios, "semana complicada", "jornada de volatilidad".
- Precio explicado por el precio del mismo objeto o de sus componentes: "arrastrado por la banca", "las ventas de tecnológicas provocan…", "las tecnológicas moderan su caída".
  - Vale también con el sector de la IA (24/11/2026): *Wall Street se desploma por ola de ventas en la IA…*, *Caídas
    en las bolsas de Asia ante el desplome de las acciones tecnológicas* → **Precio sin causa** (ni el índice ni el
    sector se anotan). Sí es causa una narrativa que no es precio (*La resaca de la IA arrastra al IBEX 35…* → Ibex
    **-2**) o un hecho concreto (*el regreso del CEO de Nvidia impulsa al sector tecnológico*).
- Récords, rankings e hitos de precio: "Inditex arrebata el trono a Santander como mayor valor del Ibex", "El mejor día del año para el S&P 500".
- Acompañamiento sin relación causal: "El Ibex abre con un alza del 0,4%… con el petróleo a más de 114 dólares".

### Precio con causa → relevante, como hasta ahora
El movimiento se atribuye a algo concreto:
- Un hecho: "La victoria de Lula tumba a Telefónica y Santander", "CoreWeave, Nebius e Iren caen tras aviso de Musk", "Caídas en Wall Street tras los resultados de Meta y Tesla".
- Un miedo o una expectativa con nombre: "…ante los temores sobre la financiación de la IA", "Los disturbios en Francia agravan los temores de una crisis de deuda".
- Otra variable de mercado distinta del objeto: "El oro sufre por el alza del petróleo", "El Treasury llega al 5,34%: las compañías que más sufren".

La causa puede estar en el titular o en el resumen. El tono sigue saliendo solo del titular (regla v3.3).

Origen Mercado (redefinido): movimiento de precio con causa atribuida por la prensa. Si la causa es un hecho de la empresa o un dato oficial y el titular trata del hecho, el origen sigue siendo Hecho.

### Análisis técnico → no relevante, motivo "Análisis técnico"
Titulares cuyo contenido es la lectura técnica del precio: soportes, resistencias, directrices, niveles clave, sobrecompra o sobreventa, figuras, rupturas, patrones estacionales o electorales (Halloween, midterms) y consultorios de análisis técnico. Va a "Análisis técnico" aunque lo firme un analista o un bróker. Ejemplos: "Santander se la juega en soportes clave", "El Ibex ataca niveles clave de soporte", "Puig rompe resistencias y apunta más alto", "Los chips: cerca de soportes y muy sobrevendido", "Halloween llega al rescate de los alcistas". Excepción: si el titular técnico trae una causa concreta ("el petróleo rompe resistencias por los ataques hutíes"), se clasifica por la causa con las reglas anteriores.

### No cambia
- Agenda / convocatoria sigue igual ("Futuros del Nasdaq +160: 5 claves antes de la apertura", "Día de PMI y cautela en bolsa").
- Un análisis fundamental o un artículo que explica el porqué de una caída ("Por qué Bankinter cae un 7,56%") sigue siendo relevante, con su origen correspondiente.

### Ejemplos anteriores que la v3.5 deja superados
Estos ejemplos de secciones anteriores ya no se aplican tal como están escritos:
- 8.1 n.º 1, *Inditex arrebata el trono a Santander…* → No relevante · **Precio sin causa** (ranking de precio).
- 8.3 n.º 11, *La impecable directriz alcista del petróleo* → No relevante · **Análisis técnico**.
- 8.4 n.º 14, *Indra y el muro de los 65-66 euros* → No relevante · **Análisis técnico**.
- 10 a, *Las tecnológicas moderan su caída en Asia y el crudo toca máximos de cinco meses* → No relevante · **Precio sin causa**.
- La definición de **Mercado** en la sección 5 ("movimientos de precio y crónicas de mercado sin un hecho concreto detrás") queda sustituida por la de esta sección: un movimiento sin causa ya no es relevante.

## 13. v3.6–v3.8 Nexo causal y objetos (prevalece sobre todo lo anterior)

- Una causa solo cuenta si hay un nexo causal explícito: "por", "tras", "ante", "debido a", "a causa de", "por miedo/temor a", "golpeado/lastrado/impulsado/arrastrado por" + una variable distinta del objeto, o construcciones del tipo "X tumba/hunde/dispara/castiga/amenaza a Y" ("el petróleo amenaza el rebote" es causa) o "X aviva/agrava/mantiene los temores/la alerta".
- **"Con", "mientras" y similares (v3.7)** no son causa por sí mismos: decide lo que va detrás.
  - Un **hecho concreto** (decreto, ataques, resultados, una decisión de un gobierno, de un banco central o de una empresa, una negociación) que pueda explicar el movimiento **en el sentido del titular** → es causa y el titular es relevante. Ejemplos: "Solaria y Merlin aceleran en el Ibex con el nuevo decreto de centros de datos", "El petróleo crudo extiende sus ganancias mientras los ataques hutíes se intensifican", "El crudo cae un 1% mientras la diplomacia con Irán disipa los temores sobre la oferta".
  - Un **precio o nivel de otra variable**, o una **atención genérica** → acompañamiento, Precio sin causa si no hay otro nexo. Ejemplos: "Ligeras caídas en las Bolsas europeas con el petróleo imparable", "El Ibex pierde los 19.000 puntos con el petróleo por encima de los 116 dólares", "Europa apunta a la baja mientras la financiación de la IA concentra las miradas".
  - Un hecho que empuja **en sentido contrario** al movimiento equivale a "pese a" → Precio sin causa. Ejemplo: "El petróleo alcanza los 117 dólares mientras Trump mueve ficha para elevar la producción".
- Siguen sin ser causa: "pese a", "a la espera de", "pendientes de", "con la mira en", "en una jornada de". Ejemplo: "El petróleo cede pese a la escalada militar" → la cesión no se anota; desde el 30/10 sí se anota el hecho
  que sigue a "pese a" con su tono (ver *"A pesar de" / "pese a" + hecho* en las aclaraciones): Global · Petróleo → **1**.
- **Temor o esperanza con nombre (v3.8).** Si tras "con/mientras" va un temor o una esperanza con nombre que cambia en el sentido del movimiento, es causa: "Wall Street anticipa caídas mientras crece el temor a un pinchazo en la burbuja de la IA", "El Brent toca los 116 dólares mientras se desvanece la esperanza de paz en Oriente Medio" → relevantes. La atención o la espera genérica no lo es: "mientras la OPI de Anthropic pone la atención en…", "dividida entre…", "mientras los operadores esperan…", "El crudo mira a los 110 dólares mientras…" → Precio sin causa.
- **Empresa y Sector (v3.8).** La regla 11 e solo prohíbe anotar en la misma noticia una Empresa y el Sector al que pertenece esa empresa. Una Empresa y un Sector distinto pueden convivir. La empresa que en el titular solo es la causa y tendría tono 0 no se anota. Pero si lo que le pasa a la empresa causante tiene tono por sí mismo (la salida de su CEO "sacude" al sector, "dudas con…", "terremoto en…"), se anota con ese tono además del mercado o sector afectado (14/11/2026): *El S&P 500 y el Nasdaq caen tras salida del CEO de Nvidia, que sacude al sector de la IA* → EE. UU. **-1** · Sector Tecnología **-1** · Nvidia **-1** (Nvidia es Semiconductores, puede convivir con Tecnología). Si el titular nombra un grupo ("los operadores de telecomunicaciones estadounidenses"), se anota ese Sector aunque se nombre también la empresa que lo causa.
- **El objeto de acompañamiento no se anota (v3.7)**, aunque la noticia sea relevante por otra causa: en "…y con el petróleo a 116 dólares" eso es precio narrado del petróleo, no una afectación de Petróleo. Esto deja superado el ejemplo 8.1 n.º 3 en cuanto a la afectación de acompañamiento.
- Ejemplos con causa (relevantes): "Los bonos dan un respiro, pero el 5% de EE. UU. y la deuda francesa mantienen la alerta"; "La tecnología china se desploma: ¿una señal de alerta para las bolsas mundiales?" (opinión sobre Global · Mercados; la caída de la tecnología china en sí no se anota).
- Análisis técnico incluye también divergencias y rotaciones entre sectores o mercados ("¿Rotación o antesala de una venta generalizada?", "La extrema divergencia entre tecnología y finanzas…"). Si el titular no tiene vocabulario técnico (soporte, resistencia, directriz, sesgo, sobrevendido, patrón, divergencia, rotación, señales alcistas/bajistas) ni causa, va a Precio sin causa.
- Afectaciones de Empresa: solo si la empresa está nombrada en el titular o en el resumen. Los símbolos de TradingView sirven para detectar, nunca generan una afectación por sí solos. Si el titular nombra un grupo ("los operadores de telecomunicaciones estadounidenses"), se anota el Sector.
- **Producto inequívoco = empresa nombrada (12/11/2026).** Si el titular o el resumen nombran un producto o una marca conocida que solo puede ser de una empresa cotizada, se anota esa empresa como si estuviera nombrada: GTA VI / NBA 2K → Take-Two; Cybertruck → Tesla; Gemini → Alphabet; Ozempic / Wegovy → Novo Nordisk; Zepbound / Mounjaro → Eli Lilly; iPhone → Apple; Starship → SpaceX; Neutron → Rocket Lab. Se aplican las reglas de tono habituales (por ejemplo, muertes en la fábrica que hace el iPhone → Apple **-2**). Si el producto es genérico o compartido ("los chips de IA", "un fármaco contra la obesidad"), no basta. Un titular que solo identifica a la empresa por su símbolo de TradingView, sin nombre ni producto, sigue siendo **Sin objeto identificable**.
  - **Consejero delegado inequívoco (02/12/2026).** Vale igual para el nombre de un primer ejecutivo que identifica sin
    duda a una sola empresa cotizada: Jensen Huang / Huang → Nvidia. No vale si dirige varias (Musk: Tesla, SpaceX…).
    - *Huang no convence al Congreso de EEUU, que le acusa de "ceguera deliberada"* → Empresa · Nvidia → **-1**
    - *Trump apoya Huang tras su declaración en el Congreso: "Me pareció muy sincera"* → Empresa · Nvidia → **1**
- El ejemplo de la regla 10 d con "pese a" ("Los rendimientos del Tesoro repuntan pese a las menores apuestas de subida de tipos") se ha sustituido por uno con nexo causal, porque ese titular ahora es Precio sin causa.

## 14. v3.9 Empresas descartadas (prevalece sobre todo lo anterior)

Las empresas de `docs/empresas_descartadas.md` son cotizadas que se decidió no dar de alta: microcotizadas, bancos
regionales de EE. UU. y pequeñas de menos de ~4.000 M (desde el 22/11/2026, de menos de **~5.000 M**: solo se
aprueban las grandes). Al proponer, el grupo «límite» es 4.000–5.000 M. Léelo antes de clasificar.
- Si la noticia **solo** trata de una empresa descartada: no relevante, motivo **Fuera de alcance (Latam, India…)**.
  - *Woodlands Financial Services Company (WDFN) declara un dividendo trimestral de $0.34* → No relevante · **Fuera de alcance (Latam, India…)**
  - *SES (SES) amplía hasta 2040 su acuerdo de capacidad con CANAL+* → No relevante · **Fuera de alcance (Latam, India…)** (las dos están descartadas)
- Si tiene **otros objetos**, se anotan esos y la empresa descartada no.
  - *Iberdrola y MediaMarkt firman un PPA en España* → Empresa · Iberdrola → **1** (Ceconomy, matriz de MediaMarkt, no se anota)
  - *La FTC presentará una demanda para bloquear la operación entre Cintas y UniFirst, según informa Semafor* → Empresa · Cintas → **-1** (UniFirst no se anota)
- Las descartadas **no se proponen** en `empresas_nuevas`.
- **Empresas nuevas (v3.9).** Una cotizada que no está en la tabla `empresas` se sigue proponiendo en `empresas_nuevas`,
  pero su afectación **no se escribe** hasta que esté dada de alta: `cargar.py` rechaza cualquier afectación de Empresa
  sin empresa_id. Si la noticia tiene otros objetos, anota esos.
- **Españolas pequeñas (aclaración de la v3.9).** Las cotizadas españolas del **Mercado Continuo** se dan de alta
  aunque sean pequeñas. Las de **BME Growth** o **Euronext Growth** (mercados de crecimiento) se descartan. Al
  proponer una española, indica en el comentario en qué mercado cotiza. **Las microcotizadas del Continuo se
  descartan** como cualquier otra microcotizada (20/11/2026; Ayco, Liwe).
- **Empresa pendiente de alta (aclaración de la v3.9).** Una noticia que solo trata de una empresa propuesta y todavía
  no dada de alta: no relevante, motivo **Empresa pendiente de alta** (no "Otros", que se reserva para los descartes
  reales). `cargar.py` guarda el id de la noticia en la propuesta. Cuando se decide sobre la empresa
  (`clasificacion/decidir_empresas.py`), sus noticias se reclasifican: si se da de alta, se anota la empresa; si se
  descarta, pasan a **Fuera de alcance (Latam, India…)**, o se anotan sus otros objetos.

### Aclaraciones del 28/10/2026 (v3.9)

- **Origen de declaraciones.** Las declaraciones públicas de responsables de un banco central o de un gobierno son
  **Hecho (empresa o dato oficial)**. Lo que llega por fuentes anónimas ("según fuentes", "fuentes de…") es
  **Rumor / según fuentes**.
  - *El BCE pausará las alzas de tipos ante la tensión en la deuda* (resumen: "Diferentes miembros del Consejo de
    Gobierno apuntan a diciembre…") → Hecho · Mercado · Europa → **1**
- **"A pesar de" / "pese a" + hecho.** El hecho se anota con su tono; el movimiento del precio no se anota (precio sin
  causa), salvo que el titular le atribuya otra causa explícita.
  - *Microsoft cae a pesar de batir previsiones con sus cuentas gracias al crecimiento de Azure* → Resultados · Hecho · Microsoft → **1**
  - *El oro cae pese a la tensión en Oriente Medio* → la tensión sostiene el oro: Global · Materias primas → **1**; la caída no se anota
  - *Lloyds cae pese a duplicar el beneficio trimestral: decepciona que no eleve sus previsiones* → la caída tiene otra
    causa explícita: Mercado · Lloyds → **-1**
  - **Entre dos hechos del mismo objeto** (12/11/2026): es la regla del "pero" al revés. Manda la oración principal,
    con tope **±1**, aunque por sí sola valiera ±2.
    - *Vodafone eleva previsiones pese a registrar pérdidas de 3.597 millones por ajustes contables* → Vodafone → **1**
    - *Digi entra en pérdidas operativas hasta septiembre pese a elevar sus ingresos un 15%* → Digi → **-1**
- **"Pero" y "aunque".** Con fuerzas opuestas sobre el mismo objeto, el valor es **0** (regla 11 c), salvo que el
  titular las una con "pero" o "aunque": entonces manda lo que va detrás, con valor **±1** en su sentido. Vale para
  cualquier tema, también Resultados, aunque la cifra vaya en sentido contrario.
  - *PIMCO espera una pausa de la Fed en octubre y una subida de tipos en diciembre* → EE. UU. → **0**
  - *Los mercados prevén que la Fed pause hoy los tipos, aunque descuentan una subida en diciembre* → EE. UU. → **-1**
  - *Endesa convence con sus resultados, pero los analistas ven la valoración exigente* → Empresa · Endesa → **-1**
  - Solo cuenta si lo que va detrás tiene tono contrario. Un "pero" que **solo matiza** el alcance ("aún no es
    generalizada", "todavía es pronto") no invierte nada: manda el hecho (25/11/2026).
    - *El clima empresarial de Alemania mejora: "La recuperación avanza, pero aún no es generalizada"* → DAX → **1**
  - *Santander cae, pero los analistas no dudan…* → Empresa · Santander → **1**
  - *La actividad mundial parece resistir, aunque se aprecia cierta inflexión* → Global · Economía → **-1**

  Tres precisiones:
  - **a) Mismo objeto con palabras distintas.** Si las dos partes hablan del mismo objeto con palabras distintas ("las
    bolsas" / "el mercado"), es el mismo objeto: manda lo que va detrás, con ±1. La causa que trae la segunda parte se
    anota aparte, con su propio tono, si tiene nexo explícito.
    - *La IA impulsa las bolsas, pero el petróleo vuelve a poner en alerta al mercado* → Global · Mercados → **-1**;
      Global · Petróleo → **1**
  - **b) Lo que va detrás no tiene dirección** ("mirará a", "estará pendiente de", "a la espera de"): es atención, no
    una fuerza opuesta. El tono sale solo de la primera parte (si es una cifra de resultados, manda la cifra).
    - *Rovi prepara un trimestre sólido, pero la bolsa mirará a su guía de 2027* → Empresa · Rovi → **1**
    - "Mantiene" (ventas, previsiones…) tampoco tiene dirección: *Reig Jofre gana un 46% menos hasta septiembre pero
      mantiene sus ventas en 241 millones* → Empresa · Reig Jofre → **-2** (manda la cifra del beneficio)
  - **c) El tope de ±1 se mantiene** aunque lo que va detrás sea muy grande por sí solo.
    - *Meta bate previsiones con el impulso de Muse, pero deberá pagar 25.000 millones por Cambridge Analytica* →
      Empresa · Meta → **-1**
- **Origen de los movimientos de precio con causa.** Si el titular trata del movimiento del precio (cae, sube, se
  hunde, se dispara, rebota, se desploma, "se estrella en Bolsa", "el mercado penaliza / castiga / premia"…), el origen
  es **Mercado**, sea cual sea la causa: resultados, ventas, previsiones, una operación… El valor sale del movimiento
  (con intensificador → ±2). El origen es **Hecho** solo cuando el titular trata de la cifra o del hecho en sí ("X
  gana…", "X eleva su beneficio…", "el beneficio de X sube un 17 %"). Si la caída es de un índice arrastrado por un
  componente, el índice no se anota.
  - *BBVA cae con fuerza tras sus resultados: los expertos señalan la debilidad de España y Turquía* → Mercado · Empresa · BBVA → **-2**
  - *El Ibex cae con fuerza arrastrado por los abultados recortes de BBVA tras resultados* → Mercado · Empresa · BBVA → **-1** (sin Ibex)
  - *Kering cae con fuerza en Bolsa ante los malos datos de ventas de Gucci* → Mercado · Empresa · Kering → **-2**
  - *Galp se hunde tras romper negociaciones con Moeve para fusionar sus negocios de petróleo* → Mercado · Empresa · Galp → **-2**
  - *El beneficio de Barclays sube un 17% hasta septiembre…* → Hecho (trata de la cifra)
- **"Datos clave" y titulares que mezclan precio y datos.** En los "Datos clave" de TradingView, y en cualquier titular
  que mezcle precio y datos, cada parte se evalúa por separado. El precio sin causa no se anota. Si no queda ningún
  hecho ni cifra con dirección, la noticia es **Precio sin causa**.
  - *Datos clave: AMD cae 8% y luego rebota; el margen operativo GAAP fue de 17%* → No relevante · **Precio sin causa**
    (el movimiento no tiene causa y el margen, sin comparación, no tiene dirección)
  - *Datos clave: HSBC Holdings (HSBA) cae a ~1,350p; lanza RedCoin* → Hecho · Empresa · HSBC → **0** (el precio se
    ignora; se anota el hecho corporativo)
- **En Resultados manda la cifra, no el verbo.** El umbral de la escala (beneficio +20 % o más → 2; −20 % o peor → -2)
  prevalece sobre el verbo del titular, salvo un "pero" o un "aunque" (punto anterior). La regla 10 f ("mismo dato,
  distinto verbo") queda para los datos macro.
  - *Aena dispara un 12% su beneficio aupada por el récord de tráfico y el alza de las tasas* → Empresa · Aena → **1**
  - **El umbral vale también para los ingresos** (18/11/2026): ingresos o ventas +20 % o más → **2**; −20 % o peor →
    **-2** (por debajo, ±1). Vale para los ingresos de la empresa o de un negocio o producto suyo nombrado.
    - *Datos clave: Los ingresos de Azure suben un 48%, se ofrecen 60,000 bajas voluntarias y caen las acciones* → Empresa · Microsoft → **2**
  - **Cifra de resultados ≥ ±20 % frente a una señal contraria menor** (19/11/2026). Si el titular junta, sin "pero",
    una cifra de beneficio o ingresos que supera el umbral y una señal en contra más débil (la empresa modera sus
    expectativas, un analista recorta el objetivo), manda la cifra con tope **±1**. No es 0 por fuerzas opuestas.
    - *Datos clave: Los ingresos de Cloudflare suben un 39%; … la empresa modera las expectativas de superar previsiones* → Empresa · Cloudflare → **1**
    - *Datos clave: La ganancia neta de StoneX sube un 72%; Jefferies recorta el precio objetivo a $53* → Empresa · StoneX → **1**
  - **El beneficio manda sobre los ingresos** (14/11/2026). Si el titular da ingresos y beneficio en sentidos
    opuestos sin "pero", no es resultado mixto: manda la cifra del beneficio.
    - *Audax eleva los ingresos hasta 1.470 millones y recorta un 38% el beneficio* → Empresa · Audax Renovables → **-2**
  - **Pérdidas.** Pérdidas sin comparación con el periodo anterior → **-1**. Paso explícito de beneficio a pérdidas
    ("entra en pérdidas", "pasa a números rojos") → **-2**.
    - *Iberpapel pierde 6,4 millones hasta septiembre por los costes energéticos* → Empresa · Iberpapel → **-1**
  - **Vuelta a beneficios** (12/11/2026). Es el reverso de "entra en pérdidas": paso explícito de pérdidas a
    beneficio ("vuelve a beneficios", "sale de pérdidas", "regresa a los números negros") → **2**.
    - *Telefónica vuelve a beneficios con 464 millones hasta septiembre* → Empresa · Telefónica → **2**
- **En Recomendación / análisis manda la cifra del potencial** o de la revisión del precio objetivo, con el mismo umbral
  que en Resultados: potencial ≥ +20 % → **2**; positivo menor → **1**; ≤ −20 % → **-2**; negativo menor → **-1**. Sin
  cifra: **±1** según la recomendación (comprar / sobreponderar o vender / infraponderar), **0** si es neutral o mantener.
  Si el titular junta además otro hecho en el mismo sentido, la cifra manda igual. Precisiones:
  - **Sin cifra pero con señal doble o intensificador** (14/11/2026): **±2** si el titular junta una revisión del
    objetivo y la recomendación en el mismo sentido ("eleva el precio objetivo y reitera comprar"), o si usa un
    intensificador claro ("espaldarazo", "apuesta fuerte", "dispara su objetivo", "recorta con fuerza"). Con una sola
    señal y sin intensificador, sigue en ±1.
    - *Espaldarazo de Bankinter a Santander y BBVA: eleva el precio objetivo y reitera 'comprar'* → Santander → **2** · BBVA → **2**
  - **Recomendación y objetivo sin cambios** (30/11/2026): si el analista mantiene la recomendación **y** el precio
    objetivo, el valor es **0**, sea cual sea la recomendación (comprar, neutral o vender). Reiterar no es noticia.
    - *Needham mantiene a Microchip Technology en «compra» y su precio objetivo en $85* → Empresa · Microchip → **0**
  - **Revisión casi nula** (19/11/2026): si el precio objetivo se revisa menos de un 1 % (en cualquier sentido),
    cuenta como "mantiene": **0**, salvo que la recomendación cambie.
    - *B of A Securities mantiene a Progressive en «compra» y recorta su precio objetivo de $262 a $261* → Empresa · Progressive → **0**
  - "Hasta X %" sin atribución clara a cada objeto = sin cifra (±1 por la recomendación).
  - Un descuento o una infravaloración que el analista califica de injustificado cuenta como potencial.
  - Las métricas automáticas de valoración (GF Value de GuruFocus y similares) no son un potencial de analista.
  - Con un "pero" se mantiene el tope de ±1 (regla del "pero").
  - **Una rebaja o una mejora explícita de la recomendación manda sobre la cifra** (12/11/2026): rebaja → **-1**,
    mejora → **1**, aunque el potencial que se cite sea alto o negativo.
    - *Rheinmetall pierde la recomendación de compra: el potencial del 42% ya no basta* → Rheinmetall → **-1**
  - **Revisión del objetivo en contra del potencial** (14/11/2026): si el precio objetivo baja pero el potencial sigue
    siendo positivo (o al revés), tope **±1** en el sentido del potencial. Si van en el mismo sentido, la cifra completa.
    - *NVIDIA Corporation: precio objetivo a 12 meses baja a $309.21; potencial subida del 78%* → Nvidia → **1**
  - *BofA corona a CaixaBank y Santander… con un potencial de hasta el 27%* → CaixaBank → **1** · Santander → **1**
  - *BofA ve un descuento injustificado del 40% en Puig y mantiene comprar* → Empresa · Puig → **2**
  - *Goldman recorta un 25% su objetivo del Kospi, pero todavía ve un potencial cercano al 60%* → Mercado · Corea → **1**
  - *Santander bate previsiones y Bankinter ve un potencial del 26,6% en bolsa* → Empresa · Santander → **2**
  - *Bankinter ve un potencial del 20,9% en EssilorLuxottica tras superar las previsiones* → Empresa · EssilorLuxottica → **2**
  - *Raymond James apuesta por MACOM y apunta a los 300 dólares* (sin porcentaje) → Empresa · MACOM → **1**
- **Advertencias o sanciones con muertes.** Si una advertencia de un regulador, una demanda o un problema de producto
  menciona fallecimientos, es un hecho grave: **-2**, aunque no sea una multa ni una retirada.
  - *La FDA emite una advertencia sobre las camas Medline tras dos fallecimientos y 16 lesiones graves* → Empresa · Medline → **-2**
- **Rechazo regulatorio de un fármaco propio** (16/11/2026). Que la FDA, la EMA u otro regulador rechace aprobar un
  fármaco o producto sanitario de la empresa es un hecho grave: **-2**, aunque el verbo no tenga intensificador.
  - *La FDA de EEUU rechaza aprobar el medicamento contra el cáncer de pulmón de Summit Therapeutics* → Empresa · Summit Therapeutics → **-2**
- **Precios al consumo de alimentos** (fruta, verdura, la cesta de la compra) no son Materias primas: si no hay un dato
  de inflación de un país, la noticia es **Otros**.
- **Compras y ventas de acciones de directivos o de inversores relevantes.** Que un directivo de la compañía, o un
  inversor ajeno relevante (un fondo activista, una empresa del sector, un inversor de referencia), compre acciones o
  tome una participación es una señal muy positiva: **+2**. Que las venda: **-2**. No entran las recompras de la propia
  empresa (Corporativo, con su valor habitual) ni las notificaciones rutinarias de fondos índice al cruzar un umbral
  (BlackRock con el 1 %): estas no se anotan (contraparte pasiva). Tampoco entran los fondos que arbitran una fusión
  u opa ya anunciada (no es una apuesta por la empresa): **0** (12/11/2026).
  - *Capula, cuarto mayor 'hedge fund' de Europa, se lanza a arbitrar la fusión de Cirsa* → Empresa · Cirsa → **0**
  - **Cualquier inversor nombrado cuenta como relevante** (10/12/2026). No se juzga si el comprador es grande o
    pequeño: el inversor que lee el titular no lo sabe y reacciona igual. Que una gestora, un banco o un inversor con
    nombre compre o suba su participación es **+2**; que venda o la reduzca, **-2**. La excepción de las notificaciones
    rutinarias de fondos índice (BlackRock, Vanguard al cruzar un umbral) se mantiene.
    - *¿Nike en oferta? Capital Wealth empieza a comprar tras la caída del 46%* → Empresa · Nike → **2**
    - *JP Morgan sube hasta el 3,5% su participación en Enagás, en máximos desde febrero* → Empresa · Enagás → **2**
- **Precio de la luz** (10/12/2026). Que la luz suba favorece al Ibex 35, por el peso de las eléctricas en el índice:
  subida → Ibex **positivo**; bajada → **negativo**. Con cifra extrema o intensificador, **±2**.
  - *Los precios de la luz no dan tregua y suben un 186% interanual en noviembre* → Mercado · Ibex 35 → **2**
- **Posiciones cortas** (18/11/2026). Que los fondos tomen posiciones cortas en una empresa es **-1**; si el titular lo
  presenta como un ataque o con intensificador ("pasan al ataque", "atacan", "acorralan", "se ceban"), **-2**.
  - *Los hedge asoman en Merlin tras un rebote del 4,4% en cinco sesiones* → Empresa · Merlin Properties → **-1**
  - *Los hedge pasan al ataque en Colonial con la vista en Francia* → Empresa · Colonial → **-2**
  - *Botín compra acciones de Santander por 3,1 millones de euros* → Empresa · Santander → **2**
  - *Datos clave: Air Liquide SA informa una participación de Elliott…* → Empresa · Air Liquide → **2**
  - Vale aunque el titular trate de lo que ganó el inversor con la venta (18/11/2026): *María del Pino gana 445
    millones a través de su holding gracias a la venta de acciones de Ferrovial* → Empresa · Ferrovial → **-2**
  - También cuenta cuando quien compra o vende es una **persona muy relevante** aunque no sea directivo ni inversor de
    referencia (un jefe de Estado o de Gobierno, un gran inversor conocido), sea cual sea la cantidad (19/11/2026):
    *Trump compró acciones de Nvidia por hasta 265.000 dólares* → Empresa · Nvidia → **2**
- **Protagonistas y contrapartes pasivas.** Los protagonistas de una operación (comprador, vendedor, la empresa que
  anuncia) se anotan aunque su tono sea 0. Las contrapartes pasivas (inquilino, cliente o socio de un contrato,
  accionista que se notifica, empresa que solo es la causa) no se anotan.
  - *Intertek aprueba el acuerdo con EQT* → Intertek → **1** · EQT AB (compradora) → **0**
  - No se anotan: Crédit Agricole como inquilina de Merlin, Alphabet en el PPA de Fortum, BlackRock como accionista
    que se notifica.
- **Acuerdos y contratos sin cifra** (12/11/2026). Por defecto **0** (informativo). **1** solo si el titular lo valora
  ("estratégico", "récord", "histórico", "gran contrato") o si es un contrato con un cliente de peso que el titular
  nombra. Con cifra, se valora por la cifra en su contexto.
  - *Quantinuum amplía su colaboración con…* → **0** · *Navantia se alía con la noruega Kongsberg para…* (cliente de
    peso nombrado) → Kongsberg → **1**
- **Resultados de una filial que cotiza aparte** (12/11/2026). Si la filial no está en la tabla y el titular la nombra
  junto con la matriz (Telefônica Brasil → Telefónica), se anota la matriz con tope **±1**: no es el resultado del grupo.
  - *Telefônica Brasil aumenta un 30,1% interanual su beneficio neto en el tercer trimestre* → Telefónica → **1**
- **Cobro de dividendos.** Las noticias sobre fechas o trámites para cobrar un dividendo ya anunciado no son
  relevantes: **Agenda / convocatoria** si solo dan la fecha, **Finanzas personales** si explican qué hacer para
  cobrarlo. El anuncio de un dividendo nuevo, o de un cambio en el dividendo, sí es relevante.
  - *Último día para cobrar los dividendos de Inditex y Santander* → No relevante · **Agenda / convocatoria**
  - *Inditex y Santander reparten 4.500 millones en dividendos: ¿qué hay que hacer para cobrarlos?* → No relevante · **Finanzas personales**

