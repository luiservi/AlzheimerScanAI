# Demo subject files

With the dataset disk mounted and the Test split prepared, generate numbered
local folders:

```bash
.venv/bin/python -m src.data.prepare_demo_subjects
```

The command creates `demo/subjects/subject_001`, `subject_002`, and so on.
Each folder contains `T1.mgz`, `brainmask.mgz`, and `aseg.mgz`; when available,
it also links `aparc+aseg.mgz` from the corresponding prepared Test subject.
Folder numbering is stable, ordered by the pseudonymous participant code in
the Test manifest. The app's “Test subject #1” selector uses
`demo/subjects/subject_001`.

The live view overlays selected FreeSurfer `aseg` boundaries (hippocampus and
amygdala by default) on the Grad-CAM visualization. Choose **Center slices on**
to place the axial, coronal, and sagittal views at the largest cross-section
of a selected structure. This avoids missing small structures such as the
amygdala when a view uses only the brain-center slices. `aparc+aseg` also adds
the entorhinal cortex label when it is available. The live view can compare
Grad-CAM, LayerCAM, Guided Grad-CAM, and optional 3D occlusion sensitivity.
It reports regional Grad-CAM mass share alongside region size; these are
descriptive saliency summaries, not evidence that a structure is abnormal or
causally important. Existing FreeSurfer parcellations are reused; the project
does not install a second segmentation model. Manual uploads can optionally
include an aligned `aseg` or `aparc+aseg` volume.

Guided Grad-CAM is an experimental comparison and can appear sparse. LayerCAM
and occlusion maps are also exploratory: visual sharpness or regional overlap
does not establish attribution fidelity or anatomical relevance.

The interface can also display the current raw score against scores from the
34-person Validation split and sample the classifier's dropout layer for
score variability. These views are cohort context and a model-variability
probe—not calibrated probabilities, population percentiles, confidence
intervals, or clinical uncertainty estimates.

The MRI files are not copied into the repository or uploaded to GitHub. The
generated `demo/subjects/` directory is Git-ignored; rerun the command if the
dataset mount or prepared Test split changes. Test examples are for
demonstration only, not for model selection, threshold tuning, or new metrics.
Local Qwen retrieval questions and expected evidence are listed in
`demo/rag_eval_questions.txt`; they are smoke checks, not a guarantee of
hallucination-free or clinically valid answers.

## Ejecutar en Windows

La app es Python y debería poder ejecutarse en Windows, pero no se ha validado
en Windows nativo. Se recomienda **WSL2 + Ubuntu** para mantener compatibilidad
con el entorno Linux del proyecto, especialmente para rutas de datos y enlaces
simbólicos.

### Opción recomendada: WSL2

Instala WSL2/Ubuntu, clona el repositorio dentro del sistema de archivos de
Linux (por ejemplo, `~/projects/AlzheimerScanAI`; evita `/mnt/c` para mejorar
el acceso a muchos archivos) e instala una versión de Python compatible con
PyTorch y las dependencias:

```bash
git clone https://github.com/luisinho-stufufu/AlzheimerScanAI.git
cd AlzheimerScanAI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m streamlit run src/chatbot_app.py
```

Abre `http://localhost:8501` en el navegador de Windows. PyTorch usará CPU si
no hay una GPU CUDA disponible. Para GPU, instala la rueda de PyTorch compatible
con el controlador y la configuración de CUDA de WSL2 siguiendo las
instrucciones oficiales de PyTorch.

El disco externo de Windows suele quedar accesible bajo `/mnt/<unidad>/` en
WSL2. Los manifiestos y rutas del dataset deben apuntar a los archivos
preparados desde ese entorno. Para seleccionar sujetos Test, genera los enlaces
locales:

```bash
python -m src.data.prepare_demo_subjects
```

La carpeta `outputs/training/final_seed44/` y el checkpoint
`ResNet18_zscore_clip_44_20261121T085326181171Z/best_model.pt` no están en Git:
transfiérelos de forma segura desde el equipo de origen y conserva la ruta
esperada. Para la vista de ejemplos guardados también hacen falta
`presentacion/figuras/gradcam/gradcam_validation_examples.json` y las imágenes
referidas por ese archivo. Si no se tiene el dataset, se puede escoger la
opción de subir MRI y máscara alineada; el checkpoint sigue siendo necesario.

### Windows nativo

Desde PowerShell, crea y activa el entorno, instala las dependencias y arranca
la interfaz:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run src/chatbot_app.py
```

Si `py -3.14` no está disponible, utiliza una versión de Python compatible con
las ruedas de PyTorch y las demás dependencias. Para GPU instala la rueda de
PyTorch adecuada para Windows; la CPU funciona sin configuración CUDA.
Windows puede bloquear la creación de enlaces simbólicos que usa
`prepare_demo_subjects`: habilita Developer Mode o permisos de symlink, o usa
WSL2. La entrada por carga manual evita esos enlaces, pero no elimina el
requisito del checkpoint.

### Qwen/Ollama opcional

Instala Ollama en el mismo entorno donde corre la app, descarga
`qwen2.5:3b` con `ollama pull qwen2.5:3b` e inicia el servicio si no está ya
activo. El adaptador solo se conecta a `127.0.0.1:11434`; al ejecutar la app
en WSL2, instalar Ollama también dentro de WSL2 es la opción más sencilla.
El modo determinista no necesita Ollama.
