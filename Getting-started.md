# First steps
---------------------------------------------------------------------
### Creating a hologram

> **Note**  
> Display.Billboard.CENTER = the hologram rotates to the player like a nametag (default value)<br>
> Display.Billboard.FIXED = The holograms rotation is fixed<br>
> Display.Billboard.VERTICAL = The hologram only rotates to the left and right (is horizontally fixed)<br>
> Display.Billboard.HORIZONTAL = The hologram only rotates up and down (is vertically fixed)<br>

```java
TextHologram hologram = new TextHologram("your_hologram_id")
                .setText(ChatColor.AQUA + "Hello world!")
                .addLine(ChatColor.RED + "Second line")
                .addLine("Third line")
                .addLine("Another line...") // You can add as many lines as you want
                .setBillboard(Display.Billboard.VERTICAL)
                .setTextShadow(true)
                .setBackgroundColor(Color.fromARGB(0/*Opacity*/, 255/*Red*/, 236/*Green*/, 222/*Blue*/)) // You can use the https://htmlcolorcodes.com/color-picker/ to get the RGB color you want!
                .spawn(location);
```

You can change the attributes of the hologram afterwards but you always **need** to call the TextHologram#**update()** method to apply the changes to the hologram

```java
hologram.setSize(0.5F,0.5F,0.5F); // The hologram is now 50% smaller
hologram.setSize(5,5,5); // And now 5 times bigger
hologram.addLine("Another hologram line");
hologram.update();
```

You can also kill the hologram what only kills the entity not the data in that TextHologram object
This means you can just call the TextHologram#spawn() method
```java
hologram.kill();
hologram.spawn(LOCATION);
```
---------------------------------------------------------------------
### Animations

**Text animation**
This animation changes the text content every _x_ ticks after _x_ ticks
```java
TextAnimation animation = new TextAnimation()
                        .addFrame(ChatColor.RED + "First frame")
                        .addFrame("Second frame")
                        .addFrame("Third frame\nSecond line")
                        .addFrame("Last frame");
```
Default values of speed and delay are 20 ticks (1 second)
You can change these values like that:
```java
animation.setDelay(20 * 5); // The animation starts after 5 seconds
animation.setSpeed(20 * 3); // The text gets updated every 3 seconds
```

**Apply the animation on a hologram**
> If the hologram already has an active animation the new one will be played and the previous cancelled
```java
HologramAPI.getHologramManager().applyAnimation(hologram, animation);
```

**Stop an animation**
```java
HologramAPI.getHologramManager().cancelAnimation(hologram);
```
---------------------------------------------------------------------

# Other

**Kill all holograms with same ID**
```java
HologramAPI.getHologramManager().removeAll("your_hologram_id");
```

Get all holograms with the same ID as a list
```java
List<TextHologram> test_holograms = HologramAPI.getHologramManager().getHologramsByID("your_hologram_id");
```