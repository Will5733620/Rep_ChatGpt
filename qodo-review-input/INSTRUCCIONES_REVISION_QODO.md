# INSTRUCCIONES DE REVISIÓN INDEPENDIENTE — QODO

## Objetivo
Realizar una auditoría técnica independiente de dos documentos reales de investigación del proyecto SDV/SDI. Esta revisión busca determinar si Qodo aporta valor verificable al trabajo metodológico existente.

## Documentos y jerarquía de lectura
1. **Documento principal:** `INVESTIGACION_METODOS_SEP_MOTOR_MVSEP_SGM_V1.md`.
2. **Documento complementario:** `INVESTIGACION_MATEMATICA_Y_DE_PROCESAMIENTO_DE_AUDIO.md`.

Leer ambos documentos completos. Usar el principal como referencia central y el complementario para contrastar, detectar omisiones o contradicciones. No asumir que una afirmación es correcta por estar repetida.

## Alcance de la auditoría
Examinar, cuando el contenido lo permita:

- Corrección de identidades algebraicas, supuestos y propagación de errores en las bases mixtas SDV/SDI.
- Coherencia entre las definiciones de los estimadores y sus propiedades declaradas.
- Validez de las afirmaciones sobre muestras pequeñas (n=5), eficiencia finita, punto de ruptura, MAD=0 y comportamiento con valores atípicos.
- Tratamiento de Huber, biweight de Tukey, Hodges–Lehmann, medias recortada y winsorizada.
- Riesgos de correlación entre estimaciones y límites de las conclusiones estadísticas.
- Propuestas de tratamiento estéreo/vectorial y distinción entre formulaciones clásicas y adaptaciones hipotéticas.
- Coherencia del razonamiento aplicado a audio: escala, fase, transitorios, reverberación, bleeding, identidad y naturalidad.
- Reproducibilidad de cálculos/simulaciones y suficiencia de la descripción metodológica.
- Calidad y pertinencia de referencias bibliográficas, sin inventar citas ni atribuirles resultados no comprobados.
- Contradicciones, cambios de criterio o diferencias de alcance entre ambos documentos.

## Reglas
- Esta es una **revisión**, no una tarea de implementación.
- No modificar, reescribir, corregir ni reemplazar los documentos.
- No crear código ni proponer cambios automáticos en el repositorio.
- No tratar hipótesis o inferencias como hechos demostrados.
- No afirmar superioridad perceptual o musical de un método sin evidencia auditiva/experimental.
- Distinguir explícitamente robustez estadística, conservación de información y calidad perceptual.
- No exigir trabajo adicional de alineación, procedencia o validación que no sea material para juzgar las afirmaciones de estos documentos.
- No inventar resultados de simulación, fuentes, referencias, números de página ni fragmentos.
- Si una fuente externa o un cálculo no puede verificarse, indicarlo claramente.
- Evitar observaciones cosméticas o de estilo salvo que afecten la comprensión técnica.

## Formato obligatorio de cada hallazgo
Para cada hallazgo, informar:

1. **Severidad:** crítica / alta / media / baja.
2. **Documento y ubicación:** nombre del archivo y sección/subsección; añadir página o línea solo si se puede verificar.
3. **Fragmento identificador:** breve, fiel al documento.
4. **Clasificación:** error demostrado / afirmación no sustentada / incertidumbre legítima / contradicción entre documentos / sugerencia opcional.
5. **Explicación técnica:** por qué importa y qué supuesto o propiedad está implicado.
6. **Evidencia:** demostración, cálculo o fuente verificable; si no se puede comprobar, declararlo.
7. **Corrección concreta:** solo cuando exista un error real; no imponer una preferencia metodológica como si fuera corrección.

Separar los hallazgos confirmados de las sugerencias opcionales. Priorizar pocos hallazgos sólidos frente a listas extensas de observaciones menores.

## Resultado esperado
Entregar un dictamen global breve sobre la fiabilidad técnica de la investigación, seguido de hallazgos ordenados por severidad. Si no se detectan errores materiales, decirlo expresamente y explicar qué aspectos sí pudieron verificarse y cuáles permanecen como hipótesis o pendientes de validación.

No fusionar ni aplicar cambios. El propósito es evaluar la calidad de la revisión de Qodo, no alterar el trabajo original.
