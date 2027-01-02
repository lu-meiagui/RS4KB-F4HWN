# AGENTS.md - Guía para IA en UV-Fabric

UV-Fabric es un programa de escritorio en C con GTK3 (Linux primero) para crear apps overlay (`.app`) para las radios Quansheng UV-K5 y UV-K1 con firmware F4HWN. Una app se programa con bloques (`blocks.txt`, que genera `app.c`) o con C puro (`app.c`, compilado con `arm-none-eabi-gcc`).

## 1. Comandos (desde la raíz del repositorio)

- `make`: compila UV-Fabric.
- `make test`: corre las pruebas. No necesitan la radio.
- `./uv-fabric --build CARPETA`: compila un proyecto sin abrir la ventana.
- `./uv-fabric --sdk`: baja los SDK de los niveles 1 a 5 a `sdk/`.
- `./uv-fabric --radio-scan /dev/ttyUSB0`: muestra las ranuras de la radio.
- `./uv-fabric --radio-install /dev/ttyUSB0 APP.app [--slot N] [--force] [--verify]`: instala una app en la radio.

## 2. Reglas del firmware

- La pantalla es de 128 x 64 y monocromática.
- No hay libc estándar: no uses `printf`, `malloc` ni `sprintf`. Usa las funciones de `sdk/nivelN/app_api.h` o los bloques.
- No uses `/` ni `%` en C. El nivel 1 no trae esas rutinas; el nivel 2 sí trae `uidivmod` en `app_api.h`. Los bloques ya lo resuelven solos.
- El punto de entrada es `void app_main(const app_api_t *api)`.
- Compilar genera dos archivos: `NOMBRE.app` (firmware 6.0.0 a 7.0.0 y simulador uvk1-app-bench) y `NOMBRE_8.app` (firmware 8.0.0).
- El nivel mínimo lo calcula el programa al compilar, según los bloques que uses. El selector de nivel de la barra superior elige el nivel de destino.

## 3. Bloques (`blocks.txt`)

Ejemplo válido. La sintaxis de cada evento está en `ejemplos/`: copia de ahí si dudas.

```
var contador 0
pantalla inicio
evento al_dibujar en inicio
accion limpiar
accion texto 10 20 "Pulsos: %d", contador
accion barra 10 40 100 8 contador 20
evento al_tecla UP en inicio
accion si contador < 20
accion suma contador 1
accion tono 880 50
accion fin
```

Acciones (`accion NOMBRE ...`):

- **Pantalla:** `limpiar`; `texto X Y "formato", var` (formatos `%d`, `%u`, `%%`; el formato tiene hasta 120 caracteres); `linea X1 Y1 X2 Y2`; `rect X1 Y1 X2 Y2`; `marco X1 Y1 X2 Y2` (cuadro sin relleno, solo el borde); `barra X Y ANCHO ALTO valor maximo`; `bateria` (dibuja la batería en la barra de estado, filas Y -8 a -1; va después de `limpiar`. Sin él, esas filas son de la app y un texto ahí va con Y de -8 a -5).
- **Sonido:** `tono HZ MS`; `morse "texto"`.
- **Variables:** `pon var valor`; `suma var valor`.
- **Control:** `si condicion`, `sino_si condicion`, `sino`, `mientras condicion`, `repetir N`, `romper`, `esperar MS`, `fin`. Cada bloque de control se cierra con `fin`.
- **Teclas y pantallas:** `si_tecla TECLA`, `si_no_tecla TECLA`, `si_pantalla NOMBRE`, `ir_pantalla NOMBRE`, `volver`, `salir`.
- **Radio:** `senal var` (dBm, nivel 1); `frecuencia var` (kHz, nivel 2); `led 1|0` (nivel 1); `tiempo var` (ms, nivel 2); `aleatorio var limite` (nivel 2); `si_pasaron MS` (nivel 2); `espera_tecla var`; `pedir_numero var minimo maximo`; `mensaje "texto", MS`; `menu_lista var "Título" "A|B|C"`; `rand var limite` (nivel 2); `seed N`; `seed_radio` (nivel 2).
- **Otros:** `comentario "texto"` (es una nota; no genera código); `api:NOMBRE argumentos` (llama una función de `app_api.h`; revisa sus argumentos allí).

Teclas válidas: `0` a `9`, `MENU`, `UP`, `DOWN`, `STAR`, `F`, `PTT`, `SIDE1`, `SIDE2`. `EXIT` está reservada para salir de la app.

Un bloque desactivado lleva la palabra `apagado` delante y no entra al código.

## 4. Piezas reutilizables

En `piezas/<id>/` hay código ya hecho, por ejemplo `multitap` y `cw_tx`. Antes de escribir lógica compleja desde cero, revisa si ya existe una pieza. En la app se insertan desde **Insertar**. En modo código, tras **Bloques > Pasar a código**, se usan con `#include "<id>.h"`.

## 5. Reglas para la IA

1. Antes de escribir una app, lee `ejemplos/` y, si hace falta, `piezas/`.
2. No cambies `sdk/` ni los archivos del programa. Trabaja en la carpeta de la app.
3. No inventes funciones de la API. Revisa `sdk/nivelN/app_api.h` con el nivel que vayas a usar.
4. Compila con `./uv-fabric --build CARPETA` y corrige los avisos antes de dar la app por lista.
5. Usa el nivel más bajo que sirva para lo que pides.
6. Dile al usuario qué archivo cambiar y cómo probarlo. No supongas que tiene la radio conectada.
7. Al escribir código nuevo, sigue la sección 7 (portabilidad a Windows).

## 6. Licencia

Apache 2.0 (archivo `LICENSE`). Las apps que crea el usuario son de él. Los archivos generados llevan la línea «Creado con UV-Fabric con amor <3».

## 7. Portabilidad (Windows, más adelante)

- Destino: Windows con MSYS2 UCRT64, con la misma interfaz y las mismas funciones que en Linux. No se reescribe la interfaz para Windows.
- Código nuevo: evitar lo que solo existe en POSIX: `unistd.h`, `sys/wait.h`, `fork`, `termios` y rutas con `/` escritas a mano.
- Usar GLib para rutas, carpetas y procesos: `g_build_filename`, `g_get_user_config_dir`, `g_spawn_sync`, `g_mkdir_with_parents` y `g_file_get_contents`.
- Lo que depende del sistema (el puerto serie de `radio.c` con termios, y el simulador: `sim_webkit.c` (WebKit2GTK en Linux) y `sim.c` (en el navegador con un servidor temporal de python3, para Windows; después WebView2)) va detrás de una interfaz clara y de bloques `#ifdef _WIN32`. Así después se puede integrar Win32 COM o WebView2 sin tocar el resto.
- Pendiente de esa migración: `radio.c` (termios y `unistd.h`), `uvf.c` (incluye `unistd.h`) y el puerto por defecto `/dev/ttyACM0` en `ui.c`. Esto todavía no se cambia.
