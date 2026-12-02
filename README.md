# Práctica 4: Hoja de Ejercicios 3

Resolución de la Hoja de Ejercicios 3 de la asignatura **Bioinformática en laboratorio** (BLAST). Los ejercicios se resuelven en un único cuaderno de Jupyter con [Biopython](https://biopython.org/), lanzando BLAST de forma online (`NCBIWWW.qblast`) y local (BLAST+ con `subprocess`) y leyendo los resultados XML con `SearchIO`.

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Contenido de los ejercicios

| Ejercicio | Tema | Qué hace |
|---|---|---|
| 1 | Alerta epidemiológica | `blastn` de un fragmento del ARN ribosomal 16S del líquido cefalorraquídeo de un paciente contra la base `16S_ribosomal_RNA`, online y local. Identifica *Neisseria meningitidis*. |
| 2 | La caza de enzimas industriales | `blastx` local de ADN crudo de un géiser contra SwissProt (traduce los 6 marcos de lectura). Encuentra la Taq polimerasa de *Thermus aquaticus* en el marco +1. |
| 3 | Búsqueda de proteínas célebres | `tblastn` local de hemoglobina alfa, mioglobina y albúmina contra el genoma humano GRCh38, en una sola ejecución con un multi-FASTA. Localiza cada proteína en su cromosoma y explica los HSP por exones. |
| 4 | El árbol de la vida | `blastp` online de la hemoglobina alfa humana contra `nr`, mostrando los 10 mejores hits y comentándolos. |

## Estructura del repositorio

```
.
├── datos/                                   Secuencias de entrada (FASTA)
│   ├── paciente_lcr.fasta                   Fragmento 16S del paciente (ejercicio 1)
│   ├── adn_geiser.fasta                     ADN del géiser (ejercicio 2)
│   ├── P69905.fasta, P02144.fasta, P02768.fasta   Proteínas de UniProt (ejercicios 3 y 4)
│   └── proteinas_celebres.fasta             Multi-FASTA con las tres proteínas (ejercicio 3)
├── resultados/                              Salidas de BLAST en XML (-outfmt 5)
│   ├── ejercicio1_online.xml
│   ├── ejercicio1_local.xml
│   ├── ejercicio2_local.xml
│   ├── ejercicio3_local.xml
│   └── ejercicio4_online.xml
├── T04 - ... Hoja de Ejercicios 3 (pub) v01.pdf   Enunciado de la práctica
├── ejercicios.ipynb                         Cuaderno con la resolución de todos los ejercicios
├── pyproject.toml                           Dependencias del proyecto
└── uv.lock                                  Versiones fijadas de las dependencias
```

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Dependencias, definidas en `pyproject.toml`: `biopython`, `pandas` y `python-dotenv`. Para el cuaderno también se usa `ipykernel`, incluido en el grupo de desarrollo.
- Solo para repetir las búsquedas:
  - Conexión a internet (ejercicios 1 y 4, online, y descarga del genoma en el ejercicio 3).
  - BLAST+ 2.17.0 y sus bases de datos, instalados a mano (ejercicios 1, 2 y 3). Ver el apartado siguiente.
  - Unos **6 GB libres** en disco.

## Instalación de BLAST local

BLAST local no es una librería de Python: es un conjunto de programas del NCBI (**BLAST+**) que se instala aparte. Biopython solo los lanza con `subprocess`, como en los ejemplos de la asignatura. Además de los programas, hacen falta las **bases de datos** contra las que se busca, porque en local no se consulta nada por internet.

**BLAST+ y las bases 16S y SwissProt se descargan a mano una sola vez, antes de ejecutar el cuaderno** (pasos 1 y 2). El cuaderno no los instala: solo los usa. Lo único que descarga el propio cuaderno es el genoma humano del ejercicio 3 (paso 3).

Todo se guarda en una misma carpeta **fuera del repositorio**, porque ocupa varios GB (solo el genoma humano son unos 3 GB) y no es código nuestro. Puede estar en cualquier sitio; en este README usamos como ejemplo:

| Sistema | Carpeta de ejemplo |
|---|---|
| Windows | `C:/dev/BIOINFORMATICA/ncbi` |
| Linux | `/home/tu_usuario/ncbi` |

### Paso 1: descargar e instalar BLAST+

1. Crea la carpeta elegida.
2. Entra con el navegador en la página de descargas de BLAST+ del NCBI: <https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/>. Usamos la versión 2.17.0 y no la carpeta `LATEST`, porque el cuaderno espera que la carpeta de BLAST+ se llame `ncbi-blast-2.17.0+`.
3. Descarga el paquete de tu sistema operativo:

   | Sistema | Fichero |
   |---|---|
   | Windows (64 bits) | `ncbi-blast-2.17.0+-x64-win64.tar.gz` |
   | Linux (64 bits, Intel/AMD) | `ncbi-blast-2.17.0+-x64-linux.tar.gz` |
   | Linux (ARM) | `ncbi-blast-2.17.0+-aarch64-linux.tar.gz` |

   Ignora los ficheros `.md5`: sirven para comprobar que la descarga no se ha corrompido. En Windows no uses el instalador `ncbi-blast-2.17.0+-win64.exe`: instala BLAST+ en otra carpeta (`C:/Program Files/NCBI/...`) y no seguiría esta estructura.
4. Mueve el fichero a la carpeta elegida y descomprímelo ahí:
   - **Windows 11:** clic derecho sobre el fichero → *Extraer todo*. En versiones anteriores, con 7-Zip; un `.tar.gz` se descomprime dos veces, primero el `.gz` y después el `.tar` que sale.
   - **Linux:** clic derecho sobre el fichero → *Extraer aquí* en el gestor de archivos.
5. Se crea la carpeta `ncbi-blast-2.17.0+`. Dentro, en el directorio `bin`, están los ejecutables que se invocan por línea de órdenes: `blastn`, `blastp`, `blastx`, `tblastn`, `tblastx` y `makeblastdb`, entre otros (en Windows terminan en `.exe`).
6. Ya se puede borrar el `.tar.gz`.

No hace falta añadir BLAST+ al `PATH` del sistema: el cuaderno llama a cada programa con su ruta completa. Tampoco pone `.exe`: Windows lo añade solo, y así el mismo código vale en Linux.

### Paso 2: descargar las bases de datos preformateadas

El NCBI ofrece bases de datos **preformateadas**, es decir, ya convertidas al formato propio de BLAST, en <https://ftp.ncbi.nlm.nih.gov/blast/db/>. Cada una viene en un `.tar.gz` que, al descomprimirse, da muchos ficheros con el mismo nombre y distinta extensión (`.nsq`, `.nin`, `.nhr`... en ADN; `.psq`, `.pin`, `.phr`... en proteínas). BLAST los usa todos juntos, por eso a BLAST se le indica solo el nombre común, sin extensión.

Ponemos cada base en su propia subcarpeta, para que quede ordenado y se sepa qué fichero es de cada una. Para cada una: crea la subcarpeta dentro de la carpeta elegida, descarga el fichero con el navegador, muévelo a esa subcarpeta y descomprímelo ahí como en el paso 1.

| Base de datos | Ejercicio | Fichero a descargar | Subcarpeta | Tamaño |
|---|---|---|---|---|
| 16S del ARN ribosomal (ADN) | 1 | `16S_ribosomal_RNA.tar.gz` | `bd_16s` | Pocos MB |
| SwissProt (proteínas) | 2 | `swissprot.tar.gz` | `bd_swissprot` | ~225 MB comprimido |

Al terminar, dentro de `bd_16s` tiene que haber ficheros que empiecen por `16S_ribosomal_RNA.` y dentro de `bd_swissprot`, ficheros que empiecen por `swissprot.`. Las descargas traen además unos ficheros `taxdb` (taxonomía) que BLAST usa para los nombres de las especies.

### Paso 3: el genoma humano (ejercicio 3)

El genoma humano no está preformateado, así que hay que **construir la base de datos**. No hay que hacerlo a mano: lo hace el propio cuaderno la primera vez, porque es parte del enunciado del ejercicio 3.

1. Descarga el genoma de referencia GRCh38.p14 en FASTA del FTP del NCBI (~1 GB comprimido).
2. Lo descomprime (~3 GB), porque `makeblastdb` necesita el FASTA sin comprimir.
3. Lo convierte en base de datos con `makeblastdb`, indicando que es ADN (`-dbtype nucl`). Tarda varios minutos.
4. Borra el FASTA y el comprimido, que ya no hacen falta.

Esta misma idea sirve para buscar contra cualquier colección propia de secuencias: se juntan en un FASTA y se pasa por `makeblastdb`.

### Paso 4: indicar la carpeta en el `.env`

Al final la carpeta tiene que quedar así, igual en Windows y en Linux:

```
ncbi/
├── ncbi-blast-2.17.0+/bin/      programas de BLAST+
├── bd_16s/                      base 16S (ejercicio 1)
├── bd_swissprot/                base SwissProt (ejercicio 2)
└── genoma_humano/               la crea el cuaderno (ejercicio 3)
```

Su ruta se escribe en la variable `CARPETA_NCBI` del `.env` (ver el apartado siguiente), siempre con barras `/` y sin barra final:

| Sistema | Línea del `.env` |
|---|---|
| Windows | `CARPETA_NCBI=C:/dev/BIOINFORMATICA/ncbi` |
| Linux | `CARPETA_NCBI=/home/tu_usuario/ncbi` |

Así cada uno instala BLAST+ donde quiera y el código es el mismo para todos.

### Paso 5: comprobar la instalación

1. En la carpeta `ncbi-blast-2.17.0+/bin` está el programa `blastn` (`blastn.exe` en Windows).
2. En `bd_16s` hay ficheros `16S_ribosomal_RNA.*` y en `bd_swissprot` ficheros `swissprot.*`.
3. En el `.env`, la ruta de `CARPETA_NCBI` coincide exactamente con la carpeta creada.
4. Al ejecutar la celda local del ejercicio 1, imprime `XML guardado en resultados/ejercicio1_local.xml` en un par de segundos.

Errores habituales:

| Error | Causa |
|---|---|
| `FileNotFoundError` al lanzar BLAST | La ruta de `CARPETA_NCBI` está mal, falta el `.env` o la carpeta de BLAST+ no se llama `ncbi-blast-2.17.0+`. |
| `BLAST Database error: No alias or index file found` | La base no está descomprimida en su subcarpeta (`bd_16s` o `bd_swissprot`). |
| `PermissionError` en Linux | Los programas no tienen permiso de ejecución. Pasa si se descomprimen con una herramienta que no conserva los permisos; vuelve a extraer el `.tar.gz` con el gestor de archivos. |
| `URLError` o `getaddrinfo failed` | Se ha cortado la conexión a internet durante una descarga o una búsqueda online. Vuelve a ejecutar la celda. |

Si se cambia el `.env` con el cuaderno abierto, hay que reiniciar el kernel (*Restart*) para que lo vuelva a leer.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Instala las dependencias:

   ```bash
   uv sync
   ```

3. Crea un fichero `.env` en la raíz del proyecto. El fichero está en `.gitignore`, así que no se sube al repositorio.

   ```
   NCBI_EMAIL=tu_correo@ejemplo.com
   CARPETA_NCBI=C:/dev/BIOINFORMATICA/ncbi
   ```

   - `NCBI_EMAIL`: el NCBI pide identificarse en las consultas online (`NCBIWWW.email`).
   - `CARPETA_NCBI`: la carpeta con BLAST+ y las bases de datos del apartado anterior. Solo hace falta para repetir las búsquedas locales.

4. Abre `ejercicios.ipynb` en VS Code o en Jupyter, selecciona el kernel del entorno `.venv` y ejecuta las celdas en orden.

**Los XML de `resultados/` están incluidos en el repositorio.** Si un XML ya existe, el cuaderno no repite la búsqueda y lo lee directamente, así que se puede ejecutar entero sin BLAST+ y sin esperar a la cola del NCBI. Para repetir una búsqueda, borra su XML.

## Decisiones y notas por ejercicio

### Comunes

- **Funciones.** `blast_online` y `blast_local` lanzan BLAST y guardan el XML; `mostrar_mejor_hit` y `tabla_hits` leen los resultados con `SearchIO`. Se escriben una vez y se usan en los cuatro ejercicios.
- **Medidas.** Las de la teoría: identidad (coincidencias / longitud del HSP), cobertura de la query y del subject, e-value, score y bitscore. En las tablas se usa el mejor HSP de cada hit.

### Ejercicio 1

- **Cadena.** En el enunciado la secuencia empieza con un espacio; se quita con `.strip()` (56 pb).
- **Programa.** `blastn`, porque la query y la base de datos son ADN. El `blastn` local usa megablast por defecto, así que online se pasa `megablast="on"` para que las dos búsquedas sean iguales.
- **Base de datos.** Online se llama `rRNA_typestrains/16S_ribosomal_RNA`; en local es la misma base descargada del FTP del NCBI. Parámetros por defecto salvo `-outfmt 5`.
- **Resultado.** *Neisseria meningitidis* (56/56 bases idénticas, e-value 4.7e-23). Online y local dan los mismos hits.
- **Cola del NCBI.** Al hacer la práctica, el NCBI estimaba unas 5 horas de espera (`RTOE`) para cualquier búsqueda online; el local tardó 0.5 s.

### Ejercicio 2

- **Programa.** `blastx`: no se conoce la cadena ni el marco de lectura, así que se traduce la query en los 6 marcos y se compara con proteínas (SwissProt).
- **Resultado.** Taq polimerasa (P19821), marco +1, 23/23 aminoácidos idénticos. La cobertura del subject (2.8 %) indica que la query es solo un fragmento de la proteína.

### Ejercicio 3

- **Proteínas.** Hemoglobina alfa (P69905), mioglobina (P02144) y albúmina (P02768), descargadas de UniProt.
- **Una sola ejecución.** Las tres van en un multi-FASTA y se lanza `tblastn` una vez contra el genoma GRCh38.p14 (`-evalue 1e-5`, `-max_target_seqs 5`). Tarda unos 30 segundos.
- **Varios HSP por hit.** El genoma tiene intrones, así que cada exón sale como un HSP. La cobertura total se calcula con la unión de las posiciones de la proteína cubiertas por algún HSP.

### Ejercicio 4

- **Online.** `nr` ocupa cientos de GB, así que no se descarga. Se usa `hitlist_size=10` para obtener los 10 mejores hits.
- **Resultado.** Los 10 hits son hemoglobina alfa humana (o sintética) salvo uno de gorila, todos con 99-100 % de identidad. `nr` es redundante y las entradas humanas ocupan el top 10, así que no salen otros vertebrados.

## Licencia

Consulta el fichero [LICENSE](LICENSE).
