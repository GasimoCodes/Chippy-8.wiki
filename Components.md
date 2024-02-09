
# PyChip8.py
This is the entry point of the program. It applies all json settings, initializes the runtime and then executes the main game loop.

![Untitled Diagram drawio(2)](https://github.com/GasimoCodes/Chippy-8/assets/22917863/2ac05a40-2d1a-48ad-8300-cc74d6724249)


# Renderer
This class handles translating CHIP-8 Screen commands into PyGame surface. 
 
#### Redraw()
Redraws the screen by resizing from the chip8 buffer

#### clear()
Clears the screen (Sets all pixels to black)

#### clear()
Clears the screen (Sets all pixels to black)

#### setPixel(self, x: int, y: int) -> bool
XOR's an pixel at a given x,y position. Returns true if a pixel got "erased".

# CPU
This class represents an CHIP8 CPU. It contains counters, registers and memory (including read-only memory for sprites)

# INPUT
This class represents an CHIP8 CPU. It contains counters, registers and memory (including read-only memory for sprites)




# Executer
This component handles translating CHIP8 Opcodes to python instructions. 

