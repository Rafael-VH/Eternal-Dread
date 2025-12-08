# 🌑 Eternal Dread

Un mundo sumido en la oscuridad eterna... donde los muertos caminan y la desesperanza es tu única compañía.

![Minecraft 1.20.1](https://img.shields.io/badge/Minecraft-1.20.1-00a000?logo=minecraft)
![Forge 47.4.10](https://img.shields.io/badge/Forge-47.4.10-orange)
![Modpack 1.0](https://img.shields.io/badge/Modpack-1.0-blue)

**Temática**: Sobrevivencia en un mundo post-apocalíptico con noche permanente, hordas de zombis mejoradas, estructuras abandonadas y armamento realista.

---

## 📦 ¿Qué ofrece este modpack?

**Eternal Dread** transforma tu mundo de Minecraft en un infierno zombi constante. Con la noche eterna activada, los zombis nunca duermen, las lunas especiales desatan eventos horribles, los muertos se multiplican y evolucionan, y las estructuras ocultas guardan tanto recursos como peligros. Pero no estás indefenso: defiéndete con armas de fuego realistas, fortalezas impenetrables y sistemas de defensa automática. Sobrevive… si puedes.

---

### 📦 Modpack Breakdown (1.20.1 - Forge)

📁 Este repositorio incluye mods, resource packs y data packs.
⚠️ **Importante**: Algunos mods requieren librerías. ¡No las elimines!

---

#### 📁 I. Mods (`.jar`)

##### 🧱 Librerías y APIs

| Nombre del mod | Mods que dependen de él | Mods que necesita | Descripción breve |
|---|---|---|---|
| [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api) | ModernFix, KubeJS, Cloth Config | — | API multi-loader que permite compatibilidad entre Forge y Fabric. Esencial para la estabilidad moderna. |
| [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib) | Alex's Mobs, Mutant Monsters, TaCZ, Zombies Reworked | — | Librería central para animaciones avanzadas de entidades. Sin ella, muchos mobs perderían sus movimientos realistas. |
| [Citadel](https://www.curseforge.com/minecraft/mc-mods/citadel) | Alex's Mobs | — | Gestiona entidades complejas, permitiendo comportamientos avanzados y colisiones precisas. |
| [Puzzles Lib](https://www.curseforge.com/minecraft/mc-mods/puzzles-lib) | Mutant Monsters, Held Item Tooltips, Pick Up Notifier, Leaves Be Gone, Respawning Animals | — | Colección de utilidades limpias y eficientes por Fuzs. Reduce el código repetido en múltiples mods. |
| [Sophisticated Core](https://www.curseforge.com/minecraft/mc-mods/sophisticated-core) | Sophisticated Backpacks, Sophisticated Storage | — | Núcleo compartido que habilita las funcionalidades avanzadas de la serie Sophisticated. No funcional por sí solo. |
| [Cloth Config API](https://www.curseforge.com/minecraft/mc-mods/cloth-config) | Embeddium, ModernFix, ImmediatelyFast, KubeJS | — | Proporciona menús de configuración integrados y limpios en el juego. |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | The Graveyard, TaCZ mods | — | Añade slots personalizables de accesorios (linterna táctica, cartucheras, etc.). Fundamental para inmersión táctica. |
| [Selene (Moonlight Lib)](https://www.curseforge.com/minecraft/mc-mods/selene) | Farmer’s Delight | — | Librería de MehVahdJukaar para gestionar entidades, bloques y recetas de forma eficiente. |
| [CorgiLib](https://www.curseforge.com/minecraft/mc-mods/corgilib) | Enhanced Celestials, Black Moon, Horde Moon | — | Base técnica para eventos lunares y cambios celestiales. |
| [Data Anchor](https://www.curseforge.com/minecraft/mc-mods/data-anchor) | Enhanced Celestials, Peaceful/Black/Horde Moon | CorgiLib | Extiende CorgiLib para manejar datos personalizados de lunas y eventos sin romper mundos guardados. |
| [CreativeCore](https://www.curseforge.com/minecraft/mc-mods/creativecore) | AmbientSounds, ItemPhysic, EnhancedVisuals | — | Librería de CreativeMD para gráficos, sonidos y efectos visuales avanzados. |
| [CoroUtil](https://www.curseforge.com/minecraft/mc-mods/coroutil) | Zombie Awareness, Enhanced AI | — | Fundación para IA compleja, detección sensorial y comportamientos basados en entorno. |
| [InsaneLib](https://www.curseforge.com/minecraft/mc-mods/insanelib) | Enhanced AI | CoroUtil | Extensión de CoroUtil que añade funciones avanzadas para IA adaptativa. |
| [ClockworkLib](https://www.curseforge.com/minecraft/mc-mods/clockworklib) | Zombies Reworked | — | Librería específica para ASEStefan que soporta lógica de animación y comportamiento zombi. |
| [Framework](https://www.curseforge.com/minecraft/mc-mods/framework) | Catalogue | — | Librería de MrCrayfish para integración de inventarios y menús personalizados. |
| [Atlas Lib](https://www.curseforge.com/minecraft/mc-mods/atlas-lib) | The Hordes | — | Herramientas para gestionar eventos masivos de enemigos. |
| [DreamCasLib](https://www.curseforge.com/minecraft/mc-mods/dreamcaslib) | Mutants Plus | — | Librería para angrymutantendermanz que extiende funcionalidades de Mutant Monsters. |
| [Almanac Lib](https://www.curseforge.com/minecraft/mc-mods/almanac-lib) | Let Me Despawn | — | Permite control avanzado sobre la desaparición de ítems en el mundo. |
| [EpheroLib](https://www.curseforge.com/minecraft/mc-mods/epherolib) | Croptopia | — | Librería de utilidades para agricultura y recetas. |
| [Nirvana Library](https://www.curseforge.com/minecraft/mc-mods/nirvana-library) | Loot Beams: Refork | — | Base para efectos visuales de botín, como rayos al abrir cofres. |
| [Iceberg](https://www.curseforge.com/minecraft/mc-mods/iceberg) | Varios mods modernos | — | Gestiona eventos del juego y configuraciones comunes. Mejora compatibilidad. |
| [Collective](https://www.curseforge.com/minecraft/mc-mods/collective) | Stack Refill, Cupboard | — | Librería modular de Serilum para pequeñas mejoras de jugabilidad. |
| [Placebo](https://www.curseforge.com/minecraft/mc-mods/placebo) | Storage Drawers, FastSuite | — | Utilidades esenciales para mods de Shadows_of_Fire. |
| [Silent Lib](https://www.curseforge.com/minecraft/mc-mods/silent-lib) | — | — | Librería heredada. Mantenida por compatibilidad. |
| [Balm](https://www.curseforge.com/minecraft/mc-mods/balm) | Waystones | — | Librería de BlayTheNinth para interfaces y recetas. |
| [Library Ferret](https://www.curseforge.com/minecraft/mc-mods/library-ferret-forge) | — | — | Librería específica para jtl_elisa, usada en generación de contenido. |
| [GlitchCore](https://www.curseforge.com/minecraft/mc-mods/glitchcore) | — | — | Librería experimental con funciones genéricas. |
| [Kotlin for Forge](https://www.curseforge.com/minecraft/mc-mods/kotlin-for-forge) | — | — | Permite ejecutar mods escritos en Kotlin. |
| [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino) | KubeJS | — | Motor de JavaScript que permite a KubeJS ejecutar scripts. |
| [Common Network](https://www.curseforge.com/minecraft/mc-mods/common-network) | — | — | Unifica el sistema de red entre mods para evitar conflictos. |
| [Fzzy Config](https://www.curseforge.com/minecraft/mc-mods/fzzy-config) | — | — | Alternativa moderna a Cloth Config. |
| [YetAnotherConfigLib (YACL)](https://www.curseforge.com/minecraft/mc-mods/yacl) | — | — | Librería de configuración con menús visuales limpios. |
| [Berezka's library](https://www.curseforge.com/minecraft/mc-mods/berezka-library) | The Lost City | — | Librería necesaria para The Lost City de Berezka. |

##### ⚡ Rendimiento y Optimización

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Embeddium](https://www.curseforge.com/minecraft/mc-mods/embeddium) | — | Fork de Sodium para Forge. Mejora drásticamente los FPS. |
| [Chloride](https://www.curseforge.com/minecraft/mc-mods/chloride) | Embeddium | Añade funciones avanzadas a Embeddium, como mejoras en iluminación. |
| [ModernFix](https://www.curseforge.com/minecraft/mc-mods/modernfix) | Architectury API | Reduce uso de RAM y acelera carga de mundos. |
| [FerriteCore](https://www.curseforge.com/minecraft/mc-mods/ferritecore) | — | Elimina datos innecesarios de objetos, reduciendo memoria. |
| [ImmediatelyFast](https://www.curseforge.com/minecraft/mc-mods/immediatelyfast) | Cloth Config API | Optimiza renderizado de texto y UI. |
| [Entity Culling](https://www.curseforge.com/minecraft/mc-mods/entityculling) | — | No renderiza entidades fuera del campo de visión. |
| [Dynamic FPS](https://www.curseforge.com/minecraft/mc-mods/dynamic-fps) | — | Reduce recursos al minimizar la ventana. |
| [FPS Reducer](https://www.curseforge.com/minecraft/mc-mods/fps-reducer) | — | Baja los FPS cuando el jugador está inactivo. |
| [Fastload](https://www.curseforge.com/minecraft/mc-mods/fastload) | — | Acelera la carga inicial del juego. |
| [FastSuite](https://www.curseforge.com/minecraft/mc-mods/fastsuite) | Placebo | Colección de optimizaciones ligeras para fluidez general. |
| [CullLessLeaves Reforged](https://www.curseforge.com/minecraft/mc-mods/culllessleaves-reforged) | — | Mejora renderizado de hojas en biomas densos. |
| [DEUF](https://www.curseforge.com/minecraft/mc-mods/deuf-duplicate-entity-uuid-fix) | — | Corrige errores críticos con UUIDs duplicados. |
| [Duplicationless](https://www.curseforge.com/minecraft/mc-mods/duplicationless) | — | Evita duplicación accidental de ítems. |

##### 🗺️ UI, Mapas y Herramientas

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Xaero's Minimap](https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap) | — | Minimapa con marcadores, waypoints y modo espía. |
| [Xaero's World Map](https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map) | — | Mapa interactivo del mundo entero. |
| [Xaero's Minimap & World Map - Waystones Compatibility](https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap-world-map-waystones-compability) | Xaero's Minimap, Xaero's World Map, Waystones | Integra Waystones como waypoints visibles. |
| [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) | — | Visualizador de recetas indispensable. |
| [JER](https://www.curseforge.com/minecraft/mc-mods/just-enough-resources-jer) | JEI | Muestra dónde encontrar minerales y estructuras. |
| [Catalogue](https://www.curseforge.com/minecraft/mc-mods/catalogue) | Framework | Explora todos los ítems del juego en un catálogo visual. |
| [Neat](https://www.curseforge.com/minecraft/mc-mods/neat) | — | Muestra la salud de los mobs encima de ellos. |
| [Aggro Indicator](https://www.curseforge.com/minecraft/mc-mods/aggroindicator) | — | Indica claramente qué criaturas te están atacando. |
| [JeremySeq's Damage Indicators](https://www.curseforge.com/minecraft/mc-mods/jeremyseq-damage-indicator) | — | Muestra números de daño flotantes al golpear. |
| [Held Item Tooltips](https://www.curseforge.com/minecraft/mc-mods/held-item-tooltips) | Puzzles Lib | Muestra en pantalla el nombre del ítem que sostienes. |
| [Pick Up Notifier](https://www.curseforge.com/minecraft/mc-mods/pick-up-notifier) | Puzzles Lib | Notificación visual al recoger ítems. |
| [Stack Refill](https://www.curseforge.com/minecraft/mc-mods/stack-refill) | Collective | Rellena automáticamente stacks desde tu inventario. |
| [Patchouli](https://www.curseforge.com/minecraft/mc-mods/patchouli) | TaCZ, Farmer’s Delight, The Graveyard | Sistema de libros guiados. |

##### 🌍 Generación del Mundo y Estructuras

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Terralith](https://www.curseforge.com/minecraft/mc-mods/terralith) | — | Transforma biomas vanilla en paisajes únicos y atmosféricos. |
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty) | TerraBlender | Añade +100 biomas nuevos. |
| [TerraBlender](https://www.curseforge.com/minecraft/mc-mods/terrablender) | — | Permite que múltiples mods de biomas coexistan. |
| [Repurposed Structures](https://www.curseforge.com/minecraft/mc-mods/repurposed-structures) | — | Reimagina estructuras vanilla con nuevos estilos y loot. |
| [The Lost Cities](https://www.curseforge.com/minecraft/mc-mods/the-lost-cities) | — | Ciudades post-apocalípticas abandonadas (McJty). |
| [The Lost City](https://www.curseforge.com/minecraft/mc-mods/the-lost-city) | Berezka's library | Ciudades abandonadas alternativas (Berezka). |
| [Underground Bunkers](https://www.curseforge.com/minecraft/mc-mods/underground-bunkers) | — | Bunkers militares subterráneos con suministros vitales. |
| [Modern Structures](https://www.curseforge.com/minecraft/mc-mods/modern-structures-mod) | — | Edificios urbanos modernos: apartamentos, gasolineras. |
| [Additional Structures](https://www.curseforge.com/minecraft/mc-mods/additional-structures) | — | Cabañas, graneros, torres de vigilancia. |
| [Shrines Structures](https://www.curseforge.com/minecraft/mc-mods/shrines-structures) | — | Santuarios místicos ocultos en biomas remotos. |
| [Farmers Structures](https://www.curseforge.com/minecraft/mc-mods/farmers-structures) | — | Granjas, molinos y silos rurales. |
| [Structure Gel API](https://www.curseforge.com/minecraft/mc-mods/structure-gel-api) | — | API para diseñar estructuras complejas sin conflictos. |
| [Large Ore Deposits](https://www.curseforge.com/minecraft/mc-mods/large-ore-deposits) | — | Minerales en grandes vetas, reduciendo minería tediosa. |
| [Immersive Weathering](https://www.curseforge.com/minecraft/mc-mods/immersive-weathering-forge) | — | El mundo envejece: hierro se oxida, madera se pudre. |
| [Lithosphere](https://www.curseforge.com/minecraft/data-packs/lithosphere) | — | *(Data Pack)* Mejora la generación subterránea con rocas y estratificación. |
| [Tectonic](https://www.curseforge.com/minecraft/data-packs/tectonic) | — | *(Data Pack)* Añade fallas geológicas y cuevas profundas realistas. |

##### 🎮 Jugabilidad y Mecánicas

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Sophisticated Backpacks](https://www.curseforge.com/minecraft/mc-mods/sophisticated-backpacks) | Sophisticated Core | Mochilas con inventario expandible y automatización. |
| [Sophisticated Storage](https://www.curseforge.com/minecraft/mc-mods/sophisticated-storage) | Sophisticated Core | Cofres y barriles con slots ilimitados y búsqueda. |
| [Storage Drawers](https://www.curseforge.com/minecraft/mc-mods/storage-drawers) | Placebo | Almacena recursos de forma visual y compacta. |
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight) | Selene | Sistema de cocina avanzado: fogones, cuchillos, comidas con efectos. |
| [Alex's Delight](https://www.curseforge.com/minecraft/mc-mods/alexs-delight) | Farmer’s Delight, Alex’s Mobs | Cocina con carne de mobs exóticos: grizzly, blobfish, etc. |
| [Corail Tombstone](https://www.curseforge.com/minecraft/mc-mods/corail-tombstone) | — | Al morir, tu inventario se guarda en una tumba. |
| [The Graveyard](https://www.curseforge.com/minecraft/mc-mods/the-graveyard-forge) | Curios API | Genera cementerios temáticos con criptas y mobs esqueléticos. |
| [Lootr](https://www.curseforge.com/minecraft/mc-mods/lootr) | — | Cada cofre es único por jugador. Ideal para servidores. |
| [Loot Integrations](https://www.curseforge.com/minecraft/mc-mods/loot-integrations) | — | Une tablas de botín de múltiples mods. |
| [Loot Integrations: The Graveyard](https://www.curseforge.com/minecraft/mc-mods/loot-integrations-the-graveyard) | Loot Integrations, The Graveyard | Integra loot de The Graveyard en otros mods. |
| [Loot Cities - TaC:Z and VPB Loot tables](https://www.curseforge.com/minecraft/mc-mods/loot-cities-loot-integration) | The Lost Cities, TaCZ | Añade armas y municiones de TaCZ al loot de The Lost Cities. |
| [Cupboard](https://www.curseforge.com/minecraft/mc-mods/cupboard) | Collective | Armario decorativo para utensilios de cocina. |
| [Respawning Animals](https://www.curseforge.com/minecraft/mc-mods/respawning-animals) | Puzzles Lib | Los animales no desaparecen del mundo. |
| [Leaves Be Gone](https://www.curseforge.com/minecraft/mc-mods/leaves-be-gone) | Puzzles Lib | Las hojas desaparecen al romper troncos. |
| [Let Me Despawn](https://www.curseforge.com/minecraft/mc-mods/let-me-despawn) | Almanac Lib | Controla cuándo desaparecen los ítems en el suelo. |
| [DespawnTweaker](https://www.curseforge.com/minecraft/mc-mods/despawntweaker) | — | Ajusta reglas de desaparición de entidades e ítems. |
| [DoesPotatoTick?](https://www.curseforge.com/minecraft/mc-mods/doespotatotick) | — | Corrige bug donde las patatas no crecen bajo tierra. |
| [The Flesh That Hates](https://www.curseforge.com/minecraft/mc-mods/the-flesh-that-hates) | — | Mecánicas de horror cósmico: carnes vivas, entidades corruptoras. |
| [Dusk](https://www.curseforge.com/minecraft/mc-mods/dusk) | — | Efectos visuales al anochecer… aunque aquí siempre es noche. |
| [Sona Survival 101](https://www.curseforge.com/minecraft/mc-mods/sona-survival-101) | — | Guía integrada de supervivencia para nuevas amenazas. |
| [GlobalPacks](https://www.curseforge.com/minecraft/mc-mods/globalpacks) | — | Permite activar resource/data packs globalmente. |

##### 👹 Mobs, IA y Combate

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Alex's Mobs](https://www.curseforge.com/minecraft/mc-mods/alexs-mobs) | GeckoLib, Citadel | +60 mobs únicos con IA compleja: cacatillo, blobfish, grizzly. |
| [Mutant Monsters](https://www.curseforge.com/minecraft/mc-mods/mutant-monsters) | GeckoLib, Puzzles Lib | Mobs vanilla mutados: esqueletos gigantes, creepers explosivos. |
| [Mutants Plus](https://www.curseforge.com/minecraft/mc-mods/mutants-buff) | DreamCasLib | Extensión con más mutaciones y variantes. |
| [Zombie Awareness](https://www.curseforge.com/minecraft/mc-mods/zombie-awareness) | CoroUtil | Zombis reaccionan al ruido y a la luz. |
| [Enhanced AI](https://www.curseforge.com/minecraft/mc-mods/enhanced-ai) | CoroUtil, InsaneLib | IA mejorada: evitan fuego, usan escaleras, coordinan ataques. |
| [AI Improvements](https://www.curseforge.com/minecraft/mc-mods/ai-improvements) | — | Optimiza IA sin cambiar comportamiento. |
| [Zombies Reworked](https://www.curseforge.com/minecraft/mc-mods/zombies-reworked-forge) | ClockworkLib | Zombies con animaciones realistas y comportamientos individuales. |
| [We Got Runners!](https://www.curseforge.com/minecraft/mc-mods/we-got-runners) | — | Algunos zombis corren hacia ti. |
| [Zombies More](https://www.curseforge.com/minecraft/mc-mods/zombie-more) | — | Variantes adicionales: zombis con armadura o armas. |
| [Resourceful Zombies](https://www.curseforge.com/minecraft/mc-mods/resourceful-zombies) | — | Droppean recursos útiles: carne podrida curable, herramientas. |
| [The Hordes](https://www.curseforge.com/minecraft/mc-mods/the-hordes) | Atlas Lib | Eventos de hordas masivas en puntos específicos. |
| [Enhanced Hordes](https://www.curseforge.com/minecraft/mc-mods/enhanced-hordes) | — | Sistema alternativo de hordas con más control. |
| [Horde Moon / Extreme Horde Moon / Black Moon / Peaceful Moon](https://www.curseforge.com/minecraft/mc-mods/horde-moon) | CorgiLib, Data Anchor | Lunas que desencadenan hordas, terror cósmico o treguas. |
| [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials) | CorgiLib, Data Anchor | Sistema central para lunas personalizadas. |
| [Extra Gore](https://www.curseforge.com/minecraft/mc-mods/extra-gore) | — | Efectos visuales sangrientos al dañar mobs. |
| [SmartBrainLib](https://www.curseforge.com/minecraft/mc-mods/smartbrainlib) | — | Nueva generación de IA basada en comportamientos modulares. |
| [Bocchium](https://www.curseforge.com/minecraft/mc-mods/bocchium) | — | Añade nuevos mobs de horror cósmico inspirados en SCP. |

##### 🔫 Armas y Horror

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [[TaCZ] Timeless and Classics Zero](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero) | GeckoLib, Citadel | Sistema realista de armas de fuego: recarga manual, municiones limitadas. |
| [Hoth's TaCZ Attributes](https://www.curseforge.com/minecraft/mc-mods/hoths-tacz-attributes) | TaCZ Zero | Añade stats RPG a las armas: precisión, cadencia, retroceso. |
| [[TaCZ] LesRaisins Append Pack](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-guns-lesraisins-append-pack) | TaCZ Zero | Añade armas francesas: FAMAS, P90, etc. |
| [[TACZ] Enchanted Arsenal](https://www.curseforge.com/minecraft/mc-mods/enchanted-arsenal) | TaCZ Zero | Armas encantadas dentro del sistema TaCZ: rifles que ralentizan, etc. |
| [THE UNDEAD REVAMPED](https://www.curseforge.com/minecraft/mc-mods/theundead) | — | Rediseño completo de texturas y sonidos de zombis vanilla. |
| [Horror Elements mod](https://www.curseforge.com/minecraft/mc-mods/horror-elements-mod) | — | Susurros, sombras que te siguen, puertas que se cierran solas. |
| [Eternal Nights (Only Night)](https://www.curseforge.com/minecraft/mc-mods/eternal-nights-only-night) | — | **El corazón del modpack**: el sol nunca vuelve a salir. |
| [Fungal Infection:Spore](https://www.curseforge.com/minecraft/mc-mods/fungal-infection-spore) | — | Infección fúngica que se propaga; los infectados te persiguen. |
| [Explosive Enhancement: Reforged](https://www.curseforge.com/minecraft/mc-mods/explosive-enhancement-reforged) | — | Mejoras visuales y sonoras en explosiones. |
| [Zombie Survival Kit](https://www.curseforge.com/minecraft/mc-mods/zombie-survival-kit) | — | Kit inicial de supervivencia contra zombis. |
| [Zombie Siege (LootTables) TacZ](https://www.curseforge.com/minecraft/mc-mods/zombie-siege-loottables-tacz) | TaCZ | Tablas de botín personalizadas para asedios zombi. |

##### 🍲 Cocina y Agricultura

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight) | Selene | Base del sistema de cocina. |
| [Croptopia](https://www.curseforge.com/minecraft/mc-mods/croptopia) | EpheroLib | +50 cultivos del mundo real: tomate, arroz, café... |

##### 🔊 Sonido e Inmersión

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [AmbientSounds](https://www.curseforge.com/minecraft/mc-mods/ambientsounds) | CreativeCore | Sonidos ambientales dinámicos: viento, gritos lejanos. |
| [Sound Physics Remastered](https://www.curseforge.com/minecraft/mc-mods/sound-physics-remastered) | — | Física realista del sonido: eco, atenuación, dirección. |
| [Presence Footsteps](https://www.curseforge.com/minecraft/mc-mods/presence-footsteps-forge) | — | Sonidos de pasos realistas según el bloque. |
| [EnhancedVisuals](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals) | CreativeCore | Efectos visuales: sangre, niebla, distorsión al daño. |
| [ItemPhysic Full](https://www.curseforge.com/minecraft/mc-mods/itemphysic) | CreativeCore | Ítems caen con física realista. |

##### 🧠 Animaciones y Modelos

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [playerAnimator](https://www.curseforge.com/minecraft/mc-mods/playeranimator) | — | Animaciones personalizadas del jugador al caminar, correr, atacar. |
| [Entity Model Features (EMF)](https://www.curseforge.com/minecraft/mc-mods/entity-model-features) | — | Personalización avanzada de modelos de entidades. |
| [Entity Texture Features (ETF)](https://www.curseforge.com/minecraft/mc-mods/entity-texture-features-fabric) | — | Texturas personalizadas por entidad, con soporte para mods. |
| [GeckoLib - Iris/Oculus Compat](https://www.curseforge.com/minecraft/mc-mods/geckoanimfix) | GeckoLib | Soluciona incompatibilidades con shaders. |

##### ⚙️ Scripting y Personalización

| Nombre del mod | Dependencias | Descripción breve |
|---|---|---|
| [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) | Rhino, Architectury API | Permite personalizar recetas, eventos, loot con JavaScript. |
| [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino) | — | Motor JavaScript para KubeJS. |

---

#### 🎨 II. Resource Packs (`.zip` en `resourcepacks`)

⚠️ No son mods. Solo afectan texturas, modelos o sonidos.

| Nombre | Descripción breve |
|---|---|
| [Hellim's 3D Blocks](https://www.curseforge.com/minecraft/texture-packs/hellims-3d-blocks) | Texturas 3D para bloques estándar con profundidad. |
| [Hellim's Glowing Textures](https://www.curseforge.com/minecraft/texture-packs/hellims-glowing-textures) | Brillo a bloques e ítems clave. Útil en oscuridad. |
| [Hellim's Dark Mode](https://www.curseforge.com/minecraft/texture-packs/hellims-dark-mode) | Interfaz de menús oscura. Reduce fatiga visual. |
| [Fresh Animations](https://www.curseforge.com/minecraft/texture-packs/fresh-animations) | Animaciones fluidas al caminar, minar o atacar. |
| [Fresh Animations: Extensions](https://www.curseforge.com/minecraft/texture-packs/fresh-animations-extensions) | Extiende Fresh Animations con más movimientos. |
| [Farm 3D](https://www.curseforge.com/minecraft/texture-packs/farm-3d) | Cultivos y plantas en 3D. |
| [Better Ores 3D](https://www.curseforge.com/minecraft/texture-packs/better-ores-3d) | Minerales con texturas tridimensionales. |
| [Blue's Better Zombies](https://www.curseforge.com/minecraft/texture-packs/minecraft-better-zombies) | Mejoras visuales en zombis vanilla. |
| [The Graveyard - Terralith Compat](https://www.curseforge.com/minecraft/texture-packs/the-graveyard-terralith-compat) | Compatibilidad visual entre The Graveyard y Terralith. |
| [MoreMcmeta](https://www.curseforge.com/minecraft/mc-mods/moremcmeta) | Soporte avanzado para animaciones y texturas. |
| [MoreMcmeta Emissive](https://www.curseforge.com/minecraft/mc-mods/moremcmeta-emissive-forge) | Habilita texturas emisivas (brillo sin luz). |

---

#### 📜 III. Data Packs

⚠️ No son mods. Modifican recetas o eventos mediante JSON.

| Nombre | Descripción breve |
|---|---|
| [Dynamic Lights](https://www.curseforge.com/minecraft/data-packs/tschipcrafts-dynamic-lights) | Iluminación dinámica basada en ítems en mano. |
| [Spawn Animations](https://www.curseforge.com/minecraft/data-packs/spawn-animations) | Animaciones al reaparecer: humo, destello, sonido. |
| [Lithosphere](https://www.curseforge.com/minecraft/data-packs/lithosphere) | Mejora geología subterránea. |
| [Tectonic](https://www.curseforge.com/minecraft/data-packs/tectonic) | Añade fallas y cuevas profundas realistas. |

---

### 💀 Consejos para Sobrevivir en Eternal Dread

- **Lleva siempre una fuente de luz.** La noche es eterna, y la oscuridad es mortal.
- **Construye tu base cerca de un bunker subterráneo.** Son fuentes seguras de recursos tempranos.
- **El ruido atrae zombis.** Usa *Sound Physics* y *Presence Footsteps* para entrenar tu sigilo.
- **Las lunas no son decorativas.** Una *Horde Moon* puede arrasar tu base si no estás preparado.
- **Usa JEI y JER** para descubrir recetas de armas, defensas y comidas de supervivencia.
- **Guarda tu inventario en una tumba.** Si mueres, *Corail Tombstone* y *The Graveyard* te dan una segunda oportunidad.

---

### 🌐 ¿Dónde encontrar más?

- 🔗 **[CurseForge del modpack](https://www.curseforge.com/minecraft/modpacks/eternal-dread)**
- 💬 **Discord comunitario: [próximamente]**
- 🛠️ **¿Quieres personalizar?** Usa *KubeJS* y *Patchouli* para crear tus propias reglas.

> 🕯️ *"En la eterna oscuridad, cada sonido es una amenaza… y cada aliento, un milagro."*
> — Bienvenido a **Eternal Dread**.
