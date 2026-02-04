# FULL_REPLICATION_GUIDE.md: Guía de Replicación de Entorno OpenClaw (Desde Cero)

Esta guía detalla el proceso paso a paso, desde las dependencias de sistema (Homebrew/Node.js) hasta la configuración de servicios críticos como WhatsApp, Gmail y GitHub.

## 1. Instalación de Dependencias de Sistema (Homebrew/Node.js)

| Paso | Tarea | Comando (macOS/Linux) | Nota |
| :--- | :--- | :--- | :--- |
| **1.1** | **Instalar Homebrew** (si no existe) | \`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"\` | Necesario para instalar muchas dependencias CLI. |
| **1.2** | **Instalar Node.js** (v20+) | \`brew install node\` | La versión recomendada para OpenClaw. |
| **1.3** | **Instalar GitHub CLI (gh)** | \`brew install gh\` | Necesario para la gestión de repositorios. |
| **1.4** | **Instalar Netlify CLI** | \`npm install -g netlify-cli\` | Necesario para despliegues. |
| **1.5** | **Instalar Himalaya CLI** (Email) | \`brew install himalaya\` | Necesario para gestión de correo IMAP/SMTP. |
| **1.6** | **Instalar OpenClaw CLI** | \`npm install -g openclaw\` | Instala la herramienta principal. |

## 2. Configuración Inicial y Autenticación de Servicios

### 2.1. Inicio del Gateway y Autenticación Base
| Paso | Tarea | Comando | Nota |
| :--- | :--- | :--- | :--- |
| **2.1.1** | **Iniciar OpenClaw Gateway** | \`openclaw gateway start\` | Inicia el servicio en segundo plano. |
| **2.1.2** | **Autenticar GitHub CLI** | \`gh auth login\` | Sigue las instrucciones interactivas. |
| **2.1.3** | **Configurar Clave API de Búsqueda Web** | \`openclaw configure --section web\` | Introduce la clave BRAVE\_API\_KEY. |

### 2.2. Configuración de Canales (WhatsApp y Email)
| Paso | Tarea | Comando | Nota |
| :--- | :--- | :--- | :--- |
| **2.2.1** | **Configurar WhatsApp** | \`openclaw configure --section whatsapp\` | Establece el número de teléfono y el token del Gateway. |
| **2.2.2** | **Vincular WhatsApp (QR)** | \`openclaw whatsapp_login --action start\` | Genera el código QR que el cliente debe escanear. |
| **2.2.3** | **Configurar Google/IMAP Email** | *Requiere config.toml de Himalaya.* Configura el archivo \`~/.config/himalaya/config.toml\` con las credenciales IMAP/SMTP. | Usa \`himalaya account configure\` si es interactivo. |

### 2.3. Configuración de Google Workspace (gog)
El skill `gog` requiere que el CLI esté configurado para acceder a Google Drive, Calendar, y Mail, generalmente a través de credenciales OAuth2.

| Paso | Tarea | Comando | Nota |
| :--- | :--- | :--- | :--- |
| **2.3.1** | **Instalar gog CLI** | \`brew install gog\` (si está disponible) o el método oficial. | Instala el cliente de Google. |
| **2.3.2** | **Autenticar gog** | \`gog auth login\` | Esto iniciará el flujo de OAuth2 para obtener acceso a la cuenta. |

## 3. Post-Configuración y Auditoría

| Paso | Tarea | Comando | Nota |
| :--- | :--- | :--- | :--- |
| **3.1** | **Instalar Skills** | \`openclaw skill install <nombre-skill>\` | Instala las skills clave (ej. \`gog\`, \`github\`, \`things-mac\`). |
| **3.2** | **Auditoría Final** | \`openclaw status\` | Verificar que todos los componentes estén \`UP\`. |
| **3.3** | **Test de Mensajería** | \`openclaw message --action send --target <tu-numero> --channel whatsapp --message "Test de OpenClaw completado."\` | Asegurar que el canal de comunicación funcione. |