# JEJAJO Player — Media Controls for OBS

Panel acoplable (*Custom Browser Dock*) modular, accesible y multilingüe para controlar fuentes de **audio o vídeo** (`Fuente multimedia` / FFmpeg y `Fuente de vídeo VLC`) directamente dentro de **OBS Studio 28–33+**, sin instalar DLLs ni dependencias externas.

## Novedades v2.0

- **12 idiomas** con detección automática y soporte **RTL** para árabe y hebreo (`ES`, `EN`, `FR`, `IT`, `DE`, `CA`, `ZH`, `JA`, `RU`, `HI`, `AR`, `HE`).
- **5 skins (temas visuales):** *OBS Slate*, *Midnight Neon*, *Studio Amber*, *Daylight Clean* y *High Contrast (A11y)*.
- **Panel modular tipo Photoshop:** cada sección se puede **contraer/expandir (`−` / `+`)** y **reordenar (`↑` / `↓`)** con persistencia automática.
- **Disposición inteligente:** `Automática` (cambia a **Horizontal** cuando el panel es ancho y bajo), `Vertical` u `Horizontal`.
- **Accesibilidad real (WCAG 2.2 AA / AAA en Alto Contraste):** escala `100%–150%`, botones grandes (`≥ 44×44 px`), reducción de animaciones, estado con forma + color + texto, navegación por teclado y región `aria-live` para lectores de pantalla.
- **Nuevos controles:** **Audio (Silenciar / Volumen)**, **Bucle (Loop)**, **Live Lock 🔒** (bloquea *Detener* y *Reiniciar* en directo) y **Marcadores (*Cue Points*)** por fuente.
- **Ralentizador y acelerador exacto:** `÷1.25` (`0.80×`), `÷1.50` (`0.67×`), `÷1.75` (`0.57×`), `÷2.00` (`0.50×`), `Normal (1×)`, `1.25×`, `1.50×`, `1.75×`, `2.00×` y deslizador fino `10%–200%` con opción para **conservar la posición**.
- **Capturas de pantalla (PNG / JPG)** de la fuente o de la escena actual con vista previa en miniatura.
- **Exportar / Importar configuración (JSON)** sin incluir tu contraseña.
- **Manual interactivo multilingüe (`manual.html`)** que lee el mismo diccionario `i18n.js` e incluye botón **Imprimir / Guardar PDF**, además de los PDFs listos en Español e Inglés.

## Instalación rápida (3 pasos)

1. **Activa `obs-websocket` en OBS:** ve a *Herramientas → Ajustes del servidor WebSocket*, marca **Habilitar servidor WebSocket**, revisa el puerto (`4455` por defecto) y copia la contraseña si dejas la autenticación activa.
2. **Registra el panel en OBS:** ve a *Paneles → Paneles de navegador personalizados…*.
   - **Nombre:** `JEJAJO Player`
   - **URL:** ruta `file:///` hacia tu archivo `index.html` (usa `/` y `%20` para espacios), por ejemplo:
     ```text
     file:///C:/Users/TuUsuario/Documents/JEJAJO-Player/index.html
     ```
   - Pulsa **Aplicar** y **Cerrar**.
3. **Conecta:** abre *Paneles → JEJAJO Player*, pulsa **Ajustes (⚙)** arriba a la derecha, ingresa puerto/contraseña y pulsa **Guardar y conectar**.

## Atajos de teclado (con el panel enfocado)

- `Espacio`: Play / Pausa (o reiniciar si finalizó)
- `←` / `→`: Retroceder / Adelantar el salto seleccionado (`5s`–`60s`)
- `↑` / `↓` o `+` / `-`: Subir / Bajar por la escala de velocidad (`Shift` para `±5%`)
- `0`: Restablecer velocidad a `1.00× (100%)`
- `R`: Reiniciar (si el candado *Live Lock* está desactivado)
- `S`: Hacer screenshot
- `M`: Silenciar / Activar audio

## Archivos incluidos

- `index.html` — Panel principal de JEJAJO Player.
- `i18n.js` — Diccionario compartido con los 12 idiomas.
- `manual.html` — Manual interactivo multilingüe (imprimible a PDF en cualquiera de los 12 idiomas).
- `Manual_JEJAJO_Player_ES.pdf` / `Manual_JEJAJO_Player_EN.pdf` — Manuales PDF listos para lectura offline.
- `JEJAJO-Player.zip` — Paquete completo descargable.
- `LICENSE` — Licencia MIT.

## Nota sobre traducciones

Las traducciones fuera de Español e Inglés fueron asistidas por IA. Si eres hablante nativo y detectas una expresión mejorable, abre un **Issue** o **Pull Request** en el repositorio.

## Licencia y créditos

Distribuido bajo la **Licencia MIT**. Consulta [LICENSE](LICENSE).

- **Autor:** [benazuaje](https://github.com/benazuaje/controlmultimedia) (`Copyright (c) 2026 benazuaje`)
- **Asistencia de IA:** Antigravity (Google DeepMind)
