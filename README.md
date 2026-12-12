# Maestro · Centro de mando

Maestro reúne sesiones de distintos proyectos en un escritorio. Puedes empezar en una carpeta de WSL, compartir una consola de Windows y trabajar con varias terminales en paralelo.

## Demo en PC

![Maestro organiza sesiones ficticias de Debian, Ubuntu y Windows Terminal](maestro-demo.gif)

## Demo en celular

![Maestro abre un proyecto, envía un comando y muestra una consola Windows en la vista móvil](maestro-celular.gif)

Las grabaciones usan la interfaz de Maestro con terminales simuladas. Los proyectos, rutas y salidas son ficticios.

## Conectar el celular y la PC mediante Cloudflare Tunnel

1. Arranca Maestro Remote en el equipo anfitrión. En esta configuración escucha en `http://127.0.0.1:18876`. Ejecuta `cloudflared` en el mismo entorno de red de Maestro si usas esa dirección local.
2. En Cloudflare, entra a **Networking → Tunnels**, elige el túnel conectado y agrega una ruta **Published application**. Usa tu propio subdominio, por ejemplo `maestro.example.com`, y pon `http://127.0.0.1:18876` como servicio de origen.
3. Configura `MAESTRO_ORIGIN=https://maestro.example.com` en el servicio de Maestro y reinicia el servicio web. Abre `https://maestro.example.com/api/health` para verificar el túnel.
4. Abre el mismo enlace HTTPS en el celular o la PC. Inicia sesión y elige una terminal. En el celular puedes enviar con el botón ✓ o la tecla de envío del teclado.
5. Para abrir la web como app, usa **Añadir a pantalla de inicio** en Safari o **Instalar app** en un navegador compatible. En la PC anfitriona también puedes abrir `http://127.0.0.1:18876` desde el navegador.

El equipo anfitrión, Maestro y el conector del túnel deben estar en ejecución. Guarda el token del túnel como credencial del conector.

[Guía de Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/#publish-an-application)
