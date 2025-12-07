
---

# 📦 Modpack Breakdown (1.20.1 - Forge)

> 📁 Este repositorio incluye **mods**, **resource packs** y **data packs**.  
> ⚠️ **Importante**: Algunos mods requieren librerías. ¡No las elimines!

---

## 📁 I. Mods (`.jar`)

### 🧱 Librerías y APIs

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Architectury API|No|Sí|ModernFix, KubeJS, Cloth Config|—|API multi-loader para desarrollo eficiente.|
|GeckoLib|No|Sí|Alex's Mobs, Ice and Fire, Mutant Monsters, TaCZ|—|Librería para animaciones de entidades.|
|Citadel|No|Sí|Alex's Mobs, Ice and Fire|—|Gestión avanzada de entidades.|
|Puzzles Lib|No|Sí|Mutant Monsters, Held Item Tooltips, Pick Up Notifier, Leaves Be Gone, Respawning Animals|—|Librería de utilidades por Fuzs.|
|Sophisticated Core|No|Sí|Sophisticated Backpacks, Sophisticated Storage|—|Núcleo común para la serie Sophisticated.|
|Cloth Config API|No|Sí|Embeddium, ModernFix, ImmediatelyFast, KubeJS|—|Sistema de menús de configuración.|
|Curios API|No|Sí|The Graveyard, TaCZ mods, Comforts|—|Slots de accesorios personalizados.|
|Selene (Moonlight Lib)|No|Sí|Farmer’s Delight, Comforts, Ice and Fire Delight|—|Librería para mods de MehVahdJukaar.|
|CorgiLib|No|Sí|Enhanced Celestials, Black Moon, Horde Moon|—|Librería para eventos lunares.|
|Data Anchor|No|Sí|Enhanced Celestials, Peaceful/Black/Horde Moon|CorgiLib|Gestión de datos lunares.|
|CreativeCore|No|Sí|AmbientSounds, ItemPhysic, EnhancedVisuals|—|Librería gráfica y de sonido.|
|CoroUtil|No|Sí|Zombie Awareness, Enhanced AI|—|Base para IA y comportamiento de mobs.|
|InsaneLib|Sí|Sí|Enhanced AI|CoroUtil|Librería complementaria para Enhanced AI.|
|ClockworkLib|No|Sí|Zombies Reworked|—|Librería para ASEStefan.|
|Framework|No|Sí|Catalogue|—|Librería de MrCrayfish.|
|Atlas Lib|No|Sí|The Hordes|—|Librería para smileycorp.|
|DreamCasLib|No|Sí|Mutants Plus|—|Librería para angrymutantendermanz.|
|Almanac Lib|No|Sí|Let Me Despawn|—|Librería para frikinjay.|
|EpheroLib|No|Sí|Croptopia|—|Librería para thethonk.|
|Nirvana Library|No|Sí|Loot Beams: Refork|—|Librería para Clefal15.|
|Iceberg|No|Sí|Varios mods modernos|—|Gestión de eventos y configuración.|
|Collective|No|Sí|Stack Refill, Cupboard|—|Librería de Serilum.|
|Placebo|No|Sí|Storage Drawers, FastSuite|—|Utilidades para mods de Shadows_of_Fire.|
|Silent Lib|No|Sí|Algunos mods antiguos|—|Librería heredada (poco usada aquí).|
|Balm|No|Sí|Waystones|—|Librería de BlayTheNinth.|
|Library Ferret|No|Sí|Better Villages|—|Librería para jtl_elisa.|
|GlitchCore|No|No|—|—|Librería experimental (poca documentación).|
|Kotlin for Forge|No|No|—|—|Permite mods escritos en Kotlin.|
|Rhino|No|Sí|KubeJS|—|Motor JavaScript para KubeJS.|
|Common Network|No|Sí|Algunos mods modernos|—|Networking unificado.|
|Fzzy Config|No|Sí|Algunos mods de fzzyhmstrs|—|Alternativa a Cloth Config.|
|YetAnotherConfigLib (YACL)|No|Sí|Algunos mods modernos|—|Otra librería de configuración.|

---

### ⚡ Rendimiento y Optimización

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Embeddium|No|No|—|—|Fork de Sodium para Forge (FPS).|
|Chloride|Sí|No|—|Embeddium|Añade funciones avanzadas a Embeddium.|
|ModernFix|Sí|No|—|Architectury API|Optimización de memoria y carga.|
|FerriteCore|No|No|—|—|Reduce uso de RAM por mods.|
|ImmediatelyFast|Sí|No|—|Cloth Config API|Acelera renderizado de texto/UI.|
|Entity Culling|No|No|—|—|No renderiza entidades fuera de vista.|
|Dynamic FPS|No|No|—|—|Reduce uso al minimizar ventana.|
|FPS Reducer|No|No|—|—|Baja FPS en inactividad (ahorro batería).|
|Fastload|No|No|—|—|Acelera carga inicial.|
|FastSuite|Sí|No|—|Placebo|Paquete de optimización de Shadows_of_Fire.|
|CullLessLeaves Reforged|No|No|—|—|Mejora renderizado de hojas.|
|DEUF|No|No|—|—|Corrige duplicación de UUIDs en entidades.|
|Duplicationless|No|No|—|—|Evita duplicación de items en cofres/muertes.|

---

### 🗺️ UI, Mapas y Herramientas

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Xaero's Minimap|No|Sí|Xaero's Waystones Compatibility|—|Minimapa avanzado.|
|Xaero's World Map|No|Sí|Xaero's Waystones Compatibility|—|Mapa del mundo interactivo.|
|Xaero's Minimap & World Map - Waystones Compatibility|Sí|No|—|Xaero's Minimap, Xaero's World Map, Waystones|Integra Waystones en los mapas.|
|JEI|No|Sí|JER, Patchouli, muchos mods|—|Visualizador de recetas.|
|JER|Sí|No|—|JEI|Muestra ubicación de recursos en el mundo.|
|Catalogue|Sí|No|—|Framework|Explorador de todos los items del juego.|
|Neat|No|No|—|—|HUD minimalista para salud de mobs.|
|Aggro Indicator|No|No|—|—|Muestra qué mobs te atacan.|
|JeremySeq's Damage Indicators|No|No|—|—|Números de daño sobre entidades.|
|Held Item Tooltips|Sí|No|—|Puzzles Lib|Tooltip del item en mano.|
|Pick Up Notifier|Sí|No|—|Puzzles Lib|Notificación al recoger items.|
|Stack Refill|Sí|No|—|Collective|Rellena stacks automáticamente.|
|Patchouli|No|Sí|TaCZ, Farmer’s Delight, The Graveyard|—|Sistema de libros guiados.|

---

### 🌍 Generación del Mundo y Estructuras

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Terralith|No|Sí|The Graveyard - Terralith Compat|—|Biomas y terreno mejorados.|
|Biomes O' Plenty|Sí|No|—|TerraBlender|+100 biomas nuevos.|
|TerraBlender|No|Sí|Biomes O' Plenty|—|Permite múltiples mods de biomas.|
|Repurposed Structures|No|Sí|Farmers Structures|—|Reescribe estructuras vanilla.|
|The Lost Cities|No|Sí|Loot Cities|—|Ciudades post-apocalípticas.|
|Underground Bunkers|No|No|—|—|Bunkers subterráneos con loot.|
|Modern Structures|No|No|—|—|Estructuras urbanas modernas.|
|Additional Structures|No|No|—|—|Estructuras decorativas.|
|Shrines Structures|No|No|—|—|Santuarios místicos.|
|Farmers Structures|Sí|No|—|Repurposed Structures (opcional)|Granjas y estructuras rurales.|
|Structure Gel API|No|Sí|Algunas estructuras personalizadas|—|API para generación de estructuras.|
|Large Ore Deposits|No|No|—|—|Minerales en vetas más grandes.|
|Immersive Weathering|No|No|—|—|El mundo se oxida, enmohece, etc.|

---

### 🎮 Jugabilidad y Mecánicas

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Sophisticated Backpacks|Sí|No|—|Sophisticated Core|Mochilas con inventario avanzado.|
|Sophisticated Storage|Sí|No|—|Sophisticated Core|Cofres y barriles mejorados.|
|Storage Drawers|Sí|No|—|Placebo|Almacenamiento compacto y visual.|
|Farmer's Delight|Sí|Sí|Alex's Delight, Ice and Fire Delight|Selene|Cocina, fogones, cultivos.|
|Alex's Delight|Sí|No|—|Farmer’s Delight, Alex’s Mobs|Recetas con mobs exóticos.|
|Ice and Fire Delight|Sí|No|—|Farmer’s Delight, Ice and Fire|Recetas con dragones.|
|Comforts|Sí|No|—|Curios API, Selene|Hamacas y sacos para dormir.|
|Corail Tombstone|No|Sí|Loot Integrations: The Graveyard|—|Tumbas con inventario al morir.|
|The Graveyard|Sí|Sí|Loot Integrations: The Graveyard|Curios API|Cementerios temáticos y tumbas.|
|Lootr|No|No|—|—|Cofres únicos por jugador.|
|Loot Integrations|No|Sí|Loot Integrations: The Graveyard|—|Integra loot de otros mods.|
|Loot Cities - TaC:Z and VPB Loot tables|Sí|No|—|The Lost Cities, TaCZ|Loot específico en ciudades.|
|Cupboard|Sí|No|—|Collective|Armario decorativo de cocina.|
|Respawning Animals|Sí|No|—|Puzzles Lib|Animales reaparecen en el mundo.|
|Leaves Be Gone|Sí|No|—|Puzzles Lib|Hojas desaparecen al romper troncos.|
|Let Me Despawn|Sí|No|—|Almanac Lib|Control sobre desaparición de items.|
|DespawnTweaker|No|No|—|—|Ajusta reglas de desaparición.|
|DoesPotatoTick?|No|No|—|—|Soluciona bug del crecimiento de patatas.|
|The Flesh That Hates|No|No|—|—|Mecánicas de horror cósmico.|
|Dusk|No|No|—|—|Efectos visuales al anochecer (poco documentado).|

---

### 👹 Mobs, IA y Combate

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Alex's Mobs|Sí|Sí|Alex's Delight|GeckoLib, Citadel|+60 mobs únicos con IA compleja.|
|Ice and Fire: Dragons|Sí|Sí|Ice and Fire Delight|GeckoLib, Citadel|Dragones, hipogrifos, bestias.|
|Mutant Monsters|Sí|No|—|GeckoLib, Puzzles Lib|Mobs vanilla mutados y gigantes.|
|Mutants Plus|Sí|No|—|DreamCasLib|Extensión no oficial de Mutant Monsters.|
|Zombie Awareness|Sí|No|—|CoroUtil|Zombies reaccionan a ruido/luz.|
|Enhanced AI|Sí|No|—|CoroUtil, InsaneLib|IA mejorada para mobs.|
|AI Improvements|No|No|—|—|IA más eficiente sin romper balance.|
|Zombies Reworked|Sí|No|—|ClockworkLib|Zombies más realistas.|
|We Got Runners!|No|No|—|—|Zombies que corren.|
|Zombies More|No|No|—|—|Variantes adicionales de zombies.|
|Resourceful Zombies|No|No|—|—|Zombies droppean recursos útiles.|
|The Hordes|Sí|No|—|Atlas Lib|Eventos de hordas masivas.|
|Enhanced Hordes|No|No|—|—|Sistema alternativo de hordas.|
|Horde Moon / Extreme Horde Moon / Black Moon / Peaceful Moon|Sí|Sí|Enhanced Celestials|CorgiLib, Data Anchor|Lunas que activan eventos.|
|Enhanced Celestials|Sí|Sí|Lunas temáticas|CorgiLib, Data Anchor|Sistema de lunas especiales.|
|Extra Gore|No|No|—|—|Efectos visuales sangrientos.|
|SmartBrainLib|No|Sí|Algunos mods modernos de IA|—|IA basada en comportamientos.|

---

### 🔫 Armas y Horror

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|[TaCZ] Timeless and Classics Zero|Sí|Sí|LesRaisins Append Pack, Enchanted Arsenal, Hoth's Attributes|GeckoLib, Citadel|Sistema realista de armas de fuego.|
|Hoth's TaCZ Attributes|Sí|No|—|TaCZ Zero|Añade stats RPG a las armas.|
|[TaCZ] LesRaisins Append Pack|Sí|No|—|TaCZ Zero|Armas adicionales (francesas).|
|[TACZ] Enchanted Arsenal|Sí|No|—|TaCZ Zero|Armas mágicas/enchantadas.|
|THE UNDEAD REVAMPED|No|No|—|—|Rediseño visual/sonoro de zombies.|
|Horror Elements mod|No|No|—|—|Susurros, sombras, terror psicológico.|
|Eternal Nights (Only Night)|No|No|—|—|El mundo siempre está en noche.|
|Fungal Infection:Spore|No|No|—|—|Infección fúngica que se propaga.|
|Explosive Enhancement: Reforged|No|No|—|—|Mejoras visuales y sonoras en explosiones.|

---

### 🍲 Cocina y Agricultura

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|Farmer's Delight|Sí|Sí|Alex's Delight, Ice and Fire Delight|Selene|Base de cocina y cultivos.|
|Croptopia|Sí|No|—|EpheroLib|+50 cultivos del mundo real.|
|Alex's Delight|Sí|No|—|Farmer’s Delight, Alex’s Mobs|Recetas con carne exótica.|
|Ice and Fire Delight|Sí|No|—|Farmer’s Delight, Ice and Fire|Platos con dragones.|

---

### 🔊 Sonido e Inmersión

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|AmbientSounds|Sí|No|—|CreativeCore|Sonidos ambientales dinámicos.|
|Sound Physics Remastered|No|No|—|—|Física avanzada de sonido (eco, atenuación).|
|Presence Footsteps|No|No|—|—|Sonidos realistas de pasos según el bloque.|

---

### ⚙️ Scripting y Personalización

|Nombre del mod|¿Tiene dependencia?|¿Otros mods dependen de él?|Mods que dependen de él|Mods que necesita|Descripción breve|
|---|---|---|---|---|---|
|KubeJS|Sí|No|—|Rhino, Architectury API|Scripting personalizado en JavaScript.|
|Rhino|No|Sí|KubeJS|—|Motor JavaScript para KubeJS.|

---

## 🎨 II. Resource Packs (`.zip` en `resourcepacks`)

> ⚠️ **No son mods**. Solo afectan texturas, modelos o sonidos. No tienen dependencias técnicas.

|Nombre|Descripción breve|
|---|---|
|Hellim's 3D Blocks|Texturas 3D para bloques estándar.|
|Hellim's Glowing Textures|Brillo en bloques/items específicos.|
|Hellim's Dark Mode|Interfaz oscura para menús.|
|Fresh Animations|Animaciones fluidas al caminar/minar.|
|Fresh Animations: Extensions|Extiende Fresh Animations con más movimientos.|
|Farm 3D|Cultivos y plantas en 3D.|
|Better Ores 3D|Minerales con texturas tridimensionales.|
|MoreMcmeta|Soporte para animaciones y texturas avanzadas.|
|MoreMcmeta Emissive|Habilita texturas emisivas (brillo sin luz).|

---

## 📜 III. Data Packs (en `datapacks` o incluidos en estructuras)

> ⚠️ **No son mods**. Modifican recetas, comportamientos o eventos mediante JSON.

|Nombre|Descripción breve|
|---|---|
|Dynamic Lights [Data Pack]|Iluminación dinámica basada en items en mano.|
|Spawn Animations [Data Pack]|Animaciones al reaparecer en el mundo.|

---

> 📌 **Notas finales**:
> 
> - Todas las **librerías** son obligatorias si usas los mods que dependen de ellas.
> - Los **resource/data packs** se pueden desactivar sin romper el juego.
> - Si falta contenido o el juego se cierra, revisa **dependencias faltantes**.

---
