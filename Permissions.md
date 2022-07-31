----
Key:

* <font color="orange">(variable)</font> - Required
* <font color="green">[variable]</font> - Optional

See the [Commands](https://github.com/DSH105/EchoPet/wiki/Commands) for detailed explanations on each of the commands.

A full list of permissions can be found in the [plugin.yml](https://github.com/Arnuh/EchoPet/blob/master/src/resources/plugin.yml#L19)
Running a development version? Use the [Development plugin.yml](https://github.com/Arnuh/EchoPet/blob/development/src/resources/plugin.yml#L19)

----

## Basic Commands

|Command|Permission|Action|
|:-----:|:--------:|:----:|
|/pet help|`echopet.pet`|View the EchoPet help menu|
|/pet <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.type.(type)` for both pet types|Spawn a pet by your side|
|/pet remove|`echopet.pet.remove`|Remove your current pet|
|/pet list|`echopet.pet.list`|List the pet types|
|/pet info|`echopet.pet.info`|Provides info on your current pet|
|/pet ride|`echopet.pet.type.(type).ride`|Ride and control your pet|
|/pet hat|`echopet.pet.type.(type).hat`|Place your pet on your head and wear it like a hat|
|/pet menu|`echopet.pet.menu`|Open the Data Menu GUI for your pet|
|/pet show|`echopet.pet.show`|Show your hidden pet|
|/pet hide|`echopet.pet.hide`|Hide your current pet|
|/pet call|`echopet.pet.call`|Call your pet to your side|
|/pet name <font color="orange">(name)</font|`echopet.pet.name`|Set the name tag of your current pet.|
|/pet mount <font color="orange">(type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.type.(type)`|Changes the mount type of your current pet|
|/pet name mount <font color="orange">(name)</font>|`echopet.pet.name`|Set the name tag of your pet's mount|
|/pet mount remove|`echopet.pet.remove`|Remove your current pet|
|/pet default set <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.pet.default.set.type.(type)` for both pet types|Set the default pet for when you log in|
|/pet default set current|`echopet.pet.default.pet.set.current`|Set the default pet to your current pet|
|/pet default remove|`echopet.pet.default.remove`|Remove your default pet|
|/pet select|`echopet.pet.select`|Open the Pet Selector GUI menu|
|/pet selector|`echopet.pet.selector`|Give yourself the Pet Selector|
|/pet modify|`echopet.pet.modify`|Modify a specific Pet Data value for your current pet|

### Group Nodes

|Node|Function|
|:--:|:------:|
|`echopet.pet.*`|All permissions under the `/pet` command|
|`echopet.pet.type.*`|All pet type permissions|
|`echopet.pet.type.(type).*`|All pet data permissions for a certain pet type|
|`echopet.pet.ride.*`|All ride permissions|
|`echopet.pet.hat.*`|All hat permissions|
|`echopet.pet.default.*`|All permissions under `/pet default <...>`|
|`echopet.pet.default.set.type.*`|All pet types for `/pet default set <...>`|

----

## Admin Commands

|Command|Permission|Action|
|:-----:|:--------:|:----:|
|/petadmin reload|`echopet.petadmin.reload`|Reload the Configuration File|
|/petadmin help|`echopet.petadmin`|View the PetAdmin Help Menu|
|/petadmin <font color="orange">(player) (type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.type.(type)` for both pet types|Spawn a pet by a player's side|
|/petadmin remove <font color="orange">(player)</font>|`echopet.petadmin.remove`|Remove a player's pet|
|/petadmin list|`echopet.petadmin.list`|List the pet types|
|/petadmin info <font color="orange">(player)</font>|`echopet.petadmin.info`|Provides info on a player's current pet|
|/petadmin ride <font color="orange">(player)</font>|`echopet.petadmin.ride.(type)`|Force a player to ride their pet|
|/petadmin hat <font color="orange">(player)</font>|`echopet.petadmin.hat.(type)`|Force a player to wear their pet on their head|
|/petadmin menu <font color="orange">(player)</font>|`echopet.petadmin.menu`|Open the Data Menu GUI for your pet|
|/petadmin show <font color="orange">(player)</font>|`echopet.petadmin.show`|Show a player's hidden pet|
|/petadmin hide <font color="orange">(player)</font>|`echopet.petadmin.hide`|Hide a player's current pet|
|/petadmin call <font color="orange">(player)</font>|`echopet.petadmin.call`|Call a player's pet to their side|
|/petadmin name <font color="orange">(player) (name)</font>|`echopet.petadmin.name`|Set the name tag of a player's pet|
|/petadmin mount <font color="orange">(player) (type)</font>:<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.type.(type)`|Changes the mount type of a player's current pet|
|/petadmin name <font color="orange">(player)</font> mount <font color="orange">(name)</font>|`echopet.petadmin.name`|Set the name tag of a player's pet's mount|
|/petadmin mount <font color="orange">(player)</font> remove|`echopet.petadmin.remove`|Remove a player's current pet|
|/petadmin default <font color="orange">(player)</font> set <font color="orange">(type)</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font> <font color="green">[mount]</font>:<font color="green">[data]</font>,<font color="green">[data]</font>;<font color="green">[name]</font>|`echopet.petadmin.default.set.type.(type)` for both pet types|Set the default pet for when a certain player logs in|
|/petadmin default <font color="orange">(player)</font> set current|`echopet.petadmin.default.pet.set.current`|Set the default pet of a player to their current pet|
|/petadmin default <font color="orange">(player)</font> remove|`echopet.petadmin.default.remove`|Remove a player's default pet|
|/petadmin select <font color="orange">(player)</font>|`echopet.petadmin.select`|Open the Pet Selector GUI menu for another player|
|/petadmin selector <font color="orange">(player)</font>|`echopet.petadmin.selector`|Give another player the Pet Selector|

### Group Nodes

|Node|Function|
|:--:|:------:|
|`echopet.petadmin.*`|All permissions under the `/petadmin` command|
|`echopet.petadmin.type.*`|All pet type permissions for PetAdmin commands|
|`echopet.petadmin.type.(type).*`|All pet data permissions for a certain pet type|
|`echopet.petadmin.ride.*`|All ride permissions for PetAdmin commands|
|`echopet.petadmin.hat.*`|All hat permissions for PetAdmin commands|
|`echopet.petadmin.default.*`|All permissions under `/petadmin default <...>`|
|`echopet.petadmin.default.set.type.*`|All pet types for `/petadmin default set <...>`|

## Data Type Permissions

Data Type Permissions are in the following format:
> `echopet.pet.type.<type>.<datatype>`

For example, in order to use the **Power** Data Type for Creepers, the player will need:
> `echopet.pet.type.creeper.powered`

All data type permissions are as they appear in the Config.yml (in lower case).
For example, to reset a Horse's markings, a player will need:
> `echopet.pet.type.horse.no_marking`

To give access to ALL data types for any pet a player has access to, use:
> `echopet.pet.data.*`
