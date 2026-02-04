# COMMAND_SUMMARY.md: Resumen de Comandos E2E

Esta tabla contiene los comandos necesarios para instalar, configurar y auditar OpenClaw de forma segura, listos para copiar y pegar.

| Fase | Tarea | Comando (Copiar y Pegar) | Nota |
| :--- | :--- | :--- | :--- |
| **Instalación** | Instalar CLI (asumiendo Node.js) | \`npm install -g openclaw\` | |
| **1. Config** | Configurar clave API de Búsqueda Web | \`openclaw configure --section web\` | Introduce la clave BRAVE\_API\_KEY. |
| **2. Repo** | Inicializar Git en el nuevo proyecto | \`cd <directorio-proyecto> && git init -b main && git add . && git commit -m "Initial commit"\` | Reemplazar \`<directorio-proyecto>\`. |
| **2. Repo** | Crear y subir repositorio a GitHub | \`gh auth login && gh repo create <owner>/<repo-name> --public --source . --remote=origin && git push -u origin main\` | Requiere autenticación \`gh\`. |
| **3. Deploy** | Despliegue único a Netlify (Manual) | \`netlify deploy --dir <directorio-proyecto> --prod\` | Para un despliegue sin CD/CI. |
| **4. Link** | Linkear repositorio al sitio Netlify | *Requiere Panel Web:* Configurar en **Build & deploy** → **Continuous Deployment** (Repo, Rama: \`main\`, Publish Dir: \`.\`) | El CLI no siempre puede cambiar el repo de forma remota. |
| **Auditoría** | Revisar estado general | \`openclaw status\` | |
| **Auditoría** | Listar tareas programadas (Cron) | \`openclaw cron list\` | |
| **Auditoría** | Leer tareas de Heartbeat | \`openclaw read HEARTBEAT.md\` | Útil para detectar bucles. |
| **Mantenimiento** | Actualizar OpenClaw Gateway | \`openclaw gateway update.run\` | Solo bajo petición explícita del cliente. |