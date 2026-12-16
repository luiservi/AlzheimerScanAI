# Brief seguro para crear la presentacion del proyecto

Este documento contiene contexto, hechos agregados y una estructura sugerida
para pedir a un asistente de presentaciones que cree una charla de hasta 10
minutos. Los resultados se copiaron de los informes del proyecto; no se
ejecutaron experimentos nuevos para redactarlo.

**Privacidad:** este brief de texto no contiene MRI ni identificadores de
participantes. No adjuntar a servicios externos el ZIP completo
`AlzheimerScanAI_materiales.zip`, imágenes Grad-CAM, archivos MRI, manifiestos
por sujeto, resultados individuales ni checkpoints. El ZIP de presentación sí
contiene imágenes derivadas de MRI de Validation. Para mostrar mapas Grad-CAM,
usar una diapositiva con un espacio reservado y añadir la imagen localmente
después, solo si su uso está autorizado.

## Instrucciones para Claude

Crear una presentación académica clara, visual y rigurosa, de **máximo 10
minutos** (objetivo: 9:40) sobre el proyecto AlzheimerScanAI. Audiencia:
estudiantes y docentes de informática biomédica que no necesariamente conocen
MRI 3D ni evaluación de modelos.

- Crear nueve diapositivas en formato 16:9. Todo el texto visible en las
  diapositivas, gráficas, ejes y leyendas debe estar en inglés.
- Añadir notas del orador en español, con un guion que sume unos 9:40 y
  transiciones breves entre diapositivas.
- Basarse exclusivamente en los hechos, cifras y límites de este brief. No
  inventar métricas, resultados, citas, imágenes, diagnósticos ni conclusiones.
- Explicar primero el problema de datos y el protocolo; después el modelo,
  resultados y demo. No presentar cada experimento como si fuera una
  competición entre arquitecturas.
- Usar diagramas originales, formas y tablas a partir de los conteos agregados
  de aquí. No se proporcionan imágenes MRI ni Grad-CAM a este asistente.
- En la diapositiva de Grad-CAM, crear un marcador visual sobrio, por ejemplo
  “Insert approved Validation Grad-CAM example locally”. No generar una
  pseudo-MRI ni inventar un mapa de activación.
- Entregar un archivo PPTX editable, una exportación PDF y las notas del
  orador. Si la herramienta no puede crear notas, entregar el guion en un
  documento separado.
- Mantener un diseño limpio: una idea principal por diapositiva, poco texto,
  buen contraste, cifras legibles y referencias breves al pie en las
  diapositivas con resultados.
- No llamar “diagnóstico de Alzheimer” a la predicción. La tarea es CDR 0
  frente a CDR > 0. CDR > 0 no confirma la etiología Alzheimer; CDR ausente no
  equivale a CDR 0 ni a control sano.

## Resumen ejecutivo del proyecto

AlzheimerScanAI es un prototipo local de investigación que estudia si un
clasificador puede distinguir etiquetas CDR 0 y CDR > 0 a partir de MRI T1. El
modelo procesa el volumen completo en 3D; las vistas axial, coronal y sagital
sirven para inspección, no son tres entradas independientes. La app permite
explorar una predicción, mapas de saliencia, segmentación anatómica ya
disponible y respuestas fundamentadas sobre la salida.

El proyecto prioriza reproducibilidad y controles contra fuga de información:
las particiones se hacen por sujeto; las visitas repetidas no deben cruzar
Train, Validation y Test. Los resultados son internos, de una cohorte pequeña,
y no demuestran generalización externa ni utilidad clínica.

## Datos y problema de preparación

- Referencia: OASIS-1, cohorte basal. En el conjunto de partida hay 416 sujetos.
- 181 no tienen CDR registrado. Se mantienen como desconocidos y no se asignan
  a la clase CDR 0.
- De los 235 con CDR disponible, nueve no tenían una MRI T1 procesada
  disponible localmente. La cohorte preparada para este experimento es de 226
  sujetos: 133 con CDR 0 y 93 con CDR > 0. Los valores CDR 0.5, 1 y 2 se
  agrupan en la clase CDR > 0.
- Particiones disjuntas por sujeto: Train 158 (93 CDR 0, 65 CDR > 0),
  Validation 34 (20/14) y Test 34 (20/14). La sesión elegida es MR1.
- Auditoría de los 226 volúmenes y sus máscaras: sin errores de lectura o
  alineamiento; orientación RAS tras canonicalización, tamaño 256 x 256 x 256
  y resolución de 1 mm isotrópica.
- Hallazgo importante: los 158 sujetos de Train tenían intensidades no nulas
  fuera de la máscara cerebral. La media era 18.21 % de los voxels externos.
  Se corrigió el flujo para aplicar la máscara de forma consistente y dejar el
  fondo a cero. La primera corrida baseline, anterior a esta corrección, se
  conserva como histórico pero no se compara con el protocolo corregido.
- Se revisaron visualmente unos pocos casos en los tres planos para detectar
  defectos obvios de máscara. Fue un spot-check, no una revisión anatómica
  exhaustiva.

## Preparación y metodología

- Todas las entradas conservan un volumen 3D. La MRI se remuestrea de 256³ a
  64³ para el clasificador; los tres cortes que se enseñan son vistas del
  volumen, no muestras independientes.
- La referencia final usa `zscore_clip`: clipping P1/P99 y estadísticas
  globales masked mean/std ajustadas solo con Train y reutilizadas sin
  recalcular en Validation o Test. Para el modelo final, los límites fueron
  13 y 112; media 68.0451 y desviación estándar 29.8796. Estos son parámetros
  de preprocesamiento, no métricas de rendimiento.
- Se compararon el baseline enmascarado, `zscore_clip` y CLAHE. En la
  comparación de tres folds agrupados por sujeto, la AUC media máxima
  registrada fue 0.7548 para `zscore_clip` y 0.5310 para la configuración
  probada de CLAHE. No significa que CLAHE sea siempre inferior; describe
  únicamente ese experimento.
- Las búsquedas y controles se hicieron con validación cruzada estratificada y
  agrupada por sujeto dentro de Train. Los límites de normalización se
  reajustaron dentro de cada fold con su Train interno. El máximo de AUC
  escogido entre folds, épocas y configuraciones es exploratorio y puede ser
  optimista; no es una estimación independiente de generalización.
- La augmentation 3D ligera se aplicó solo al Train de cada fold. En dos pares
  de semillas fijas, las AUC máximas fueron 0.7291/0.7161 sin augmentation y
  0.7679/0.7766 con augmentation. Es una señal exploratoria de dos
  inicializaciones, no una prueba concluyente.

## Decisión del modelo y evaluación final

- Se compararon MONAI ResNet18 3D y DenseNet121 3D bajo configuraciones
  controladas. ResNet18 se mantuvo como candidato de demo; esta elección se
  refiere a las configuraciones estudiadas y no afirma que sea la mejor
  arquitectura universal.
- Se ejecutó búsqueda de hiperparámetros de ResNet18 mediante CV agrupada
  dentro de Train y se repitió la configuración candidata con varias semillas.
  Las AUC pico de CV para las semillas finales fueron 0.76847, 0.74536 y
  0.75490. La variabilidad entre semillas impide presentar el máximo como
  rendimiento generalizable.
- El modelo final es ResNet18 3D, con `zscore_clip`, augmentation ligera solo
  en Train y entrada 64³. Se entrenó con los 158 sujetos de Train. Validation
  eligió el checkpoint de la época 11 de 12 (ROC-AUC 0.78929).
- El umbral 0.4214745 se seleccionó en Validation maximizando Youden J
  (sensibilidad + especificidad - 1). La muestra de Validation es pequeña y
  el umbral es exploratorio.
- Test se evaluó una sola vez, después de congelar checkpoint y umbral:

| Métrica | Validation (n=34) | Test (n=34) |
|---|---:|---:|
| ROC-AUC | 0.7893 | 0.7500 |
| Accuracy | 0.8235 | 0.7353 |
| Sensitivity | 0.7143 | 0.5714 |
| Specificity | 0.9000 | 0.8500 |
| F1 | 0.7692 | 0.6400 |

Test tuvo TP=8, TN=17, FP=3 y FN=6; 25 de 34 decisiones coincidieron con la
etiqueta. No volver a usar este Test para escoger modelos, umbrales o
explicadores. Con 34 sujetos, las métricas tienen incertidumbre considerable.

## Explicabilidad, segmentación e interfaz

- La demo es una aplicación local de Streamlit. Tiene ejemplos guardados de
  Validation y un flujo de inferencia que admite un sujeto Test preparado o
  una MRI T1 subida junto con una máscara cerebral alineada. Para la inferencia
  en vivo se necesita el checkpoint local. Test se usa solo para la demo, no
  para generar nuevas métricas o tomar decisiones.
- La demo muestra score sigmoid bruto frente al umbral congelado. El score no
  está calibrado como probabilidad clínica.
- Grad-CAM se calculó en distintas capas de ResNet18. Para entrada 64³,
  `layer2`, `layer3` y `layer4` tienen mapas de características 16³, 8³ y 4³
  respectivamente. Interpolar un mapa a la cuadrícula de MRI ayuda a verlo,
  pero no añade detalle ni demuestra causalidad, lesión o anatomía afectada.
- Se probaron LayerCAM, Guided Grad-CAM y sensibilidad por oclusión 3D.
  También son métodos exploratorios; Guided Grad-CAM puede verse disperso y
  el mapa de oclusión depende del tamaño de los bloques.
- Se reutilizan segmentaciones FreeSurfer existentes `aseg` /
  `aparc+aseg` alineadas para mostrar contornos de hipocampo, amígdala,
  ventrículos laterales y corteza entorrinal cuando están disponibles. No se
  añadió ni entrenó un nuevo segmentador. El solapamiento o masa CAM por ROI
  es descriptivo, no validación anatómica.
- El contexto de scores frente a los 34 sujetos de Validation no es un
  percentil poblacional independiente. MC Dropout resume variabilidad del
  modelo, no un intervalo de confianza ni incertidumbre clínica calibrada.

## Asistente local y RAG

- El modo Qwen/Ollama es opcional; el modo determinista es el predeterminado.
- La recuperación BM25 busca fragmentos locales revisados y permitidos, con
  términos y alias en español e inglés. La base está limitada a información
  curada del proyecto y sus referencias.
- Qwen no recibe la MRI ni IDs de participantes. Recibe la pregunta, los
  extractos relevantes y, cuando se necesita, campos validados de la salida
  actual.
- El modelo debe seleccionar citas literales en JSON. El programa valida el
  ID de la fuente y que el texto citado sea una subcadena exacta del extracto,
  y construye la respuesta visible. Si no hay evidencia suficiente, se
  abstiene; una salida inválida usa fallback determinista.
- Esto reduce respuestas inventadas, pero no garantiza cero alucinaciones:
  una cita literal puede ser irrelevante o la base curada puede equivocarse.
  El RAG no convierte la predicción en una conclusión clínica.

## ViT3D y trabajo pendiente

- Se añadió un ViT3D pequeño basado en MONAI al pipeline de entrenamiento,
  CV agrupada y evaluación. Se inicia desde cero, sin pesos preentrenados:
  patches 16³, cuatro bloques transformer, hidden size 192, MLP 384 y cuatro
  cabezas.
- Una primera CV de tres folds dentro de Train y una sola semilla alcanzó AUC
  media máxima 0.71282 en época 1; la época 12 terminó en 0.65141. Es una
  prueba experimental insuficiente para decidir que ViT es mejor. El modelo
  de la demo sigue siendo el ResNet18 congelado; no hay explicador ViT
  integrado.
- Siguientes pasos razonables: repetir ViT con más semillas y mismos folds;
  ampliar la cohorte; buscar validación externa; evaluar estabilidad/fidelidad
  de explicaciones; y medir pertinencia/abstención del RAG con preguntas
  adversariales. Mantener el Test ya utilizado fuera de toda nueva selección.

## Propuesta de 9 diapositivas (9:40)

| # | Tiempo | Mensaje y contenido visible sugerido (inglés) | Narración sugerida (español) |
|---:|---:|---|---|
| 1 | 0:30 | **From 3D MRI to an Inspectable Research Prototype**. Subtitle: “OASIS-1 · T1 MRI · CDR 0 vs CDR > 0”. | Presentar la pregunta del proyecto: estudiar patrones asociados a categorías CDR en volúmenes cerebrales 3D y construir un flujo que se pueda inspeccionar. Aclarar desde el inicio que es un prototipo de investigación. |
| 2 | 1:15 | **From 416 Participants to 226 Usable MRI Volumes**. Diagrama: 416 → 235 CDR recorded → 226 MRI available; 181 CDR missing remain unknown. Clases finales: 133 / 93. | Explicar que faltaban etiquetas en 181 personas y que no se inventaron controles sanos. Nueve sujetos con CDR no tenían T1 procesado local. La tarea binaria agrupa CDR 0.5, 1 y 2 como CDR > 0. |
| 3 | 1:10 | **Data Quality Changed the Preprocessing Baseline**. Mostrar particiones 158/34/34 y pasos máscara → clipping → z-score → 64³. | Contar el problema decisivo: intensidades fuera de máscara en todos los sujetos de Train. Se unificó el soporte cerebral y el fondo cero. Los parámetros se ajustan solo con Train; los sujetos permanecen agrupados para evitar fuga entre visitas. |
| 4 | 1:20 | **Why a 3D ResNet18 Baseline?**. Diagrama de volumen completo → 3D ResNet18 → score CDR; comparadores: DenseNet121, preprocessing, augmentation, ViT3D. | Aclarar que los tres cortes son vistas del mismo volumen, no tres entradas. ResNet18 se seleccionó por los experimentos controlados y el cierre en Validation; la elección es específica de esta configuración. Mencionar ViT como candidato nuevo, aún experimental. |
| 5 | 1:00 | **Internal Evaluation: Promising, Still Limited**. Tabla pequeña Validation/Test con ROC-AUC, sensitivity y specificity; n=34 por partición. | Comunicar Validation y Test con el umbral fijado en Validation. Test se usó una sola vez. Las cifras son internas y tienen incertidumbre por tamaño de muestra; no equivalen a diagnóstico ni prueban generalización. |
| 6 | 1:05 | **Grad-CAM Shows Model Saliency, Not a Lesion**. Crear placeholder para insertar localmente una imagen autorizada; diagrama de mapas 16³/8³/4³ por capa. | Explicar que la resolución real del mapa `layer3` es 8³ y que interpolar solo ayuda a visualizar. Los mapas no identifican una lesión ni prueban que una región cause el resultado. No cargar imágenes MRI/Grad-CAM a la herramienta externa. |
| 7 | 0:55 | **A Local Interface for 3D Inspection**. Diagrama de entrada T1 + máscara → score/threshold → Grad-CAM + contornos → chat fundamentado. | Enseñar el flujo Streamlit: sujeto demo o carga de volumen y máscara; capas/planos y contornos anatómicos opcionales. La segmentación reutiliza archivos disponibles y sus resúmenes son descriptivos. |
| 8 | 1:45 | **Live Demo: From Volume to Evidence**. Secuencia de 4 pasos numerados, sin datos de sujeto. | Demostrar la selección/carga, correr predicción, mostrar score y mapa, y preguntar qué se puede inferir. Si la demo local no está disponible, usar capturas previamente aprobadas y respuestas deterministas. No recalcular métricas sobre Test. |
| 9 | 0:40 | **What We Built — and What Must Come Next**. Tres conclusiones: reproducible 3D pipeline; exploratory explanations; local evidence-grounded assistant. Próximos pasos: more subjects, external validation, multi-seed ViT/RAG evaluation. | Cerrar recordando el alcance y las limitaciones. CDR > 0 no confirma Alzheimer; hace falta más evidencia y validación externa. |

Los tiempos suman 9:40. Se pueden comprimir si se incluye una demo extensa.

## Referencias internas para verificar hechos

Estas rutas son referencias del repositorio para el usuario; no hace falta
adjuntarlas a una herramienta externa:

- `PROJECT_CONTEXT.md`: propósito, CDR y límites de uso.
- `docs/PROJECT_STATUS.md`: cronología y estado actual.
- `docs/experiments/001_normalization_comparison.md`: QC, máscara,
  normalización y experimentos controlados.
- `docs/experiments/003_sweep_execution_2026-11-19.md`: búsqueda W&B y
  variabilidad de configuración.
- `presentacion/informes/004_final_evaluation_2026-11-21.md`: entrenamiento,
  selección y evaluación final.
- `presentacion/informes/005_gradcam_demo_2026-11-22.md`: capas, ejemplos y
  limitaciones de Grad-CAM.
- `docs/experiments/006_vit3d_candidate_2026-12-10.md`: candidato ViT3D.
- `demo/README.md` y `docs/chatbot_prompt.md`: interfaz, segmentación y RAG.
