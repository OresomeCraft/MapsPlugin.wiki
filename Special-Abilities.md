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

