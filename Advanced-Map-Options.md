There are many more things you can do with these map configurations, this is one of the great benefits of having it coded in Java. Please note that these examples will have less documentation than the configuration explained above.

**Wait what? Why don't you guys just import the classes?** To make it more copy/paste friendly. Many people were submitting maps with this code in it without importing the classes.

## Attributes
You're able to define map configuration attributes in your map class file's constructer.

Your constructor looks something like this:

```java
    public SomeMap() {
        super.initiate(this);
        setDetails(name, fullName, creators, modes);
        setAllowBuild(false); // <-- Disables block breaking and placing!
    }
```

### Disable block breaking and placing
Add the following code to the constructor:
```java
    setAllowBuild(false);
```

### Set TDM play time
Add the following code to the constructor:
```java
    setTDMTime(10); // Sets play time to 10 minutes
```

### Disable certain item drops
Add the following code to the constructor:
```java
    disallowDrops(new Material[]{Material.STONE_SWORD, Material.STONE_AXE});
```
STONE_SWORD and STONE_AXE can obviously be replaced with the materials you want and you can add as many more as you like, separated by comma's. Materials can be found here: http://jd.bukkit.org/dev/apidocs/org/bukkit/Material.html 

## Inventory Utilities

### Colour leather armour according to team
Armour can be coloured according to a player's team by adding the following code before their armour is set:
```java
InvUtils.colourArmourAccordingToTeam(p, new ItemStack[]{LEATHER_HELMET, LEATHER_CHESTPLATE, LEATHER_PANTS, LEATHER_BOOTS});
```
LEATHER_HELMET, etc being the armour variables you defined. Make sure this is run before p.setBoots(), etc is called!

### Naming an item
An item can easily be named by running the following code before adding the item to their inventory:
```java
InvUtils.nameItem(IRON_SWORD, ChatColor.RED + "Blade of death!");
```
IRON_SWORD being the declared variable for an iron sword.

## Abilities / Effects
### Disable breaking of certain blocks
```java
    @EventHandler
    public void protection(org.bukkit.event.block.BlockBreakEvent event) {
        org.bukkit.Block b = event.getBlock();
        int mat = b.getTypeId();
        Location loc = b.getLocation();
        if (loc.getWorld().getName().equals(name)) {
            if (contains(loc, x1, x2, y1, y2, z1, z2) {
                if (mat == 43 || mat == 44 || mat == 35 || mat == 42
                        || mat == 49 || mat == 123 || mat == 69 || mat == 124) {

                    event.setCancelled(true);
                }
            }
        }
    }
```
This will disable the breaking block of these specific blocks.

Key:

mat - Get the block being hit

|| - Or operator

Again, these topics are more suited for people who have more of a clue what they're doing. If you would like to have this but don't know how to do it yourself, just leave a comment (using // <Text here> ) in the class file explaining what blocks you don't want them to be able to break.


### Setting an item's description (Naming items continued..)
Not only can you set the item's name, but you can also give it a description (lore). The description is basically shown where an enchantment would be shown.
```java
    ItemMeta egg_hypno = EGG_HYPNO.getItemMeta(); // Get the item's metadata
    egg_hypno.setDisplayName(ChatColor.BLUE + "Flash bang grenade"); // Set the name

    List<String> eggLore = new ArrayList<String>(); // ArrayList to store the lore
    eggLore.add(org.bukkit.ChatColor.BLUE + "Everyone's favourite item!"); // Lore (Description)
    egg_hypno.setLore(eggLore); // Set the lore
    EGG_HYPNO.setItemMeta(egg_hypno); // Set the metadata
```
You can also have multiple lines of lore. To add a new line just do 'lore.add("Stuff here");' on the line below the first one to add another line!

### Creating particles where a projectile hits
This can help create some oresome visual effects. I highly recommend people experiment with this if they're in the advanced category of people.
```java
    @EventHandler
    public void arrowBoom(org.bukkit.event.entity.ProjectileHitEvent event) {
        org.bukkit.entity.Entity arrow = event.getEntity();
        World world = Bukkit.getWorld(name);
        if (Utility.getArena().equals(name)) {
            if (arrow instanceof org.bukkit.entity.Arrow) {
                world.playEffect(arrow.getLocation(), org.bukkit.Effect.STEP_SOUND, 8);
            }
        }
    }
```
You can make this play any sort of particles, but you'll need to do your own research to find them. The example above makes a block breaking particle effect. The number defined at the end is the ID of the block, so in this case water. If you wanted a golden explosion, you would change that number to the ID of a gold block.

You may also notice the if statement that makes sure this is an arrow, you could change this to say snowballs, it's up to you!

### Prevent certain items from dropping on player death
This can help prevent player's inventory getting cluttered with useless (spawn kit) items.
```java
    @EventHandler
    public void death(org.bukkit.event.entity.PlayerDeathEvent event) {
        Player p = event.getEntity();

        for (ItemStack item : event.getDrops()) {
            Material mat = item.getType();

            if (mat == Material.IRON_SWORD
                    || mat == Material.BOW
                    || mat == Material.IRON_BOOTS
                    || mat == Material.IRON_LEGGINGS
                    || mat == Material.IRON_CHESTPLATE
                    || mat == Material.IRON_HELMET
                    || mat == Material.FISHING_ROD
                    || mat == Material.STONE_SPADE
                    || mat == Material.IRON_PICKAXE || mat == Material.ARROW
                    || mat == Material.BLAZE_ROD || mat == Material.SKULL_ITEM
                    || mat == Material.LEATHER_LEGGINGS
                    || mat == Material.LEATHER_BOOTS
                    || mat == Material.LEATHER_CHESTPLATE
                    || mat == Material.EMERALD || mat == Material.STONE_HOE) {

                item.setType(Material.AIR);
            }
        }
    }
```
This code here prevents a number of items from being dropped on death. (The '||' stands for 'OR')

### Making particles follow an entity (in this case an arrow)
```java
    public int particles;

    @EventHandler
    public void arrowParticles(org.bukkit.event.world.WorldLoadEvent event) {
        if (event.getWorld().getName().equals(name)) {
            particles = Bukkit.getScheduler().scheduleSyncRepeatingTask(plugin, new Runnable() {
                public void run() {
                    World world = Bukkit.getWorld(name);
                    if (Utility.getArena().equals(name)) {
                        for (org.bukkit.entity.Entity arrow : world.getEntities()) {
                            if (arrow != null) {
                                if (arrow instanceof org.bukkit.entity.Arrow) {
                                    world.playEffect(arrow.getLocation(), org.bukkit.Effect.SMOKE, 10);
                                }
                            }
                        }
                    }
                }
            }, 5L, 5L);
        }
    }

    @EventHandler
    public void cancelParticles(com.oresomecraft.OresomeBattles.events.BattleEndEvent event) {
        Bukkit.getScheduler().cancelTask(particles);
    }
```
This code will make a trail of smoke follow the arrow once it is fired. In fact, this code will create smoke around ALL loaded arrow entities in the world. To prevent this (if you don't want that happening), check out the code example below to automatically remove arrow entities.

### Automatically remove arrows
Getting lots of arrows everywhere? They can be automatically removed!
```java
    @EventHandler
    public void arrowAway(org.bukkit.event.entity.ProjectileHitEvent event) {
        org.bukkit.entity.Entity projectile = event.getEntity();
        Location loc = p.getLocation();
        org.bukkit.Block b = loc.getBlock();
        Material mat = b.getType();

        if (loc.getWorld().getName().equals(name)) {

            if (projectile instanceof org.bukkit.entity.Arrow) {
                org.bukkit.entity.Arrow a = (Arrow) p;
                a.remove();
            }
        }
    }
```

### I want stuff like the Grappling hook in my map! 

You can easily add that to your map! The code for all our abilities open source and can easily be accessed via this repo. Simply navigate to that classes configuration file and copy it! Be careful though, as many of these classes use imports, so make sure you're including the required imports!

[here]:https://github.com/OresomeCraft/OresomeBattles-Maps/wiki/Special-Abilities
Alternatively you can get a copy of most of the effects [here]