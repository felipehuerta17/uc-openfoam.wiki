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
*
Seguir las siguientes [instrucciones de la página OpenMPI](https://www.open-mpi.org/faq/?category=building)