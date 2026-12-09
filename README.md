# Archivos del bot de peluches

Repo publico con los archivos que el bot de WhatsApp de la Fabrica de Peluches Mundo Disney baja al arrancar
(Railway, servicio botdewhatsapp). El bot los decodifica y los guarda en su disco (/data/assets).

## Que hay aqui

- `intenciones.part01.txt` ... `intenciones.part07.txt`: un JSON `{ id: base64 }` con las 39 notas de voz de
  intencion, partido en trozos de 240 KB porque el editor web de GitHub no acepta archivos mas grandes.
- `catalogo-peluches.pdf.part01.b64` ... `part22.b64` y `catalogo-cojines.pdf.part01.b64` ... `part21.b64`:
  los dos catalogos en base64, partidos igual.
- `saludo.ogg.b64`, `espera.ogg.b64`, `catalogo.ogg.b64`, `cierre.ogg.b64`, `humano.ogg.b64`: las cinco
  notas de voz fijas.

## Como regenerar un archivo partido

    base64 -w0 archivo.pdf > archivo.pdf.b64
    split -b 240000 -d -a 2 --additional-suffix=.b64 archivo.pdf.b64 archivo.pdf.part

Los trozos deben quedar como `archivo.pdf.part01.b64`, `part02.b64`, ... (dos digitos, sin huecos).

## Como lo usa el bot

Al arrancar pide, para cada archivo: `<nombre>.b64`; si no existe, `<nombre>.partNN.b64` en orden; si tampoco,
el binario. Lo decodifica, lo guarda en `/data/assets` y deja una linea `[archivos] ok <ruta> <bytes>` en el
log por cada archivo, mas `[archivos] intenciones listas <n>`.
