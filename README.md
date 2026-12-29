# CraftPix Restaurant

This small Defold top-down pixel art sample project shows how to create separate rooms and move between them.

Thanks to the collaboration betweeb the Defold Foundation and CraftPix the Restaurant Pixel Art Pack is made free for everyone and can be downloaded here:

[https://craftpix.net/freebies/free-fantasy-restaurant-kitchen-top-down-pixel-art-tileset/](https://craftpix.net/freebies/free-fantasy-restaurant-kitchen-top-down-pixel-art-tileset/)

![gameplay](docs/restaurant.gif)

## Run the game

Open `game.project` in Defold and choose **Project → Build**.

Use the `W`, `A`, `S`, `D` keys or the **arrow keys** to move around.

## How it works

The game loads one of the available rooms with player included. The [player.script](main/player.script) handles keyboard input and collisions. Adjust the `speed` property to change how fast the player moves.

The [door.go](main/door.go) game object allows to traverse between the rooms. The `proximity` trigger opens the door visually as you approach and closes it when you walk away. When you enter the smaller `doorway` trigger, [door.script](main/door.script) tells [room_loader.script](main/room_loader.script) to switch rooms using [collection proxies](https://defold.com/manuals/collection-proxy/).

![Kitchen door and player in Defold’s Outline, with the door script’s target_room set to exterior](docs/kitchen-door.png)

## Add your own room

You can add more rooms to the project, it might be a good learning opportunity.

1. Duplicate [kitchen.collection](main/kitchen.collection) as `pantry.collection` and set the new collection’s **Name** to `pantry`.
2. In [main.collection](main/main.collection), right-click `rooms` and choose **Add Component → Collection Proxy**. Set **Id** to `pantry` and **Collection** to `pantry.collection`.
3. In `kitchen.collection`, duplicate the door and move it to a spot the player can reach. In **Outline**, expand the new door and select its `door` script. In **Properties**, set `target_room` to the proxy ID (`pantry`).
4. In `pantry.collection`, set the door’s `target_room` to `kitchen` so you can walk back.

![The kitchen collection proxy selected under rooms in main.collection, with Collection set to /main/kitchen.collection](docs/collection-proxy.png)

## How Y sorting works

Each tilemap layer has a fixed Z value. It also contains `Layers` with a different assigned Z values. If a layer has higher Z, it appears in front of the player.

When the player walks e.g. to the top, the Y coordinate of the player increases and their Z decreases. After all collisions are resolved, in the `late_update()` in [player.script](main/player.script) we set the position of the player’s feet to  `pos.z = 0.8 - pos.y * 0.003`.

## Add objects to the tilemap

To place an object in the tilemap, don't forget about proper layer assignment. Choose the layer with such Y coordinate where the player should pass behind it. Use the formula to pick or create a layer with the corresponding Z. For example, `Y = 105` gives `Z = 0.485` for the `worktables` layer in [kitchen.tilemap](assets/tilemap/kitchen.tilemap).

![The worktables layer selected in the kitchen tilemap, with Z set to 0.485 in Properties](docs/worktables.png)

## Credits and licenses

CraftPix created the Restaurant Kitchen Pack in collaboration with the Defold Foundation and made it available to download for free to everyone.

The [CraftPix license](https://craftpix.net/file-licenses/) covers art packs:
- [Restaurant Kitchen tileset](https://craftpix.net/freebies/free-fantasy-restaurant-kitchen-top-down-pixel-art-tileset/)
- [Swordsman](https://craftpix.net/freebies/free-swordsman-1-3-level-pixel-top-down-sprite-character-pack/)
CraftPix has given the Defold Foundation explicit written permission to redistribute this artwork as part of this free sample.

The [MIT License](LICENSE) regards the sample code only.