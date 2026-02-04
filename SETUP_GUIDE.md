# SETUP_GUIDE.md: Guía de Configuración E2E de OpenClaw (Seguro y Óptimo)

Esta guía cubre la instalación, configuración inicial, medidas de seguridad y optimización de OpenClaw.

## FASE 1: Instalación y Primer Inicio

### 1.1. Instalación de Requisitos y OpenClaw
1.  **Instalar Node.js:** Asegurarse de tener una versión reciente (v20+ recomendado).
2.  **Instalar OpenClaw:** Usar npm (o el método oficial para el OS del cliente).
    \`\`\`bash
    npm install -g openclaw
    \`\`\`

### 1.2. Inicio Inicial y Verificación
1.  **Ejecutar el Gateway:**
    \`\`\`bash
    openclaw gateway start
    \`\`\`
2.  **Verificar Estado:** Abrir una nueva terminal y confirmar que el servicio está corriendo y los permisos son correctos.
    \`\`\`bash
    openclaw status
    \`\`\`
3.  **Primer Interfaz:** Iniciar sesión en la interfaz web (generalmente `http://localhost:1984`).

## FASE 2: Configuración de Seguridad y Acceso

### 2.1. Gestión de Tokens y Acceso
1.  **Configurar `gateway.token`:** Establecer un token largo y seguro en el archivo de configuración (`~/.openclaw/config.yaml`). Este es crucial para la seguridad del API.
2.  **Configurar `gateway.allowedOrigins`:** Restringir las URLs desde donde se permite el acceso al Gateway (por defecto, solo localhost).

### 2.2. Autenticación de Herramientas (APIs)
Asegurar que las herramientas externas (`web_search`, `browser`, `tts`, etc.) utilicen claves API seguras, idealmente a través de variables de entorno o la configuración de OpenClaw.

1.  **Brave Search (web\_search):**
    \`\`\`bash
    openclaw configure --section web
    # Aquí se configura BRAVE_API_KEY
    \`\`\`
2.  **Modelos LLM:** Configurar claves para modelos externos si se usan (ej. Gemini, OpenAI, etc.).

## FASE 3: Configuración de Agentes y Memoria

### 3.1. Memoria Segura
1.  **Revisar `AGENTS.md`:** Asegurarse de que las reglas de memoria (`MEMORY.md` solo en Main Session, etc.) estén claras.
2.  **Configurar `memorySearch.extraPaths`:** Si se necesitan búsquedas en directorios fuera del workspace.

### 3.2. Canales de Comunicación (`plugins`)
1.  **Configurar WhatsApp/Telegram/Discord:**
    \`\`\`bash
    openclaw configure --section whatsapp
    # (o --section telegram, --section discord, etc.)
    \`\`\`
2.  **Vincular WhatsApp:** Usar el comando `whatsapp_login` para generar el QR si se usa ese canal.
    \`\`\`bash
    openclaw whatsapp_login --action start
    \`\`\`

### 3.3. Configuración de Roles y Persona
1.  Crear y/o actualizar `SOUL.md`, `IDENTITY.md`, y `USER.md` para definir la personalidad y el contexto del asistente.
2.  Asegurarse de que `USER.md` contenga la información de contacto correcta del cliente (números de teléfono, etc.).

## FASE 4: Mantenimiento y Auditoría Periódica

### 4.1. Auditoría de Seguridad (Checklist)
| Comando | Propósito | Frecuencia |
| :--- | :--- | :--- |
| `openclaw status` | **Estado del sistema y uso del modelo.** | Diario |
| `openclaw config.get` | **Revisar toda la configuración del Gateway.** | Mensual / Post-cambio |
| `openclaw cron list` | **Detectar tareas automatizadas no deseadas.** | Semanal |
| `openclaw sessions_list` | **Monitorear actividad de sub-agentes.** | Semanal |
| `openclaw nodes status` | **Verificar salud de dispositivos conectados.** | Semanal |

### 4.2. Mantenimiento y Actualizaciones
1.  **Actualizar Gateway y CLI:** Se permite solo cuando el cliente lo pide explícitamente.
    \`\`\`bash
    openclaw gateway update.run
    \`\`\`
2.  **Gestión de Skills:** Instalar y verificar skills necesarias.
    \`\`\`bash
    openclaw skill install <skill-name>
    \`\`\`

### 4.3. **Prevención de Emails No Deseados (Tu Problema Actual)**
Si el agente envía correos/mensajes no deseados, la causa es una tarea automatizada.

1.  **Listar Tareas Programadas:**
    \`\`\`bash
    openclaw cron list
    \`\`\`
2.  **Eliminar Tarea Ofensiva:** Si encuentras un job que envía emails (Payload: `message` o `systemEvent` con texto de correo), elimínalo usando su ID:
    \`\`\`bash
    openclaw cron remove --jobId <id-del-job-ofensivo>
    \`\`\`
3.  **Revisar Heartbeat:** Si no es un cron job, revisar `HEARTBEAT.md` y eliminar o comentar cualquier comando que invoque a `gog` o `message` para enviar correos.
    \`\`\`bash
    openclaw read HEARTBEAT.md
    # Luego editar con openclaw write o openclaw edit
    \`\`\`