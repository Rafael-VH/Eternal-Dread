
# 🌑 Eternal Dread

Un mundo sumido en la oscuridad eterna... donde los muertos caminan y la desesperanza es tu única compañía.

![Minecraft 1.20.1](https://img.shields.io/badge/Minecraft-1.20.1-00a000?logo=minecraft)
![Forge 47.4.10](https://img.shields.io/badge/Forge-47.4.10-orange)
![Modpack 1.0](https://img.shields.io/badge/Modpack-1.0-blue)

**Temática**: Sobrevivencia en un mundo post-apocalíptico con noche permanente, hordas de zombis mejoradas, estructuras abandonadas y armamento realista.

---

## 📦 ¿Qué ofrece este modpack?

*Eternal Dread* transforma tu mundo de Minecraft en un infierno zombi constante. Con la noche eterna activada, los zombis nunca duermen, las lunas especiales desatan eventos horribles, los muertos se multiplican y evolucionan, y las estructuras ocultas guardan tanto recursos como peligros. Pero no estás indefenso: defiéndete con armas de fuego realistas, fortalezas impenetrables y sistemas de defensa automática. **Sobrevive… si puedes.**

---

## 📦 Modpack Breakdown (1.20.1 - Forge)

📁 Este repositorio incluye **mods**, **resource packs** y **data packs**.
⚠️ **Importante**: Algunos mods requieren librerías. ¡No las elimines!

---

### 📁 I. Mods (`.jar`)

#### 🧱 Librerías y APIs

| Nombre del mod | Mods que dependen de él | Mods que necesita | Descripción breve |
|----------------|-------------------------|-------------------|-------------------|
| [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api) | ModernFix, KubeJS, Cloth Config | — | API multi-loader creada por **shedaniel** que permite compatibilidad entre Forge y Fabric. Esencial para la estabilidad de mods modernos. |
| [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib) | Alex's Mobs, Mutant Monsters, TaCZ, Zombies Reworked | — | Librería central para animaciones avanzadas de entidades. Sin ella, muchos mobs perderían sus movimientos realistas y expresivos. Desarrollada por **Gecko**. |
| [Citadel](https://www.curseforge.com/minecraft/mc-mods/citadel) | Alex's Mobs | — | Gestiona entidades complejas, permitiendo comportamientos avanzados, colisiones precisas y memoria eficiente. Creada por **sbom_xela**. |
| [Puzzles Lib](https://www.curseforge.com/minecraft/mc-mods/puzzles-lib) | Mutant Monsters, Held Item Tooltips, Pick Up Notifier, Leaves Be Gone, Respawning Animals | — | Colección de utilidades limpias y eficientes por **Fuzs**. Reduce el código repetido y mejora la compatibilidad entre sus mods. |
| [Sophisticated Core](https://www.curseforge.com/minecraft/mc-mods/sophisticated-core) | Sophisticated Backpacks, Sophisticated Storage | — | Núcleo compartido que habilita las funcionalidades avanzadas de la serie Sophisticated. No es funcional por sí solo. Creado por **P3pp3rF1y**. |
| [Cloth Config API](https://www.curseforge.com/minecraft/mc-mods/cloth-config) | Embeddium, ModernFix, ImmediatelyFast, KubeJS | — | Proporciona menús de configuración integrados y limpios en el juego. Desarrollado por **shedaniel**. |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | The Graveyard, TaCZ mods | — | Añade slots personalizables de accesorios (linterna táctica, cartucheras, amuletos). Fundamental para inmersión táctica y rol. Por **TheIllusiveC4**. |
| [Selene (Moonlight Lib)](https://www.curseforge.com/minecraft/mc-mods/selene) | Farmer’s Delight | — | Librería de **MehVahdJukaar** para gestionar entidades, bloques y recetas de forma eficiente. Base de muchos mods agrícolas y de construcción. |
| [CorgiLib](https://www.curseforge.com/minecraft/mc-mods/corgilib) | Enhanced Celestials, Black Moon, Horde Moon | — | Base técnica para eventos lunares y cambios celestiales. Creada por **Corgi_Taco**, esencial para lunas temáticas. |
| [Data Anchor](https://www.curseforge.com/minecraft/mc-mods/data-anchor) | Enhanced Celestials, Peaceful/Black/Horde Moon | CorgiLib | Extiende CorgiLib para manejar datos personalizados de lunas y eventos sin romper mundos guardados. También por **Corgi_Taco**. |
| [CreativeCore](https://www.curseforge.com/minecraft/mc-mods/creativecore) | AmbientSounds, ItemPhysic, EnhancedVisuals | — | Librería de **CreativeMD** para gráficos, sonidos y efectos visuales avanzados. El núcleo de la inmersión audiovisual. |
| [CoroUtil](https://www.curseforge.com/minecraft/mc-mods/coroutil) | Zombie Awareness, Enhanced AI | — | Fundación para IA compleja, detección sensorial y comportamientos basados en entorno. Desarrollada por **Corosus**. |
| [InsaneLib](https://www.curseforge.com/minecraft/mc-mods/insanelib) | Enhanced AI | CoroUtil | Extensión de CoroUtil que añade funciones avanzadas para IA adaptativa. Por **Insane96**. |
| [ClockworkLib](https://www.curseforge.com/minecraft/mc-mods/clockworklib) | Zombies Reworked | — | Librería específica para **ASEStefan** que soporta lógica de animación y comportamiento zombi en *Zombies Reworked*. |
| [Framework](https://www.curseforge.com/minecraft/mc-mods/framework) | Catalogue | — | Librería de **MrCrayfish** para integración de inventarios y menús personalizados. |
| [Atlas Lib](https://www.curseforge.com/minecraft/mc-mods/atlas-lib) | The Hordes | — | Herramientas para gestionar eventos masivos de enemigos. Creada por **smileycorp**. |
| [DreamCasLib](https://www.curseforge.com/minecraft/mc-mods/dreamcaslib) | Mutants Plus | — | Librería para **angrymutantendermanz** que extiende funcionalidades de *Mutant Monsters*. |
| [Almanac Lib](https://www.curseforge.com/minecraft/mc-mods/almanac-lib) | Let Me Despawn | — | Permite control avanzado sobre la desaparición de ítems en el mundo. Por **frikinjay**. |
| [EpheroLib](https://www.curseforge.com/minecraft/mc-mods/epherolib) | Croptopia | — | Librería de utilidades para agricultura y recetas. Desarrollada por **thethonk**. |
| [Nirvana Library](https://www.curseforge.com/minecraft/mc-mods/nirvana-library) | Loot Beams: Refork | — | Base para efectos visuales de botín, como rayos al abrir cofres. Por **Clefal15**. |
| [Iceberg](https://www.curseforge.com/minecraft/mc-mods/iceberg) | Varios mods modernos | — | Gestiona eventos del juego y configuraciones comunes. Mejora compatibilidad y rendimiento. Por **Grend_G**. |
| [Collective](https://www.curseforge.com/minecraft/mc-mods/collective) | Stack Refill, Cupboard | — | Librería modular de **Serilum** para pequeñas mejoras de jugabilidad sin sobrecargar el juego. |
| [Placebo](https://www.curseforge.com/minecraft/mc-mods/placebo) | Storage Drawers, FastSuite | — | Utilidades esenciales para mods de **Shadows_of_Fire**. Añade funcionalidades comunes sin redundancia. |
| [Silent Lib](https://www.curseforge.com/minecraft/mc-mods/silent-lib) | — | — | Librería heredada por **SilentChaos512**. Mantenida por compatibilidad con mods antiguos. |
| [Balm](https://www.curseforge.com/minecraft/mc-mods/balm) | Waystones | — | Librería de **BlayTheNinth** para interfaces y recetas, usada en sus mods de calidad. |
| [Library Ferret](https://www.curseforge.com/minecraft/mc-mods/library-ferret-forge) | — | — | Librería específica para **jtl_elisa**, usada en generación de contenido personalizado. |
| [GlitchCore](https://www.curseforge.com/minecraft/mc-mods/glitchcore) | — | — | Librería experimental por **TheAdubbz** con funciones genéricas para desarrollo rápido. |
| [Kotlin for Forge](https://www.curseforge.com/minecraft/mc-mods/kotlin-for-forge) | — | — | Permite ejecutar mods escritos en Kotlin. Esencial para compatibilidad con ciertos proyectos modernos. |
| [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino) | KubeJS | — | Motor de JavaScript que permite a **KubeJS** ejecutar scripts personalizados. Por **LatvianModder**. |
| [Common Network](https://www.curseforge.com/minecraft/mc-mods/common-network) | — | — | Unifica el sistema de red entre mods para evitar conflictos. Por **Mysticdrew**. |
| [Fzzy Config](https://www.curseforge.com/minecraft/mc-mods/fzzy-config) | — | — | Alternativa moderna y ligera a Cloth Config. Por **fzzyhmstrs**. |
| [YetAnotherConfigLib (YACL)](https://www.curseforge.com/minecraft/mc-mods/yacl) | — | — | Librería de configuración con menús visuales limpios y accesibles. |
| [Berezka's library](https://www.curseforge.com/minecraft/mc-mods/berezka-library) | The Lost City | — | Librería necesaria para *The Lost City* de **Berezka**. Permite generación de estructuras únicas. |
| [ForgeEndertech](https://www.curseforge.com/minecraft/mc-mods/forgeendertech) | Large Ore Deposits | — | Librería de **EnderLanky** que extiende funcionalidades técnicas para generación y minería eficiente. |

#### ⚡ Rendimiento y Optimización

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Embeddium](https://www.curseforge.com/minecraft/mc-mods/embeddium) | — | Fork de Sodium para Forge, desarrollado por **FiniteReality**. Mejora drásticamente los FPS y reduce stutter. |
| [Chloride](https://www.curseforge.com/minecraft/mc-mods/chloride) | Embeddium | Añade funciones avanzadas a Embeddium, como mejoras en iluminación dinámica y renderizado. Por **SrRapero720**. |
| [ModernFix](https://www.curseforge.com/minecraft/mc-mods/modernfix) | Architectury API | Reduce uso de RAM, acelera carga de mundos y corrige memory leaks. Esencial para grandes modpacks. Por **embeddedt**. |
| [FerriteCore](https://www.curseforge.com/minecraft/mc-mods/ferritecore) | — | Elimina datos innecesarios de objetos, reduciendo memoria y mejorando el rendimiento. Por **malte0811**. |
| [ImmediatelyFast](https://www.curseforge.com/minecraft/mc-mods/immediatelyfast) | Cloth Config API | Optimiza renderizado de texto y UI, eliminando lag en menús. Por **RaphiMC**. |
| [Entity Culling](https://www.curseforge.com/minecraft/mc-mods/entityculling) | — | No renderiza entidades fuera del campo de visión, ahorrando recursos gráficos. Por **tr7zw**. |
| [Dynamic FPS](https://www.curseforge.com/minecraft/mc-mods/dynamic-fps) | — | Reduce recursos al minimizar la ventana o estar en menús. Por **juliand665**. |
| [FPS Reducer](https://www.curseforge.com/minecraft/mc-mods/fps-reducer) | — | Baja los FPS cuando el jugador está inactivo, ahorrando batería y CPU. Por **bre2el**. |
| [Fastload](https://www.curseforge.com/minecraft/mc-mods/fastload) | — | Acelera la carga inicial del juego eliminando pausas innecesarias. Por **StockiesLad**. |
| [FastSuite](https://www.curseforge.com/minecraft/mc-mods/fastsuite) | Placebo | Colección de optimizaciones ligeras para fluidez general, por **Shadows_of_Fire**. |
| [CullLessLeaves Reforged](https://www.curseforge.com/minecraft/mc-mods/culllessleaves-reforged) | — | Mejora renderizado de hojas en biomas densos, evitando pop-in. Por **ccr4ft3r**. |
| [DEUF](https://www.curseforge.com/minecraft/mc-mods/deuf-duplicate-entity-uuid-fix) | — | Corrige errores críticos con UUIDs duplicados que rompen mundos. Por **CAS_ual_TY**. |
| [Duplicationless](https://www.curseforge.com/minecraft/mc-mods/duplicationless) | — | Evita duplicación accidental de ítems en cofres o inventarios. Por **nArUTo**. |
| [Chunky (Forge/NeoForge)](https://www.curseforge.com/minecraft/mc-mods/chunky-pregenerator-forge) | — | Precarga mundos para evitar lag al explorar. Ideal para grandes estructuras o servidores. Por **pop4959**. |

#### 🗺️ UI, Mapas y Herramientas

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Xaero's Minimap](https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap) | — | Minimapa con marcadores, waypoints y modo espía. Esencial para navegación en un mundo hostil. Por **xaero96**. |
| [Xaero's World Map](https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map) | — | Mapa interactivo del mundo entero, actualizado en tiempo real. Por **xaero96**. |
| [Xaero's Minimap & World Map - Waystones Compatibility](https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap-world-map-waystones-compability) | Xaero's Minimap, Xaero's World Map, Waystones | Integra Waystones como waypoints visibles en los mapas. Por **ArcaneAlloy**. |
| [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) | — | Visualizador de recetas indispensable. Muestra cómo fabricar cualquier ítem. Por **mezz**. |
| [JER](https://www.curseforge.com/minecraft/mc-mods/just-enough-resources-jer) | JEI | Muestra en el mapa dónde encontrar minerales, estructuras y mobs raros. Por **way2muchnoise**. |
| [Catalogue](https://www.curseforge.com/minecraft/mc-mods/catalogue) | Framework | Explora todos los ítems del juego en un catálogo visual, sin salir del inventario. Por **MrCrayfish**. |
| [Neat](https://www.curseforge.com/minecraft/mc-mods/neat) | — | Muestra la salud de los mobs encima de ellos, crucial para combate táctico. Por **Vazkii**. |
| [Aggro Indicator](https://www.curseforge.com/minecraft/mc-mods/aggroindicator) | — | Indica claramente qué criaturas te están atacando, evitando sorpresas. Por **Raverbury**. |
| [JeremySeq's Damage Indicators](https://www.curseforge.com/minecraft/mc-mods/jeremyseq-damage-indicator) | — | Muestra números de daño flotantes al golpear, mejorando feedback visual. Por **JeremySeq**. |
| [Held Item Tooltips](https://www.curseforge.com/minecraft/mc-mods/held-item-tooltips) | Puzzles Lib | Muestra en pantalla el nombre del ítem que sostienes, útil en oscuridad. Por **Fuzs**. |
| [Pick Up Notifier](https://www.curseforge.com/minecraft/mc-mods/pick-up-notifier) | Puzzles Lib | Notificación visual al recoger ítems, evitando perder recursos. Por **Fuzs**. |
| [Stack Refill](https://www.curseforge.com/minecraft/mc-mods/stack-refill) | Collective | Rellena automáticamente stacks desde tu inventario (ej. flechas al disparar). Por **Serilum**. |
| [Patchouli](https://www.curseforge.com/minecraft/mc-mods/patchouli) | TaCZ, Farmer’s Delight, The Graveyard | Sistema de libros guiados integrados en el juego. Esencial para tutoriales y lore. Por **Vazkii**. |

#### 🌍 Generación del Mundo y Estructuras

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Terralith](https://www.curseforge.com/minecraft/mc-mods/terralith) | — | Transforma biomas vanilla en paisajes únicos y atmosféricos (desiertos rojos, montañas neblinosas). Por **Starmute**. |
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty) | TerraBlender | Añade +100 biomas nuevos, desde pantanos venenosos hasta bosques esporádicos. Por **Forstride**. |
| [TerraBlender](https://www.curseforge.com/minecraft/mc-mods/terrablender) | — | Permite que múltiples mods de biomas coexistan sin conflictos. Por **TheAdubbz**. |
| [Repurposed Structures](https://www.curseforge.com/minecraft/mc-mods/repurposed-structures) | — | Reimagina estructuras vanilla con nuevos estilos (templos abandonados, fortalezas zombi). Por **telepathicgrunt**. |
| [The Lost Cities](https://www.curseforge.com/minecraft/mc-mods/the-lost-cities) | — | Ciudades post-apocalípticas abandonadas generadas verticalmente. Ideal para loot temprano. Por **McJty**. |
| [The Lost City](https://www.curseforge.com/minecraft/mc-mods/the-lost-city) | Berezka's library | Ciudades abandonadas alternativas con estilo soviético y generación horizontal. Por **Berezka**. |
| [Underground Bunkers](https://www.curseforge.com/minecraft/mc-mods/underground-bunkers) | — | Bunkers militares subterráneos con suministros vitales: armas, comida, medicinas. Por **Aureljz**. |
| [Modern Structures](https://www.curseforge.com/minecraft/mc-mods/modern-structures-mod) | — | Edificios urbanos modernos: apartamentos, gasolineras, centros comerciales. Por **thobor123456**. |
| [Additional Structures](https://www.curseforge.com/minecraft/mc-mods/additional-structures) | — | Cabañas, graneros, torres de vigilancia y puestos de caza. Por **XxRexRaptorxX**. |
| [Shrines Structures](https://www.curseforge.com/minecraft/mc-mods/shrines-structures) | — | Santuarios místicos ocultos en biomas remotos, con loot y trampas. Por **silverminer007**. |
| [Farmers Structures](https://www.curseforge.com/minecraft/mc-mods/farmers-structures) | — | Granjas, molinos y silos rurales para expandir tu base agrícola. Por **BlackAuresArt**. |
| [Structure Gel API](https://www.curseforge.com/minecraft/mc-mods/structure-gel-api) | — | API para diseñar estructuras complejas sin conflictos de generación. Por **ModdingLegacy**. |
| [Large Ore Deposits](https://www.curseforge.com/minecraft/mc-mods/large-ore-deposits) | ForgeEndertech | Minerales en grandes vetas esféricas, reduciendo minería tediosa. Por **EnderLanky**. |
| [Immersive Weathering](https://www.curseforge.com/minecraft/mc-mods/immersive-weathering-forge) | — | El mundo envejece: hierro se oxida, madera se pudre, piedra se erosiona. Por **OrdanaryMods**. |
| [Lithosphere](https://www.curseforge.com/minecraft/data-packs/lithosphere) | — | (Data Pack) Mejora la generación subterránea con rocas y estratificación realista. Por **J4yzet**. |
| [Tectonic](https://www.curseforge.com/minecraft/data-packs/tectonic) | — | (Data Pack) Añade fallas geológicas y cuevas profundas realistas. Por **Apollo**. |

#### 🎮 Jugabilidad y Mecánicas

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Sophisticated Backpacks](https://www.curseforge.com/minecraft/mc-mods/sophisticated-backpacks) | Sophisticated Core | Mochilas con inventario expandible, filtros, automatización y soporte para upgrades. Por **P3pp3rF1y**. |
| [Sophisticated Storage](https://www.curseforge.com/minecraft/mc-mods/sophisticated-storage) | Sophisticated Core | Cofres y barriles con slots ilimitados, búsqueda y conectividad con redes de almacenamiento. |
| [Storage Drawers](https://www.curseforge.com/minecraft/mc-mods/storage-drawers) | Placebo | Almacena recursos de forma visual y compacta. Ideal para bases organizadas. Por **Texelsaur**. |
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight) | Selene | Sistema de cocina avanzado: fogones, cuchillos, comidas con efectos. Por **vectorwing**. |
| [Alex's Delight](https://www.curseforge.com/minecraft/mc-mods/alexs-delight) | Farmer’s Delight, Alex’s Mobs | Cocina con carne de mobs exóticos: grizzly, blobfish, cacatillo. Por **Baisylia**. |
| [Corail Tombstone](https://www.curseforge.com/minecraft/mc-mods/corail-tombstone) | — | Al morir, tu inventario se guarda en una tumba accesible. Puedes rezar para recuperarlo. Por **Corail_31**. |
| [The Graveyard](https://www.curseforge.com/minecraft/mc-mods/the-graveyard-forge) | Curios API | Genera cementerios temáticos con criptas, tumbas y mobs esqueléticos hostiles. Por **finallion_13**. |
| [Lootr](https://www.curseforge.com/minecraft/mc-mods/lootr) | — | Cada cofre es único por jugador. Ideal para servidores y evita el griefing. Por **Noobanidus**. |
| [Loot Integrations](https://www.curseforge.com/minecraft/mc-mods/loot-integrations) | — | Une tablas de botín de múltiples mods en una sola experiencia coherente. |
| [Loot Integrations: The Graveyard](https://www.curseforge.com/minecraft/mc-mods/loot-integrations-the-graveyard) | Loot Integrations, The Graveyard | Integra loot de The Graveyard en otros mods (como Lost Cities o TaCZ). |
| [Loot Cities - TaC:Z and VPB Loot tables](https://www.curseforge.com/minecraft/mc-mods/loot-cities-loot-integration) | The Lost Cities, TaCZ | Añade armas y municiones de TaCZ al loot de The Lost Cities. Por **ogTurnstone**. |
| [Cupboard](https://www.curseforge.com/minecraft/mc-mods/cupboard) | Collective | Armario decorativo para utensilios de cocina, integrado con Farmer’s Delight. |
| [Respawning Animals](https://www.curseforge.com/minecraft/mc-mods/respawning-animals) | Puzzles Lib | Los animales no desaparecen del mundo, asegurando recursos renovables. Por **Fuzs**. |
| [Leaves Be Gone](https://www.curseforge.com/minecraft/mc-mods/leaves-be-gone) | Puzzles Lib | Las hojas desaparecen al romper troncos, limpiando el bosque en tiempo real. |
| [Let Me Despawn](https://www.curseforge.com/minecraft/mc-mods/let-me-despawn) | Almanac Lib | Controla cuándo desaparecen los ítems en el suelo (útil para evitar lag). Por **frikinjay**. |
| [DespawnTweaker](https://www.curseforge.com/minecraft/mc-mods/despawntweaker) | — | Ajusta reglas de desaparición de entidades e ítems con precisión. Por **nArUTo**. |
| [DoesPotatoTick?](https://www.curseforge.com/minecraft/mc-mods/doespotatotick) | — | Corrige bug donde las patatas no crecen bajo tierra. Por **nArUTo**. |
| [The Flesh That Hates](https://www.curseforge.com/minecraft/mc-mods/the-flesh-that-hates) | — | Mecánicas de horror cósmico: carnes vivas, entidades corruptoras, cultos ocultos. Por **winvicc**. |
| [Dusk](https://www.curseforge.com/minecraft/mc-mods/dusk) | — | Efectos visuales al anochecer… aunque aquí siempre es noche. Añade atmósfera crepuscular constante. |
| [Sona Survival 101](https://www.curseforge.com/minecraft/mc-mods/sona-survival-101) | — | Guía integrada de supervivencia para nuevas amenazas, accesible desde el inventario. Por **Scarasol**. |
| [GlobalPacks](https://www.curseforge.com/minecraft/mc-mods/globalpacks) | — | Permite activar resource/data packs globalmente sin menú de selección. Por **JTK222**. |

#### 👹 Mobs, IA y Combate

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Alex's Mobs](https://www.curseforge.com/minecraft/mc-mods/alexs-mobs) | GeckoLib, Citadel | +60 mobs únicos con IA compleja: cacatillo, blobfish, grizzly, mantarraya. Por **sbom_xela**. |
| [Mutant Monsters](https://www.curseforge.com/minecraft/mc-mods/mutant-monsters) | GeckoLib, Puzzles Lib | Mobs vanilla mutados: esqueletos gigantes, creepers explosivos, zombis con escudos. Por **Fuzs**. |
| [Mutants Plus](https://www.curseforge.com/minecraft/mc-mods/mutants-buff) | DreamCasLib | Extensión con más mutaciones y variantes, incluyendo mobs de otros mods. Por **angrymutantendermanz**. |
| [Zombie Awareness](https://www.curseforge.com/minecraft/mc-mods/zombie-awareness) | CoroUtil | Zombis reaccionan al ruido (minado, pasos) y a la luz (corren hacia antorchas). Por **Corosus**. |
| [Enhanced AI](https://www.curseforge.com/minecraft/mc-mods/enhanced-ai) | CoroUtil, InsaneLib | IA mejorada: evitan fuego, usan escaleras, coordinan ataques en grupo. Por **Insane96**. |
| [AI Improvements](https://www.curseforge.com/minecraft/mc-mods/ai-improvements) | — | Optimiza IA sin cambiar comportamiento, reduciendo lag en hordas. Por **QueenOfMissiles**. |
| [Zombies Reworked](https://www.curseforge.com/minecraft/mc-mods/zombies-reworked-forge) | ClockworkLib | Zombies con animaciones realistas, comportamientos individuales y sonidos aterradores. Por **ASEStefan**. |
| [We Got Runners!](https://www.curseforge.com/minecraft/mc-mods/we-got-runners) | — | Algunos zombis corren hacia ti con velocidad aterradora. Por **punpanprolol**. |
| [Zombies More](https://www.curseforge.com/minecraft/mc-mods/zombie-more) | — | Variantes adicionales: zombis con armadura, armas o herramientas. Por **CaraAleatorio7**. |
| [Resourceful Zombies](https://www.curseforge.com/minecraft/mc-mods/resourceful-zombies) | — | Droppean recursos útiles: carne podrida curable, herramientas, incluso munición. Por **LordCoroln**. |
| [The Hordes](https://www.curseforge.com/minecraft/mc-mods/the-hordes) | Atlas Lib | Eventos de hordas masivas en puntos específicos (aldeas, bunkers). Por **smileycorp**. |
| [Enhanced Hordes](https://www.curseforge.com/minecraft/mc-mods/enhanced-hordes) | — | Sistema alternativo de hordas con más control y variedad de enemigos. Por **nojustgavin**. |
| [Horde Moon / Extreme Horde Moon / Black Moon / Peaceful Moon](https://www.curseforge.com/minecraft/mc-mods/horde-moon) | CorgiLib, Data Anchor | Lunas que desencadenan hordas, terror cósmico o treguas. Por **DraconicArcher**. |
| [Enhanced Celestials](https://www.curseforge.com/minecraft/mc-mods/enhanced-celestials) | CorgiLib, Data Anchor | Sistema central para lunas personalizadas, con eventos únicos por fase. Por **Corgi_Taco**. |
| [Extra Gore](https://www.curseforge.com/minecraft/mc-mods/extra-gore) | — | Efectos visuales sangrientos al dañar mobs: salpicaduras, miembros voladores. Por **Eruannie_9**. |
| [SmartBrainLib](https://www.curseforge.com/minecraft/mc-mods/smartbrainlib) | — | Nueva generación de IA basada en comportamientos modulares y adaptativos. Por **Scimiguy**. |
| [Bocchium](https://www.curseforge.com/minecraft/mc-mods/bocchium) | — | Añade nuevos mobs de horror cósmico inspirados en SCP, con mecánicas únicas. Por **nArUTo**. |

#### 🔫 Armas y Horror

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [[TaCZ] Timeless and Classics Zero](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero) | GeckoLib, Citadel | Sistema realista de armas de fuego: recarga manual, municiones limitadas, retroceso. Por **nekocrane**. |
| [Hoth's TaCZ Attributes](https://www.curseforge.com/minecraft/mc-mods/hoths-tacz-attributes) | TaCZ Zero | Añade stats RPG a las armas: precisión, cadencia, retroceso, durabilidad. Por **HoboftheHobby**. |
| [[TaCZ] LesRaisins Append Pack](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-guns-lesraisins-append-pack) | TaCZ Zero | Añade armas francesas y europeas: FAMAS, P90, MP5. Por **xjqshm**. |
| [[TACZ] Enchanted Arsenal](https://www.curseforge.com/minecraft/mc-mods/enchanted-arsenal) | TaCZ Zero | Armas encantadas dentro del sistema TaCZ: rifles que ralentizan, escopetas con splash damage. Por **maxinablender**. |
| [THE UNDEAD REVAMPED](https://www.curseforge.com/minecraft/mc-mods/theundead) | — | Rediseño completo de texturas y sonidos de zombis vanilla: más descompuestos, aterradores. Por **punpanprolol**. |
| [Horror Elements mod](https://www.curseforge.com/minecraft/mc-mods/horror-elements-mod) | — | Susurros aleatorios, sombras que te siguen, puertas que se cierran solas. Por **predator97427fr**. |
| [Eternal Nights (Only Night)](https://www.curseforge.com/minecraft/mc-mods/eternal-nights-only-night) | — | El corazón del modpack: el sol nunca vuelve a salir. Oscuridad permanente. Por **mmgmismasgames**. |
| [Fungal Infection:Spore](https://www.curseforge.com/minecraft/mc-mods/fungal-infection-spore) | — | Infección fúngica que se propaga; los infectados te persiguen y se multiplican. Por **the_harbinger69**. |
| [Explosive Enhancement: Reforged](https://www.curseforge.com/minecraft/mc-mods/explosive-enhancement-reforged) | — | Mejoras visuales y sonoras en explosiones: fuego, humo, ondas expansivas. Por **xylonity**. |
| [Zombie Survival Kit](https://www.curseforge.com/minecraft/mc-mods/zombie-survival-kit) | — | Kit inicial de supervivencia contra zombis: antorcha, cuchillo, pan, libro de consejos. Por **Scarasol**. |
| [Zombie Siege (LootTables) TacZ](https://www.curseforge.com/minecraft/mc-mods/zombie-siege-loottables-tacz) | TaCZ | Tablas de botín personalizadas para asedios zombi, con armas y medicinas. Por **DarthCreeper11**. |
| [Realistic Torches](https://www.curseforge.com/minecraft/mc-mods/realistic-torches) | — | Las antorchas se consumen con el tiempo y deben reemplazarse. Esencial en eterna oscuridad. Por **Chaosyr**. |

#### 🍲 Cocina y Agricultura

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight) | Selene | Base del sistema de cocina: fogones, cuchillos, comidas con efectos. Por **vectorwing**. |
| [Croptopia](https://www.curseforge.com/minecraft/mc-mods/croptopia) | EpheroLib | +50 cultivos del mundo real: tomate, arroz, café, ajo. Expande la agricultura realista. Por **thethonk**. |

#### 🔊 Sonido e Inmersión

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [AmbientSounds](https://www.curseforge.com/minecraft/mc-mods/ambientsounds) | CreativeCore | Sonidos ambientales dinámicos: viento, gritos lejanos, susurros en cuevas. Por **CreativeMD**. |
| [Sound Physics Remastered](https://www.curseforge.com/minecraft/mc-mods/sound-physics-remastered) | — | Física realista del sonido: eco en cuevas, atenuación con la distancia, dirección 3D. Por **henkelmax**. |
| [Presence Footsteps](https://www.curseforge.com/minecraft/mc-mods/presence-footsteps-forge) | — | Sonidos de pasos realistas según el bloque (madera, piedra, hierba). Por **Paint_Ninja**. |
| [EnhancedVisuals](https://www.curseforge.com/minecraft/mc-mods/enhancedvisuals) | CreativeCore | Efectos visuales: sangre, niebla, distorsión al daño, visión borrosa. Por **CreativeMD**. |
| [ItemPhysic Full](https://www.curseforge.com/minecraft/mc-mods/itemphysic) | CreativeCore | Ítems caen con física realista: rebotan, ruedan, se deslizan. Por **CreativeMD**. |

#### 🧠 Animaciones y Modelos

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [playerAnimator](https://www.curseforge.com/minecraft/mc-mods/playeranimator) | — | Animaciones personalizadas del jugador al caminar, correr, atacar o mirar. Por **KosmX**. |
| [Entity Model Features (EMF)](https://www.curseforge.com/minecraft/mc-mods/entity-model-features) | — | Personalización avanzada de modelos de entidades: tamaño, rotación, partes móviles. Por **Traben**. |
| [Entity Texture Features (ETF)](https://www.curseforge.com/minecraft/mc-mods/entity-texture-features-fabric) | — | Texturas personalizadas por entidad, con soporte para mods. Por **Traben**. |
| [GeckoLib - Iris/Oculus Compat](https://www.curseforge.com/minecraft/mc-mods/geckoanimfix) | GeckoLib | Soluciona incompatibilidades con shaders, manteniendo animaciones fluidas. Por **ElocinDev**. |
| [Oculus](https://www.curseforge.com/minecraft/mc-mods/oculus) | — | Soporte para shaders en Forge (reemplaza OptiFine). Esencial para Insanity Shader. Por **Asek3**. |

#### ⚙️ Scripting y Personalización

| Nombre del mod | Dependencias | Descripción breve |
|----------------|--------------|-------------------|
| [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) | Rhino, Architectury API | Permite personalizar recetas, eventos, loot y más con JavaScript. Por **LatvianModder**. |
| [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino) | — | Motor JavaScript que permite a KubeJS ejecutar scripts. |

---

### 🎨 II. Resource Packs (`.zip` en `resourcepacks`)

⚠️ **No son mods. Solo afectan texturas, modelos o sonidos.**

| Nombre | Descripción breve |
|--------|-------------------|
| [Hellim's 3D Blocks](https://www.curseforge.com/minecraft/texture-packs/hellims-3d-blocks) | Texturas 3D detalladas para bloques estándar, añadiendo profundidad y realismo visual. Ideal para construcciones inmersivas en un mundo oscuro. Por **edward_09_**. |
| [Hellim's Glowing Textures](https://www.curseforge.com/minecraft/texture-packs/hellims-glowing-textures) | Añade brillo sutil a bloques clave (como redstone, esmeralda o antorchas). Esencial para orientación en la eterna oscuridad. Por **DoCelikkol**. |
| [Hellim's Dark Mode](https://www.curseforge.com/minecraft/texture-packs/hellims-dark-mode) | Interfaz de menús completamente oscura, reduciendo fatiga visual y manteniendo la inmersión temática. Por **DoCelikkol**. |
| [Fresh Animations](https://www.curseforge.com/minecraft/texture-packs/fresh-animations) | Animaciones fluidas y realistas al caminar, minar, atacar o usar ítems. Da vida al jugador en un mundo hostil. Por **FreshLX**. |
| [Fresh Animations: Extensions](https://www.curseforge.com/minecraft/texture-packs/fresh-animations-extensions) | Extensión oficial que añade animaciones adicionales: correr, agacharse, nadar, y más. Por **FreshLX**. |
| [Farm 3D](https://www.curseforge.com/minecraft/texture-packs/farm-3d) | Cultivos y plantas con modelos 3D (trigo, zanahorias, etc.), integrándose perfectamente con *Farmer’s Delight*. Por **HeyCronus**. |
| [Better Ores 3D](https://www.curseforge.com/minecraft/texture-packs/better-ores-3d) | Minerales como hierro, oro y diamante con texturas tridimensionales que destacan en cuevas oscuras. Por **Marceus**. |
| [Blue's Better Zombies](https://www.curseforge.com/minecraft/texture-packs/minecraft-better-zombies) | Rediseño visual detallado de zombis vanilla: piel descompuesta, ropa rasgada, ojos vacíos. Aumenta el horror. Por **mrblueyeti**. |
| [Blue's Better Monsters](https://www.curseforge.com/minecraft/texture-packs/blues-better-monsters) | Mejoras visuales similares para esqueletos, creepers y otros mobs hostiles. Coherencia estética con el tema zombi. Por **mrblueyeti**. |
| [The Graveyard - Terralith Compat](https://www.curseforge.com/minecraft/texture-packs/the-graveyard-terralith-compat) | Asegura que las tumbas y estructuras de *The Graveyard* se integren visualmente con los biomas únicos de *Terralith*. Por **finallion_13**. |
| [[Moonsu] Better GUI for Sophisticated Backpacks](https://www.curseforge.com/minecraft/texture-packs/moonsu-better-gui-for-sophisticated-backpacks) | Interfaz mejorada y estilizada para las mochilas de *Sophisticated Backpacks*, más intuitiva y acorde al estilo oscuro del modpack. Por **Moongosu**. |
| [MoreMcmeta](https://www.curseforge.com/minecraft/mc-mods/moremcmeta) | Librería que habilita animaciones avanzadas, transparencias y efectos de partículas en resource packs. Requerida por varios packs visuales. Por **soir20**. |
| [MoreMcmeta Emissive](https://www.curseforge.com/minecraft/mc-mods/moremcmeta-emissive-forge) | Extensión de MoreMcmeta que permite texturas **emisivas** (brillan sin fuente de luz), crucial para ítems o bloques en la oscuridad total. Por **soir20**. |

---

### 📜 III. Data Packs

⚠️ **No son mods. Modifican recetas o eventos mediante JSON.**

| Nombre | Descripción breve |
|--------|-------------------|
| [Dynamic Lights](https://www.curseforge.com/minecraft/data-packs/tschipcrafts-dynamic-lights) | Los ítems en tu mano (antorcha, espada encantada, etc.) emiten luz dinámica en tiempo real. Vital cuando cada fuente de luz cuenta. Por **Tschipcraft**. |
| [Spawn Animations](https://www.curseforge.com/minecraft/data-packs/spawn-animations) | Animaciones espectaculares al reaparecer: humo, destellos, sonidos ambientales. Refuerza la narrativa de "renacer en el infierno". Por **Tschipcraft**. |
| [Lithosphere](https://www.curseforge.com/minecraft/data-packs/lithosphere) | Rediseña completamente la generación subterránea: capas de roca, vetas irregulares, cuevas estratificadas. El subsuelo se siente geológicamente realista. Por **J4yzet**. |
| [Tectonic](https://www.curseforge.com/minecraft/data-packs/tectonic) | Añade fallas tectónicas, grietas profundas y sistemas de cuevas verticales. Ideal para explorar bunkers o esconder fortalezas. Por **Apollo**. |

---

### 🎮 IV. Shaders (Opcional)

| Nombre | Descripción breve |
|--------|-------------------|
| [Insanity Shader](https://www.curseforge.com/minecraft/shaders/insanity-shader) | Shader de horror psicológico creado por **ElocinDev**. Incluye distorsiones visuales, sombras que se mueven, efectos de niebla dinámica y post-procesado que simula paranoia. **¡Usa con precaución!** Puede ser intenso. Perfecto para *Eternal Dread*. |

---

## 💀 Consejos para Sobrevivir en Eternal Dread

- **Lleva siempre una fuente de luz.** La noche es eterna, y la oscuridad es mortal.
- **Construye tu base cerca de un bunker subterráneo.** Son fuentes seguras de recursos tempranos.
- **El ruido atrae zombis.** Usa *Sound Physics* y *Presence Footsteps* para entrenar tu sigilo.
- **Las lunas no son decorativas.** Una *Horde Moon* puede arrasar tu base si no estás preparado.
- **Usa JEI y JER** para descubrir recetas de armas, defensas y comidas de supervivencia.
- **Guarda tu inventario en una tumba.** Si mueres, *Corail Tombstone* y *The Graveyard* te dan una segunda oportunidad.

---

## 🌐 ¿Dónde encontrar más?

🔗 [CurseForge del modpack](https://www.curseforge.com/minecraft/modpacks/eternal-dread)
💬 Discord comunitario: [próximamente]
🛠️ ¿Quieres personalizar? Usa **KubeJS** y **Patchouli** para crear tus propias reglas.

> 🕯️ *"En la eterna oscuridad, cada sonido es una amenaza… y cada aliento, un milagro."*
> — Bienvenido a **Eternal Dread**.
