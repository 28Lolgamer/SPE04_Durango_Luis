# Practica IPC con Memoria Compartida POSIX (ITID452)

Comunicacion entre dos procesos en C (`emisor` y `receptor`) usando `shm_open`, `mmap` y bandera de estado en `/ipc_practica_clase`.

## Modificacion realizada (Seccion 7)
- Opcion A: invertir el texto recibido en `receptor.c` (`"hola linux"` -> `"xunil aloh"`).

## Compilacion
```bash
gcc -Wall -Wextra emisor.c -o emisor -lrt
gcc -Wall -Wextra receptor.c -o receptor -lrt
