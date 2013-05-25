This page has the snippets for all the special effects currently used on our maps! Feel free to copy them into your own maps!

### Grappling Hook
```java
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
            if (contains(loc, x1, x2, y1, y2, z1, z2)) {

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

This can be used to shoot any projectile too!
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