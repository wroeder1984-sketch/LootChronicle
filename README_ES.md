# ⚔️ Loot Chronicle

**Tu colección. Tus personajes. Tu lista de farmeo.**

![Version](https://img.shields.io/badge/Version-0.5.1_Alpha-orange)
![Expansions](https://img.shields.io/badge/Expansions-Classic_to_Legion-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![Price](https://img.shields.io/badge/Price-Free-green)

Aplicación gratuita para Windows que permite registrar manualmente monturas, intentos de farmeo y drops legendarios de varios personajes de WoW.

**[Descargar 0.5.1 Alpha](https://github.com/wroeder1984-sketch/LootChronicle/releases/tag/v0.5.1-alpha)** · [Cambios](CHANGELOG.md) · [Discord](https://discord.gg/ZBUZF6MrjV)

[English](README.md) | [Deutsch](README_DE.md) | Español

## Novedades de 0.5.1 Alpha

- Añadir y corregir intentos anteriores por personaje y objetivo.
- Los intentos anteriores se incluyen en los totales y las probabilidades acumuladas, sin crear bloqueos actuales ni contar como intentos de hoy.
- 23 monturas nuevas y 39 entradas actualizadas: 60 ofertas de la tienda de Tauri representadas por 62 monturas individuales. El catálogo contiene 626 entradas.
- 62 imágenes de monturas y nombres revisados en alemán, inglés y español. La disponibilidad en la tienda de Tauri se indica como específica del servidor.
- Añadidos los datos de jefes e instancias que faltaban para Raptor Razzashi acorazado, Draco del viento del Norte, Draco del viento del Sur, Experimento 12-B, Draco azul y Dragón nimbo astral.
- El Draco de piedra vítreo sigue permitiendo intentos repetidos en dificultad normal.
- Rutas de imagen propias para monturas sin ID de la guía.
- Icono establecido para la ventana principal y la barra de tareas; configuración Release del editor alineada con la aplicación autónoma.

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

1. Descarga **v0.5.1-alpha.zip** desde los Assets de la versión.
2. Extrae el archivo completo.
3. Abre la carpeta incluida **v0.5.1-alpha** y ejecuta **LootChronicle.exe**.
4. Elige idioma y expansión.
5. Añade personajes y selecciona objetivos de monturas.
6. Asigna los legendarios al personaje correspondiente.
7. Abre Farmeo y registra los intentos completados.

No requiere instalación. Incluye el entorno de ejecución de .NET. Extrae todo el archivo para conservar la licencia de la fuente.

La versión es una aplicación Windows x64 basada en .NET 10/WPF.

## Otras funciones

- Guardado automático.
- Copias de seguridad manuales y automáticas con restauración.
- Estadísticas y cálculos de probabilidad.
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

## VirusTotal y SHA-256 — 0.5.1 Alpha

La EXE final y la EXE del ZIP se han comprobado. Ambos hashes coinciden con el identificador del informe.

[Informe de VirusTotal](https://www.virustotal.com/gui/file/3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940/detection)

**LootChronicle.exe SHA-256:** `3212ba83d1e1686d3af98a1a620988ac9c5ae7b0ade1222bfa34c4ef52fcf940`

**v0.5.1-alpha.zip SHA-256:** `050128df9fc4d68fca23edd399434f22c25adf20d1589bb28e96d8eba3458bd0`

El hash de la EXE del ZIP debe coincidir con el identificador del informe. Un análisis no garantiza la seguridad; cada compilación nueva requiere otra comprobación.

## Alfa pública

Todavía puede haber errores, duplicados y datos de farmeo incorrectos. Comunica los errores mediante la aplicación o los canales de la comunidad.

El filtro de expansión no verifica la disponibilidad, probabilidades o reinicios de cada servidor privado.

## Actualizaciones previstas — no incluidas en 0.5.1

- Aplicaciones complementarias para Android y iPhone.
- Sincronización opcional entre PC y móvil mediante Azure.
- Uso local del PC sin cuenta en la nube.
- Más objetivos legendarios y mejoras del seguimiento de componentes.
- Mascotas obtenibles en bandas y mazmorras.
- Más mejoras de interfaz y correcciones del catálogo.

No hay fechas anunciadas. Mascotas, aplicaciones móviles y sincronización todavía no están incluidos. Los juguetes no forman parte de la hoja de ruta actual.

## Contacto y apoyo

[Únete a Discord](https://discord.gg/ZBUZF6MrjV), [comunica un error](https://github.com/wroeder1984-sketch/LootChronicle/issues) o escribe a **lootchronicle@gmail.com**.

Loot Chronicle es gratuito. Las donaciones son opcionales y no desbloquean funciones adicionales.

[Ko-fi](https://ko-fi.com/lootchronicle) · [PayPal](https://paypal.me/lootchronicle)

## Aviso

Proyecto independiente de fans, sin afiliación ni respaldo de Blizzard Entertainment o de operadores de servidores privados.

Las marcas y los recursos gráficos de World of Warcraft pertenecen a sus respectivos propietarios. La fuente Cinzel se distribuye bajo la SIL Open Font License; su licencia está incluida.

