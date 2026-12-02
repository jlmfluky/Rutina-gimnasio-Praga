# Mi rutina de gimnasio

App web para seguir tu rutina de gimnasio en el móvil. Se puede instalar como app (PWA). Funciona sin conexión.

No usa servidor ni cuentas. Los datos se quedan en tu móvil.

## Qué hace

- Tiene tres días de entrenamiento (A, B y C) con 6 ejercicios de máquina cada uno.
- Cada ejercicio muestra el número de máquina, la zona y el peso.
- Cambias el peso con los botones − y + (pasos de 2,5 kg).
- Marcas cada serie hecha. El objetivo es 5 series de 10 repeticiones.
- Muestra la sesión anterior de cada ejercicio (peso y series).
- El peso de partida es el de la última sesión.
- Guarda un historial de sesiones (se muestran las últimas 20).
- Dibuja una gráfica de progreso del peso por ejercicio.
- Avisa si tienes molestias. Eliges rodilla, espalda, codo, hombro o cuello. Los ejercicios que cargan esa zona muestran un consejo.
- Permite escribir una nota por ejercicio.
- Cada día incluye bici estática al empezar y al terminar (10 min, se marca como hecha) y abdominales en la máquina Total Abdominal (4 × 25).
- Registra sesiones de Pilates y muestra si ya has ido esta semana.
- El historial junta gimnasio y Pilates, con filtros.
- Permite añadir sesiones pasadas que olvidaste registrar. Se marcan como "Añadida después".
- Permite borrar sesiones del historial, con confirmación.
- Tiene copia de seguridad: mostrar y cargar tus datos como texto.

Los botones "Hoy me molesta" se reinician cada día.

## Instalar en el móvil

La app necesita una dirección web con HTTPS. Puedes usar GitHub Pages.

### Publicar con GitHub Pages

1. Sube estos archivos a un repositorio de GitHub.
2. Ve a **Settings > Pages**.
3. En **Source**, elige **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`. Guarda.
5. Espera un par de minutos. GitHub te da el enlace.

### Instalar

- **Android (Chrome):** menú ⋮ y luego **Instalar app**.
- **iPhone (Safari):** botón Compartir y luego **Añadir a pantalla de inicio**.

## Probar en el ordenador

Abre una terminal en esta carpeta y ejecuta:

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000` en el navegador.

## Estructura

| Archivo | Función |
|---|---|
| `index.html` | Toda la app (HTML, CSS y JavaScript) |
| `manifest.webmanifest` | Datos para instalar la app |
| `sw.js` | Service worker. Guarda los archivos para uso sin conexión |
| `logo.png` | Logo de Estudio Praga Gimnasio Madrid (cabecera de la app) |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Iconos |

## Cambiar tu rutina

Edita estas partes dentro de `index.html`:

- `PLAN`: los ejercicios de cada día. Cada línea es `[nombre, máquina, zona, peso inicial]`.
- `AREA`: las zonas del cuerpo que carga cada ejercicio.
- `TIPS`: el consejo que se muestra para cada zona.
- `SETS`, `REPS` y `STEP`: series, repeticiones y salto de peso.

Si cambias el nombre de un ejercicio, el historial y las notas del nombre anterior no se enlazan con el nuevo.

## Actualizar la app

1. Sustituye los archivos en GitHub por los nuevos. No cambies el nombre del repositorio ni de tu usuario, porque cambiaría la dirección.
2. Espera uno o dos minutos.
3. Abre la app con conexión dos veces. Se actualiza sola.

Tus datos se mantienen, porque la dirección web es la misma.

## Datos y privacidad

- Todo se guarda en `localStorage`, con la clave `gym-v1`.
- No se envía nada a ningún servidor.
- Cada dirección web guarda sus propios datos. Si cambias de dirección, empiezas de cero.
- Si borras los datos del navegador, pierdes el historial.
- La fuente tipográfica se carga desde Google Fonts. Sin conexión se usa una fuente del sistema.

## Límites

- No hay copia de seguridad ni sincronización entre dispositivos.
- La gráfica muestra solo el peso, no las repeticiones.
- Las zonas del cuerpo de cada ejercicio son una estimación general.

## Aviso

Los consejos de la app son generales. No sustituyen a un médico ni a un fisioterapeuta. Si el dolor es agudo o no mejora, consulta a un profesional.

## Origen del proyecto

Es una prueba de concepto para aprender a crear apps con Claude (Anthropic). El código fue generado con ayuda de Claude y revisado por José Luis Martínez Fueyo.

## Licencia

Licencia MIT. Mira el archivo [LICENSE](LICENSE).

Copyright (c) 2026 José Luis Martínez Fueyo

### Logo

El logo (`logo.png`) pertenece a Estudio Praga Gimnasio Madrid. No está cubierto por la licencia MIT. Úsalo solo con permiso del gimnasio. Si reutilizas el código, cambia el logo y los iconos por los tuyos.
