---
map_height_y: 3570
map_width_x: 3570
scale_pixels: 268
scale_pixels_range: 25
mapCalc1: 0.09328358208955223
---

> [!NOTE]- Quick Calculator  
> Map Height in Pixels: `INPUT[number:map_height_y]`  
> Map Width in Pixels: `INPUT[number:map_width_x]`  
> lat: `VIEW[{map_height_y} / 2][math]`  
> long: `VIEW[{map_width_x} / 2][math]`  
> How Many Pixels In Scale: `INPUT[number:scale_pixels]`  
> How Many Units in Scale: `INPUT[number:scale_pixels_range]`  
> Scale: `VIEW[1/({scale_pixels}/{scale_pixels_range})][math:mapCalc1]`



```leaflet  
id: MapCalcExample ### Must be unique with no spaces  
image: [[cave-min.png]] ### Link to the map image file. Do not add a ! in front of the image  

bounds: [[0,0], [3570, 3570]] ### Size of the map in px Height_y, Width_x. Ignore 0,0  
height: 850px ### Size of the leaflet embed in px on your screen  
width: 95% ### Size of the leaflet embed in your note  
lat: 1785 ### To center the map, make this half of the map height.  
long: 1785 ### To center the map, make this half of the map width.  
minZoom: -2.5 ### Controls how far away from the map you can zoom out. Hover over the target icon to see the current level.  
maxZoom: 1 ### Controls how far towards the map you can zoom in. Hover over the target icon to see the current level.  
defaultZoom: -1 ### Sets the default zoom level when the map loads. Hover over the target icon to see the current level.  
zoomDelta: 0.5 ### Adjust how much the zoom changes when you zoom in or out.  
unit: mi ### The value displayed when measuring so you know what type of unit is being measure.  
scale: 0.09328358208955223 ### Real units/px (resolution) of your map  
recenter: false  
darkmode: true ### marker

```



### Room-1
Room Features A large kiln and coal bin sit in the center of the room, and someone has scrawled "Run away!" in blood on the north wall
### Room-2
Monster 7 [Wight](Wight.md)
### Room-3
A set of demonic war masks hangs on the north wall, and someone has scrawled "You cannot kill it with swords" on the east wall

Monster: 3x [Ettin Skeleton](Ettin.md)

Hidden Treasure Locked Simple Wooden Chest (Open Lock DC 30, break DC 15; hard 5, 10 hp) 400 gp; Arcane Scroll (Acid Arrow (150 gp), Darkvision (150 gp)) (total 300 gp), Potion of Resist Cold (10) (300 gp), Potion of Resist Fire (10) (300 gp); hoard total 1300 gp

Trap
- **Trigger:** Magical proximity (the column of fire erupts when a creature enters the area; detect magic would reveal it).
    
- **Effect:** A column of divine fire smites intruders. All creatures in a 10’ radius must make a **Reflex save DC 17**.
    
    - **Failure:** Target takes **4d6 fire damage**.
        
    - **Success:** Target takes half damage.
        
- **Reset:** Automatic (the trap recharges after 1 round).
    
- **Detection:** A **DC 20 Intelligence check** (or Judge’s ruling with thief skills like _Find Trap_).
    
- **Disarming:** A **DC 20 Agility check** with appropriate thief skills (_Disable Trap_) or by magically dispelling/suppressing the ward. Failure by 5 or more may trigger the trap.
    
- **Appearance:** The floor is faintly scorched and etched with divine runes; clerics may recognize the mark of a sun god or fire god with a **DC 15 Knowledge of religion check**
### Room-4
Empty
### Room-5
[Dragon Skeleton](Dragon%20Skeleton.md)
### Room-6
Wide-Mouth Spiked Pit with Poisoned Spikes (DCC RPG)
- **Trigger:** Location (any creature stepping onto the trapdoor causes it to swing open).
    
- **Effect:** All creatures in a **10’ × 10’ area** must succeed on a **Reflex save DC 20** or fall into the pit.
    
- **Pit Depth:** 70 ft. fall = **7d6 damage** on impact.
    
- **Spikes:** Each falling creature is impaled on **1d4 spikes**, each spike attacks at **+8 melee**.
    
    - **Hit:** **1d4+5 damage** per spike.
        
    - **Poison:** Victims must save vs. poison (**Fort save DC 16**). Failure = **1d6 Agility damage**, second save 1 turn later = another **1d6 Agility damage**. (Modeled after giant wasp poison.)
        
- **Detection:** Thieves can attempt to detect with **Find Trap (DC 20)** or an **Intelligence check DC 20**.
    
- **Disarming / Bypass:**
    
    - Requires **Disable Trap (DC 20)** or clever ingenuity (jam the door, build a bridge, etc.).
        
    - A **hidden lock** mechanism can also hold the trap shut; opening it requires an **Open Locks (DC 20)** attempt.
        
- **Reset:** Manual—the pit must be reset by someone closing and locking the trapdoor.

Hidden Treasure Locked Iron Chest (Open Lock DC 30, break DC 28; hard 10, 60 hp) 80000 cp; Alexandrite (800 gp), Aquamarine (800 gp), Deep Blue Spinel (400 gp), Jasper (70 gp); Light Wooden Shield (Small) (+1 shield) (1153 gp), Potion of Barkskin (+2) (300 gp), Potion of Shield of Faith (+3) (300 gp); hoard total 4623 gp