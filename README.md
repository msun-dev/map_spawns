# map_spawns script

![SICK ICON](./brand_img.png)

CS2 script to cycle through player spawns on maps that are included in the Premier mode.
You can support it by leaving comment and *thumbs up* on the steam guide page for better visibility [steamcommuinty](https://steamcommunity.com/sharedfiles/filedetails/?id=3772403251)

## Installing

To install this script: 
- Get script by downloading raw file: (RMB > Save As) [raw git](https://raw.githubusercontent.com/msun-dev/map_spawns/refs/heads/main/map_spawns.cfg)
- Edit binds for aliases in the first 5 lines. Aliases explained below.
- Throw map_spawns.cfg in the `*cs2-directory*/game/csgo/cfg`
- Add `exec map_spawns` to the launch options. Or, if exists, add `exec map_spawns` to your autoexec
- Use your setup binds to cycle through maps

## Controls

- `next_spawn`: alias to cycle through spawns of the selected map 
- `prev_spawn`: alias to cycle back through spawns of the selected map
- `current_spawn`: alias to return to the last spawn
- `next_side`: alias to change side
- `next_map`: alias to cycle through maps

## Funny things

Dust2 has `info_player_*` entities defined in a way like entities in the maps that have Wingman mode. 
Seems like Valve wanted to make a Wingman mode for Dust2, but for some reasons they didn't release it.

Also Cache on CT side has 4 defined spawns and 5th one is pulled from the Casual mode spawns (like 15 of them which I didn't add :P)

## Reporting bugs

Write an issue or something...
