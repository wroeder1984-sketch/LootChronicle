# ⚔️ Loot Chronicle

**Tu colección. Tus personajes. Tu lista de farmeo.**

![Version](https://img.shields.io/badge/Version-0.7.0_Beta-blue)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Aplicación gratuita para Windows que permite registrar manualmente monturas, mascotas, intentos de farmeo y drops legendarios de varios personajes de WoW.

**[Descargar 0.7.0 Beta](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.7.0-beta)** · [Cambios](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

[English](README.md) | [Deutsch](README_DE.md) | Español

## Novedades de 0.7.0 Beta

- Nueva guía sin conexión con ocho temas: configuración, personajes, objetivos de monturas, intentos y botín, probabilidades del catálogo, mascotas de bandas, legendarios y copias.
- Acceso mediante **Guía**, **F1** o el botón de novedades.
- Selección de temas, navegación Anterior/Siguiente y desplazamiento en ventanas pequeñas.
- Guía disponible en inglés, alemán y español. Cambiar su idioma conserva el tema y no cambia el idioma del resto de la aplicación.
- Añadidas **14 probabilidades de botín indicadas manualmente**, como porcentajes fijos por intento en la lista de monturas y su vista previa.
- Las monturas sin un valor válido registrado dejan esa zona vacía.
- Farmeo conserva los contadores por personaje y totales, los intentos anteriores y el registro separado del botín obtenido.
- Información de versión de la aplicación y del ejecutable actualizada a **0.7.0 Beta**.

## Probabilidades de botín de monturas

El catálogo muestra porcentajes fijos por intento indicados manualmente. Pueden variar según el servidor; no se calculan a partir del número de intentos. Se mantienen 626 monturas y 78 mascotas de bandas.

| Mount | Chance per attempt |
|---|---:|
| Ashes of Al'ar | 1.9% |
| Astral Cloud Serpent | 1% |
| Blue Drake | 1% |
| Drake of the North Wind | 0.9% |
| Drake of the South Wind | 1% |
| Experiment 12-B | 2% |
| Fiery Warhorse | 0.9% |
| Armored Razzashi Raptor | 0.7% |
| Blazing Drake | 2% |
| Mimiron's Head | 9% |
| Pureblood Fire Hawk | 1% |
| Swift Zulian Panther | 1.09% |
| Invincible | 1% |
| Vitreous Stone Drake | 0.6% |

## Farmeo y seguimiento de legendarios

Despliega un personaje, consulta sus objetivos y marca los intentos completados. Cuando consigas el objeto, márcalo por separado como obtenido.

Elige el personaje que farmea cada legendario. Objetivos iniciales: Thunderfury, Sulfuras, Gujas de guerra de Azzinoth y Thori’dal. Las ataduras y armas individuales se registran por separado.

Se registran drops y componentes, no todos los materiales de fabricación, misiones o requisitos de transfiguración.

## Colección de monturas

Busca en el catálogo, marca las monturas que ya tienes y selecciona tus objetivos compartidos con la estrella. Elige una expansión desde Classic hasta Legion y oculta opcionalmente el contenido posterior.

## Capturas — 0.5.0 Alpha (interfaz anterior)

### Vista de farmeo

![Vista de farmeo](screenshots/farming-overview-0.5.png)

### Seguimiento de legendarios

![Seguimiento de legendarios](screenshots/legendaries-0.5.png)

### Catálogo de monturas

![Catálogo de monturas](screenshots/mount-catalog-0.5.png)

## Primeros pasos

1. Descarga **LootChronicle-0.7.0-beta-win-x64.zip** desde los Assets de la versión.
2. Extrae el archivo completo.
3. Abre la carpeta incluida **v0.7.0-beta** y ejecuta **LootChronicle.exe**.
4. Elige idioma y expansión.
5. Añade personajes y selecciona objetivos de monturas.
6. Asigna los legendarios al personaje correspondiente.
7. Abre Farmeo y registra los intentos completados.
8. Abre **Guía** en la parte superior izquierda o pulsa **F1** para consultar los ocho temas.

No requiere instalación. Incluye el entorno de ejecución de .NET. Extrae todo el archivo para conservar la licencia de la fuente.

La versión es una aplicación Windows x64 basada en .NET 10/WPF.

## Otras funciones

- Guardado automático.
- Copias de seguridad manuales y automáticas con restauración.
- Estadísticas de intentos de farmeo.
- Horarios de reinicio configurables.
- Temas y tamaños de letra.
- Comprobación de actualizaciones.
- Interfaz en alemán, inglés y español.
- Funciones principales disponibles sin conexión.

## Registro manual y datos personales

Loot Chronicle es una aplicación independiente, no un addon del juego. No lee automáticamente el progreso o los bloqueos del juego, no automatiza acciones y no requiere credenciales de WoW.

Los bloqueos se calculan a partir de tus registros, el catálogo y los horarios configurados. Las funciones principales trabajan sin conexión; las actualizaciones y enlaces externos necesitan internet.

Crea una copia de seguridad antes de actualizar. Los datos personales se guardan por separado del ejecutable en:

`%LOCALAPPDATA%\LootChronicle`

## SHA-256 — 0.7.0 Beta

Estas sumas corresponden al paquete **LootChronicle-0.7.0-beta-win-x64.zip** y su ejecutable.

**LootChronicle.exe:** `ba7788800e67b110d67b0370d2a6effb1c9f7cde2e2b201f5441a208e1e44069`

**LootChronicle-0.7.0-beta-win-x64.zip:** `37e819ee8bad9266e83115fe1287f82620e2a8fc8d094e60d5ef564b778d32e3`

La EXE del ZIP se ha comparado con el ejecutable final. Todavía no se ha añadido un informe de VirusTotal para esta compilación exacta. Una nueva compilación cambia el hash.

## Beta pública

Todavía puede haber errores, duplicados y datos de farmeo incorrectos. Comunica los errores mediante la aplicación o los canales de la comunidad.

El filtro de expansión no verifica la disponibilidad, probabilidades o reinicios de cada servidor privado.

## Actualizaciones previstas — no incluidas en 0.7.0

- Aplicaciones complementarias para Android y iPhone.
- Sincronización opcional entre PC y móvil mediante Azure.
- Uso local del PC sin cuenta en la nube.
- Más objetivos legendarios y mejoras del seguimiento de componentes.
- Más mejoras de interfaz y correcciones del catálogo.

No hay fechas anunciadas. Las aplicaciones móviles y la sincronización todavía no están incluidas. Los juguetes no forman parte de la hoja de ruta actual.

## Contacto y apoyo

[Únete a Discord](https://discord.gg/ZBUZF6MrjV), [comunica un error](https://github.com/wroeder1984-sketch/LootChronicle/issues) o escribe a **lootchronicle@gmail.com**.

Loot Chronicle es gratuito. Las donaciones son opcionales y no desbloquean funciones adicionales.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Aviso

Proyecto independiente de fans, sin afiliación ni respaldo de Blizzard Entertainment o de operadores de servidores privados.

Las marcas y los recursos gráficos de World of Warcraft pertenecen a sus respectivos propietarios. La fuente Cinzel se distribuye bajo la SIL Open Font License; su licencia está incluida.

