

# gHyPart_TACO
Este es el repositorio de código fuente para el trabajo original "gHyPart: GPU-friendly End-to-End Hypergraph Partitioner" aceptado por ACM TACO.

# Benchmarks
El conjunto de benchmarks utilizado en nuestro trabajo está disponible en [zenodo](https://zenodo.org/records/14822691) y también se puede descargar desde [aquí](https://hkustgz-my.sharepoint.com/:u:/g/personal/zwu065_connect_hkust-gz_edu_cn/EUE2L_acRZdOsALyzbGZ018Bg-KzptQwsxrokg5ws9z3zA?e=CZ2CeA).

# Compilación de los trabajos base en CPU
`git clone --recurse-submodules https://github.com/zlwu92/gHyPart_TACO.git`

`cd cpu_works/BiPart/` y `cd cpu_works/Mt-KaHyPar-SDet/`

`mkdir build && cd build/`

`cmake .. -DCMAKE_BUILD_TYPE=RELEASE`

`make bipart-cpu -j` y `make MtKaHyPar -j`

# Compilación de gHyPart
Vaya al directorio raíz de gHyPart.

`mkdir build && cd build/ && cmake ..`

`make -j`

# Ejecutar experimentos
Vaya a la carpeta `scripts/` y use `python run-xxx.py` para ejecutar todos los experimentos.

# Generar figuras del artículo
Vaya a la carpeta `figure_plotting` y ejecute todos los scripts; podrá obtener las figuras generadas para el artículo.
