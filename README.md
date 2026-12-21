# Practica IPC con Memoria Compartida POSIX (ITID452)
**Asignatura:** Sistemas operativos
**Docente:** Ing. José Naranjo
**Estudiante:** Luis Durango
**Fecha:** 21 de Diciembre del 2026

## Descripción
Implementación de dos programas independientes en C (`emisor.c` y `receptor.c`) que se comunican mediante memoria compartida POSIX en `/dev/shm/ipc_practica_clase`, utilizando `shm_open()`, `ftruncate()`, `mmap()`, `munmap()` y `shm_unlink()`. La sincronización se realiza mediante una bandera de estado (`int estado`) y `usleep()`, sin utilizar `fork()`, `mutex` ni semáforos.

## Estructura del repositorio
- `comun.h`: define el nombre del segmento (`NOMBRE_SHM`), el tamaño máximo del mensaje (`TAM_MSG = 256`) y la estructura `DatosCompartidos`.
- `emisor.c`: crea el segmento de memoria compartida, lee el mensaje desde teclado, espera la respuesta y elimina el segmento al finalizar.
- `receptor.c`: se conecta al segmento existente, lee el mensaje, aplica el procesamiento requerido y devuelve la respuesta.
- `README.md`: documentación de compilación, ejecución y reto implementado.


##Reto implementado
**Opcion A:** `receptor.c` invierte el texto recibido de atrás hacia adelante.
  - Ejemplo: `"hola linux"` → `"xunil aloh"`


## Compilacion
```bash
gcc -Wall -Wextra emisor.c -o emisor -lrt
gcc -Wall -Wextra receptor.c -o receptor -lrt
