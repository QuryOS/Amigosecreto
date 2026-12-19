# Amigo secreto

Sorteo de amigo secreto para el teléfono. Cada persona se registra con su nombre, y cuando termina el tiempo descubre a quién le toca tocando una cajita 5 veces. Al final ve un código QR con el nombre.

No necesita servidor ni base de datos: el registro viaja directo entre teléfonos (WebRTC con PeerJS) y el resultado se publica en un archivo cifrado en GitHub Pages.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | Página de los participantes. Se registran y, cuando sale el sorteo, abren la cajita. |
| `admin.html` | Página del organizador. Abre la sala, fija la hora de cierre y hace el sorteo. |
| `sorteo.json` | Lo generas tú al finalizar y lo subes al repo. Está cifrado. |

## Publicar en GitHub Pages (una sola vez)

1. Crea un repositorio y sube `index.html`, `admin.html` y este `README.md` a la raíz.
2. Ve a Settings > Pages. En "Build and deployment" elige Deploy from a branch, rama `main`, carpeta `/ (root)`.
3. Espera un minuto. El enlace queda como `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Cómo se usa

**Antes del sorteo**
1. Abre `.../admin.html` en tu teléfono.
2. Escribe el código de la sala (por defecto `amigosecreto`; conviene añadirle algo, como `amigosecreto2026`).
3. Fija "El registro cierra el" con la fecha y hora que quieras.
4. Toca "Abrir sala" y deja la página abierta con la pantalla encendida.
5. Comparte el QR o el enlace que aparece. Cada persona escribe nombre y apellido y toca "Enviar". El punto verde junto a "Código de la sala" indica que la sala está abierta.

**Al terminar el tiempo**
1. En `admin.html` toca "Finalizar y sortear" (dos toques para confirmar).
2. Toca "Descargar sorteo.json".
3. En GitHub: Add file > Upload files, sube `sorteo.json` a la raíz (junto a `index.html`) y confirma el commit. Si ya existía, se reemplaza.
4. En un par de minutos, a cada participante le aparece la cajita en su teléfono. La página lo detecta sola.

**Ajuste del organizador:** en `admin.html`, toca 5 veces seguidas el título para elegir quién eres y a quién te tiene que tocar.

## Privacidad

- `sorteo.json` está cifrado. Cada entrada solo se abre con la clave que el teléfono de esa persona generó al registrarse; el repo puede ser público sin revelar el sorteo.
- El historial que descargas desde `admin.html` incluye nombres y claves. No lo subas al repo.
- Cada persona debe volver a `index.html` desde el mismo teléfono y navegador donde se registró.

## Notas técnicas

- La conexión usa el servidor público de PeerJS solo para el primer contacto; los datos van directo entre teléfonos. Algunas redes móviles no permiten la conexión directa: en ese caso conviene que se registren con la misma red wifi.
- El organizador debe mantener `admin.html` abierto mientras la gente se registra. Lo registrado se guarda en IndexedDB del navegador, así que no se pierde si recargas.
- Librerías: [PeerJS](https://peerjs.com/) (cargada desde jsDelivr, con respaldo en unpkg) y un generador de QR de Kazuhiko Arase (MIT) incluido dentro de las páginas.
