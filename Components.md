# PyChip8.py
This is the entry point of the program. It applies all json settings, initializes the runtime and then executes the main game loop.

![Untitled Diagram drawio(1)](https://github.com/GasimoCodes/Chippy-8/assets/22917863/0eadf2f1-5498-42cd-a1a7-96ad5c110a4d)


# Renderer
This class handles translating CHIP-8 Screen commands into PyGame surface, including wrapping values and XORing pixels. 

# CPU
This class represents an CHIP8 CPU. It contains counters, registers and memory (including read-only memory for sprites)

## Registers
## Sprite Memory
## Rom Memory


# Executer
This component handles translating CHIP8 Opcodes to python instructions. 

