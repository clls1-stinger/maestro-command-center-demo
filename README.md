# Master

**Your CLI agents, on your phone.** Run Claude Code, Codex and OpenCode on your own PC or server. Open the same project terminal from your phone to review a diff, ask for a test or give the agent its next task.

[Try the terminal](https://master.emky.com.mx/#prueba) · [English](#english) · [Español](#español)

![Three simulated terminal sessions showing Claude Code fixing a health check, Codex handling a blank CSV row and OpenCode limiting retries](cli-agents.gif)

## English

### Give an agent a task

Open the demo, pick a tab and press **Enter** to send its example. You can also type your own request. Each tab keeps its own conversation while you switch projects.

| Agent | Try asking | What to watch for |
| --- | --- | --- |
| Claude Code | “Fix the failing health check” | The route changes from HTTP 204 to 200 and the focused test passes. |
| Codex | “Skip blank rows in the CSV import” | A blank-line guard appears in the importer. |
| OpenCode | “Cap retries at three attempts” | The queue gets a stop condition and the retry test passes. |

Try two requests in the same tab. Send `Create note.txt with Hello`, then `cat note.txt` to read back what the agent wrote. These are scripted sessions with fictional files. The preview runs entirely in your browser. You can also download [index.html](index.html) and open it offline.

### Use Master with your own machine

With Maestro Remote running on your host, open its portal, select a project folder and start an installed CLI agent. Leave the host running when you switch devices. For a shell session, choose a detected Linux, WSL or Windows shell. See the [desktop walkthrough](maestro-demo.gif) and [phone walkthrough](maestro-celular.gif).

<details>
<summary>Connect your own portal through Cloudflare Tunnel</summary>

1. Start Maestro Remote and verify the portal at `http://127.0.0.1:18876` on the host. Run `cloudflared` in the same network namespace when using this loopback address.
2. In your Cloudflare tunnel, add a **Published application** route for a hostname you own, such as `master.example.com`. Point the route to the local HTTP service.
3. Set `MAESTRO_ORIGIN=https://master.example.com` on the Maestro service, using your hostname, and restart the service.
4. Open the HTTPS URL on your phone or PC and sign in. To keep the portal on your home screen, choose **Add to Home Screen** in Safari or **Install app** in a supported browser.

Keep the host, the service and the tunnel connector running. Store the tunnel credential with the connector. [Cloudflare Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/)

</details>

**Contact** · Discord `emnky`

## Español

**Tus agentes CLI, desde el celular.** Ejecuta Claude Code, Codex y OpenCode en tu PC o servidor. Abre la misma terminal desde el celular para revisar un cambio, pedir una prueba o darle al agente su siguiente tarea.

### Pídele algo a un agente

[Abre la demo en español](https://master.emky.com.mx/?lang=es#prueba), elige una pestaña y pulsa **Enter** para enviar el ejemplo. También puedes escribir tu propia petición. Cada agente conserva su conversación cuando cambias de proyecto.

| Agente | Prueba con esta petición | Qué verás |
| --- | --- | --- |
| Claude Code | «Corrige la prueba de salud que falla» | La ruta pasa de HTTP 204 a 200 y su prueba pasa. |
| Codex | «Omite las filas vacías al importar el CSV» | El importador aprende a saltarse una fila vacía. |
| OpenCode | «Limita los reintentos a tres» | La cola recibe una condición de salida y la prueba pasa. |

Prueba dos peticiones en la misma pestaña. Envía `Crea nota.txt con Hola` y después `cat nota.txt` para leer lo que escribió el agente. La demo usa sesiones simuladas y archivos ficticios. Todo ocurre en tu navegador. También puedes descargar [index.html](index.html) y abrirlo sin conexión.

### Usa Master con tu propio equipo

Con Maestro Remote en ejecución, abre su portal, elige la carpeta del proyecto e inicia un agente CLI instalado. Deja el equipo encendido al cambiar de dispositivo. Para usar una terminal, selecciona uno de los intérpretes detectados de Linux, WSL o Windows. Mira el recorrido [en PC](maestro-demo.gif) o [en celular](maestro-celular.gif).

<details>
<summary>Conecta tu portal mediante Cloudflare Tunnel</summary>

1. Inicia Maestro Remote y comprueba que el portal abre en `http://127.0.0.1:18876` desde el anfitrión. Si usas esa dirección local, ejecuta `cloudflared` en el mismo entorno de red.
2. En tu túnel de Cloudflare, agrega una ruta **Published application** para un subdominio tuyo, por ejemplo `master.example.com`. Apúntala al servicio HTTP local.
3. Configura `MAESTRO_ORIGIN=https://master.example.com` en el servicio de Maestro con tu propio subdominio y reinicia el servicio.
4. Abre la URL HTTPS desde tu celular o PC e inicia sesión. Para guardar el portal, elige **Añadir a pantalla de inicio** en Safari o **Instalar app** en un navegador compatible.

Deja en ejecución el anfitrión, el servicio y el conector. Guarda la credencial del túnel con el conector. [Documentación de Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/)

</details>

**Contacto** · Discord `emnky`
