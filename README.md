<div align="center">

<img src="assets/readme/banner.svg" alt="Proyect Summer: bot de WhatsApp en Node.js con Baileys" width="100%">

**Español** · [English](README.en.md)

**Un bot de WhatsApp multidispositivo con un catálogo de comandos en crecimiento y un control de acceso pensado para no dejar nada al azar.**

<img src="assets/readme/status.es.svg" alt="Node 22.13+, 155 comandos, 331 alias, 18 filtros automáticos, lanzamiento público en primavera" width="100%">

</div>

<img src="assets/readme/divider.svg" alt="" width="100%">

## Qué es

Proyect Summer es un bot de WhatsApp hecho con Node.js y [Baileys](https://github.com/WhiskeySockets/Baileys). Reúne administración de grupos, juegos, stickers, herramientas, gacha, perfiles sociales y sub-bots en un solo proyecto, con una jerarquía de dueños clara y un registro de todo lo que se hace con los comandos sensibles.

Está en desarrollo activo y el repositorio será público en primavera. Por eso el nombre.

## Capacidades

| Área | Qué incluye |
| --- | --- |
| **Administración de grupos** | Antilink, antibots, antispam, antitoxic, advertencias, silenciar, promover y degradar, abrir y cerrar el grupo, aviso a admins |
| **Stickers** | Sticker normal y animado, sticker de cita (`qc`), brat y marca de agua |
| **Juegos** | Ahorcado, tres en raya, trivia, piedra papel o tijera, adivina la bandera, matemáticas, emoji quiz y más |
| **Gacha** | Reclamar personajes, colección (harem), regalos, votos y tablero |
| **Herramientas** | Traductor, clima, divisas, criptomonedas, QR, capturas web, conversión de imagen, audio y video |
| **Sociales** | Perfiles, matrimonios y parejas |
| **Sub-bots** | Otros números pueden vincularse como sub-bots y se gestionan desde el principal, con un límite de sub-bots |
| **Menú** | Imagen y categorías: `.menu`, `.menu <categoría>` y `.menu all`. Los comandos de dueño solo se muestran a dueños |

El número de comandos sigue creciendo. El de arriba sale de la carga real de módulos del bot.

<details>
<summary><b>Ver comandos por categoría</b></summary>
<br>
<img src="assets/readme/commands.es.svg" alt="Gráfica de comandos por categoría. Administración 27, Herramientas 22, Diversión 22, Grupos 20, Interacciones 15, Juegos 12, Social 9, Gacha 7, Stickers 6, Principal 6, Subbots 5, Otros 4. Total 155" width="100%">
</details>

<img src="assets/readme/divider.svg" alt="" width="100%">

## Seguridad

El bot distingue quién eres antes de decidir qué puedes hacer.

<img src="assets/readme/access.es.svg" alt="Niveles de acceso: Root, Extra y Usuarios, más el interruptor .vivo" width="100%">

- **Dos niveles de dueño.** Los dueños root se definen en `src/config/owners.json` o en la variable `BOT_OWNERS`. Los dueños extra se agregan y quitan desde WhatsApp con `.addowner` y `.delowner`.
- **Comandos peligrosos aislados.** `shell`, `eval`, `^`, `update`, `restart`, `ds`, `rescmd`, `addowner` y `delowner` son solo para root.
- **Registro de auditoría.** Cada uso de un comando de dueño queda en `database/audit.log`, incluidos los intentos denegados. Se consulta con `.auditoria`.
- **Interruptor de hombre muerto.** Si el dueño no escribe `.vivo` en 24 horas de actividad del bot, los comandos peligrosos se bloquean hasta que lo haga.
- **Números de México.** Los formatos `521…` y `52…` se reconocen como el mismo número.
- **Sin dueños, sin mensajes privados.** Si no hay ningún root configurado, el bot ignora los chats privados y lo avisa en la consola al arrancar.

<img src="assets/readme/divider.svg" alt="" width="100%">

## Arquitectura

Cada mensaje sigue siempre el mismo camino.

<img src="assets/readme/flow.es.svg" alt="Recorrido de un mensaje: recepción, identidad, filtros, comando, control y ejecución" width="100%">

1. **Recepción.** Los mensajes entran en una cola con límite de concurrencia para que ráfagas de mensajes no saturen el bot.
2. **Identidad.** Se resuelve el número real, incluso cuando WhatsApp entrega un identificador LID.
3. **Filtros.** Los filtros automáticos (antilink, antibots, antispam, antitoxic y las partidas de juegos activas) revisan el mensaje antes de buscar un comando.
4. **Comando.** Se resuelve por nombre o alias.
5. **Control.** Se revisan bloqueos, nivel de dueño, permisos del comando, el interruptor `.vivo` y se escribe la auditoría.
6. **Ejecución.** Corre el comando y responde.

`core/loader.js` carga todos los `.js` de `modules/` al arrancar y avisa en la consola de errores, nombres repetidos y alias que chocan.

## Inicio rápido

Requisitos:

- Node.js 22.13 o superior
- ffmpeg

```bash
git clone https://github.com/yerick842-stack/Summer-Proyect.git
cd Summer-Proyect
npm install
npm start
```

Al iniciar por primera vez el bot pide el número con código de país, sin signos, y muestra un código de vinculación en la consola. En WhatsApp ve a *Dispositivos vinculados*, elige *Vincular con el número de teléfono* y escribe ese código.

Antes de usarlo, define al menos un dueño root:

```json
{
  "root": ["521XXXXXXXXXX"]
}
```

Ese archivo es `src/config/owners.json`. También puedes usar la variable de entorno:

```bash
BOT_OWNERS=521XXXXXXXXXX,52YYYYYYYYYY npm start
```

## Configuración

| Variable | Para qué sirve | Por defecto |
| --- | --- | --- |
| `BOT_OWNERS` | Dueños root, separados por comas | vacía |
| `DEADMAN_HOURS` | Horas de actividad antes de que `.vivo` bloquee los comandos peligrosos | `24` |

El nombre del bot se cambia en `BOT_NAME`, dentro de `src/config/functions.js`. La imagen del menú es `assets/banner.png`.

<details>
<summary><b>Variables de rendimiento</b></summary>
<br>

| Variable | Por defecto |
| --- | --- |
| `HANDLER_CONCURRENCY` | `8` |
| `HANDLER_QUEUE` | `300` |
| `HANDLER_PRIORITY` | `24` |
| `KEY_CACHE_MAX` | `2000` |
| `GC_HEAP_MB` | `120` |
| `SUBBOT_START_DELAY_MS` | `2000` |
| `SUBBOT_KEY_CACHE_MAX` | `600` |
| `STICKER_FPS` | `10` |
| `STICKER_SIZE` | `512` |
| `STICKER_SECONDS` | `8` |
| `STICKER_QUALITY` | `40` |
| `STICKER_IMAGE_QUALITY` | `70` |
| `STICKER_COMPRESSION` | `3` |
| `STICKER_THREADS` | `2` |
| `STICKER_ANIM_MAX_KB` | `800` |
| `STICKER_IMAGE_MAX_KB` | `300` |

</details>

## Comandos de dueño

| Comando | Qué hace | Nivel |
| --- | --- | --- |
| `.addowner <número \| @mención \| responder>` | Agrega un dueño extra | root |
| `.delowner <número \| @mención \| responder>` | Quita un dueño extra | root |
| `.owners` | Lista los dueños | root |
| `.auditoria [n]` | Últimos usos de comandos de dueño, con los intentos denegados | root |
| `.vivo` | Reinicia el contador del interruptor y desbloquea | root |
| `.vivo estado` | Muestra el tiempo restante | root |
| `.vivo test` | Simula el vencimiento para probar el bloqueo | root |
| `.vivo off` / `.vivo on` | Desactiva o activa el interruptor | root |

## Crear un comando

Crea un archivo en la carpeta de su categoría, con el mismo nombre que el comando:

```js
export const saludoModule = {
    category: 'fun',
    commands: {
        saludo: {
            name: 'saludo',
            alias: ['hola'],
            run: async (m, { text }) => m.reply(`Hola ${text || 'mundo'}`)
        }
    }
};
```

Permisos disponibles en cada comando: `rowner`, `owner`, `group`, `admin`, `botAdmin` y `private`.

## Estructura

```
core/        mensajes, carga de módulos, serialización y eventos
database/    datos locales (ignorados por git)
modules/     comandos, una carpeta por categoría
src/config/  configuración y dueños
src/utils/   dueños, auditoría, interruptor, interfaz de consola
assets/      imagen del menú y gráficos de este README
```

<img src="assets/readme/divider.svg" alt="" width="100%">

## Hoja de ruta

- [ ] Lanzamiento público del repositorio en primavera
- [ ] Más comandos y más contenido visual en el menú
- [ ] Más pruebas con distintas cuentas y grupos antes del lanzamiento

<div align="center">

<sub>Proyect Summer · en crecimiento</sub>

</div>
