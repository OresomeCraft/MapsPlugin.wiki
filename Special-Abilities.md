This page has the snippets for all the special effects currently used on our maps! Feel free to copy them into your own maps!

### Grappling Hook
The grappling hook found in Casa de Perro.
```java

    @EventHandler(priority = EventPriority.NORMAL)
    public void fishing(org.bukkit.event.player.PlayerFishEvent event) {
        org.bukkit.event.player.PlayerFishEvent.State state = event.getState();
        Player p = event.getPlayer();
        ItemStack is = p.getItemInHand();
        Material mat = is.getType();
        Location loc = p.getLocation();
        if (loc.getWorld().getName().equals(name)) {
            if (mat == Material.FISHING_ROD) {
                if (state == State.IN_GROUND) {
                    p.launchProjectile(Snowball.class);
                }
            }
        }
    }

    @EventHandler(priority = EventPriority.NORMAL)
    public void grapple(org.bukkit.event.entity.ProjectileHitEvent event) {
        org.bukkit.entity.Entity proj = event.getEntity();
        Location hit = proj.getLocation();
        if (hit.getWorld().getName().equals(name)) {
            if (proj instanceof org.bukkit.entity.Snowball) {

                org.bukkit.entity.Snowball fish = (org.bukkit.entity.Snowball) proj;
                org.bukkit.entity.Entity shooter = fish.getShooter();

                if (shooter instanceof Player) {

                    Player p = (Player) shooter;
                    Location loc = p.getLocation();
                    ItemStack is = p.getItemInHand();
                    Material mat = is.getType();
                    if (mat == Material.FISHING_ROD) {
                        p.setFallDistance(0);
                        p.playSound(loc, org.bukkit.Sound.ARROW_HIT, 1, 1);

                        int hitx = hit.getBlockX();
                        int hity = hit.getBlockY();
                        int hitz = hit.getBlockZ();
                        int locx = loc.getBlockX();
                        int locy = loc.getBlockY();
                        int locz = loc.getBlockZ();
                        double co[] = new double[3];

                        if (hitx > locx) {
                            co[0] = 1.2;
                        } else if (hitx < locx) {
                            co[0] = -1.2;
                        } else if (hitx == locx) {
                            co[0] = 0;
                        }

                        if (hity > locy) {
                            co[1] = 1.4;
                        } else if (hity < locy) {
                            co[1] = -0.8;
                        } else if (hity == locy) {
                            co[1] = 0;
                        }

                        if (hitz > locz) {
                            co[2] = 1.2;
                        } else if (hitz < locz) {
                            co[2] = -1.2;
                        } else if (hitz == locz) {
                            co[2] = 0;
                        }

                        p.setVelocity(new org.bukkit.util.Vector(co[0], co[1], co[2]));

                    }
                }
            }
        }
    }
```


### Gun
The (in?)famous gun found on Wartown.
```java
    @SuppressWarnings("deprecation")
    @EventHandler(priority = EventPriority.NORMAL)
    public void gun(org.bukkit.event.player.PlayerInteractEvent event) {
        Player p = event.getPlayer();
        Location loc = p.getLocation();
        org.bukkit.event.block.Action a = event.getAction();
        ItemStack i = p.getItemInHand();
        Inventory inv = p.getInventory();
        Material tool = i.getType();
        final World world = loc.getWorld();
        String name = p.getName();

        if (battles.spectator.contains(name)) {
            event.setCancelled(true);
        } else {
            if (loc.getWorld().getName().equals(name)) {
                if (tool == Material.BLAZE_ROD) {
                    if (a == org.bukkit.event.block.Action.RIGHT_CLICK_AIR
                            || a == org.bukkit.event.block.Action.RIGHT_CLICK_BLOCK) {

                        if (inv.contains(Material.FLINT)) {
                            p.launchProjectile(org.bukkit.entity.Arrow.class);
                            world.playSound(loc, org.bukkit.Sound.COW_WALK, 10, 10);
                            ItemStack AMMO = new ItemStack(Material.FLINT, 1);
                            org.bukkit.inventory.meta.ItemMeta ammo = AMMO.getItemMeta();
                            ammo.setDisplayName(org.bukkit.ChatColor.BLUE + "Ammunition");
                            AMMO.setItemMeta(ammo);
                            inv.removeItem(AMMO);
                            p.updateInventory();
                        }
                    } else {
                        world.playSound(loc, org.bukkit.Sound.CLICK, 10, 10);
                    }
                }
            }
        }
    }
```


### Enderpearl bow
The enderbow used on Xenon. This can be used to shoot any projectile too!
```java
    @EventHandler
    public void onFireBow(org.bukkit.event.entity.EntityShootBowEvent event) {
        if (com.oresomecraft.OresomeBattles.BattleHandler.activeArena.equals(name)) {
            if (event.getEntityType() == org.bukkit.entity.EntityType.PLAYER) {
                Player player = (Player) event.getEntity();
                if (player.getInventory().contains(Material.ARROW)) {
                    event.setCancelled(true);
                    player.getInventory().removeItem(new ItemStack(Material.ARROW, 1));
                    player.launchProjectile(org.bukkit.entity.EnderPearl.class).setVelocity(event.getProjectile().getVelocity());
                } else {
                    event.setCancelled(true);
                }
            }
        }
    }
```


### Ice Hook
The Ice Hook found on Arctic
```java
    @EventHandler(priority = EventPriority.NORMAL)
    public void icePick(org.bukkit.event.player.PlayerInteractEvent event) {
        Player p = event.getPlayer();
        ItemStack i = p.getItemInHand();
        Material mat = i.getType();
        org.bukkit.event.block.Action a = event.getAction();
        Location loc = p.getLocation();

        ItemStack STONE_HOE = new ItemStack(Material.STONE_HOE, 1);
        org.bukkit.inventory.meta.ItemMeta stone_hoe = STONE_HOE.getItemMeta();
        stone_hoe.setDisplayName(org.bukkit.ChatColor.BLUE + "Ice hook");
        STONE_HOE.setItemMeta(stone_hoe);
        World world = Bukkit.getWorld(name);

        if (loc.getWorld().getName().equals(name)) {
            if (mat == Material.STONE_HOE) {
                if (a == org.bukkit.event.block.Action.LEFT_CLICK_BLOCK) {
                    org.bukkit.block.BlockFace f = event.getBlockFace();
                    Block b = event.getClickedBlock();
                    Material Bmat = b.getType();
                    if (Bmat == Material.STONE || Bmat == Material.ICE) {
                        if (f != org.bukkit.block.BlockFace.UP && f != org.bukkit.block.BlockFace.DOWN) {
                            p.setVelocity(new org.bukkit.util.Vector(0, 1, 0));
                            p.setFallDistance(0);
                            world.playEffect(b.getLocation(), org.bukkit.Effect.STEP_SOUND, 79);
                        }
                    }
                }
            }
        }
    }
```


### Nuke

The Nuke (Egg) found in Spire.

```java
    @EventHandler(priority = EventPriority.NORMAL)
    public void superEgg(org.bukkit.event.player.PlayerEggThrowEvent event) {
        org.bukkit.entity.Egg egg = event.getEgg();
        World w = egg.getWorld();
        Location location = egg.getLocation();

        if (location.getWorld().getName().equals(name)) {
            event.setHatching(true);
            w.createExplosion(location, 25);
            int strikes = 0;
            while (strikes < 20) {
                strikes++;
                w.strikeLightning(location);
            }
        }
    }
```


### Turrets
The Turrets found in Spire. (Stand on top of them, your arrows become explosive)

```java
    @EventHandler(priority = EventPriority.NORMAL)
    public void explodingArrow(org.bukkit.event.entity.ProjectileHitEvent event) {
        org.bukkit.entity.Entity projectile = event.getEntity();
        World w = projectile.getWorld();
        Location hit = projectile.getLocation();

        if (hit.getWorld().getName().equals(name)) {

            if (projectile instanceof org.bukkit.entity.Arrow) {
                org.bukkit.entity.Arrow arrow = (org.bukkit.entity.Arrow) projectile;
                org.bukkit.entity.Entity shooter = arrow.getShooter();
                Location l = shooter.getLocation();
                Block bl = l.getBlock();
                Block b = bl.getRelative(org.bukkit.block.BlockFace.DOWN, 2);
                Material mat = b.getType();

                if (shooter instanceof Player) {
                    Player p = (Player) shooter;
                    ItemStack is = p.getItemInHand();
                    Material i = is.getType();

                    if (i == Material.BOW && mat == Material.SPONGE) {
                        w.createExplosion(hit, 2);
                        Bukkit.getWorld(name).playEffect(arrow.getLocation(), org.bukkit.Effect.STEP_SOUND, 10);

                    }
                }
            }
        }
    }
```


### C4
The C4 found on Wartown

```java
    java.util.Map<Player, Block> placer = new java.util.HashMap<Player, Block>();
    java.util.Map<Block, Player> placerB = new java.util.HashMap<Block, Player>();

    @SuppressWarnings("deprecation")
    @EventHandler(priority = EventPriority.NORMAL)
    public void c4(org.bukkit.event.player.PlayerInteractEvent event) {

        Player p = event.getPlayer();
        Location loc = p.getLocation();
        org.bukkit.event.block.Action a = event.getAction();
        ItemStack i = p.getItemInHand();
        Material tool = i.getType();
        org.bukkit.block.BlockFace face = event.getBlockFace();
        Inventory inv = p.getInventory();
        String name = p.getName();

        if (!GameUtils.isSpectator(name)) {

            if (contains(loc, x1, x2, y1, y2, z1, z2)) {
                if (tool == Material.LEATHER) {

                    if (a == org.bukkit.event.block.Action.RIGHT_CLICK_BLOCK) {

                        Block b = event.getClickedBlock();
                        Block place = b.getRelative(face);

                        if (!placerB.containsValue(p)) {

                            place.setType(Material.BRICK);
                            p.playSound(loc, org.bukkit.Sound.STEP_GRAVEL, 1, 1);

                            placer.put(p, place);
                            placerB.put(place, p);

                        }
                    }

                }

                if (a == org.bukkit.event.block.Action.RIGHT_CLICK_AIR) {

                    if (placer.containsKey(p) && placerB.containsValue(p)) {

                        Block charge = placer.get(p);
                        Location chargeloc = charge.getLocation();
                        World w = charge.getWorld();
                        p.playSound(loc, org.bukkit.Sound.CLICK, 1, 1);
                        w.createExplosion(chargeloc, 4);

                        ItemStack LEATHER = new ItemStack(Material.LEATHER, 1);
                        org.bukkit.inventory.meta.ItemMeta leather = LEATHER.getItemMeta();
                        leather.setDisplayName(org.bukkit.ChatColor.BLUE + "C4");
                        LEATHER.setItemMeta(leather);

                        inv.removeItem(LEATHER);
                        p.updateInventory();
                        placer.remove(p);
                        placerB.remove(charge);

                    }
                }
            }
        }
    }

    @SuppressWarnings("deprecation")
    @EventHandler(priority = EventPriority.NORMAL)
    public void c4premature(org.bukkit.event.entity.ProjectileHitEvent event) {
        org.bukkit.entity.Projectile p = event.getEntity();
        World w = p.getWorld();
        World world = Bukkit.getWorld(name);
        if (event.getEntity().getWorld().getName().equals(name)) {
            if (p instanceof org.bukkit.entity.Arrow) {
                world.playEffect(p.getLocation(), org.bukkit.Effect.STEP_SOUND, 10);
            }
        }

        Location loc = p.getLocation();
        Block b = loc.getBlock();
        Block bD = b.getRelative(org.bukkit.block.BlockFace.DOWN);
        Block bU = b.getRelative(org.bukkit.block.BlockFace.UP);
        Block bE = b.getRelative(org.bukkit.block.BlockFace.EAST);
        Block bW = b.getRelative(org.bukkit.block.BlockFace.WEST);
        Block bN = b.getRelative(org.bukkit.block.BlockFace.NORTH);
        Block bS = b.getRelative(org.bukkit.block.BlockFace.SOUTH);

        ItemStack LEATHER = new ItemStack(Material.LEATHER, 1);
        org.bukkit.inventory.meta.ItemMeta leather = LEATHER.getItemMeta();
        leather.setDisplayName(org.bukkit.ChatColor.BLUE + "C4");
        LEATHER.setItemMeta(leather);

        if (contains(loc, x1, x2, y1, y2, z1, z2)) {

            if (placer.containsValue(b)) {
                Player own = placerB.get(b);
                Inventory i = own.getInventory();
                i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(b);

            } else if (placer.containsValue(bD)) {
                Player own = placerB.get(bD);
                Inventory i = own.getInventory();
                i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bD);

            } else if (placer.containsValue(bU)) {
                Player own = placerB.get(bU);
                Inventory i = own.getInventory();
                i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bU);

            } else if (placer.containsValue(bE)) {
                Player own = placerB.get(bE);
                Inventory i = own.getInventory();
                i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bE);

            } else if (placer.containsValue(bW)) {
                Player own = placerB.get(bW);
                // Inventory i = own.getInventory();
                // i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bW);

            } else if (placer.containsValue(bN)) {
                Player own = placerB.get(bN);
                Inventory i = own.getInventory();
                i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bN);

            } else if (placer.containsValue(bS)) {
                Player own = placerB.get(bS);
                // Inventory i = own.getInventory();
                // i.removeItem(LEATHER);
                own.updateInventory();
                w.createExplosion(loc, 4);
                placerB.remove(bS);

            }
        }
    }

```

