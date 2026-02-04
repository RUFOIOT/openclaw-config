# TROUBLESHOOTING.md: Comandos Especiales para Solución de Problemas (Bugs)

Esta tabla resume soluciones para problemas comunes encontrados en las implementaciones de OpenClaw.

| Problema / Bug | Causa Común | Comandos de Solución de Problemas |
| :--- | :--- | :--- |
| **Email o mensaje constante** | Tarea programada (Cron Job) o Heartbeat. | 1. \`openclaw cron list\` (Identificar ID del job) <br> 2. \`openclaw cron remove --jobId <job-id>\` (Eliminar job) <br> 3. \`openclaw read HEARTBEAT.md\` (Revisar si hay comandos \`message\` o \`gog\`) <br> 4. \`openclaw write HEARTBEAT.md --content "# HEARTBEAT.md\n# Keep this file empty to skip heartbeat API calls."\` (Limpiar HEARTBEAT.md) |
| **WhatsApp no conecta (QR caducado)** | Sesión de WhatsApp no vinculada o caducada. | 1. \`openclaw whatsapp_login --action start\` (Genera nuevo QR) <br> 2. Escanear el QR con la app de WhatsApp. |
| **Browser/Canvas no funciona** | El servicio de Browser está caído o mal configurado. | 1. \`openclaw browser --action status\` (Ver estado) <br> 2. \`openclaw browser --action start\` (Intentar reiniciarlo) |
| **Rendimiento bajo / Uso alto de tokens** | Tareas de Reasoning o modelos muy grandes. | 1. \`openclaw session_status\` (Ver consumo/modelo) <br> 2. \`openclaw session_status --model default\` (Resetear override de modelo) |
| **"Command exited with code 1"** | Comando no encontrado, ruta incorrecta, o variable de entorno faltante. | 1. \`which <comando>\` (Ej. \`which gh\`) <br> 2. \`echo $PATH\` (Revisar PATH) |