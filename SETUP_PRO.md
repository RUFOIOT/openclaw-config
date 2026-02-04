# SETUP_PRO.md: Guía de Implementación Frictionless PRO (Estándar de Oro)

Esta guía consolida la instalación, configuración y auditoría en un proceso lineal, diseñado para evitar bugs comunes (como los bucles de email) y garantizar el más alto estándar de seguridad y operatividad.

## FASE 1: Cimientos (Prerequisites y Base)

| Paso | Acción | Comando | Verificación/Nota PRO |
| :--- | :--- | :--- | :--- |
| **1.1** | **Instalar Homebrew** (si no existe) | \`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"\` | Homebrew es el gestor de paquetes de macOS. |
| **1.2** | **Instalar Node.js** (v20+) | \`brew install node\` | Mantiene el entorno de ejecución actualizado. |
| **1.3** | **Instalar Dependencias de CLI** | \`brew install gh netlify-cli himalaya\` | Instala GitHub, Netlify y el cliente de Email. |
| **1.4** | **Instalar OpenClaw** | \`npm install -g openclaw\` | Instala la herramienta principal. |

## FASE 2: Servicios y Seguridad (Authentication)

| Paso | Acción | Comando | Verificación/Nota PRO |
| :--- | :--- | :--- | :--- |
| **2.1** | **Iniciar Gateway** | \`openclaw gateway start\` | Inicia el servicio central de OpenClaw. |
| **2.2** | **Configurar Token de Seguridad** | *Editar config.yaml* o usar \`openclaw config.patch\` | Asegurar \`gateway.token\` largo y complejo. |
| **2.3** | **Autenticar GitHub** | \`gh auth login\` | Concede acceso a la gestión de repositorios. |
| **2.4** | **Configurar Búsqueda Web** | \`openclaw configure --section web\` | Introduce la clave BRAVE\_API\_KEY para \`web\_search\`. |

## FASE 3: Comunicación y Conectividad (Skills)

| Paso | Acción | Comando | Verificación/Nota PRO |
| :--- | :--- | :--- | :--- |
| **3.1** | **Instalar Skills Críticas** | \`openclaw skill install gog himalaya whatsapp\` | Asegura que los comandos de Google y Email/WA estén disponibles. |
| **3.2** | **Configurar WhatsApp** | \`openclaw configure --section whatsapp\` | Introduce el número del cliente. |
| **3.3** | **Vincular WhatsApp (QR)** | \`openclaw whatsapp\_login --action start\` | **ACCIÓN MANUAL:** El cliente escanea el código. |
| **3.4** | **Configurar Google/Email** | *Configurar \`~/.config/himalaya/config.toml\`* | Para IMAP/SMTP. Usar \`gog auth login\` para Google Workspace. |

## FASE 4: Prevención de Fricción (Bug-Proofing)

Este es el paso más crítico para evitar el bug de los emails no deseados.

| Paso | Acción | Comando | Verificación/Nota PRO |
| :--- | :--- | :--- | :--- |
| **4.1** | **Eliminar HEARTBEAT.md** | \`rm -f HEARTBEAT.md\` | Eliminar el archivo por defecto para evitar bucles de comandos. |
| **4.2** | **Crear HEARTBEAT.md Seguro** | \`openclaw write HEARTBEAT.md --content "# HEARTBEAT.md\n# Keep this file empty (or with only comments) to skip heartbeat API calls."\` | Crea un archivo seguro y vacío. |
| **4.3** | **Auditar CRON** | \`openclaw cron list\` | Asegurar que no hay tareas programadas heredadas. |
| **4.4** | **Desactivar Auto-Completar** | *Configuración de OpenClaw:* Establecer \`model.autoCompleteEnabled: false\` si es necesario. | Previene respuestas automáticas excesivas. |

## FASE 5: Entrega y Auditoría Final

| Paso | Acción | Comando | Verificación/Nota PRO |
| :--- | :--- | :--- | :--- |
| **5.1** | **Revisar Estado General** | \`openclaw status\` | Confirma que el \`Gateway\` y el \`LLM\` están \`UP\`. |
| **5.2** | **Test de Mensajería** | \`openclaw message --action send --target <cliente> --channel whatsapp --message "OpenClaw PRO ready."\` | Prueba de comunicación E2E. |
| **5.3** | **Instalar Repositorio Guía** | \`git clone https://github.com/RUFOIOT/openclaw-config.git\` | Deja la guía en el workspace del cliente. |
| **5.4** | **Commit de Archivos del Agente** | \`git add AGENTS.md USER.md SOUL.md && git commit -m "docs: Initial agent config"\` | Versionar la personalidad y el contexto inicial. |