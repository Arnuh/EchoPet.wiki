***

Key:

* <font color="orange">(variable)</font> - Required
* <font color="green">[variable]</font> - Optional
* <font color="red">Permission</font>
* <font color="purple">Available Group Nodes</font>

***

* /pet <font color="orange">(petType)</font> <font color="green">[mountType]</font>
    * Creates a pet with the specified mount
        * <font color="orange">(petType)</font> AND <font color="green">[mountType]</font>
            * Data can be specified after the colon, with each value separated by commas
                * For example:
                    > /pet sheep:baby,orange
            * Data Values can be specified after the data type by adding an equals sign after
                * If a value is not provided, a default value will be used.
                * For example:
                    > /pet irongolem:health=20
            * Mounts are optional and will not be spawned if a type is not defined
            * Pet names can be specified after a semi-colon
                * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
                * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
                * For example:
                    > /pet sheep;&6Sheep
            * Names can be combined with data in the same argument:
                * For example:
                    > /pet sheep;&6Sheep:baby,orange<br/>/pet sheep:baby,orange;&6Sheep
    * <font color="red">echopet.pet.type.(petType)</font> AND <font color="red">echopet.pet.type.[mountType]</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.type.*</font>

***

* /pet <font color="orange">name</font> <font color="orange">(new pet name)</font>
    * Set the name tag of your pet
    * <font color="orange">(new pet name)</font>
        * The new name to be applied to your pet
        * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
        * Can include spaces
        * For example:

            > /pet name &eDSH105's Pet
    * <font color="red">echopet.pet.name</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">ride</font>
    * Ride your Pet
        * Pets can be controlled using the `W``A``S``D` and `Space Bar` Keys
        * See the documentation on [Ride Mode And Hat Mode](https://github.com/Arnuh/EchoPet/wiki/Pet-Behaviour#ride-mode-and-hat-mode) for more information
    * <font color="red">echopet.pet.type.(type).ride</font>
    * <font color="purple">echopet.pet.ride.*</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">hat</font>
    * Set your Pet as a Hat
        * Pets appear to ride higher on the Owner's Client to prevent large view obstruction
        * See the documentation on [Ride Mode And Hat Mode](https://github.com/Arnuh/EchoPet/wiki/Pet-Behaviour#ride-mode-and-hat-mode) for more information
    * <font color="red">echopet.pet.type.(type).hat</font>
    * <font color="purple">echopet.pet.hat.*</font>
    * <font color="purple">echopet.pet.type.*</font>

***

* /pet <font color="orange">menu</font>
    * Open the Data Menu GUI for your current Pet
        * Opens a menu with various options for configuring your Pet
        * Boolean values are toggles
    * <font color="red">echopet.pet.menu</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">show</font>
    * Shows any saved or hidden Pets
    * <font color="red">echopet.pet.show</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">hide</font>
    * Hides your currently active Pet
        * Pets will only remain hidden for the duration of your current session
        * This can be reversed using `/pet show`
    * <font color="red">echopet.pet.hide</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">call</font>
    * Calls your current Pet to your side
        * Teleports your current Pet to your location
        * Useful if the Pet AI is having difficulty locating the owner
    * <font color="red">echopet.pet.call</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">name</font> <font color="orange">mount</font> <font color="orange">(new pet name)</font>
    * Set the name tag of your pet's mount
    * <font color="orange">(new pet name)</font>
        * The new name to be applied to your pet's mount
        * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
        * Can include spaces
        * For example:

            > /pet name &eDSH105's Pet
    * <font color="red">echopet.pet.name</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">remove</font> <font color="green">mount</font>
    * Removes your currently active pet
    * Removes your pet's mount if specified in the second argument
    * <font color="red">echopet.pet.remove</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">mount</font> <font color="orange">(mountType)</font>
    * Changes the mount of your currently active pet
        * <font color="orange">(mountType)</font>
            * Data can be specified after the colon, with each value separated by commas
                * For example:

                    > /pet mount sheep:baby,orange
            * Pet names can be specified after a semi-colon
                * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
                * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
                * For example:

                    > /pet mount sheep;&6Sheep
            * Names can be combined with data in the same argument:
                * For example:

                    > /pet mount sheep;&6Sheep:baby,orange
                    > /pet mount sheep:baby,orange;&6Sheep
    * <font color="red">echopet.pet.type.(mountType)</font>
    * <font color="purple">echopet.pet.*</font>
    * <font color="purple">echopet.pet.type.*</font>

***

* /pet <font color="orange">list</font>
    * Lists all available Pet Types and corresponding Data Types
        * Types that the sender does not have permission for will show in **RED**
        * Types that the sender has permission for will show in **GREEN**
        * Data Types are not affected by permissions
    * <font color="red">echopet.pet.list</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">info</font>
    * Provides information on your currently active Pet
        * Pet Type
        * Name
        * Data
        * Mount Type
        * Mount Name
        * Mount Data
    * <font color="red">echopet.pet.info</font>
    * <font color="purple">echopet.pet.*</font>

***

* /pet <font color="orange">default</font> <font color="orange">(parameters)</font>
    * <font color="orange">set</font>
        * <font color="orange">(petType)</font> <font color="green">[mountType]</font>
            * Sets your Default Pet
                * Data can be specified after the colon, with each value separated by commas
                    * For example:

                        > /pet default set sheep:baby,orange
                * Pet names can be specified after a semi-colon
                    * Names cannot contain spaces, as this will be registered in the second argument (as a mount type)
                    * [Bukkit Colour Codes](http://wiki.bukkit.org/Help.yml#Text_Color_And_Formatting) are supported
                    * For example:

                        > /pet default set sheep;&6Sheep
                * Names can be combined with data in the same argument:
                    * For example:

                        > /pet default set sheep;&6Sheep:baby,orange
                        > /pet default sheep:baby,orange;&6Sheep
            * <font color="red">echopet.pet.default.set.type.(petType)</font>
            * <font color="red">echopet.pet.default.set.type.[mountType]</font>
            * <font color="purple">echopet.pet.*</font>
            * <font color="purple">echopet.pet.default.*</font>
            * <font color="purple">echopet.pet.default.set.type.*</font>
        * <font color="orange">current</font>
            * Makes your currently active Pet your Default Pet
            * <font color="red">echopet.pet.default.set.current</font>
            * <font color="purple">echopet.pet.*</font>
            * <font color="purple">echopet.pet.default.*</font>
        * <font color="orange">remove</font>
            * Makes your currently active Pet your Default Pet
            * <font color="red">echopet.pet.default.remove</font>
            * <font color="purple">echopet.pet.*</font>
            * <font color="purple">echopet.pet.default.*</font>

***


* /pet <font color="orange">select</font>
    * Open the Pet Selector GUI Menu
        * Opens a menu with various options for selecting Pets
        * Also contains icons for the basic commands
    * <font color="red">echopet.pet.select</font>
    * <font color="purple">echopet.pet.*</font>

***


* /pet <font color="orange">selector</font>
    * Give yourself the Pet Selector item
        * Interacting with this item in hand will open the Pet Selector GUI
    * <font color="red">echopet.pet.selector</font>
    * <font color="purple">echopet.pet.*</font>

***


* /pet <font color="orange">modify</font>
    * Modify a specific data and its value for the active pet.
        * If a value is not provided, a default value will be used.
        * For example:
            > /pet modify health 20
    * <font color="red">echopet.pet.modify</font> AND <font color="red">echopet.pet.type.[pettype].[petdata]</font>
    * <font color="purple">echopet.pet.*</font>

***

## Admin Commands

The EchoPet PetAdmin commands are based off the basic ones listed above. A full list of Admin Commands can be found on the [Permissions Wiki](https://github.com/Arnuh/EchoPet/wiki/Permissions#admin-commands) page.