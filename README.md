# Práctica 4: Hoja de Ejercicios 4

Resolución de la Hoja de Ejercicios 4 de la asignatura **Bioinformática en laboratorio** (BLAST). Los ejercicios se resuelven en un único cuaderno de Jupyter con [Biopython](https://biopython.org/).

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Estructura del repositorio

```
.
├── Ejemplos_06_BLAST/
│   └── Ejemplos_06_BLAST.ipynb                          Cuaderno de ejemplos de BLAST de la sesión
├── .gitignore
├── .python-version                                      Versión de Python
├── T04 - Bioinformática en laboratorio - Sesión 04 v03.pdf   Presentación de la sesión
├── LICENSE
├── README.md
├── pyproject.toml                                       Dependencias del proyecto
└── uv.lock                                              Versiones fijadas de las dependencias
```

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Conexión a internet para las consultas a BLAST y al NCBI.
- Dependencias, definidas en `pyproject.toml`: `biopython`, `pandas`, `matplotlib`, `seaborn` y `python-dotenv`. Para el cuaderno también se usa `ipykernel`, incluido en el grupo de desarrollo.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Instala las dependencias:

   ```bash
   uv sync
   ```

3. Crea un fichero `.env` en la raíz del proyecto con tu correo. El NCBI exige identificarse en cada consulta. El fichero está en `.gitignore`, así que no se sube al repositorio.

   ```
   ENTREZ_EMAIL=tu_correo@ejemplo.com
   ```

4. Abre el cuaderno en VS Code o en Jupyter, selecciona el kernel del entorno `.venv` y ejecuta las celdas en orden.
