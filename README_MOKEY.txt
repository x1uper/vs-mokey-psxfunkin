Port de Vs Mokey (Krima Update) a PSX Funkin - solo canciones
=============================================================
Copia el CONTENIDO de esta carpeta encima de la raiz del repo (sobrescribe los
archivos modificados) y compila con `make` como siempre.

STORY MODE (3 semanas) / FREEPLAY (7 canciones)
 Week 2  WEEK BOI    : Boy -> Ah Hyuck -> Dilan Noises
 Week 3  WEEK KRIMAH : Krimah -> Christmas Hope -> Waa Hoo
 Week 4  YEKOM       : Yekom

NUEVOS
 iso/songs/<cancion>/   Inst.ogg, Voices.ogg y charts .json (easy / normal / hard)
 iso/songs/mk1..mk4.mus.txt   pares de canciones XA (4 canales cada uno)
 iso/characters/<id>/   oponente de cada cancion (PNG 8bpp + .txt + .json)
 iso/stages/<fondo>/    fondo de cada cancion (2 paginas 8bpp)
 src/stages/mokey.c/.h  un solo codigo de escenario para los 5 fondos

MODIFICADOS (reemplazar)
 Makefile.tim, funkin.xml, iso/hud/hud1.png, iso/menu/hud1.png,
 src/psx/{audio.h,audio_def.h,stage.h,stage.c,stagedef_disc1.h}, src/menu/menu.c

QUE SE CONSERVA
 Notas, sustains, BPM (incl. los 4 cambios de Krimah) y foco de camara.

QUE SE ELIMINO / SIMPLIFICO
 - Notas "Instakill" (107 en Krimah) y todos los eventos/scripts/Lua
   (Screen Shake, flashes, camaras, videos, cutscenes, dialogos, etc.).
 - Dificultad "ohboi" (PSX solo tiene easy/normal/hard). Dilan Noises no tiene
   easy en el mod: usa el chart normal.
 - Notas "Tough Attack" (Yekom) = notas normales.
 - Jugador siempre BF (en Christmas Hope el mod usa a Mokey como jugador).
 - Fondos: una imagen estatica por cancion (sin la multitud animada).
 - Iconos de salud tomados de los iconos originales del mod.

AJUSTES POSIBLES
 - Velocidad: campo "speed" en iso/songs/<cancion>/*.json
 - Tamano/posicion de oponente: "scale" y "camera_position" en su .json
 - Las partidas guardadas viejas no son compatibles (StageId_Max cambia)

NOTA: no se pudo compilar ni probar el juego (faltan los archivos PsyQ);
los assets si se convirtieron con las herramientas del repo sin errores.
