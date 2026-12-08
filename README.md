# TRAMS Software

Software desarrollado para la generación y validación de TRAMs (Treatment Response Assessment Maps) a partir de estudios de resonancia magnética. Además permite visualización de capturas de MRS.

## Funcionalidades

- Lectura de estudios DICOM.
- Registro rígido, deformable y con ROI de imágenes.
- Generación de mapas TRAMs.
- Validación de la correspondencia espacial bajo TG-132.
- Lectura de capturas de MRS.
- Exportación de resultados.
- Visualización simultánea de TRAMs y MRS.

## Requisitos

Python 3.12.10.

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
python Looped_NERV.py
```

## Ejecución interfaz de usuario (UI)

```bash
python NERV_GUI.py
```

## Autor

Facundo Main
Proyecto de Tesis - Bioingeniería