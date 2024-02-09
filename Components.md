
# PyChip8.py
This is the entry point of the program. It applies all json settings, initializes the runtime and then executes the main game loop.

![Untitled Diagram drawio(2)](https://github.com/GasimoCodes/Chippy-8/assets/22917863/2ac05a40-2d1a-48ad-8300-cc74d6724249)


# Renderer
This class handles translating CHIP-8 Screen commands into PyGame surface. 
 
### Redraw()
Redraws the screen by resizing from the chip8 buffer

### clear()
Clears the screen (Sets all pixels to black)

### setPixel(self, x: int, y: int) -> bool
XOR's an pixel at a given x,y position. Returns true if a pixel got "erased".

# CPU
This class represents an CHIP8 CPU. It contains counters, registers and memory (including read-only memory for sprites)

### __init__(self, renderer : Rend.Renderer, keyboard : Input.Keyboard):
 Creates an CPU Object. It sets internal references with the arguments and then creates Memory, Registers and Timers. 

###  LoadSprites(self):
Loads a set of hard-coded sprites into memory (addresses `0x000 ` - `0x0080`)

### LoadROM(self, ROM):
Loads the entire ROM.data into memory starting at `0x200`

### Tick(self):
Performs a single CPU cycle. It gets the next OPCODE (Based on `programCounter`) and passes it to Executer for execution. Then it updates internal timers and redraws the screen.

### updateTimers(self):
Updates CPU counters by substracting 1 if the counter is not 0.

# INPUT
## Keyboard
Handles reading keyboard input and translating it to CHIP8 values as described [here](https://github.com/GasimoCodes/Chippy-8/wiki/Keyboard-Mapping) using `self.keymap` dictionary.

### isKeyDown(self, key: numpy.uint8) -> bool:
Performs a translation of CHIP8 key to PyGame key and returns true if the key is currently being held down.

## ROM
Performs ROM operations.

### __init__(self, path: str):
 Creates an object of type ROM, and loads the rom under `path` using `load()` into an byte array.

### load(self):
Helper method which loads a file at path, converts it to byte array and makes it available using self.data.


# Executer
This component handles translating CHIP8 Opcodes to python instructions and executing them. 

### Execute(self, opcode):
Executes the given `opcode` and increases `CPU.programCounter` by 2 (since instructions are 2 bytes long).
For ease of access to common nibbles (as noted by Cogwood) variables `x,y` were declared and store the 2nd and 3rd nibble of the instruction.
