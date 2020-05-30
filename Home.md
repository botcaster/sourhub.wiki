Sourhub is a Minecraft plugin that creates a dynamic display wall make of blocks.

## Basic syntax
`sour [command] [font_size] [text_material] [background_material]`

`sour [command] [initial_value] [font_size] [text_material] [background_material]`

## Examples
### Count
`sour count_up 1 20 redstone_block glass`

`sour count_down 8 20 dirt air`

### Time
`sour time 20 redstone_block glass`

### Minecraft time
`sour mc_time 20 redstone_block glass`

### Get text from a nearby sign
`sour sign 20 redstone_block glass`

`sour sign_rotate 0 20 redstone_block glass`

### Count items from a nearby chest
`sour chest 20 redstone_block glass`

### Server Usages
`sour cpu_percentage 20 redstone_block glass`

`sour ram 20 redstone_block glass`

`sour ram_percentage 20 redstone_block glass`

`sour disk 20 redstone_block glass`

`sour disk_percentage 20 redstone_block glass`

### Server Info
`sour online_players 20 redstone_block glass`

`sour offline_players 20 redstone_block glass`

`sour max_players 20 redstone_block glass`

`sour tps 20 redstone_block glass`

### Twitch Number of Viewers
`sour tvc 20 sealantern air`