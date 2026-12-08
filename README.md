# Monitor de métricas en fila para Conky (Lua + Cairo)

Widget de escritorio minimalista para XFCE que muestra, en cuatro tarjetas con esquinas redondeadas colocadas una al lado de la otra, el estado de la **CPU**, la **GPU**, la **RAM** y la **NPU** de un portátil con AMD Ryzen AI, junto con el rendimiento del modelo de lenguaje local que se ejecuta en la NPU.

- **CPU**: uso total en anillo, temperatura, frecuencia, carga media y uso de cada hilo en una rejilla de 4×4.
- **GPU** (Radeon integrada): uso en anillo, temperatura, potencia, VRAM y gráfica de uso reciente.
- **RAM**: uso en anillo, memoria usada y total, swap y gráfica de uso reciente.
- **NPU** (XDNA): potencia actual, temperatura, pico de potencia de la sesión y gráfica de potencia. Incluye además la sección **Última respuesta**, con los **tokens por segundo** y el **tiempo hasta el primer token** de la última respuesta real del modelo en `aichat`.

Cada tarjeta tiene su propio color de acento (azul claro, lavanda, verde menta y ámbar).

---

## Archivos

| Archivo | Ubicación | Función |
|---|---|---|
| `monitor.conf` | `~/.config/conky/` | Configuración de Conky. Crea una ventana transparente del tamaño de la fila y carga el script Lua. No dibuja nada por sí misma. |
| `monitor.lua` | `~/.config/conky/` | Dibuja las tarjetas con Cairo, lee las métricas de CPU, GPU y RAM de `/proc` y `/sys` y muestra las métricas del modelo que guarda `npu-proxy`. |
| `sensores.sh` | `~/.config/conky/` | Lee la temperatura y la potencia de la NPU mediante `xrt-smi` y guarda la salida en caché unos segundos, porque `xrt-smi` es lento. `monitor.lua` lo llama solo para la NPU. |
| `npu-proxy` | `~/.local/bin/` | Intermediario entre `aichat` y `flm`. Reenvía las peticiones sin modificarlas y mide cada respuesta real del modelo. |
| `aichat-npu` | `~/.local/bin/` | Lanzador de `aichat`: pone las métricas a cero, arranca `npu-proxy` si no está en marcha y abre `aichat` con los mismos argumentos. |

Estructura final:

```
~/.config/conky/
├── monitor.conf
├── monitor.lua
└── sensores.sh
~/.local/bin/
├── npu-proxy
└── aichat-npu
~/.config/autostart/
├── conky-monitor.desktop     ← arranque automático de Conky
└── local_llm.desktop         ← arranque automático del servidor flm
~/.cache/npu_bench.txt        ← métricas del modelo (lo crean aichat-npu y npu-proxy)
```

---

## Herramientas que utiliza

| Herramienta | Para qué se usa |
|---|---|
| **Conky** (paquete `conky-all`) | Motor del widget: crea la ventana en el escritorio, ejecuta el script Lua una vez por segundo y aporta datos como el uso de CPU por hilo, la frecuencia y la carga. |
| **Lua** | Lenguaje del script de dibujo. Viene integrado en Conky; no hay que instalarlo aparte. |
| **Cairo** | Librería de dibujo vectorial integrada en `conky-all`. Permite las esquinas redondeadas, los anillos y las gráficas, que Conky no sabe dibujar con sus elementos básicos. |
| **`/proc` y `/sys`** | Interfaces del kernel de las que se leen las métricas: `/proc/meminfo` (RAM), `/proc/cpuinfo` (modelo e hilos), el driver `k10temp` (temperatura de la CPU) y el driver `amdgpu` (uso, temperatura, potencia y VRAM de la GPU). |
| **XRT de Xilinx / `xrt-smi`** | Herramienta de AMD/Xilinx para la NPU. Se usa `xrt-smi examine -r platform`, que solo informa de temperatura y potencia; por eso la tarjeta de la NPU no muestra porcentaje de uso. |
| **FastFlowLM (`flm serve`)** | Servidor que ejecuta el modelo de lenguaje en la NPU y ofrece una API compatible con OpenAI en el puerto 52625. |
| **aichat** | Cliente de chat en terminal desde el que se conversa con el modelo. |
| **Python 3** | Lenguaje de `npu-proxy` y `aichat-npu`. Solo usan la biblioteca estándar. |
| **tmux** | Divide la terminal en dos paneles: zsh a la izquierda y `aichat` a la derecha. |
| **Fuentes Inter y JetBrains Mono** | Tipografías del diseño. Son opcionales: sin ellas el widget funciona con la fuente por defecto. |
| **Compositor de XFCE (xfwm4)** | Necesario para que el fondo de la ventana sea transparente y solo se vean las tarjetas. |

---

## Cómo se miden las métricas del modelo

```
aichat  →  npu-proxy (127.0.0.1:52626)  →  flm serve (127.0.0.1:52625)
                    │
                    └──→ ~/.cache/npu_bench.txt  →  monitor.lua (Conky)
```

1. Al abrir una terminal, tmux lanza `aichat-npu` en el panel derecho. Este escribe `cero` en `~/.cache/npu_bench.txt`, arranca `npu-proxy` si hace falta y se convierte en `aichat` (no se abre ningún chat adicional).
2. Mientras no hables con el modelo, el monitor muestra **0 tok/s** y **0 ms**, con la indicación "sin actividad".
3. Cada vez que el modelo responde, `npu-proxy` mide la respuesta y actualiza el archivo. El monitor muestra entonces los valores y cuánto hace que se midieron ("ahora", "hace 5 min"…).

No se envía ninguna pregunta de prueba: solo se miden tus conversaciones reales.

- **Tiempo hasta el primer token**: desde que `aichat` envía la petición hasta que llega el primer fragmento de la respuesta. Incluye el procesamiento de todo el historial de la conversación, así que crece en sesiones largas.
- **Tokens por segundo**: velocidad de generación una vez que el modelo ha empezado a responder. Si `flm` no informa del número exacto de tokens, se cuenta cada fragmento recibido como un token y la cifra aparece marcada como "aprox.".

Formato de `~/.cache/npu_bench.txt` (una línea):

```
ok <marca_de_tiempo> <modelo> <ttft_ms> <tok_s> <tokens> <exacto>
cero <marca_de_tiempo> -
```

---

## Instalación

1. Instala Conky, tmux y las fuentes:

   ```bash
   sudo apt install conky-all tmux fonts-inter fonts-jetbrains-mono
   ```

2. Copia los archivos del monitor y da permiso de ejecución al script de sensores:

   ```bash
   mkdir -p ~/.config/conky
   cp monitor.conf monitor.lua sensores.sh ~/.config/conky/
   chmod +x ~/.config/conky/sensores.sh
   ```

3. Copia los scripts del modelo a `~/.local/bin` y dales permiso de ejecución:

   ```bash
   mkdir -p ~/.local/bin
   cp npu-proxy aichat-npu ~/.local/bin/
   chmod +x ~/.local/bin/npu-proxy ~/.local/bin/aichat-npu
   ```

   Comprueba que `~/.local/bin` está en el `PATH` (`which aichat-npu`). Si no lo está, añade al `~/.zshrc`, antes del bloque de tmux:

   ```zsh
   export PATH="$HOME/.local/bin:$PATH"
   ```

4. Pon la ruta **completa** del script Lua en `monitor.conf`. Algunas versiones de Conky no expanden `~` en `lua_load`, así que conviene usar la ruta absoluta (cambia `navas` por tu usuario):

   ```lua
   lua_load = '/home/navas/.config/conky/monitor.lua',
   ```

5. Haz que `aichat` se conecte a través de `npu-proxy`. En `~/.config/aichat/config.yaml`, el `api_base` del cliente de `flm` debe apuntar al puerto **52626**:

   ```yaml
   model: flm:gemma4-it:12b
   clients:
     - type: openai-compatible
       name: flm
       api_base: http://127.0.0.1:52626/v1
       api_key: none
       models:
         - name: gemma4-it:12b
   ```

   `flm serve` sigue en el puerto **52625**; no lo cambies, o chocaría con `npu-proxy`.

6. Abre `aichat` con `aichat-npu` en el bloque de tmux de `~/.zshrc` (admite los mismos argumentos que `aichat`, como `-s` para abrir una sesión guardada):

   ```zsh
   if [[ -o interactive && -z "$TMUX" && -z "$SIN_TMUX" ]] && command -v tmux > /dev/null; then
     exec tmux new-session \; split-window -h -l 40% "aichat-npu -s nombre; exec zsh" \; select-pane -L
   fi
   ```

   Después cierra todas las terminales y ejecuta `tmux kill-server` para que se aplique.

7. Comprueba que el compositor está activo en *Configuración → Ajustes del gestor de ventanas → Compositor*.

8. Lanza el monitor para probarlo:

   ```bash
   conky -c ~/.config/conky/monitor.conf &
   ```

---

## Arranque automático al iniciar sesión

Conky y el servidor del modelo necesitan la sesión gráfica, así que se arrancan al **iniciar sesión**, no al encender el equipo. `npu-proxy` no necesita arranque automático: lo lanza `aichat-npu` la primera vez que abres una terminal.

### Conky

**Opción A, desde la interfaz de XFCE**: *Configuración → Sesión e inicio → Inicio automático de aplicaciones → Añadir*, con estos valores:

- **Nombre**: `Conky monitor`
- **Comando**: `sh -c "sleep 3 && conky -c /home/navas/.config/conky/monitor.conf"`
- **Disparador**: al iniciar sesión

**Opción B, creando el archivo a mano**:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/conky-monitor.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Conky monitor
Exec=sh -c "sleep 3 && conky -c /home/navas/.config/conky/monitor.conf"
X-GNOME-Autostart-enabled=true
EOF
```

El `sleep 3` deja unos segundos para que arranquen el escritorio y el compositor. Si al iniciar sesión el widget aparece con fondo negro o no se ve, súbelo a 5 o más.

### Servidor del modelo (`flm serve`)

```bash
mkdir -p ~/.config/flm
cat > ~/.config/autostart/local_llm.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=local_llm
Exec=sh -c "flm serve gemma4-it:12b --ctx-len 65534 --port 52625 > ~/.config/flm/flm.log 2>&1"
X-GNOME-Autostart-enabled=true
EOF
```

La salida del servidor, incluidos los errores, queda en `~/.config/flm/flm.log`. Con un contexto grande, la carga del modelo en la NPU tarda un rato, y el puerto 52625 no se abre hasta que termina.

### Entorno de XRT

Lo que se lanza desde el inicio automático **no lee** `~/.zshrc` ni `~/.bashrc`. Para que `flm` y `xrt-smi` funcionen en la sesión gráfica, añade al final de `~/.profile`:

```sh
. /opt/xilinx/xrt/setup.sh > /dev/null
```

Los cambios en `~/.profile` se aplican al cerrar sesión y volver a entrar. Para comprobar que la sesión gráfica recibe el entorno:

```bash
tr '\0' '\n' < /proc/$(pgrep -x xfce4-panel)/environ | grep -i xilinx
```

Si no aparece nada, carga el `setup.sh` en el propio comando del servidor:

```ini
Exec=bash -c "source /opt/xilinx/xrt/setup.sh > /dev/null; exec flm serve gemma4-it:12b --ctx-len 65534 --port 52625 > ~/.config/flm/flm.log 2>&1"
```

---

## Personalización

**En `monitor.lua`** (sección *Ajustes*, al principio del archivo):

- `COLOR`: color de acento de cada tarjeta, en hexadecimal (`0x87d7ff`, etc.).
- `RADIO`: radio de las esquinas en píxeles; `0` para esquinas rectas.
- `RAM_ETIQUETA`: texto opcional arriba a la derecha de la tarjeta de RAM, por ejemplo `"LPDDR5X"`. El tipo de memoria no se puede leer sin permisos de administrador, por eso está vacío por defecto.
- `NPU_CADA`: segundos entre lecturas de la NPU (por defecto 5).
- `MUESTRAS`: número de puntos de cada gráfica.

**En `monitor.conf`**:

- `alignment`: posición en pantalla (`top_middle`, `bottom_middle`, `top_left`, `bottom_right`…).
- `gap_x` y `gap_y`: separación respecto a los bordes de la pantalla.

**Variables de entorno de `npu-proxy` y `aichat-npu`**:

- `NPU_PROXY_PORT`: puerto del intermediario (por defecto 52626).
- `NPU_FLM_HOST` y `NPU_FLM_PORT`: dirección del servidor `flm` (por defecto 127.0.0.1:52625).

Tras cualquier cambio en el monitor, reinicia Conky:

```bash
pkill conky; conky -c ~/.config/conky/monitor.conf &
```

---

## Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `conky_main execution failed: attempt to call a nil value` repetido | Conky no ha cargado `monitor.lua`. Revisa que `lua_load` tiene la ruta absoluta y que el archivo existe. Para ver el error real de carga: `conky -c ~/.config/conky/monitor.conf 2>&1 \| grep -v llua_do_call \| head -20`. |
| Rectángulo negro detrás de las tarjetas | El compositor está desactivado, o Conky arrancó antes que él. Actívalo o aumenta el `sleep` del arranque automático. |
| La tarjeta de la NPU muestra `–` | `xrt-smi` no responde o su salida tiene otro formato. Prueba `~/.config/conky/sensores.sh npu_power` y `xrt-smi examine -r platform`. Si el script da "Permiso denegado": `chmod +x ~/.config/conky/sensores.sh`. |
| Temperaturas de CPU o GPU con `–` | No se encuentran los drivers `k10temp` o `amdgpu`. Compruébalo con `cat /sys/class/hwmon/hwmon*/name`. |
| No aparece la sección "Última respuesta" en la tarjeta de la NPU | Conky usa una versión antigua de `monitor.lua` o no se ha reiniciado. `grep -c "ÚLTIMA RESPUESTA" ~/.config/conky/monitor.lua` debe devolver `1`; después reinicia Conky. |
| Las métricas del modelo se quedan en 0 tras hablar | Mira `cat ~/.cache/npu_bench.txt` después de una respuesta. Si dice `cero`, `aichat` no pasa por `npu-proxy`: revisa que `api_base` usa el puerto 52626. Si el archivo no existe, `aichat` no se abrió con `aichat-npu`. |
| `aichat` muestra un error 502 con "flm no responde en 127.0.0.1:52625" | `npu-proxy` funciona, pero `flm serve` no está en marcha o aún está cargando el modelo. Compruébalo con `ss -ltnp \| grep 52625` y revisa `~/.config/flm/flm.log`. |
| `aichat` no conecta y no hay error 502 | `npu-proxy` no está en marcha (por ejemplo, porque se abrió `aichat` directamente). Abre el chat con `aichat-npu` o arranca el intermediario con `npu-proxy &`. |
| Tiempo hasta el primer token muy alto | Es normal en sesiones largas (`-s`), porque el modelo procesa todo el historial antes de responder, y en la primera respuesta tras arrancar `flm`. |
| Tipografía distinta a la del diseño | Faltan las fuentes: `sudo apt install fonts-inter fonts-jetbrains-mono`. |
| Aparecen dos paneles superpuestos | Hay otra entrada de Conky en el inicio automático (por ejemplo, una configuración anterior). Desactívala o bórrala. |
| El panel da un pequeño salto cada pocos segundos | Es la consulta a `xrt-smi`, que bloquea brevemente. Puedes espaciarla subiendo `NPU_CADA`. |

---

## Notas

- Las métricas del modelo vuelven a cero cada vez que se abre una terminal, porque cada una lanza su propio `aichat` a través de `aichat-npu`. Muestran siempre la última respuesta, venga del panel que venga.
- Si cancelas una respuesta a medias con Ctrl+C, se registra lo que llegó a generarse.
- `npu-proxy` sigue en marcha después de cerrar `aichat`, para no dejar sin conexión a las demás terminales.
- El widget de chat del escritorio (`chat_npu.py`) se conecta directamente a `flm` y sus respuestas no se miden. Para medirlas, lánzalo con `NPU_CHAT_HOST=http://127.0.0.1:52626`.

---

## Entorno de referencia

- Ubuntu 26 con XFCE en sesión X11 (Conky no dibuja ventanas de escritorio en la sesión experimental de Wayland de XFCE).
- Portátil Lenovo con AMD Ryzen AI 7, GPU Radeon integrada y NPU XDNA con XRT de Xilinx instalado en `/opt/xilinx/xrt`.
- Modelo `gemma4-it:12b` servido con FastFlowLM y cliente `aichat`.
