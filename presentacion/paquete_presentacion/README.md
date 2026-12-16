# Paquete de materiales para la presentacion

Este paquete agrupa la presentacion de 10 minutos y los materiales para
revisarla o volver a generarla:

- `presentacion/AlzheimerScanAI_10min.pptx`: nueve diapositivas editables.
- `presentacion/AlzheimerScanAI_10min.pdf`: copia lista para proyectar.
- `presentacion/Guion_10min.md`: notas de exposicion en espanol, con tiempos y
  preparacion de la demostracion.
- `presentacion/PresentacionProyecto.md`: contexto tecnico ampliado.
- `presentacion/datos/`: resumenes CSV de la cohorte y resultados reportados.
- `presentacion/figuras/`: imagenes Grad-CAM usadas en las diapositivas,
  grafico de metricas y figuras de apoyo seleccionadas.
- `presentacion/build_10min_deck.py` y `presentacion/requirements.txt`: fuente
  de la presentacion y dependencia de PowerPoint.
- `presentacion/informes/`: informe de evaluacion que documenta las metricas
  y limitaciones.
- `demo/demo_questions.txt`: preguntas sugeridas para la demostracion.

## Para presentar

Abre el PPTX o PDF y usa el guion en espanol como notas. La presentacion dura
aproximadamente 9:40. El contenido visible de las diapositivas y graficos esta
en ingles. La clasificacion representa CDR 0 frente a CDR > 0; no es un
diagnostico etiologico de Alzheimer. Grad-CAM y los resúmenes regionales son
exploratorios.

## Para regenerar la presentacion

Extrae el ZIP e instala las dependencias de generacion:

```bash
python -m pip install -r presentacion/requirements.txt
```

Despues genera el deck con:

```bash
python presentacion/build_10min_deck.py
```

La exportacion a PDF requiere LibreOffice:

```bash
libreoffice --headless --convert-to pdf --outdir presentacion \
  presentacion/AlzheimerScanAI_10min.pptx
```

## Demostracion en vivo

El ZIP contiene materiales para la charla, no una copia ejecutable de toda la
aplicacion. La demo en vivo requiere el repositorio, el checkpoint local,
dependencias instaladas y los datos montados. Para la seleccion de sujetos
Test, los enlaces locales deben prepararse desde el repositorio. Qwen local es
opcional y requiere Ollama; el guion describe una alternativa con ejemplos
guardados y respuestas deterministas.

## Datos y privacidad

Los CSV solo contienen conteos agregados y metricas ya documentadas; no se
incluyen los volumenes MRI originales, identificadores de participantes ni
pesos del modelo. Las diapositivas si muestran dos ejemplos visuales de
Validation con la categoria correspondiente, sin identificadores. Las figuras
Grad-CAM son derivadas de MRI; mantener el ZIP y esas figuras en almacenamiento
autorizado del proyecto y no subirlos a servicios externos sin autorizacion.

Las metricas se copiaron de
`presentacion/informes/004_final_evaluation_2026-11-21.md`; no se ejecuto un
experimento nuevo para crear el paquete. Test se evaluo una sola vez y no debe
reutilizarse para ajustar decisiones.
