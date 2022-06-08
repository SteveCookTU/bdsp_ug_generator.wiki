# Grand Underground
The Grand Underground generation is what I like to call a _mess_ when it comes to all the things being randomized and the little quirks that happen during the encounter slot generation.

This page will describe the process that is used to generate the Pokemon in the room.

## Step 0 - Setup
The data is pulled for the specific room ID (internally called randMarkID). This includes a list of special Pokemon, the list of regular pokemon, and the underground specific data for all Pokemon. A list is then created for all available types and sizes along with a list of types and rates that are available based on the types in the types and size list. A list containing sizes is then created.

### Special Pokemon
It reads through the list of special Pokemon and pulls them based on their ID. Each is given a rate for BD and SP. The rates will for each game add up to 1000 for an even distribution. A list of types and sizes is then created which is then used to create a list of types and rates based on the room data.

### Regular Pokemon
The game pulls the Pokemon from a defined encounter file for the room ID. This list of all Pokemon are then filtered down based on game version and story flag. It filters all that have version 1 and the version for the specific game (BD = 2, SP = 3). It also filters the story flags <= the player's current story flag.

### All Pokemon Data
Nothing special is done pulling this list. One thing to note though is that it contains data for all Pokemon in the game even if they are not able to be found in the underground. The Pokemon not found in the underground are given blank spawn rates but their size and type information is still available.

### MonsDataIndexs (internal name)
This is a list of all types and sizes available in the room. An entry is added for the first type of all Pokemon and a second if the Pokemon has another type. It does not store the species of any Pokemon, just the type and size. It also calculates a value based on the type id and size which is used for all future comparisons. This value is calculated as `10 ^ size + type`. This little calculation causes an interesting bug later.

### Type Rate list
Using the room data and the MonsDataIndexs, a list of all the types and rates are created. Each room is provided a rate for each type but they are not all used. Based on the types in MonsDataIndexs, if it contains the type then the rate is added to the list.

### Size list
This list is based on the max numbers in the room data. The room data lists smax, mmax, lmax, and llmax. Entries are added to the size list based on the max for each size. Ex. smax is 3 then 0 is added to the list 3 times.
