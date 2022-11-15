# Instalación OpenFOAM en HPC de Ingeniería UC

## Acceso al HPC de la Escuela de Ingeniería UC

La Escuela de Ingeniería de la Pontificia Universidad Católica de Chile cuenta con un [centro de cómputo de alto rendimiento](https://deg.ing.uc.cl/informatica/cluster/) o HPC, por sus siglas en inglés. Este HPC puede ser utilizado por académicos y grupos de investigación de la Escuela.

**Acción**: Para obtener acceso, el académico responsable debe enviar un correo al 7500@ing.puc.cl solicitando la creación de una cuenta.

## Instalación software

El sistema operativo del HPC es linux. Desafortunadamente, un usuario normal no cuenta con permisos de administrador para poder utilizar el gestor de paquetes apt-get. Por lo tanto, la instalación de cada software requiere compilación desde el código de fuente. Los siguientes pasos se deben ejecutar en una consola conectada vía SSH al HPC:

### Pre-requisitos OpenFOAM

#### open-mpi:
* Descargar el archivo .tar.gz desde https://www.open-mpi.org/software/ompi/v4.1/, con un comando similar a
`wget https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.4.tar.gz`
* 
* Descomprimir el archivo descargado utilizando 
`tar -xvf https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.4.tar.gz`
* Seguir las siguientes [instrucciones de la página OpenMPI](https://www.open-mpi.org/faq/?category=building)
* Instrucciones y apoyo adicional se puede encontrar en la [página de la Universidad de Granada para compilar mpi](https://lsi2.ugr.es/jmantas/ppr/ayuda/datos/instalaciones/Instalacion_OpenMPI.pdf)

## cmake
* Descargar [cmake](https://cmake.org/download/)
* Leer las instrucciones en el README para compilar
* Notar que aquí se debe ejecutar /bootstrap --prefix="$HOME/local"

## boost
* Descargar código de fuente de [boost](https://boostorg.jfrog.io/artifactory/main/release/1.79.0/source/)
* 

## FFTW - Fast Fourier Transform Libraries
* No pude instalar estos paquetes y al final no fueron necesarios para los solvers que utilizo

## OpenFOAM