
https://github.com/user-attachments/assets/df2e0f1f-e72b-4f2f-b58f-5bcaeea4d392

# Triiger MIDI 🎛️⚡

**Triiger MIDI** es una aplicación web (Single Page Application) que transforma un micrófono de contacto (piezo) o cualquier entrada de audio en un **trigger MIDI súper expresivo y sin latencia**. 

Nació de la necesidad de crear un controlador MIDI casero (DIY) para un teclado Maia utilizando hardware súper barato y tecnologías web, eliminando los bloqueos y la rigidez de los triggers tradicionales.

## 🚀 Características Principales

* **Cero bloqueos (Zero-Latency feel):** Responde al instante, como un instrumento real. Sin tiempos de espera ni cooldowns que arruinen la musicalidad.
* **Velocidad Dinámica:** La fuerza con la que golpeas o frotas el piezo define el volumen (velocity) de la nota MIDI.
* **Modo Sostener (Sustain):** Ideal para pads, sintetizadores u órganos. La nota se mantiene sonando mientras dure la vibración y se apaga al instante al dejar de tocar.
* **Modo Repetir (Retrigger):** Ideal para baterías, redobles o arpegios. Mientras mantengas la vibración, dispara notas rápidamente.
* **Calibración Automática:** Ajusta el umbral (threshold) automáticamente detectando tu fuerza de toque mínima.
* **100% en el Navegador:** No requiere instalar VSTs, drivers ni software adicional.

## 🛠️ Tecnologías Utilizadas

* **HTML5 / CSS3 / Vanilla JavaScript**
* **Web Audio API:** Para capturar la señal del micrófono, aplicar filtros (paso-alto) y analizar la amplitud máxima (Pico) de la forma de onda en tiempo real.
* **Web MIDI API:** Para enviar los mensajes `Note On` y `Note Off` directamente a tu DAW o sintetizador hardware.

## 📋 Requisitos

* Navegador basado en Chromium (**Google Chrome** o **Microsoft Edge**). *Firefox y Safari aún tienen soporte limitado para Web MIDI.*
* Un micrófono de contacto (piezo) conectado a la entrada de audio (idealmente con un preamplificador o buffer).
* Una salida MIDI. Puede ser un sintetizador hardware, o un puerto virtual (como **loopMIDI** en Windows o **IAC Driver** en macOS) para rutear el audio a tu DAW (Ableton, FL Studio, Reaper, etc.).

## 🚦 Cómo usarlo

1. Descargá el archivo `index.html` de este repositorio.
2. Abrelo en Google Chrome o Edge.
3. Hacé clic en **"▶ Activar Micrófono y MIDI"** y aceptá los permisos de seguridad.
4. Seleccioná tu salida MIDI en el menú desplegable (ej. loopMIDI Port).
5. **Calibrar:** Hacé clic en "Calibrar" y frotá el piezo con la intensidad *más suave* que quieras detectar durante 1.5 segundos.
6. ¡Empezá a tocar!
   * Usá el **Modo Sostener** para notas largas.
   * Usá el **Modo Repetir** para hacer ritmos.
   * Hacé clic en "Probar salida MIDI" si no escuchás nada, para verificar que tu DAW esté recibiendo la señal.

## ⚠️ Solución de Problemas

* **No se mueve la barra verde:** Subí la ganancia en la app o el volumen de entrada de tu micrófono en el sistema operativo. Un piezo crudo genera muy poca señal; a veces se necesita un preamp.
* **No suena nada en el DAW:** Asegurate de que el puerto MIDI seleccionado en la web app sea el mismo que esté escuchando la pista de tu DAW.
* **Modo Repetir muy lento/rápido:** Podés ajustar la velocidad modificando la constante `RETRIGGER_INTERVAL_MS` en el código JS.
* 





https://github.com/user-attachments/assets/ef8033d5-5ac0-4567-810f-a5a4eb9d3f1e






## 🤝 Contribuciones

Las ideas y mejoras son bienvenidas. Si querés agregar soporte para más canales MIDI, control changes (CC) o mejorar la interfaz, sentite libre de hacer un Fork y enviar un Pull Request.

---
Hecho con 🎶 y ☕ por [Tu Nombre/Usuario de GitHub].
