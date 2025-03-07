# Objectives

This mod allows to miniaturize a set of combinators into a single combinator.

As in factorissimo, it adds a dedicated surface to edit the combinators but can run without it.

# Main features

- up to 16 input/output point between the internal combinators and the outer objects
- possibility to pack the internal combinators into hidden ones and to free the editor surface
- display of the internal lamps in the external combinator with different size of lamp depending on the count of lamps
- mini version 1x1 of the processor with 4 input/output points
- infinite nesting of processor
- external display of the color of the internally connected wire to input/output pole
- can set the direction of input/output point for external display
- fully support of blueprint , copy/paste
- copy/paste between external input/output points to easily configure the interface (exchange the internal io point and also the connected wires)

# To use it:

- search the "Compact circuits" technology, it add a new item: the miniaturization the compact "Processor"
- craft a processor and put it the map
- look at the input/output point around the processor, they are numbered from 1 to 16
- click in the center of the processor and enter the editor mode
- add internal input/output pole (click on the left button and then put it on the map). It is connected to the external input/output points.
- maybe, select the internal input/output point to change the index 
- you can also add a name to a point in order to easily find the matching external point outside the editor
- build your circuit network in the editor: you can add constant combinator, arithmetic combinator, decider combinator, power pole, input/output pole, and lamp, 
  text plates (https://mods.factorio.com/mod/textplates) and industrial  display plates (https://mods.factorio.com/mod/IndustrialDisplayPlates)
- exit from the editor
- connect the external input/output point to the rest of of the base
- you can see the values of the network in the editor
- once the circuits works as expected, checked the button "Enter the packed mode". 
When you exit the editor, the associated surface is destroyed to save space. 
And you cannot see the real time values in the editor anymore but the network is working with small hidden combinators in the main surface.
In this mode, if you add lamps in the editor, you will see them outside the editor on the processor entity.
You can switch back to the non packed mode at any time.
The lamps are not displayed in non-packed mode

# Display combinators

It is now possible to add special display combinators inside a processor. The display can be inside or outside the processor (in packed or non-packed mode)
It includes:

- a combinator to display the value of a signal
- a combinator to display the sprite of the signal with the maximum value
- a combinator to display a text
- a meta-combinator that can change the input or the output of another combinator (the signal from the red wire is applied to the combinator connected to the green wire)
- a combinator to display a set of signals in a table

For the first three combinators, the display can be modified by virtual specific signals X (position in pixel), Y (position in pixel), S (for scale) and the colors.

# Input combinators

Special constant combinators can be put inside a processor. Each are related to an input component:

- text field to input an integer value
- a slider
- one or more toggle, each toggle can set or reset a bit of an integer value
- a drop down list
- a component to choose a set of signals
- a component to input a set of signals with their value
- a component (called long distance wireless router) which is connected to a global signal channel. Each channel has a name. All combinators with the same channel name are connected with an internal hidden red and/or green wire. So they share their signals. 

When you <CONTROL> <CLICK> on a processor, all input component are gathered in a form and can be used to modify the internal state of the processor. The channel of the internal wireless combinator are also selectable.

There is a GUI panel accessible by a toolbar button to display the signals of one or more channels ![](https://github.com/Telkine2018/resources/blob/main/compaktcircuit/wireless_router_icon.png?raw=true). 

![](https://github.com/Telkine2018/resources/blob/main/compaktcircuit/wireless_router_gui.png?raw=true)

A processor to display a single signal:

`0eNqlldmOm1gQhl8l4tbdY3ZDS7mwMcYsxgYMGE+iFsuxOez7FvW7D+6MJtEoUUaZK3TqVH1VUOj/vyBe0oKiglmDvHxBoJ9nNfLy5xekhvfMTR6xZiwA8oLABqTIE5K56ePk52nhxo0PK7+FzXNR5T6o67x6xQYMeXtCYBaAAXnB3p5+gOpg1bRz5B/a14xnmN3y74rxt89PCMga2EDwdaj3w/iatakHqpn+s3FgXuSPN3pCiryey/Ps0X1GPlPYHyuWZlbUEzLOHQjsD+rtMeO/yPhvkTGWxbFfsonfYn+DMii6YjD8h2zyf7JxlPgJmfpvq/8Fn5q327kVdL9mzAts3Hv9SP3uN0RQoFaqrbbHdFpry6tt7cd2HKxh1Cw7OXUuFbGmfATr2Kp3wpD2XnWLiOiOxvhlLdVqgl8oxRnaA0WRQyZV492zFO28lVvzxHE2p5NRLt+UMcwAShonFxwF09w4eZmOvOwX+4KXdsd9wuW2Ysi6F8aZEYemnUdDeqI2a4Nu0ukKhUpwxpTcnrskFv3cMsnB3hfZ5gD0XVuaxjmEo0PvDpSysfw9Sqe7mtxFFZcsibwf4iGejNIqfHtdDzKEZx+9q9S1WntNo+EaBpXoivnTgnam3cW5d5dDwRV3qtV11j/DlHEjwbJ4dNE5TUinwnUvjNqGvRs4NHfx0AOoS3lGXqzsGLWbe2/ZZDyKqqAFW1md7+QgCc5y52yqrL7RmqqQcczwYiqmTrQu00ld58FKYLqEWqyb0/G46441R2gt13f7NI0D+yrBaWE2OzYzlPaSnMSVnLeZId728+cE2fba3+iERntx5CR7LaYa5KcyaER93HeEYkx3I9z7lsaGbe5J2hCMTWbT3nbJbc2Vs/R4Mwyu1VBxtmPiencTSiP1KVm/8wmHl2Eo9AUtpguaifc5q0orT5UVUDKLQKdqOpyqPuoBnZVAkXaR3VGeXfoLbBtNdJCCK8jtnD7m7cUp9/tOY7DxFF0qOzijOpPl5WnbrgnC2kzYnOtqDuo3jNCJ8cB1Id3ZBTxMGeRvxlq54mzP10GXWCLvBd3JA7J0kdbHbXESTas7ipKqk+4VpwvZqRW5lOb+ssNa2JpVNJ9QnR1GVEf7Mt2mK7+MCFp0iexIeYeU5vvclRdNdSlLj/MEFMMNNGYMH06oFxSC1ibAXxRNKANdszqdvyZ70OVoP0iiOaaG4BL6MZMuROhU7KWZqkBRCGKhHnhGHKLFQEo6HxLAWO3lIEoTVU8MJ1IZjma81qPADpyKjXa+bHzjasZcz67yNNg4XHmQyHYjmdL+lgbtcAgj0TP8ZYNfdHzqiVjnNUxW+zVzLjftSW3hstG9uoOEyypn0l/YQlXH5wCS24VYFYDVgK5ypWKHHlGmbn40+UBGh2xxOGiMfNr1UQtkXWXRk2Y3Psh6VV7o97wmrOVaTLxswJMk8lbWYMH6AlYuIfvtUiqs3tU+fkQePlK0zWvnztIyawzy5RPyin+ajeTTu5kta/DcwWYWtcTN7uAZDE3l+s0n5PPbXJu4Hpg9CxGS3HOTD3WT+/EcrmeNagD2zcSev3rX8m8L8xL3Pa+B8+MFw1GcRNkV81C9eYpXGMxBZvX2cLZ3Q335Tvi+NTXeYR8CWBeJO84XHajqd8XEGYxcsfhqNjGWRJm3t78AuLubmA==`

# A processor to manage a spaceship in LTN like way. 

One per destination planet is required. Each planet has a channel connected to its logistic stock. An interruption on the spaceship should be added for each planet. The controller check if there is enough stuff on the supplier planet before triggering an interruption. The content of the delivery is subtracted from the stock of the planet until the spaceship leaves the planet.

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

![](https://github.com/Telkine2018/resources/blob/main/compaktcircuit/ltn-like-processor.png?raw=true)

![](https://github.com/Telkine2018/resources/blob/main/compaktcircuit/spaceship_controller_internal.png?raw=true)

# Settings

- Allow to change the color of the displayed elements
- Allow to change the refresh rate if display combinator
- enable/disable the long range wireless combinator

# Models : allow to update a set of processor in one click

- create a new model name
- set the name to a set of processor
- modify one processor
- click "apply" to apply the modifications to all processor of the same model

# Integration of other combinators

The mod contains an interface to integrate other combinators:

- define a "packed" version of the combinator (and any other entities used) with no display and with the properties:
	
	packed_entity.flags = { 'placeable-off-grid' , "hidden", "hide-alt-info", "not-on-map", "not-upgradable", "not-deconstructable", "not-blueprintable" }
	packed_entity.collision_mask = {}
	packed_entity.collision_box = nil
	packed_entity.minable = nil
	packed_entity.selectable_in_game = false

- define a remote interface in the external mod with methods:

	get_info(entity) : get private information on an entity in a structure (properties name,  index, position, direction are reserved)
	create_packed_entity(info, surface, position, force) : create a packed entity with info (return from previous call), surface, position, force
	create_entity(info, surface, force) : create a normal combinator with info, surface, force, info.position, info.direction

- call the Compakt Circuit remote interface:

	remote.call("compaktcircuit", "add_combinator", {
		
		name = <name of the combinator>,
        packed_names = { <list of used packed combinators> },
        interface_name = <interface name of the external mod interface>
	})

- [An example of a very simple combinator](https://drive.google.com/file/d/1OG-XiAhYLdwCYssuz9pSpdL2-ovGrzbl/view?usp=sharing)

