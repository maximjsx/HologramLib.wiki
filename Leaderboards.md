HologramLib provides built-in support for creating and managing dynamic leaderboards.

<img src="https://github.com/max1mde/HologramLib/blob/master/assets/leaderboard.png?raw=true" width="500">

## Basic Leaderboard Creation

### Simple Leaderboard
```java
Map<Integer, String> leaderboardData = new LinkedHashMap<>() {{
    put(1, "MaximDe:1000");
    put(2, "dream:950");
    put(3, "BastiGHG:500");
    put(4, "Wichtiger:400");
    // ... more entries
}};

LeaderboardHologram leaderboard = hologramManager.generateLeaderboard(
        location,
        leaderboardData,
        LeaderboardHologram.LeaderboardOptions.builder()
                .title("Top Players - Kills")
                .showEmptyPlaces(true)
                .scale(1.2f)
                .maxDisplayEntries(10)
                .suffix("kills")
                .topPlayerHead(true)
                .build()
);
```

### Option Details
- `title`: The header text of the leaderboard
- `showEmptyPlaces`: Whether to display unfilled positions
- `scale`: Size multiplier for the hologram (1 is default)
- `maxDisplayEntries`: Maximum number of entries to display
- `suffix`: Text to append after each score (like: "kills", "points" or "wins")
- `topPlayerHead`: Whether to display the #1 player's head
- `emptyPlacesLimit`: Maximum number of empty positions to show

## Updating Leaderboards

### Basic Update
```java
Map<Integer, String> updatedData = new LinkedHashMap<>();
// Add new data...

hologramManager.updateLeaderboard(
    leaderboard,
    updatedData,
    leaderboard.getOptions()
);
```

### Update with New Options
```java
LeaderboardHologram.LeaderboardOptions newOptions = LeaderboardHologram.LeaderboardOptions.builder()
    .title("New Title")
    .maxDisplayEntries(5)
    .build();

hologramManager.updateLeaderboard(
    leaderboard,
    updatedData,
    newOptions
);
```

## Data Format

### Entry Format
```java
// Format: "PlayerName:Score"
Map<Integer, String> data = new LinkedHashMap<>() {{
    put(1, "Player:1000");    // First place
    put(2, "Player:950");     // Second place
    put(3, "Player:900");     // Third place
}};
```

## Advanced Features

### Managing Components
```java
/* Access the text hologram component */
TextHologram textComponent = leaderboard.getTextHologram();

/* Example modification */
textComponent.setScale(3F, 3F, 3F).update();

/* Access the head hologram (if enabled) */
BlockHologram headComponent = leaderboard.getFirstPlaceHead();
```

### Removal and Cleanup
```java
/* Remove the entire leaderboard */
hologramManager.remove(leaderboard);

/* Remove individual components */
hologramManager.remove(leaderboard.getTextHologram());
hologramManager.remove(leaderboard.getFirstPlaceHead());
```

## Best Practices

1. **Data Management**
   - Keep data map sorted
   - Use LinkedHashMap for consistent ordering
   - Update periodically for real-time rankings

2. **Performance**
   ```java
   /* Update periodically instead of every change */ - Example:
   BukkitTask updateTask = Bukkit.getScheduler().runTaskTimer(
       plugin,
       () -> updateLeaderboard(leaderboard, getLatestData()),
       0L,
       20L * 30 // Update every 30 seconds
   );
   ```

## Related Topics
- [Creating Holograms](Creating-Holograms) for hologram creation
- [Animations](Animations) for text animation management
- [Hologram Management](Hologram-Management) for advanced hologram management