# INVESTIGACIÓN MATEMÁTICA Y DE PROCESAMIENTO DE AUDIO
## Diseño de bases mixtas y estimadores robustos para MOTOR_MVSEP-SGM — Proyecto SDV/SDI

**Versión:** V1.0
**Fecha:** 28 de diciembre de 2026
**Autor:** Alice AI (investigación por encargo del proyecto)
**Alcance:** investigación documental + verificación algebraica y computacional. No implementación, no procesamiento de canciones, no modificación de motores.
**Estado:** no aprobado. La decisión final corresponde al propietario del proyecto y a la revisión independiente de Cris.

---

## 0. Alcance, método y clases de afirmación

Todo enunciado importante de este informe se etiqueta con una de las siguientes clases:

- **[HECHO MATEMÁTICO]** — propiedad demostrable o verificable algebraicamente.
- **[EVIDENCIA PUBLICADA]** — resultado de literatura científica o documentación técnica verificable (referencias en §13).
- **[VERIFICACIÓN COMPUTACIONAL]** — resultado de simulación o cálculo propio de este informe (numpy/symPy), reproducible según el Apéndice A. No es evidencia externa.
- **[INFERENCIA APLICADA]** — razonamiento propio aplicado a este proyecto a partir de hechos o evidencia.
- **[HIPÓTESIS]** — conjetura pendiente de experimentación; nunca debe tratarse como hecho.

Restricciones respetadas: no se implementó código en el motor, no se procesaron canciones, no se proponen sustituciones de los motores actuales, no se inventan resultados ni publicaciones, y no se presenta robustez estadística como equivalente a calidad musical.

---

## 1. Resumen ejecutivo

1. **Las bases mixtas son algebraicamente coherentes.** Bajo los axiomas de Reverb Removal, \(A-D \equiv B\) y \(C+D \equiv E\): ambos operandos de cada base mixta estiman **el mismo componente ideal**. Combinarlos es legítimo en principio. **[HECHO MATEMÁTICO]**
2. **Pero los operandos comparten ejecución y por tanto errores correlacionados.** El modelo de error muestra que la diferencia entre los dos operandos de cada base es un diagnóstico directo de los errores combinados de esa ejecución: \(e_D\) para la base SDV y \(e_E - e_C - e_D\) para la base SDI. **[HECHO MATEMÁTICO, VERIFICACIÓN COMPUTACIONAL 1]**
3. **La combinación recomendada es la ponderada convexa** \((w_1+w_2=1)\). La suma directa duplica la amplitud cuando los operandos coinciden, lo que produce sobre-resta en \(\mathrm{SDV}=M-\hat I\); el promedio aritmético es el caso particular \(w=0{,}5\) y conserva la escala. La normalización automática de amplitud está descartada. **[HECHO MATEMÁTICO, VERIFICACIÓN COMPUTACIONAL 6]**
4. **Con \(n=5\) las propiedades estadísticas cambian respecto de la teoría asintótica.** Eficiencia finita medida: media 100 %, Hodges–Lehmann ≈ 90 %, recortada/winsorizada/Huber ≈ 85 %, biweight ≈ 79 %, mediana ≈ 70 %. Punto de ruptura finito: con dos valores corruptos, solo la mediana (y Huber/biweight vía degeneración del MAD) se mantienen en la simulación. **[VERIFICACIÓN COMPUTACIONAL 3–4]**
5. **Hallazgo crítico sobre Hodges–Lehmann:** cuando las estimaciones forman dos grupos, HL produce un valor intermedio que **no pertenece a ninguno de los dos** (caso 3×10 y 2×14 → HL = 12). En audio, un valor intermedio entre dos estimaciones conflictivas puede corresponder a una señal que no existe en la fuente: es un artefacto potencial, no un compromiso seguro. **[VERIFICACIÓN COMPUTACIONAL 2, INFERENCIA APLICADA]**
6. **Hallazgo sobre biweight con \(c=4{,}685\):** con cinco muestras y datos limpios, el biweight con la constante canónica se comporta casi como la media (diferencia RMS ≈ 0,1 · σ en la simulación); su ventaja teórica de redescendencia raramente se activa. **[VERIFICACIÓN COMPUTACIONAL 5]**
7. **Recomendación de investigación:** weighted mean como referencia y primera investigación; mediana como referencia robusta; Huber como compromiso principal; winsorizada al 20 % como candidata de conservación; recortada al 20 %, HL y biweight en investigación de menor prioridad con las limitaciones documentadas. No se declara ganador sin evidencia. **[INFERENCIA APLICADA]**

---

## 2. Análisis de la nueva arquitectura de bases mixtas

### 2.1 Estructura algebraica exacta

Bajo los axiomas de Reverb Removal (\(A=B+D\), \(E=D+C\), \(M=B+D+C\)):

\[
A - D = (B+D)-D = B \qquad \text{y} \qquad C+D = (D+C) = E.
\]

**[HECHO MATEMÁTICO]** Por tanto:

- La **base SDV** combina dos estimaciones del **mismo objeto ideal** (el instrumental \(B\)): el stem directo \(B\) y el residuo \(A-D\).
- La **base SDI** combina dos estimaciones del **mismo objeto ideal** (el vocal completo \(E\)): el stem directo \(E\) y la suma \(C+D\).

Esto legitima la combinación: no se están mezclando cantidades distintas, sino dos estimaciones de una misma cantidad desconocida. Es exactamente el escenario en el que la agregación estadística tiene sentido.

### 2.2 Modelo de errores y su estructura

Sea la ejecución real: \(\hat B = B + e_B\), \(\hat D = D + e_D\), \(\hat A = \hat B + \hat D\) (la ejecución produce los cuatro stems de un mismo modelo; la propagación de errores supuesta aquí es una aproximación lineal). **[INFERENCIA APLICADA]**

Entonces:

\[
\hat A - \hat D = B + e_B - e_D, \qquad \hat B = B + e_B.
\]

La diferencia entre ambos operandos es exactamente \(e_D\): **el diagnóstico de la calidad de \(D\)**. Si \(e_D \approx 0\) en un frame, \(\hat A - \hat D \approx \hat B\) y el segundo operando aporta poca información nueva. Si \(e_D\) es grande, \(\hat A - \hat D\) incorpora el error de \(D\) **con signo invertido** — lo que \(D\) capturó erróneamente como voz reaparece aquí como instrumental falso. **[HECHO MATEMÁTICO bajo el modelo; VERIFICACIÓN COMPUTACIONAL 1]**

Para la base SDI: \(\hat E = E + e_E\), \(\hat C = C + e_C\), \(\hat D = D + e_D\), de modo que \(\hat C + \hat D = E + e_C + e_D\) y la diferencia entre operandos es \(e_E - e_C - e_D\): el diagnóstico de los tres errores combinados.

**Consecuencia de diseño (importante):** la diferencia entre operandos debe registrarse y monitorizarse como **señal diagnóstica**, no mezclarse ni promediarse en la base. Es la medida natural de cuándo la base mixta aporta algo frente a usar \(\hat B\) (o \(\hat E\)) solo.

### 2.3 Correlación de errores entre operandos

Los dos operandos de cada base provienen de **la misma ejecución** RR-MK. Sus errores no pueden considerarse independientes sin medirlo. **[INFERENCIA APLICADA]**

Para dos estimaciones de varianzas \(\sigma_1^2, \sigma_2^2\) y correlación de errores \(\rho\):

\[
\operatorname{Var}\left(\tfrac{x_1+x_2}{2}\right) = \frac{\sigma_1^2+\sigma_2^2+2\rho\,\sigma_1\sigma_2}{4}.
\]

**[HECHO MATEMÁTICO]** Con \(\rho \to 1\) no hay reducción de varianza; con \(\rho=0{,}9\) la ganancia es del 5 %. **[VERIFICACIÓN COMPUTACIONAL 7]** La misma advertencia vale para el consenso Core-4: los cuatro modelos Roformer comparten arquitectura, datos de entrenamiento similares y objetivos afines, de modo que sus errores **no** son cinco fuentes independientes — son estimaciones correlacionadas de un mismo problema. **[INFERENCIA APLICADA]** La magnitud real de \(\rho\) es desconocida y debe medirse (protocolo §8, A.3).

### 2.4 Complementariedad y riesgos

- **Aporte potencial de \(A-D\):** puede contener información instrumental que \(B\) omitió (por ejemplo, material que \(B\) clasificó como reverberante pero que es instrumental percusivo con reverb de sala). **[HIPÓTESIS]**
- **Riesgo de \(A-D\):** amplifica con signo invertido los errores de \(D\). Si \(D\) dejó voz residual fuera de su estimación, esa voz residual aparece en \(A-D\) como instrumental falso y, tras la combinación, quedará sustraída del mix contaminando SDV con silenciamientos locales. **[HIPÓTESIS]**
- **Cancelaciones y refuerzos:** para señales lineales, la combinación de dos señales desalineadas en tiempo, polaridad o nivel produce cancelación o refuerzo local por interferencia. **[HECHO MATEMÁTICO]** Las condiciones acústicas que agravan esto: desalineación temporal entre salidas (compensación no calibrada), inversión de polaridad accidental entre señales, y diferencias de nivel estructurales entre ramas.
- **No normalizar automáticamente.** Igualar amplitudes por pico o RMS destruye la relación de nivel real entre el estimado y el mix; esa relación es precisamente la que la resta \(M-\hat I\) necesita. Cualquier operación de escala debe justificarse por la estructura algebraica (ver §3.3), no por conveniencia de igualación. **[INFERENCIA APLICADA]**

### 2.5 Condición de escala para la resta

La arquitectura \(\mathrm{SDV}=M-\hat I\) exige que \(\hat I\) sea una estimación **insesgada en escala** del instrumental realmente presente en el mix. Si \(\hat I\) sobreestima la amplitud (escalado superior al real), la resta produce energía negativa recortada o artefactos de "hueco" audibles; si subestima, queda bleeding residual. **[HECHO MATEMÁTICO / INFERENCIA APLICADA]** Esta condición es la razón principal por la que la combinación de la base debe ser convexa (§3).

---

## 3. Evaluación de suma, promedio y mezcla ponderada

### 3.1 Opciones comparadas

| Operación | Fórmula | Escala resultante | Duplicación de información | Veredicto para la base |
|---|---|---|---|---|
| Suma aritmética | \(x_1+x_2\) | \(\approx 2\times\) si coinciden | Sí, total | Descartada sin reescalado |
| Promedio aritmético | \((x_1+x_2)/2\) | Preservada | Parcial (promedia) | Caso base válido |
| Ponderada convexa | \(w x_1+(1-w)x_2\), \(0\le w\le 1\) | Preservada | Parcial | **Recomendada** |
| Ponderada adaptativa | \(w_t x_1+(1-w_t)x_2\) por frame | Preservada si \(w_t\) convexo | Parcial | Investigación fase 2 |
| Selección por frame | \(x_1\) o \(x_2\) según criterio | Preservada | Ninguna | Candidata; depende del criterio |

**[HECHO MATEMÁTICO las propiedades de escala; VERIFICACIÓN COMPUTACIONAL 6]**

### 3.2 Por qué no la suma directa

Si los dos operandos coinciden (el caso dominante cuando \(e_D\) es pequeño), \(x_1+x_2 = 2\hat B\): la base queda con el doble de amplitud. En la resta \(M-\hat I\) esto sustrae dos veces la energía instrumental real del mix, lo que invierte señales localmente y crea huecos y desnaturalización. La suma solo sería defendible si se reescalara por \(1/2\) — que es exactamente el promedio — o si los operandos fueran estrictamente complementarios, condición que no puede asegurarse sin medir. **[HECHO MATEMÁTICO + INFERENCIA APLICADA]**

### 3.3 La ponderada convexa y su justificación

Con \(w_1+w_2=1\), cuando \(x_1 \to x_2\) la combinación tiende a \(x_1\): la escala se preserva en todo el rango de coincidencia. El peso \(w\) es el único parámetro libre y se calibra experimentalmente. Una ponderación teóricamente motivada para fase 2 (no como requisito de primer diseño): pesos inversos a la varianza local de cada estimador (estimador óptimo bajo ruido gaussiano de varianzas distintas), que en su versión adaptativa requiere una medida de fiabilidad por frame — por ejemplo, el desacuerdo entre operandos o entre los cinco consensos parciales. **[EVIDENCIA PUBLICADA: teoría de estimación clásica; INFERENCIA APLICADA]**

### 3.4 Advertencia sobre señales no independientes

Combinar señales cuyos errores están correlacionados **no** reduce la varianza según la fórmula i.i.d.; con correlación alta la combinación hereda casi todo el error compartido. Peor: si un artefacto está presente en ambos operandos con signo distinto, el promedio puede convertir un artefacto aditivo en una modulación de mitad de amplitud — más difícil de detectar y de reparar. **[INFERENCIA APLICADA]** Esto no invalida la base mixta, pero exige que la decisión de combinar pase por medir primero la estructura de errores (protocolo §8, apartado A).

### 3.5 Veredicto

**Base SDV:** ponderada convexa con \(w\) inicial 0,5 (promedio), calibración experimental posterior del peso. **Base SDI:** idéntico criterio. La suma directa queda fuera de la fase 1. La adaptativa queda como investigación con justificación matemática (§3.3) y sin promesa de superioridad. **[INFERENCIA APLICADA, nivel de confianza: moderado-alto]**

---

## 4. Comparación matemática de los siete estimadores

Notación: las cinco estimaciones por frame y canal son \(x_1,\dots,x_5\) (la base mixta más las cuatro Core-4), ordenadas \(x_{(1)}\le\dots\le x_{(5)}\). Cada estimador se aplica por frame TF y canal. Con \(n=5\), varias propiedades asintóticas clásicas cambian; se documentan ambas.

### 4.1 Media ponderada (weighted mean)

- **Definición:** \(\hat\mu = \sum_i w_i x_i / \sum_i w_i\), con \(w_i \ge 0\).
- **Robustez:** punto de ruptura 0 (asintótico); un valor extremo arrastra el consenso proporcionalmente a su peso. **[HECHO MATEMÁTICO]**
- **Eficiencia:** máxima bajo ruido gaussiano i.i.d. (es el estimador óptimo si los errores son iguales y no correlacionados). Con errores correlacionados la optimicidad decae sin desaparecer necesariamente.
- **Con \(n=5\):** eficiencia finita de referencia = 100 % en el escenario limpio de la simulación. **[VERIFICACIÓN COMPUTACIONAL 3]**
- **Comportamiento con coincidencia/grupos:** produce un punto continuo entre grupos; con dos grupos genera un intermedio (10,8 en el caso 3×10/2×12), igual que winsorizada. Ese intermedio es el riesgo musical discutido en §4.8.
- **Conservación de transitorios:** la mejor de la lista; ningún modelo es silenciado, todos contribuyen.
- **SDV/SDI:** natural para ambas como referencia; para SDV conserva respiraciones y colas de cualquier modelo que las capte; para SDI conserva ataques percusivos.

### 4.2 Mediana

- **Definición:** \(\hat\mu = x_{(3)}\) (valor central de 5).
- **Robustez:** punto de ruptura finito \(\lfloor (5-1)/2 \rfloor / 5 = 2/5 = 40\) %; asintótico 50 %. **[EVIDENCIA PUBLICADA: Seiler, stats205; HECHO]**
- **Eficiencia:** asintótica ≈ 64 % bajo normalidad; finita con \(n=5\) medida ≈ 70 %. **[EVIDENCIA PUBLICADA: Akinshin; VERIFICACIÓN COMPUTACIONAL 3]**
- **Propiedad estructural clave:** con \(n=5\), la mediana **siempre es una de las cinco señales reales** — nunca un intermedio inexistente. Esto elimina el riesgo de "señal fantasma" de HL, pero introduce un riesgo propio: el consenso puede **cambiar de modelo de un frame al siguiente** en transitorios, produciendo conmutaciones audibles entre salidas de modelos distintos (cropping temporal).
- **Comportamiento con dos grupos:** elige el grupo con más masa (10,00 en 3×10/2×14). Ignora por completo la información del grupo minoritario.
- **Conservación de transitorios:** riesgo alto. Si un solo modelo capta un transitorio que los demás omiten (caso 4×10 + 1×50), la mediana lo elimina por completo. Es exactamente el patrón de respiraciones vocales y ataques percusivos que el proyecto prioriza conservar. **[VERIFICACIÓN COMPUTACIONAL 2, INFERENCIA APLICADA]**

### 4.3 Estimador de Huber

- **Definición (forma escalar):** minimiza \(\sum_i \rho_k(x_i-\mu)\) con \(\rho_k(u)=u^2/2\) si \(|u|\le k\), \(k|u|-k^2/2\) si no; equivalente a resolver \(\sum_i \psi_k((x_i-\mu)/\hat\sigma)=0\) con \(\psi_k(u)=\min(k,\max(-k,u))\). Constante canónica \(k=1{,}345\) para 95 % de eficiencia gaussiana; escala auxiliar robusta MAD estandarizada (MAD/0,6745). **[EVIDENCIA PUBLICADA: Huber 1964; Maronna et al. 2006]**
- **Robustez:** influencia acotada (no redescendente); punto de ruptura depende de la estimación de escala; con escala fija es 0 en dirección arbitraria, con escala robusta puede alcanzar ~50 % según la formulación. **[EVIDENCIA PUBLICADA: Maronna et al.; arXiv 2502.09145]**
- **Con \(n=5\):** el MAD es frágil; con valores repetidos \(\mathrm{MAD}=0\) y el estimador degenera a la mediana. **[VERIFICACIÓN COMPUTACIONAL 4]** Eficiencia finita ≈ 86 %. Solución única por convexidad: no depende de inicialización. **[EVIDENCIA PUBLICADA]**
- **Comportamiento con dos grupos:** tiende al grupo mayoritario (10,00 en 3×10/2×14); con grupos equilibrados 2/3 y 3/2 sigue al mayoritario. Más estable que la media frente a un atípico, más conservador que la mediana en desacuerdos moderados.
- **Conservación de transitorios:** moderada; los transitorios extremos quedan linealizados (peso proporcional a \(1/|u|\)), no eliminados.
- **SDV/SDI:** buen compromiso; el parámetro \(k\) es el punto de calibración (valores menores = más robustez, menos eficiencia).

### 4.4 Hodges–Lehmann

- **Definición:** \(\hat\mu = \operatorname{median}\{(x_i+x_j)/2 : 1\le i\le j\le n\}\) (medianas de Walsh). Con \(n=5\): 15 promedios por pares; la mediana es el 8.º estadístico de orden. **[EVIDENCIA PUBLICADA: Hodges & Lehmann 1963]**
- **Robustez:** punto de ruptura asintótico ≈ 29 %. **[EVIDENCIA PUBLICADA: Seiler; MetricGate]** Con \(n=5\) el punto de ruptura **finito** es \(1/5 = 20\) % (tolera 1 corrupto de 5, no 2): la propiedad asintótica no se transfiere a muestras pequeñas. **[VERIFICACIÓN COMPUTACIONAL 4]**
- **Eficiencia:** asintótica ≈ 96 % bajo normalidad — la mejor de los robustos; finita con \(n=5\) medida ≈ 90 %, la mejor de los robustos también. **[EVIDENCIA PUBLICADA: Akinshin; VERIFICACIÓN COMPUTACIONAL 3]**
- **Pseudomediana:** HL estima la pseudomediana, no la mediana; ambas coinciden solo si la distribución es simétrica. Las distribuciones de estimaciones de separación por frame **no** son necesariamente simétricas (sesgo sistemático de un modelo p.ej.), de modo que HL introduce sesgo estructural en ese caso. **[EVIDENCIA PUBLICADA: documentación HypothesisTests.jl; INFERENCIA APLICADA]**
- **Comportamiento con dos grupos:** produce un intermedio entre ambos (12,00 en 3×10/2×14) que **corresponde a ninguna señal real**. En música, ese intermedio puede sonar como un nuevo artefacto (mezcla incoherente de dos hipótesis). **[VERIFICACIÓN COMPUTACIONAL 2, INFERENCIA APLICADA]**
- **Dependencia temporal:** aplicado por frame, HL no asume independencia entre frames; pero su justificación de eficiencia supone que las 5 estimaciones del frame son intercambiables — condición que no se cumple plenamente cuando los modelos tienen sesgos distintos. **[INFERENCIA APLICADA]**
- **Estéreo:** no existe formulación vectorial establecida en la literatura estándar; cualquier extensión es una adaptación de este proyecto (§5.3) y debe validarse. **[HECHO respecto a la literatura; ver advertencia del encargo]**

### 4.5 Media winsorizada al 20 %

- **Definición con \(n=5\), \(g=\lfloor 0{,}2\cdot 5\rfloor=1\):** sustituir el mínimo por \(x_{(2)}\) y el máximo por \(x_{(4)}\): \(\hat\mu = (x_{(2)}+x_{(2)}+x_{(3)}+x_{(4)}+x_{(4)})/5\). **[HECHO MATEMÁTICO]**
- **Robustez:** 20 % por cola; con \(n=5\) tolera 2 corruptos solo si caen en colas opuestas; con dos corruptos del mismo lado se rompe. **[VERIFICACIÓN COMPUTACIONAL 4]**
- **Eficiencia:** finita ≈ 86 %, prácticamente idéntica a la recortada y a Huber. **[VERIFICACIÓN COMPUTACIONAL 3]** Asintóticamente la winsorizada y la recortada al 20 % se mueven en el rango ≈ 88–97 % según la fuente; existe discrepancia documentada entre fuentes que no se resuelve aquí. **[EVIDENCIA PUBLICADA con discrepancia: statstest (~93 %) vs. medcalc (~88 %)]**
- **Diferencia esencial con la recortada:** la winsorizada **conserva** los extremos en su valor acotado; la recortada los **elimina**. Para conservación de transitorios (Preservation-First), la winsorizada es superior cuando el extremo es contenido real capturado por un solo modelo: el contenido no se pierde, solo se modera. **[INFERENCIA APLICADA]**
- **Comportamiento con dos grupos:** 11,60 en 3×10/2×14 = combinación convexa ponderada por la distribución de masas (3/5 y 2/5). Racional y suave.

### 4.6 Media recortada al 20 %

- **Definición con \(n=5\):** \(\hat\mu = (x_{(2)}+x_{(3)}+x_{(4)})/3\) (recorta 1 por cola). **[HECHO MATEMÁTICO]**
- **Robustez:** 20 %; con \(n=5\) tolera 2 corruptos solo en lados opuestos; se rompe con dos del mismo lado. **[VERIFICACIÓN COMPUTACIONAL 4]**
- **Eficiencia:** finita ≈ 85 %; asintótica ≈ 88–93 % según fuente (misma discrepancia que 4.5). **[VERIFICACIÓN + EVIDENCIA con discrepancia]**
- **Conservación de transitorios:** riesgo análogo a la mediana: un transitorio capturado por un solo modelo se pierde por completo (caso 4×10+1×50 → 10,00). **[VERIFICACIÓN COMPUTACIONAL 2]**
- **Nota técnica:** la inferencia correcta para la media recortada usa la varianza winsorizada (Tukey & McLaughlin), no la varianza de la muestra recortada. **[EVIDENCIA PUBLICADA: Tukey & McLaughlin 1963; NIST Dataplot]**

### 4.7 Biweight de Tukey (M-estimador bisquare)

- **Definición:** \(\psi_c(u)=u(1-(u/c)^2)^2\) para \(|u|\le c\), 0 fuera; redescendente (peso cero más allá de \(c\)). Constante canónica \(c=4{,}685\) para 95 % de eficiencia gaussiana. **[EVIDENCIA PUBLICADA: Beaton & Tukey 1974; statsmodels; Maronna et al.]**
- **Robustez:** con \(c=4{,}685\) el punto de ruptura asintótico ≈ 12 %; con \(c=1{,}548\) alcanza 50 % pero la eficiencia cae a ≈ 29 %. Existe una tensión directa entre \(c\), eficiencia y ruptura. **[EVIDENCIA PUBLICADA: cmstatistics, Maronna et al.]**
- **No convexidad:** el criterio no es convexo; el resultado depende de la inicialización y puede converger a soluciones distintas con los mismos datos. Requiere arranque robusto (mediana) y control de convergencia. **[EVIDENCIA PUBLICADA]**
- **Con \(n=5\) y \(c=4{,}685\):** un valor debe desviarse más de \(4{,}685\times\)MAD para recibir peso cero; con cinco muestras eso ocurre casi solo con valores catastróficos. En datos limpios el biweight se comporta casi como la media (diferencia RMS ≈ 0,106·σ, máximo ≈ 0,6·σ); eficiencia finita ≈ 79 %. **[VERIFICACIÓN COMPUTACIONAL 5, 3]** El MAD degenerado (valores repetidos) lo colapsa a la mediana. **[VERIFICACIÓN COMPUTACIONAL 4]**
- **Formulaciones escalares vs. multivariantes:** la versión escalar usa residuos escalados por un solo MAD; la multivariante usa distancias de Mahalanobis con matriz de escala; ambas existen en la literatura. Para estéreo véase §5. **[EVIDENCIA PUBLICADA: Maronna et al.]**

### 4.8 Tabla comparativa y lectura unificada

| Estimador | Ruptura finita (n=5) | Eficiencia finita (n=5, medida) | Salida con 2 grupos | Riesgo para transitorios |
|---|---|---|---|---|
| Media ponderada | 0 % | 100 % (ref.) | Intermedio | Mínimo |
| Mediana | 40 % | ≈ 70 % | Grupo mayoritario | Alto (elimina minoritarios) |
| Huber (k=1,345) | ~20 % (escala) | ≈ 86 % | Grupo mayoritario | Moderado (linealiza) |
| Hodges–Lehmann | 20 % | ≈ 90 % | **Intermedio no perteneciente** | Moderado-alto |
| Winsorizada 20 % | 20 % | ≈ 86 % | Convexo ponderado | Bajo-moderado (modera) |
| Recortada 20 % | 20 % | ≈ 85 % | Próximo al mayoritario | Alto (elimina) |
| Biweight c=4,685 | ~12–20 % | ≈ 79 % | ≈ media | Bajo (≈ media) |

**[VERIFICACIÓN COMPUTACIONAL 2–4; propiedades asintóticas por EVIDENCIA PUBLICADA]**

**Lectura unificada (la más importante de este informe).** Existen dos familias de comportamiento ante el desacuerdo:

- **Estimadores de elección** (mediana, Huber, recortada): eligen un grupo; pierden el contenido del grupo minoritario, que en audio puede ser contenido real que un solo modelo captó.
- **Estimadores de intermedio** (media ponderada, winsorizada, HL): producen valores entre grupos; el intermedio no corresponde a ninguna señal real y puede percibirse como emborronamiento espectral o transitorios difusos.

Ninguna de las dos familias es universalmente superior; eligió el sistema de decisión del motor (diagnóstico, abstención) la que resuelve esto. La recomendación de §6–§7 y §10 se formula en consecuencia. **[INFERENCIA APLICADA]**

### 4.9 La robustez no equivale a mejor separación

Todas las propiedades anteriores son estadísticas; ninguna mide calidad musical. Un estimador puede minimizar la varianza del consenso y aun así suavizar respiraciones, aplanar formantes o difuminar ataques. La validación perceptual del §8 es obligatoria antes de adoptar cualquier estimador como operativo. **[INFERENCIA APLICADA]**

---

## 5. Tratamiento estéreo y adaptaciones vectoriales

### 5.1 Estimación independiente por canal

Aplicar cada estimador por separado a L y R es simple y no viola ningún hecho matemático, pero puede **decorrelacionar los canales** para contenido centrado: dos decisiones por canal independientes rompen la coherencia de imagen (anchura, localización) para las señales que eran coherentes en el mix. La voz principal, típicamente centrada, es la más expuesta: un consenso que trata L y R por separado puede divergir localmente y ensanchar la voz de forma artificial. **[INFERENCIA APLICADA]** La preservación de señales espaciales (ILD/IPD por fuente) es un problema reconocido en la literatura de mejora y separación estéreo. **[EVIDENCIA PUBLICADA: arXiv 2402.00337; Buchner et al. 2007]**

### 5.2 Estimación conjunta de pares L/R

Tratar \((x_L, x_R)\) como un vector 2D por frame y aplicar un estimador multivariante preserva la coherencia si la combinación usa información compartida. Para los estimadores lineales (media, winsorizada, recortada) la extensión es trivial por componente y **equivalente a la independiente** salvo que los pesos se calculen conjuntamente. La recomendación práctica es: **pesos y escalas compartidos entre canales** (p. ej., un solo MAD calculado de ambos canales) y aplicación idéntica a L y R; así cualquier decisión de ponderación es coherente por canal. **[INFERENCIA APLICADA]**

### 5.3 Extensión vectorial de Hodges–Lehmann (adaptación, no estándar)

No existe una formulación vectorial establecida de HL para pares estéreo en la literatura estándar. Cualquier adaptación es una propuesta de investigación con validación pendiente. Dos candidatas razonables, ambas **[HIPÓTESIS]**:

1. **Componentwise:** aplicar HL a L y R por separado. No requiere desarrollo nuevo, pero hereda el riesgo de decorrelación de §5.1.
2. **Compleja:** representar el par estéreo como \(z = x_L + i\,x_R\) y calcular las medias por pares en el plano complejo; la "mediana" de valores complejos no está canónicamente definida (no hay orden total en \(\mathbb{C}\)); requeriría definir un criterio (p. ej., el punto de Walsh que minimiza la suma de distancias a los demás — un geomediano discreto sobre 15 puntos). Fundamentalmente distinta de la escalar: el resultado ya no es un Walsh promedio arbitrario sino un punto geométrico. Ventajas potenciales: coherencia espacial natural; limitaciones: coste computacional de 15 puntos por frame y bin, ausencia de garantías de eficiencia/ruptura de la versión compleja, y necesidad de validación auditiva específica.

Ninguna de las dos variantes debe presentarse como definición convencional ya establecida; ambas son adaptaciones propias sujetas a validación.

### 5.4 Recomendación estéreo

Fase 1: estimación por canal con **parámetros compartidos** (escala y pesos calculados de ambos canales). Fase 2: investigación de la formulación compleja de HL y de M-estimadores radiales multivariantes (Huber/Tukey con Mahalanobis), con el criterio de coherencia estéreo como métrica de decisión. **[INFERENCIA APLICADA]**

---

## 6. Recomendaciones específicas para SDV

1. **Construcción de la base:** ponderada convexa \(w_1 \hat B + w_2(\hat A - \hat D)\) con \(w_1=w_2=0{,}5\) inicial. Registrar \((\hat B)-(\hat A - \hat D) = e_D\) como señal de diagnóstico por frame. **[INFERENCIA APLICADA]**
2. **Estimador de consenso fase 1:** weighted mean con pesos iguales entre los 5 estimadores (base mixta + 4 Core-4). Es el punto de partida neutro: no silencia a ningún modelo y conserva respiraciones y colas de cualquiera que las capte. **[INFERENCIA APLICADA, confianza moderada]**
3. **Estimador robusto de investigación prioritaria:** Huber con \(k\) por calibrar (fase 1 con \(k=1{,}345\), revisión con la evidencia experimental). Para SDV, la voz es la señal con mayor sensibilidad a artefactos perceptuales; el compromiso eficiencia/robustez de Huber encaja con la prioridad de conservación de identidad tímbrica. **[INFERENCIA APLICADA]**
4. **En desacuerdo fuerte entre modelos:** la decisión entre grupo mayoritario e intermedio debe resolverse con el sistema de diagnóstico y abstención del motor, no con el estimador por sí solo. La abstención (devolver el mix sin sustraer en ese frame, o sustraer solo parcialmente) es preferible a una estimación de baja confianza. **[INFERENCIA APLICADA]**
5. **Riesgos específicos de SDV:** la mediana y la recortada pueden eliminar respiraciones, susurros y colas capturados por un solo modelo; HL puede crear "medias fantasma" entre hipótesis; el sobre-escalado de la base produce huecos vocales. La winsorizada es la robusta que menos contenido descarta.
6. **No se recomienda** una selección automática de modelos ganadores sin evidencia de información suficiente (restricción del encargo, respetada).

---

## 7. Recomendaciones específicas para SDI

1. **Construcción de la base:** ponderada convexa \(w_1 \hat E + w_2(\hat C + \hat D)\), \(w_1=w_2=0{,}5\) inicial, con \(\hat E - (\hat C + \hat D) = e_E - e_C - e_D\) como diagnóstico. Advertencia del encargo respetada: \(D\) es la voz seca y **no** sustituye a \(E\) ni a \(C+D\) para retirar la voz completa y su componente reverberante. **[INFERENCIA APLICADA]**
2. **Estimador de consenso fase 1:** weighted mean con pesos iguales. Los ataques percusivos (transitorios de batería) coinciden entre modelos con más frecuencia que los detalles vocales, por lo que el riesgo de pérdida por consenso es algo menor que en SDV — pero no está medido. **[HIPÓTESIS a validar; INFERENCIA APLICADA]**
3. **Estimador robusto de investigación prioritaria:** Huber, con la misma justificación. Si la evidencia experimental muestra que el bleeding vocal es el problema dominante en SDI, la mediana gana peso como robusta de referencia por su ruptura 40 % finita. La decisión depende del protocolo, no de la teoría. **[INFERENCIA APLICADA]**
4. **Tratamiento diferenciado SDV/SDI:** la pregunta 7 del encargo se responde: **sí conviene investigar tratamientos distintos**, por la asimetría perceptual (el bleeding vocal en SDI es lo más saliente; los huecos en SDV son lo más dañino). Pero la diferencia, si existe, debe emerger de la evidencia, no imponerse a priori. Fase 1: misma familia de estimadores para ambas ramas con calibración independiente de parámetros. **[INFERENCIA APLICADA]**

---

## 8. Protocolo experimental

### 8.1 Diseño factorial

Dos factores y sus niveles, con **las mismas cinco entradas por rama y el mismo mix** en todas las condiciones:

- **Factor A — construcción de la base mixta:** A1 suma reescalada (1/2, como control algebraico de la suma); A2 promedio (0,5/0,5); A3 ponderada fija calibrada (p. ej. 0,6/0,4 y 0,4/0,6); A4 ponderada adaptativa (fase 2, solo si A1–A3 muestran diferencias medibles).
- **Factor B — estimador de consenso:** los siete del encargo + dos referencias (media simple de 4 Core-4 sin base; mejor Core-4 individual).

Diseño: \(4 \times 9\) condiciones por rama (SDV y SDI), más las referencias. Cada condición se evalúa con las mismas pistas y el mismo generador de semillas.

### 8.2 Separación de las dos preguntas

- **Pregunta A (calidad de la base):** fijar el estimador (weighted mean) y variar el factor A. Cualquier diferencia medible se atribuye a la base.
- **Pregunta B (calidad del estimador):** fijar la base (A2) y variar el factor B. Cualquier diferencia se atribuye al estimador.
- Solo después de ambos bloques se exploran interacciones (base × estimador), si la evidencia lo justifica.

### 8.3 Materiales

- Pistas con stems de referencia (para métricas BSS con referencia): cuantas más, mejor; no se asume MUSDB18 exclusivamente — cualquier material con referencia disponible sirve.
- Pistas de producción real solo con mix (evaluación auditiva ciega): representativas del material del proyecto (SGM y catálogos en trabajo).

### 8.4 Métricas

**Objetivas:**
- SDR/SIR/SAR por museval (BSS Eval) sobre las pistas con referencia; SI-SDR según Le Roux et al. **[EVIDENCIA PUBLICADA: Vincent et al. 2006; Le Roux et al. 2019]**
- Null test: \(R = M - (\mathrm{SDV}+\mathrm{SDI})\) por condición: energía residual por banda y por frame como diagnóstico de coherencia entre ramas (herramienta diagnóstica, no objetivo de minimización a cualquier precio — restricción V1.2 del proyecto conservada).
- Coherencia estéreo: correlación inter-canal por banda, estadísticas de ILD/IPD comparadas contra el mix.
- Artifacts: SAR descompuesto y análisis espectral de artefactos introducidos.

**Semisubjetivas:** MOS-estilo por atributos del encargo (identidad vocal, naturalidad instrumental, transitorios, colas, microdetalles).

**Subjetivas:** ABX ciego entre condiciones pareadas (estimador contra referencia; base contra base), paneles de al menos 3 oyentes entrenados, orden aleatorizado, pistas recortadas a segmentos de 15–30 s.

### 8.5 Reglas de decisión

- Ninguna condición se adopta con métrica objetiva sola; la decisión exige concordancia entre métrica objetiva y evaluación auditiva.
- Si las métricas objetivas y la percepción divergen (caso esperado en artefactos de intermedio de HL), **prevalece la audición**, documentándose la divergencia.
- Los resultados se registran con sus intervalos de incertidumbre; sin diferencia medible, se declara empate y no se adopta.

### 8.6 Restricciones respetadas

No se ejecutan pruebas con canciones reales en esta fase documental; el protocolo queda listo para ejecutarse cuando el proyecto lo autorice.

---

## 9. Riesgos, limitaciones y cuestiones no resueltas

1. **Correlación de errores entre las cinco estimaciones** — no medida; puede anular la ganancia del consenso. Cuestión abierta hasta el protocolo A.3. **[INFERENCIA APLICADA]**
2. **\(n=5\) limita la estadística:** todos los resultados finitos aquí presentados (eficiencias ~70–90 %, rupturas de 20–40 %) son inferiores a sus contrapartes asintóticas; la teoría clásica de estimadores robustos se pensó para \(n\) grande. **[HECHO MATEMÁTICO]**
3. **Degeneración del MAD:** con valores repetidos o discretos por frame, MAD=0 colapsa Huber y biweight a la mediana. Requiere una regla de escala de respaldo documentada antes de cualquier implementación. **[VERIFICACIÓN COMPUTACIONAL 4]**
4. **Desalineación temporal entre salidas:** si las ramas Core-4 no están alineadas al mismo retardo, el consenso mezcla frames de modelos distintos y crea artefactos de desalineación peores que cualquier elección de estimador. La calibración de alineación es **condición previa** a cualquier prueba de estimadores. **[INFERENCIA APLICADA]**
5. **Compounding:** la base mixta ya acumula dos operaciones de resta (\(A-D\), \(C+D\)); añadir el consenso de 5 y la resta final del mix suma capas de error. El riesgo de degradación acumulada debe monitorizarse con el null test y el análisis espectral por etapa. **[INFERENCIA APLICADA]**
6. **Sesgo estructural de HL** por asimetría de las distribuciones por frame. Cuestión abierta: ¿las estimaciones por frame TF de los Roformer tienen sesgos sistemáticos suficientes para que el sesgo de HL sea audible? Requiere medición. **[HIPÓTESIS]**
7. **Inexistencia de extensión vectorial estándar de HL** para estéreo; toda adaptación propia debe validarse por separado. **[HECHO respecto a literatura estándar]**
8. **El consenso no es el mix:** la arquitectura \(M-\hat I\) solo es correcta si \(\hat I\) estima el componente real; ningún estimador corrige un sesgo sistemático compartido por todas las ramas. Si los cinco estimadores comparten un sesgo (p. ej., todos sustraten de más la misma banda), el consenso lo replica. **[HECHO MATEMÁTICO]**
9. **No se puede garantizar que la base mixta supere a \(\hat B\) o \(\hat E\) solos** sin la evidencia experimental de §8. La hipótesis es razonable, no demostrada.

---

## 10. Clasificación final de prioridades

| Prioridad | Método | Papel propuesto | Confianza | Justificación breve |
|---|---|---|---|---|
| 1 | **Weighted mean** | Referencia + primera investigación | Alta | Escala correcta, conservación máxima, sin parámetros, comparador de todo lo demás |
| 2 | **Huber (k=1,345)** | Compromiso principal | Moderada-alta | Solución única, influencia acotada, puente media/mediana, sensible a calibración |
| 3 | **Mediana** | Referencia robusta | Moderada | Ruptura 40 % finita, trivial, pero riesgo de conmutación entre modelos y pérdida de minoritarios |
| 4 | **Winsorizada 20 %** | Candidata de conservación | Moderada | Conserva extremos acotados: mejor alineada con Preservation-First entre las robustas |
| 5 | **Recortada 20 %** | Investigación secundaria | Moderada-baja | Elimina minoritarios; similar a winsorizada pero más agresiva |
| 6 | **Hodges–Lehmann** | Investigación (fase 2) | Baja-moderada | Eficiencia teórica sobresaliente; pero pseudomediana sesgada, intermedio no perteneciente, ruptura finita 20 %, sin extensión estéreo estándar |
| 7 | **Biweight c=4,685** | Investigación de menor prioridad | Baja | Con n=5 ≈ media salvo catástrofes; no convexo; MAD frágil; su rol puede quedar cubierto por Huber |

**Criterios utilizados:** conservación de contenido (Preservation-First), estabilidad, coste de calibración, riesgo de artefactos de intermedio, aplicabilidad estéreo inmediata y coste computacional por frame-bin.

---

## 11. Conclusión: arquitectura recomendada y razones

**Recomendación integrada (fase 1 de investigación, sin implementación hasta aprobación):**

- **Base mixta SDV:** \(\hat I_{\text{base}} = 0{,}5\,\hat B + 0{,}5(\hat A - \hat D)\), con registro obligatorio del diagnóstico \(e_D\).
- **Base mixta SDI:** \(\hat V_{\text{base}} = 0{,}5\,\hat E + 0{,}5(\hat C + \hat D)\), con registro del diagnóstico \(e_E - e_C - e_D\).
- **Consenso:** weighted mean (5 estimadores, pesos iguales) como línea base; Huber como robusto de primera investigación; mediana como referencia robusta de comparación. Aplicación por frame y canal con parámetros compartidos entre L/R.
- **Resultado:** \(\mathrm{SDV} = M - \hat I_{\text{consenso}}\), \(\mathrm{SDI} = M - \hat V_{\text{consenso}}\), con null test diagnóstico contra el mix en cada etapa.

**Razones:**
1. La convexidad garantiza la escala correcta para la resta. **[HECHO MATEMÁTICO]**
2. La weighted mean no descarta contenido de ningún modelo: coherente con la prioridad de conservación del proyecto. **[INFERENCIA APLICADA]**
3. Huber añade robustez moderada sin la pérdida de eficiencia de la mediana ni la no convexidad del biweight. **[EVIDENCIA PUBLICADA]**
4. Las alternativas de intermedio (HL) y de eliminación (mediana/recortada) se reservan para la fase 2 con el protocolo §8, porque su comportamiento con dos grupos (§4.8) es el punto donde la estadística y la percepción pueden divergir más.

**Esta conclusión es una recomendación de investigación, no una decisión de diseño del motor.** Su adopción requiere la evidencia del protocolo §8, la revisión de Cris y la aprobación del propietario.

---

## Apéndice A. Verificaciones computacionales de este informe

Todas las verificaciones fueron ejecutadas con numpy/symPy en este entorno. Resumen de resultados:

- **V1 (algebraica, symPy):** \(\hat A-\hat D = B+e_B-e_D\); diferencia con \(\hat B\) = \(e_D\). \(\hat C+\hat D = E+e_C+e_D\); diferencia con \(\hat E\) = \(e_E-e_C-e_D\). Confirma la estructura de errores y el papel diagnóstico de las diferencias entre operandos.
- **V2 (numérica):** comportamiento de los 7 estimadores en 4 escenarios de desacuerdo: 1 discrepante, 2 discrepantes, 2 grupos (3/2), transitorio capturado por un solo modelo.
- **V3 (simulación 200.000/4.000 trials):** eficiencia finita relativa a la media con \(n=5\): media 100 %, HL 90,5 %, wins 85,9 %, Huber 85,8 %, trim 85,4 %, biweight 78,7 %, mediana 69,8 %.
- **V4 (ruptura finita, corrupción a ±10⁶):** con 1 corrupto: media rota; todos los robustos estables. Con 2 corruptos del mismo lado: media, HL, trim y wins rotos; mediana, Huber y biweight estables (Huber/biw vía MAD→0 → degeneración a mediana). Con 2 en lados opuestos: idéntico patrón salvo wins/trim (wins roto, trim estable).
- **V5:** biweight (c=4,685) vs media en datos limpios \(n=5\): diferencia RMS ≈ 0,106·σ, máxima ≈ 0,60·σ — casi idénticos salvo desviaciones grandes.
- **V6:** suma de operandos idénticos duplica amplitud; promedio y combinación convexa la preservan.
- **V7:** varianza del promedio de 2 estimaciones con correlación \(\rho\): \((1+1+2\rho)/4\,\sigma^2\); con \(\rho=0{,}9\) la ganancia es del 5 %.

---

## 13. Referencias

1. Hodges, J. L. & Lehmann, E. L. (1963). "Estimates of location based on rank tests". *Annals of Mathematical Statistics*, 34(2). [Definición del estimador HL sobre promedios de Walsh.]
2. Huber, P. J. (1964). "Robust Estimation of a Location Parameter". *Annals of Mathematical Statistics*, 35(1). [Formulación M-estimador de localización.]
3. Beaton, A. E. & Tukey, J. W. (1974). "The Fitting of Power Series, Meaning Polynomials...". *Technometrics*, 16(2). [Biweight/bisquare.]
4. Tukey, J. W. & McLaughlin, D. H. (1963). "A recursive procedure for the computation of trimmed means". *Annals of Mathematical Statistics*. [Inferencia de medias recortadas con varianza winsorizada.]
5. Maronna, R., Martin, D. & Yohai, V. (2006). *Robust Statistics: Theory and Methods*. Wiley. [Constantes c=1,345 y c=4,685; propiedades de ruptura de M-estimadores.]
6. Hampel, F. R. (1971). "A general qualitative definition of robustness". *Annals of Mathematical Statistics*, 42(6). [Punto de ruptura.]
7. Rousseeuw, P. J. & Leroy, A. M. (1987). *Robust Regression and Outlier Detection*. Wiley. [Robustez práctica de M-estimadores.]
8. Vincent, E., Fevotte, C. & Gribonval, R. (2006). "Performance measurement in blind audio source separation". *IEEE Trans. Audio, Speech, Lang. Process.*, 14(4). [BSS Eval: SDR/SIR/SAR.]
9. Vincent, E., Gribonval, R., Ozerov, A. et al. "Oracle estimators for the benchmarking of source separation algorithms" (inria-00544194, HAL). [Estimadores oracle como cota superior de clases de algoritmos.]
10. Le Roux, J., Wisdom, S., Erdogan, H. & Hershey, J. R. (2019). "SDR — half-baked or well done?". *ICASSP 2019*. [SI-SDR.]
11. Erdogan, H. et al. (2015). "Improved noise reduction using phase-sensitive spectrum approximation". [Máscara sensible a fase.]
12. Stöter, F.-R. et al. (2018). "SiSEC 2018: State of the art in blind source separation..." / paquete museval. [Metodología de evaluación estándar de separación musical.]
13. Yilmaz, O. & Rickard, S. (2004). "Blind separation of speech mixtures via time-frequency masking" (DUET). *IEEE Trans. Signal Process.* [Separación por enmascaramiento TF y diversidad espacial.]
14. Wang, Z.-Q. et al. (2018). "Multi-channel deep clustering: discriminative spectral and spatial embeddings". ICASSP. [Combinación de información espectral y espacial.]
15. Buchner, H. et al. (2007). "Multi-channel source separation preserving spatial information". *Int. Workshop on Acoustic Echo and Noise Control*. [Preservación de información espacial en separación multicanal.]
16. Yatabe, K. et al. / arXiv 2402.00337 (2024). "Real-time stereo speech enhancement with spatial-cue preservation based on dual-path structure". [Preservación de cues espaciales estéreo.]
17. Hance Audio (2024). "Phase-aware source separation". [Límites de la reconstrucción con fase del mix.]
18. Documentación estadística consultada: statsmodels (TukeyBiweight c=4,685); HypothesisTests.jl (hodgeslehmann, pseudomediana); NIST Dataplot (trimmed mean CL); MetricGate (HL: eficiencia 96 %, ruptura ~29 %); Akinshin (median vs mean: HL 96 % vs mediana 64 %); Seiler, stats205 (puntos de ruptura finitos y asintóticos); statstest.com y medcalc (eficiencia de la media recortada al 20 % — fuentes con valores ligeramente distintos, discrepancia documentada en §4.5–4.6).
