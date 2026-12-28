Voy a revisar primero la guía de lectura de archivos y luego tu archivo adjunto para seguir tus instrucciones al detalle.

Ahora abriré el archivo de texto adjunto para leer las instrucciones precisas.

```text
INVESTIGACION MATEMATICA Y DE PROCESAMIENTO DE AUDIO

Diseno de bases mixtas y estimadores robustos para MOTOR_MVSEP-SGM
Proyecto SDV/SDI

Alcance: investigacion y recomendaciones. No se implementa codigo ni se
modifica la arquitectura actual.

Convenciones de lectura:
- [HECHO] = hecho matematico o estadistico verificable.
- [EVIDENCIA] = evidencia publicada revisada.
- [INFERENCIA] = conclusion aplicada a SDV/SDI a partir de los hechos anteriores.
- [HIPOTESIS] = propuesta que requiere experimentacion antes de adoptarse.

====================================================================
1. RESUMEN EJECUTIVO
====================================================================

[HECHO] La identidad de sustraccion

    SDV = Mix - I_consenso
    SDI = Mix - V_consenso

solo representa adecuadamente al componente deseado si Mix puede
descomponerse, sin desalineaciones temporales ni diferencias de ganancia
o fase, en componente deseado mas componente sustraido, y si el consenso
estima al componente sustraido en la misma escala y fase en que aparece
en Mix.

[INFERENCIA] Por tanto, el problema central no es solamente elegir un
estimador robusto. Tambien deben cumplirse simultaneamente estas
condiciones:

  a) Las tres señales RR-MK que forman la base deben estar alineadas
     con precision de muestra y ser compatibles en ganancia y fase.
  b) La base mixta debe estimar el mismo componente, a la misma escala,
     que las cuatro estimaciones Core-4.
  c) El error del consenso sustraido se transfiere directamente, con
     signo contrario, al resultado deseado.

[HECHO] Una suma directa B + (A - D) no es equivalente a un promedio:
si B y (A - D) contienen componentes coherentes comunes, su suma puede
duplicar esos componentes, mientras que el promedio conserva
aproximadamente la escala comun.

[INFERENCIA] Para señales de audio reales, la opcion inicial mas segura
no es la suma directa, sino una combinacion convexa ponderada de B y
(A - D), y analogamente de E y (C + D), cuyos pesos se determinen
experimentalmente. La suma C + D podria ser una excepcion parcial si C
y D fueran componentes vocales realmente disjuntos y complementarios,
pero esa disyuncion no puede suponerse sin medirla.

[HECHO] La formulacion ponderada anterior

    0,25 * base + 0,125 * (cuatro estimaciones Core-4)

suma pesos 0,25 + 4 * 0,125 = 0,75, no 1. Si las cinco entradas fueran
iguales a x, el consenso seria 0,75x. Esto tiene tres interpretaciones
posibles, que deben distinguirse antes de cualquier experimento:

  i)   Es intencional: se desea subestimar deliberadamente el componente
       sustraido en un 25 %, aceptando un residuo sistematico.
  ii)  Es un error de normalizacion.
  iii) Falta un termino con peso 0,25 no documentado.

[INFERENCIA] Mientras no se aclare, esa expresion no debe llamarse
media ponderada normalizada ni utilizarse como referencia principal,
porque su sesgo de escala contaminaria la comparacion con los demas
estimadores.

[INFERENCIA] Prioridad recomendada para investigacion:

  Nivel 1: mediana (referencia obligatoria) y estimador de Huber
           (principal candidato robusto).
  Nivel 2: Hodges-Lehmann escalar y media winsorizada al 20 %.
  Nivel 3: media recortada al 20 %.
  Nivel 4: biweight de Tukey / M-estimator de Tukey.

[HIPOTESIS] En audio estereofonico, una version vectorial conjunta de
Huber podria conservar mejor la imagen estereo que la aplicacion
independiente por canal. Esta es una adaptacion propuesta, no una
definicion convencional ya establecida para este problema, y debe
validarse experimentalmente.

====================================================================
2. ANALISIS DE LA NUEVA ARQUITECTURA DE BASES MIXTAS
====================================================================

2.1 Formas objetivo

Para SDV, la base debe estimar el componente instrumental presente en
Mix, incluidos sus transitorios, ambiente y reverberacion instrumental.

Para SDI, la base debe estimar el componente vocal completo presente en
Mix, incluyendo voz principal seca, coros y reverberaciones vocales.

[HECHO] Tanto la base como las cuatro estimaciones Core-4 deben apuntar
al mismo estimando. Si la base estima un objetivo distinto —por ejemplo,
instrumental mas reverberacion vocal residual— no es una quinta
estimacion del mismo objeto, aunque se la introduzca formalmente como
quinta entrada.

2.2 Base SDV: B y (A - D)

[INFERENCIA] B representa directamente una estimacion instrumental.

[INFERENCIA] A - D representa, en el mejor caso, el material de A una
vez retirada la voz principal seca D. Si A es una restauracion de Mix,
A - D puede contener:

  - instrumental;
  - reverberacion y colas vocales;
  - coros no presentes en D;
  - residuos de la voz principal no cancelados;
  - artefactos de restauracion;
  - diferencias de fase, retardo o ganancia entre A y D.

[HECHO] La resta A - D cancela correctamente un componente comun solo
si ese componente tiene en A y en D la misma forma de onda, el mismo
retardo entero o fraccionario, la misma ganancia y la misma fase dentro
de cada banda y canal.

[INFERENCIA] En consecuencia, A - D puede ser instrumentalmente util,
pero tambien puede introducir en la base de SDV residuos vocales o
artefactos. Como la base se utilizara para construir I_consenso, esos
residuos podrian terminar sustrayendingo voz natural en SDV, incluyendo
colas y reverberacion vocal que se desea conservar.

2.3 Base SDI: E y (C + D)

[INFERENCIA] E, definido como vocals-full, parece conceptualmente mas
cercano al estimando vocal completo que C + D por separado.

[INFERENCIA] C + D suma reverb/back vocals y voz principal seca. Si no
hay solapamiento espectral-temporal relevante, C + D puede reconstruir
la suma fisica de dos componentes vocales disjuntos. Pero si C contiene
fugas de la voz principal, ecos correlacionados con D o cualquier
componente tambien contenido en E, la suma duplica informacion y altera
la escala relativa frente a V_mt171, V_mt4, V_mt163 y V_mt189.

[HECHO] La suma de dos componentes disjuntos y la suma de dos
estimaciones del mismo componente son operaciones conceptualmente
distintas. Solo la primera conserva naturalmente la escala fisica.

2.4 Condiciones para que el consenso represente al componente sustraido

[HECHO] Para cada frame y canal, si las cinco estimaciones son
x1, x2, x3, x4, x5 y el estimador produce T(x1, ..., x5), entonces:

    SDV = Mix - T(...)

El error final generado por el consenso es exactamente:

    error_SDV = -(I_consenso - I_verdadero_en_Mix)

[INFERENCIA] En consecuencia:

  - Si el consenso incluye voz por fuga, SDV pierde voz.
  - Si el consenso no incluye instrumental presente en Mix, SDV conserva
    bleeding instrumental.
  - Si el consenso introduce una forma de onda que no corresponde a
    ningun modelo, SDV gana un artefacto con signo invertido.

[INFERENCIA] La robustez estadistica no garantiza por si sola naturalidad.
Un estimador puede ser robusto frente a valores extremos y, aun asi,
producir conmutaciones entre modelos que se perciban como artefactos.

====================================================================
3. EVALUACION DE SUMA, PROMEDIO Y MEZCLA PONDERADA
====================================================================

Sean p y q las dos señales candidatas a formar una base.

3.1 Suma aritmetica

    Base_suma = p + q

[HECHO] Si p = q = x en una banda, Base_suma = 2x. Hay duplicacion de
escala para el componente comun coherente.

[HECHO] Si p y q son no correlacionadas y de igual potencia, la suma
tiene el doble de potencia que cada una: ganancia aproximada de 3,01 dB
para el conjunto, no de 6,02 dB.

[INFERENCIA] La suma es apropiada unicamente cuando p y q representan
componentes fisicos disjuntos que deben coexistir en el estimando.
Para dos estimaciones del mismo componente, la suma rompe la escala
comun con las estimaciones Core-4.

Consecuencia especifica para SDV/SDI:

[INFERENCIA] B + (A - D) es riesgoso porque B y (A - D) probablemente
comparten gran parte del instrumental. El resultado no seria una
estimacion instrumental a escala de Mix, sino una estimacion con el
instrumental comun aproximadamente duplicado.

[INFERENCIA] C + D es menos concluyente: podria ser una suma fisica si
C y D son disjuntos, pero igualmente riesgosa si existe solapamiento.

3.2 Promedio aritmetico

    Base_promedio = (p + q) / 2

[HECHO] Si p = q = x, el promedio es x. Conserva la escala del
componente comun y es equivariante a escala cuando todas las entradas
se escalan igual.

[INFERENCIA] El promedio es la referencia inicial mas segura para
combinar dos estimaciones del mismo componente, porque no altera su
escala comun.

[INFERENCIA] Su desventaja es que concede igual confianza a ambas
fuentes aunque una sea sistematicamente mejor en determinadas bandas,
momentos o tipos de contenido.

3.3 Combinacion ponderada convexa

    Base = alfa * p + (1 - alfa) * q,    con 0 <= alfa <= 1

[HECHO] Si alfa esta entre 0 y 1 y p = q = x, la base es x, cualquiera
sea alfa. La escala del componente comun se conserva.

[INFERENCIA] Esta es la familia recomendada como punto de partida para
investigar ambas bases:

    Base_SDV = alfa * B + (1 - alfa) * (A - D)
    Base_SDI = beta * E + (1 - beta) * (C + D)

donde alfa y beta deben elegirse por evidencia experimental, no por
suposicion.

[INFERENCIA] Pesos distintos para SDV y SDI son plausibles: alfa y beta
no tienen por que coincidir, porque las relaciones entre las rutas
RR-MK y los objetivos vocal/instrumental son diferentes.

3.4 Pesos adaptativos

[HIPOTESIS] Podria investigarse una combinacion adaptativa por banda de
frecuencia y frame, por ejemplo eligiendo pesos segun acuerdo entre
rutas, coherencia estereo y energia relativa. Una motivacion matematica
posible es la combinacion lineal de minimo error cuadratico si se
conocieran las covarianzas de error de cada ruta.

[HECHO] Sin covarianzas de error conocidas, no existe una formula
adaptativa universalmente optima para este problema.

[INFERENCIA] Toda regla adaptativa debe validarse contra el promedio
fijo y contra las rutas individuales. De lo contrario, puede limitarse
a reforzar la ruta mas fuerte o mas correlacionada, no la mas correcta.

3.5 Normalizacion automatica de amplitudes

[INFERENCIA] No se recomienda normalizar automaticamente B, A - D, E o
C + D para igualar energias antes de combinarlas. Diferencias de energia
pueden contener informacion relevante: por ejemplo, una ruta puede ser
correctamente mas debil en una banda concreta porque alli hay menos
componente objetivo.

[HECHO] Escalar una sola de las cinco entradas antes de aplicar un
estimador no lineal —mediana, Huber, recorte, winsorizacion— cambia el
resultado de forma no equivalente a escalar todas las entradas.

Conclusion de la seccion:

[INFERENCIA] Orden inicial de investigacion para construir las bases:

  1. Rutas individuales: B; (A - D); E; (C + D) como diagnostico.
  2. Promedio aritmetico.
  3. Combinacion convexa ponderada con alfa/beta fijo.
  4. Suma directa solo como condicion diagnostica, no como candidata
     inicial, salvo uso fisica justificado para C + D.
  5. Pesos adaptativos solo despues de disponer de evidencia suficiente.

====================================================================
4. COMPARACION MATEMATICA DE LOS SIETE ESTIMADORES
====================================================================

Notacion para una rama:

    x1 = base mixta
    x2, x3, x4, x5 = cuatro estimaciones Core-4

Para SDV:

    x1 = Base_SDV
    x2 = I_mt171; x3 = I_mt4; x4 = I_mt163; x5 = I_mt189

Para SDI:

    x1 = Base_SDI
    x2 = V_mt171; x3 = V_mt4; x4 = V_mt163; x5 = V_mt189

Ordenados:

    x(1) <= x(2) <= x(3) <= x(4) <= x(5)

Todas las formulas siguientes deben aplicarse por frame y canal en el
dominio elegido —forma de onda o coeficientes tiempo-frecuencia—,
declarado explicitamente en cada experimento.

--------------------------------------------------------------------
4.1 Media ponderada (weighted_mean)
--------------------------------------------------------------------

Forma general normalizada:

    T = w1*x1 + w2*x2 + w3*x3 + w4*x4 + w5*x5
    w1 + w2 + w3 + w4 + w5 = 1

Si se desea dar a la base el doble de peso que a cada Core-4, sin
pretender que esa sea la intencion original:

    w1 = 1/3 = 0,3333...
    w2 = w3 = w4 = w5 = 1/6 = 0,1666...

Si se desea igual peso para las cinco entradas:

    w1 = w2 = w3 = w4 = w5 = 0,2

[HECHO] La media ponderada normalizada es lineal y no robusta: un error
arbitrariamente grande en una entrada produce un error proporcional en
el consenso. Su punto de ruptura es 0.

[INFERENCIA] Su ventaja musical es la continuidad: no conmuta entre
modelos y puede conservar transiciones suaves. Su desventaja es que
contamina el consenso con el error completo ponderado del modelo
discrepante.

[INFERENCIA] Cuando cuatro modelos coinciden y uno discrepa, la media
ponderada produce un valor intermedio desplazado hacia el discrepante.
Cuando hay dos grupos, produce un hibrido ponderado entre ambos.

Uso recomendado:

[INFERENCIA] Conservarla, corregida en normalizacion, como control no
robusto y como estimador de comparacion. No debe ser el candidato
principal si el objetivo declarado es protegerse de valores atipicos.

--------------------------------------------------------------------
4.2 Mediana (median)
--------------------------------------------------------------------

    T = mediana(x1, x2, x3, x4, x5) = x(3)

[HECHO] Con n = 5, la mediana es el tercer valor ordenado. Su punto de
ruptura asintotico clasico es 29,3 % en el sentido de Hodges-Lehmann y
de hasta aproximadamente 50 % para la mediana como estimador de
localizacion con n grande; con n = 5, dos valores arbitrariamente
extremos en el mismo lado pueden desplazar x(3), mientras que un solo
valor extremo no puede arrastrarla mas alla del valor central de los
otros cuatro.

[HECHO] La mediana no requiere parametro de ajuste ni escala.

[INFERENCIA] Ventajas para este proyecto:

  - Es determinista, simple y reproducible.
  - Si cuatro estimaciones se agrupan y una discrepa, selecciona un
    valor del grupo mayoritario.
  - No depende de constantes de ajuste.

[INFERENCIA] Desventajas:

  - Al cambiar el orden, puede cambiar la identidad del modelo elegido
    en frames consecutivos.
  - Ignora la magnitud de los desacuerdos.
  - Si existen grupos 3 contra 2, elige el grupo mayoritario sin saber
    si ese grupo es el correcto.
  - Con n = 5 no puede mediar entre grupos: produce un valor de uno de
    los modelos, no una sintesis intermedia.

[INFERENCIA] Es la referencia obligatoria de todo experimento. Su
simplicidad permite separar el efecto de robustez del efecto de
parametros de ajuste.

--------------------------------------------------------------------
4.3 Estimador de Huber
--------------------------------------------------------------------

Definicion escalar como M-estimador de localizacion:

    sum_i psi((xi - T) / s) = 0

donde psi(u) = u si |u| <= c, y psi(u) = c * signo(u) si |u| > c.
Aqui s es una escala robusta y c es la constante de ajuste.

Una escala habitual es:

    s = 1,4826 * MAD
    MAD = mediana(|xi - mediana(x)|)

[HECHO] El factor 1,4826 hace consistente a MAD como estimador de la
desviacion estandar bajo normalidad. La constante c = 1,345 se asocia
historicamente a una eficiencia aproximada del 95 % bajo normalidad
para el estimador de Huber con escala conocida.

[INFERENCIA] Esas garantias son asintoticas y escalares. Con n = 5 no
deben presentarse como propiedades exactas. MAD puede ser cero si al
menos tres estimaciones coinciden exactamente, o muy pequeno si hay un
grupo compacto; en ese caso la escala estimada necesita salvaguardas
declaradas previamente.

[INFERENCIA] Ventajas:

  - Reduce la influencia de discrepancias grandes sin descartarlas por
    completo.
  - Si cuatro modelos coinciden y uno discrepa, el discrepanate queda
    acotado por psi.
  - Produce valores continuos dependientes de todos los datos, lo que
    podria reducir conmutaciones bruscas frente a la mediana.

[INFERENCIA] Desventajas:

  - Depende de c, de s, del estimador inicial y del criterio de
    convergencia.
  - En presencia de dos grupos, puede situarse entre ambos o cerca del
    grupo con menor dispersion, sin garantia de elegir el musicalmente
    correcto.
  - Con n = 5, la estimacion de escala es fragil.

[INFERENCIA] Es el principal candidato robusto a investigar, siempre con
sensibilidad declarada a c y a la escala. No debe presentarse un unico
valor por defecto como universalmente optimo.

--------------------------------------------------------------------
4.4 Hodges-Lehmann
--------------------------------------------------------------------

Definicion clasica escalar:

    T_HL = mediana{ (xi + xj) / 2 : 1 <= i <= j <= n }

Con n = 5 hay 15 promedios por parejas, incluidos los cinco terminos
(xi + xi) / 2 = xi.

[HECHO] Bajo normalidad, el estimador de Hodges-Lehmann escalar tiene
una eficiencia asintotica aproximada del 95,5 % respecto a la media.
Su punto de ruptura clasico es aproximadamente 29,3 %.

[EVIDENCIA] Hodges y Lehmann (1963) introdujeron estimadores de
localizacion basados en rangos; la eficiencia anterior es un resultado
asintotico escalar, no una garantia con n = 5 ni una garantia perceptual
en audio.

[INFERENCIA] Ventajas posibles:

  - Utiliza mas informacion que la mediana simple.
  - Es determinista y no requiere constante de ajuste ni escala.
  - Al promediar parejas, puede suavizar desacuerdos moderados.

[INFERENCIA] Limitaciones especificas:

  - Con n = 5 sigue siendo una mediana de 15 valores construidos a
    partir de solo cinco estimaciones dependientes. No hay quince
    observaciones independientes.
  - Los promedios entre grupos pueden crear valores intermedios que no
    corresponden a ningun modelo.
  - No resuelve el problema de dependencia temporal: frames vecinos de
    audio no son observaciones independientes.
  - La definicion clasica es escalar. Para coeficientes complejos o
    pares estereo no existe un orden total, por lo que la mediana por
    parejas no se traslada automaticamente.
  - Si se aplica separadamente a parte real e imaginaria, o a L y R,
    pueden romperse fase y coherencia estereo.

[INFERENCIA] Hodges-Lehmann escalar merece investigacion como Nivel 2,
especialmente en el dominio de magnitud o en forma de onda real por
muestra. No debe presentarse una extension vectorial como si fuera la
definicion historica establecida.

--------------------------------------------------------------------
4.5 Media winsorizada al 20 %
--------------------------------------------------------------------

Con n = 5, winsorizar al 20 % reemplaza x(1) por x(2) y x(5) por x(4):

    T = (x(2) + x(2) + x(3) + x(4) + x(4)) / 5

[HECHO] El estimador conserva cinco terminos, pero los extremos quedan
limitados a los valores interiores adyacentes.

[INFERENCIA] Ventajas:

  - No descarta por completo ninguna posicion ordenada.
  - Es simple, sin parametros iterativos ni escala.
  - Si un modelo discrepa fuertemente, su influencia queda acotada al
    segundo valor extremo.

[INFERENCIA] Desventajas:

  - Sigue siendo una media de valores ordenados: si dos estimaciones
    estan sesgadas en el mismo sentido, pueden dominar tras la
    winsorizacion.
  - Con n = 5 toca todos los valores extremos en casi todos los frames.
  - Puede crear valores intermedios por promedio, con el consiguiente
    riesgo de hibridacion entre hipotesis rivales.

[INFERENCIA] Util como referencia de sensibilidad simple. No es
superior a Huber por definicion; su atractivo es la transparencia.

--------------------------------------------------------------------
4.6 Media recortada al 20 %
--------------------------------------------------------------------

Con n = 5:

    T = (x(2) + x(3) + x(4)) / 3

[HECHO] Elimina el minimo y el maximo y promedia los tres centrales.

[INFERENCIA] Ventajas:

  - Si una estimacion es el unico extremo, queda fuera.
  - Promedia tres valores en lugar de seleccionar uno solo.

[INFERENCIA] Desventajas:

  - Descarta el 40 % de las entradas en cada frame.
  - Si el valor descartado era el unico correcto, el estimador lo pierde
    sistematicamente.
  - En audio, el extremo puede corresponder precisamente al modelo que
    preservo un transitorio o un detalle debil que los demas suprimieron.
  - Con grupos 3 contra 2, incluye necesariamente valores de ambos
    grupos salvo configuraciones muy compactas.

[INFERENCIA] Debe conservarse como analisis de sensibilidad, no como
candidato principal con n = 5.

--------------------------------------------------------------------
4.7 Biweight de Tukey / Tukey M-estimator
--------------------------------------------------------------------

Una formulacion habitual usa psi redescendente:

    u = (xi - T) / (c * s)
    psi(u) = u * (1 - u^2)^2    si |u| < 1
    psi(u) = 0                  si |u| >= 1

y resuelve sum_i psi(ui) = 0. Con s = MAD y c = 4,685 se obtiene la
eficiencia asintotica del 95 % bajo normalidad en la parametrizacion
clasica escalar.

[HECHO] A diferencia de Huber, psi de Tukey vuelve a cero para residuos
grandes: las discrepancias extremas dejan de influir. Esto crea la
posibilidad de multiples raices y exige una inicializacion declarada,
habitualmente la mediana, y un criterio de convergencia explicito.

[INFERENCIA] Ventajas posibles:

  - Rechaza discrepancias muy grandes en lugar de solo acotarlas.
  - Si cuatro modelos coinciden y uno es un extremo severo, practicamente
    lo ignora.

[INFERENCIA] Desventajas especificas con n = 5:

  - La escala MAD es fragil y puede anular la influencia de estimaciones
    legitimas pero discrepantes.
  - El rechazo total puede eliminar un modelo que era el unico correcto.
  - En dos grupos, puede converger a un grupo segun la inicializacion,
    ocultando la ambiguedad.
  - Su comportamiento es mas dificil de auditar.

[INFERENCIA] Debe investigarse en ultimo lugar. Su mayor robustez
formal no implica mayor naturalidad perceptual.

--------------------------------------------------------------------
4.8 Comportamiento cuando los modelos discrepan
--------------------------------------------------------------------

Caso A: cuatro coinciden aproximadamente y uno discrepa.

[INFERENCIA]
  - Mediana: selecciona el grupo.
  - Winsorizada: acota la influencia del discrepante.
  - Recortada: lo elimina si es extremo.
  - Huber: lo acota suavemente.
  - Tukey: puede rechazarlo.
  - Hodges-Lehmann: lo incluye en promedios por parejas, aunque la
    mediana de parejas limita su efecto.
  - Media ponderada: lo incorpora proporcionalmente sin limite.

Caso B: dos grupos, por ejemplo tres contra dos.

[HECHO] Ningun estimador de localizacion escalar puede saber, solo a
partir de los cinco valores numericos, cual grupo representa la fuente
verdadera.

[INFERENCIA]
  - Mediana: elige un valor del grupo mayoritario.
  - Huber y Tukey: el resultado depende de separacion, dispersion
    interna e inicializacion.
  - Hodges-Lehmann: los promedios cruzados entre grupos pueden desplazar
    el resultado hacia zona intermedia.
  - Medias recortada y winsorizada: tienden a hibridar.
  - Media ponderada: hibrida de forma transparente y continua.

[INFERENCIA] En el contexto musical, hibridar dos hipotesis rivales de
separacion puede producir una sustraccion que no corresponde a ninguna
fuente coherente. Por eso la ventaja de un estimador debe demostrarse
en escucha, no deducirse solo de su funcion de influencia.

====================================================================
5. TRATAMIENTO ESTEREO Y ADAPTACIONES VECTORIALES
====================================================================

5.1 Estimacion independiente por canal

[HECHO] Aplicar el mismo estimador escalar por separado a L y R no
preserva necesariamente las diferencias intercanal de nivel y fase del
par elegido, porque el ordenamiento y los pesos inducidos pueden diferir
entre canales.

[INFERENCIA] Riesgos:

  - Cambios de anchura estereo.
  - Desplazamiento de fuentes laterales.
  - Incoherencia en transitorios, donde L y R ocupan posiciones distintas
    en el ordenamiento.
  - Modulacion de imagen cuando la identidad del modelo seleccionado
    alterna por canal.

5.2 Estimacion conjunta de pares L/R

[HIPOTESIS] Tratar cada estimacion como un vector de dos coordenadas
(L, R) y aplicar un estimador radial conjunto podria hacer que la
evaluacion de discrepancia de un modelo considere ambos canales a la
vez. Formulacion posible, solo como propuesta a validar:

    minimizar_T  sum_i rho( ||xi_vector - T_vector|| / s )

donde xi_vector = (Li, Ri), T_vector = (L_T, R_T) y rho es la funcion
asociada a Huber.

[INFERENCIA] Esta formulacion conjunta tenderia a ponderar o rechazar
un modelo completo de forma mas coherente entre canales que el calculo
independiente.

Limitaciones:

[HECHO] Las propiedades escalares clasicas de eficiencia y punto de
ruptura no se trasladan automaticamente a esta adaptacion.

[HECHO] La distancia euclidiana entre pares (L, R) mezcla canales con
posible correlacion fuerte; sin una metrica o normalizacion justificada,
un canal dominante puede gobernar la distancia.

[INFERENCIA] Para coeficientes tiempo-frecuencia complejos y estereo,
el vector completo tendria cuatro coordenadas reales por frame y banda:
real/imaginaria de L y real/imaginaria de R. Tratarlo como vector real
en R^4 es posible, pero es una extension de investigacion, no una
definicion convencional de Hodges-Lehmann ni de Huber para este motor.

5.3 Extension vectorial de Hodges-Lehmann

[HIPOTESIS] Una adaptacion podria construir los puntos medios por
parejas en R^2 o R^4 y aplicarles una mediana geometrica. Esto no es el
estimador historico de Hodges-Lehmann, porque la mediana clasica depende
de un orden total escalar.

[INFERENCIA] Antes de considerarla seria necesario demostrar:

  - estabilidad frente a cambios de grupo;
  - comportamiento ante modelos identicos o casi identicos;
  - sensibilidad a la escala relativa entre canales y componentes;
  - ausencia de artefactos de fase en el dominio tiempo-frecuencia.

5.4 Conclusion estereo

[INFERENCIA] Para preservar imagen estereo, la formulacion conjunta por
pares es conceptualmente preferible a la independiente, pero su evidencia
en este proyecto es todavia nula. La comparacion debe incluir captura
de ILD, IPD, correlacion intercanal y escucha espacial, no solo error
muestra a muestra.

====================================================================
6. RECOMENDACIONES ESPECIFICAS PARA SDV
====================================================================

[INFERENCIA] Base SDV recomendada para investigacion inicial:

    Base_SDV = alfa * B + (1 - alfa) * (A - D)

con alfa a determinar. El promedio alfa = 0,5 es el punto de referencia
inicial, no una conclusion final.

[INFERENCIA] La suma B + (A - D) debe tratarse como condicion
diagnostica de escala, no como candidata principal, porque puede
duplicar el instrumental comun y sesgar el consenso frente a las cuatro
estimaciones Core-4.

[INFERENCIA] Riesgo principal de SDV: (A - D) puede contener reverberacion
vocal, coros o residuos de voz. Si entran en I_consenso, se sustraeran de
una señal que debe conservarlos.

[INFERENCIA] Estimadores a investigar primero para SDV:

  1. Mediana: referencia obligatoria.
  2. Huber escalar por canal y, despues, su variante conjunta.
  3. Hodges-Lehmann escalar, con cautela en estereo.
  4. Media winsorizada al 20 % como sensibilidad.

Confianza:

  - Alta en que la suma directa es riesgosa por escala.
  - Media en que la combinacion convexa es la familia adecuada.
  - Baja todavia en cualquier estimador concreto como optimo perceptual.

====================================================================
7. RECOMENDACIONES ESPECIFICAS PARA SDI
====================================================================

[INFERENCIA] Base SDI recomendada para investigacion inicial:

    Base_SDI = beta * E + (1 - beta) * (C + D)

con beta a determinar y beta = 0,5 como referencia inicial.

[INFERENCIA] C + D solo deberia sumarse directamente como componente
fisico si se demuestra baja duplicacion con E y entre C y D. En caso
contrario, debe entrar como una sola estimacion (C + D) dentro de una
combinacion convexa con E, no sumarse ademas a E.

[INFERENCIA] Riesgo principal de SDI: una estimacion vocal con fugas
instrumentales o con errores de fase producira, al sustraerse, muescas
en armonicos vocales, perdida de ataque vocal o deterioro de colas de
reverberacion.

[INFERENCIA] No hay razon matematica general para imponer el mismo
estimador en SDV y en SDI. La estructura vocal es predominantemente
armonica y cuasi-periodica; la instrumental es mas heterogenea y rica
en transitorios. Por tanto:

  - SDV puede beneficiarse especialmente de continuidad temporal.
  - SDI puede ser mas sensible a la conservacion de armonicos y colas.

[HIPOTESIS] Esta diferencia podria justificar parametros de robustez
distintos por rama, pero debe demostrarse; no se recomienda ajustar
parametros por rama sin protocolo experimental comun.

Confianza:

  - Alta en que E y (C + D) deben tratarse como estimaciones del mismo
    estimando vocal y no sumarse sin control de escala.
  - Media en que la combinacion convexa sea la familia correcta.
  - Baja todavia en cualquier estimador concreto como optimo para SDI.

====================================================================
8. PROTOCOLO EXPERIMENTAL
====================================================================

Principio general:

[INFERENCIA] Deben separarse dos experimentos. Nunca debe cambiarse a
la vez la construccion de la base y el estimador si se desea atribuir
un efecto a una sola causa.

Experimento A: construccion de la base mixta.

  - Fijar un estimador neutral de comparacion, por ejemplo la mediana o
    la media aritmetica simple de cinco entradas.
  - Variar unicamente la base entre:
      * ruta individual;
      * promedio;
      * combinaciones convexas con pesos fijos decrecientes;
      * suma directa como diagnostico de escala;
      * adaptativa solo en una fase posterior.
  - Mantener identicos Mix, Core-4, alineacion y nivel de salida.
  - Evaluar SDV y SDI por separado.

Experimento B: estimador de consenso.

  - Fijar la mejor base disponible o, antes de conocerla, una base de
    referencia declarada, por ejemplo promedio alfa = beta = 0,5.
  - Variar unicamente el estimador entre los siete metodos.
  - Incluir la media ponderada normalizada y corregida como control.
  - Para Huber y Tukey, declarar c, escala, inicializacion y
    convergencia, y probar sensibilidad a esos parametros.
  - Comparar siempre contra mediana y contra cada Core-4 individual.

Material y controles:

  - Mismos cinco canales de entrada por rama en todas las condiciones.
  - Igualdad de ganancia y retardo verificada entre rutas.
  - Clips con variedad de densidad instrumental, reverberacion, coros,
    transitorios, voces suaves y voces densas.
  - Repeticion por clip y por oyente; el frame no debe tratarse como
    unidad independiente para estadistica inferencial.
  - Asignacion aleatoria y ciega del orden de escucha.

Criterios objetivos, si existen referencias limpias:

  - SDR, SIR y SAR estilo BSS_EVAL para separacion cuando existan stems
    de referencia fiables. [EVIDENCIA] Vincent, Gribonval y Fevotte
    (2006) definieron medidas de desempeno para separacion ciega de
    fuentes de audio.
  - Error espectral frente al componente deseado de referencia.
  - Energia residual en bandas y momentos dominados por la fuente no
    deseada, como indicador de bleeding.
  - Preservacion de envolvente y ataques: correlacion de onset,
    crecimiento inicial y energia en ventanas breves tras transitorios.
  - Coherencia estereo: desviaciones de ILD e IPD frente a la referencia
    deseada y estabilidad de la correlacion intercanal.
  - Fidelidad al Mix en zonas sin fuente interferente.

Evaluacion auditiva separada de los indicadores objetivos:

  - Identidad y naturalidad vocal en SDV.
  - Naturalidad instrumental en SDI.
  - Bleeding percibido.
  - Transitorios y ataques.
  - Reverberacion y colas.
  - Microdetalles.
  - Coherencia e imagen estereo.
  - Artefactos nuevos: modulaciones, huecos, aspereza, bombeo o
    inestabilidad espacial.

Regla de decision:

[INFERENCIA] Debe predefinirse un criterio primario que combine
conservacion del componente deseado y bleeding, no solo supresion.
Un metodo que suprima mas pero deteriore la identidad debe perder
frente a otro ligeramente menos supresor pero mas natural.

====================================================================
9. RIESGOS, LIMITACIONES Y CUESTIONES NO RESUELTAS
====================================================================

[HECHO] Cinco modelos no son cinco observaciones independientes. Pueden
compartir arquitectura, datos, rutas RR-MK o errores correlacionados.
Las garantias asintoticas de eficiencia y ruptura no se cumplen
literalmente con n = 5.

[INFERENCIA] Riesgos acuisticos y matematicos principales:

  1. Desalineacion submuestra entre A, D, rutas RR-MK y Core-4.
  2. Diferencias de ganancia o fase que invaliden A - D.
  3. Duplicacion de componentes comunes en sumas directas.
  4. Residuos vocales dentro de (A - D) que contaminan SDV.
  5. Duplicacion entre E y (C + D) que contamina SDI.
  6. Conmutacion entre modelos en frames o canales consecutivos.
  7. Perdida de transitorios conservados por un solo modelo correcto.
  8. Distorsion de imagen estereo al estimar L/R por separado.
  9. Inestabilidad de MAD con cinco valores.
  10. Confusion entre supresion y calidad: sustraer mas no equivale a
      separar mejor.

[HIPOTESIS] Cuestiones no resueltas:

  - Valor optimo de alfa para SDV y de beta para SDI.
  - Si C y D son suficientemente disjuntos para justificar su suma.
  - Si (A - D) aporta instrumental real o principalmente residuos.
  - Si el consenso debe calcularse en forma de onda, magnitud,
    coeficiente complejo o vector estereo.
  - Si Huber conjunto conserva mejor la imagen que Huber por canal.
  - Si Hodges-Lehmann escalar reduce artefactos frente a la mediana.
  - Si algun metodo debe diferir entre SDV y SDI.

[INFERENCIA] Mientras estas cuestiones sigan abiertas, ninguna
recomendacion debe presentarse como resultado experimental demostrado.

====================================================================
10. CLASIFICACION FINAL DE PRIORIDADES
====================================================================

Criterios utilizados:

  - Robustez sin perdida excesiva de informacion con n = 5.
  - Independencia de parametros fragiles.
  - Continuidad temporal y espacial esperada.
  - Facilidad de auditoria cientifica.
  - Adaptabilidad a audio estereo.

Prioridad 1: Mediana.
  Razon: referencia simple, sin parametros, interpretable.
  Confianza: alta como referencia; media como estimador final optimo.

Prioridad 1: Huber.
  Razon: candidato robusto principal; acota extremos sin rechazo total.
  Confianza: media-alta como candidato; baja hasta validar escala,
  constante y variante estereo.

Prioridad 2: Hodges-Lehmann escalar.
  Razon: determinista y usa mas informacion que la mediana.
  Confianza: media como candidato escalar; baja para extensiones
  vectoriales no validadas.

Prioridad 2: Media winsorizada al 20 %.
  Razon: simple y transparente; util como sensibilidad.
  Confianza: media.

Prioridad 3: Media recortada al 20 %.
  Razon: elimina extremos, pero con n = 5 elimina el 40 % de entradas.
  Confianza: media-baja.

Prioridad 4: Biweight de Tukey.
  Razon: rechazo total y posibles multiples raices; fragil con MAD y
  n pequeno.
  Confianza: baja como candidato inicial.

Control obligatorio: media ponderada normalizada.
  Razon: permite medir cuanto aporta realmente la robustez.
  Confianza: alta como control; baja como metodo final ante atipicos.

Construccion de bases:

  Prioridad 1: combinacion convexa ponderada.
  Prioridad 2: promedio aritmetico como referencia.
  Prioridad diagnostica: suma directa.
  Prioridad posterior: pesos adaptativos.

====================================================================
11. CONCLUSION: ARQUITECTURA RECOMENDADA Y RAZONES
====================================================================

[INFERENCIA] Arquitectura experimental recomendada:

    Base_SDV = alfa * B + (1 - alfa) * (A - D)
    Base_SDI = beta * E + (1 - beta) * (C + D)

    I_consenso = Estimador(Base_SDV, I_mt171, I_mt4, I_mt163, I_mt189)
    V_consenso = Estimador(Base_SDI, V_mt171, V_mt4, V_mt163, V_mt189)

    SDV = Mix - I_consenso
    SDI = Mix - V_consenso

con pesos de cualquier media ponderada normalizados para que sumen 1,
salvo que se documente expresamente una subestimacion deliberada.

[INFERENCIA] Orden de investigacion recomendado:

  1. Verificar alineacion, ganancia, fase y duplicacion entre rutas.
  2. Determinar alfa y beta mediante el Experimento A.
  3. Comparar los siete estimadores con la base fijada mediante el
     Experimento B.
  4. Usar mediana como referencia y Huber como candidato principal.
  5. Investigar Hodges-Lehmann escalar y winsorizada despues.
  6. Reservar recortada y Tukey para analisis de sensibilidad.
  7. Solo despues explorar variantes vectoriales estereo y pesos
     adaptativos en bases.

[HECHO] La robustez estadistica mejora el control de valores extremos,
pero no demuestra por si sola mejor naturalidad, mejor conservacion de
transitorios ni mejor imagen estereo.

[INFERENCIA] Por ello, la decision final para MOTOR_MVSEP-SGM debe
tomarse con el protocolo experimental descrito, ponderando identidad,
naturalidad, bleeding, transitorios, reverberacion, microdetalles y
coherencia estereo, y no unicamente con criterios estadisticos.

====================================================================
REFERENCIAS VERIFICABLES
====================================================================

Hodges, J. L. Jr. y Lehmann, E. L. (1963).
Estimates of Location Based on Rank Tests.
Annals of Mathematical Statistics, 34(2), 598-611.

Huber, P. J. (1964).
Robust Estimation of a Location Parameter.
Annals of Mathematical Statistics, 35(1), 73-101.

Tukey, J. W. (1960).
A Survey of Sampling from Contaminated Distributions.
En Contributions to Probability and Statistics. Stanford University
Press.

Rousseeuw, P. J. y Croux, C. (1993).
Alternatives to the Median Absolute Deviation.
Journal of the American Statistical Association, 88(424), 1273-1283.

Maronna, R. A.; Martin, R. D.; Yohai, V. J. y Salibian-Barrera, M.
(2019). Robust Statistics: Theory and Methods, 2a edicion. Wiley.

Vincent, E.; Gribonval, R. y Fevotte, C. (2006).
Performance Measurement in Blind Audio Source Separation.
IEEE Transactions on Speech and Audio Processing, 14(4), 1462-1469.

Nota: las referencias apoyan definiciones y medidas generales. Ninguna
afirma por si sola que un estimador concreto sea perceptual o
musicalmente superior en MOTOR_MVSEP-SGM.
```