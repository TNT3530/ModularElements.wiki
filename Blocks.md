# Blocks
List of In-game blocks and their functionality.

## Machines

### Atomic Workbench 
Used to create elements using Protons, Neutrons and Electrons. Uses Coal and Golden Apples as fuel. Place the atomic components into the lower three slots, coal into the top left, and the Basic Element into the middle left. The created element will be outputted in the rightmost slot. For copying elements, place the original into the left middle slot, and the needed atomic components into the lower three. The stack size will be enlarged while using the up the given components. 

### Tool Infuser
Used to infuse Basic Tools with user created Elements. This transfers their properties to the tool, making them mine faster, do more damage, etc. The standard fuels of Coal and Golden Apples are able to be used in the top left slot, and below that is where a stack of 32 of the element wanting to be applied is placed. Put the basic tool into the lower left slot, and the new infused one is returned in the right one. See Tool Infuser page for actual property calculations and applications.

### Atomic Compressor (IG- Atomic Manipulator)
Used to compress (manipulate) elements into ingots, ingots into blocks, and blocks into ingots again. Elemental Ingots' only current use is to create Elemental Blocks, which also gain their properties from the elements used to create them. The compressor (manipulator) can be powered like any other machine (Coal and Golden Apple) in the top left, and the thing to be processed goes in the lower left slot. Also like any other machine, output is in the lower right hand side of the GUI.

### Atomic Decomposer
Used to turn items into the Atomic Components (Protons, Neutrons and Electrons). Currently only Iron Ingots, Gold Ingots, Coal and Diamonds are supported, and each return a realistic amount of components (coal returns 6 of each for example). Powered like normal with Coal or Golden Apples in the top left slot and the item to decompose in the lower left slot. The components are returned in the right three slots. Keep in mind, there is no stack limit for the left three slots, and each decomposition takes a different amount of power based on the decomposed item. Diamonds take a lot of power to break down, but return over 500 of each component. 

## Misc Blocks

### Elemental Block
Elemental blocks are created with the Atomic Compressor (Manipulator) and can be any RGB color (>=40)The three color values are set with Protons, Neutrons and Electrons respectively. Actual color calculations can be found on the Elemental Block page. These blocks gain their properties from the elements used to create them including light level and resistance. See Elemental Block page for actual calculations.