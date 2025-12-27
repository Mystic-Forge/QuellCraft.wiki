# Becoming a Thaumaturge
Creating mechanisms to manipulate an almost endless supply of energy is the stuff of dreams- but before we can do anything even close to that, we've got to work with the energy we are given. Right now there are crystals that can be charged with quell by energetic events. 

# Processing
Constructing artifacts will require a bit more infrastructure than a basic crafting grid. 

### Crystal Cutter
Cut Crystals are a sorcerers bind to Quell, a second heart. It acts as a conduit between your present and past while ensuring you aren't ensnared by distortion. The shape of your crystal describes your personality as a sorcerer.

A crystal cutter is a finely tuned mechanism of great power, requiring immense quantities of Thaum to operate. The structure is large but often broken in its own operation. One or multiple infusers are needed to point towards a raw spectrite stone, the larger the stone the stronger the bind to quell. The to-be sorcerer must be on the brink of death in the final moments of the crystals creation to seal the bind.

### Quell Infuser
Funnels quell directly into an item, charging it. On its own it has a 50% efficiency, losing half of the energy as ambient dissipation. If you are not careful then you may cause a rift to appear.

With the use of focusing systems the infuser can become almost entirely efficient. Such systems depend on what form of quell is being used.
**Void**: Lenses that focus the beam
**Thermal**: Insulating walls to trap the heat
**Life**: A barrier of death in the form of withering blocks

### Thaumic Assembler
Constructs artifacts when provided with the right configuration of ingredients. Requires quell to operate.

A multi-block structure (a 5x5 with the corners chopped off) with 8 inputs around it. When supplied with a blueprint it will configure itself such that the inputs are in fixed locations as defined by the blueprint and the inner tiles will be like conveyor belts which can transport items around from the inputs. Some inputs will change into special machines, like a combiner that takes 2 items and combines them into 1, or an infuser which infuses an item with quell. Once all items are combined, the result can be outputted through the center and taken out with pipes or a hopper.

Blueprints are found around the world, and likely in quell space, too. They are what you scribble a routing solution onto before putting it into the thaumic assembler.

# Artifacts
An artifact is any useful accessory, tool, or item, that uses Thaum.

### Body swap item
Type: Item

Save a location and teleport back to it at any time in the future! 

_The tool reaches through the Mystic forge and binds your body at that time to the location it is at in the present. Since holding the body there is a quellic process, it takes thaum to maintain. Teleporting also implies opening a rift for your old body to come to the present, and a rift for sending your present body to Quell Space. This also takes thaum. The further you are from your saved location, the longer this teleportation takes, and your vision will be quelly until you re-appear in the present._

### Mountaineers Boots
Cling to cliffs and jump off walls!

### Thaumic Drill
An iron pickaxe with absolutely no benefits. Except that it's modular! 

Modules:
- Quell Capacitor: Increase thaum storage
- Extendo Shaft: Reach further
- Spring Shaft: If the block has nothing behind it then launch the block when mined. Otherwise, launch yourself away from the block
- Rudimentary Rift Ripper: Reach into the past, have a low chance to double drops
- Metal Detector: Overlay the location of nearby valuables

# Modular Thaumaturgy
The idea is to have multiple abstract inputs, like "space", "time", "matter", "energy", etc., and then have transformations you apply to these inputs using physical machines. 

The transformations you apply should make some sense by the laws of quell space. For example, you can extract space either in one go by taking a large area and quelling it, or you can take a slice over time to form a volume. 

This input, whatever it may be, must be used as it is produced and can not be stored.

Finally, after transformations, you can apply your thing to a location. This is a bit confusing so let's use an example:

Collect movement of space, invert it, apply it around the player. The player now has `gravity + -gravity = 0` gravity. Or put simply, a device that disables gravity.

### Inputs
**Gravity Extractor**
Collects spatial movement equivalent to a 3mx3mx3m volume under 1G, or 27Gs.

### Point Inverter
Using thaum this inverts the input. 1G becomes -1G, 20tps becomes -20tps, etc.

### Spatial Projector
Projects something into an area. You could project -1G to an area to turn off gravity. If you apply 1G to a 3x3 area then each block will experience (1/(3x3))G less gravity than normal.

_Take the movement of space from the past, invert it, and apply it to the present- what do you get? A negating effect of zero gravity! The more movement you try to transfer to the present, the more thaum is used._

### Gravity Tunnels
Move items through the air using concentrated gravity tunnels

_Take the Gravity Inverter and fine tune it, make it smarter so it knows what objects it should apply to_