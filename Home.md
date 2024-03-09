# MSS Crossover Node

Welcome to the MSS-Crossover wiki!

Hopefully it's fairly obvious and straightforward how to build the board.  The diodes and transistor must be oriented correctly but that ought to be obvious from the silk-screen on the boards.  The BoM can be extracted from the schematic in KiCad; each schematic symbol has an MPN (Manufacturer's Part Number) field for the parts I've been using to build my boards.  There's a version of the pulse transformer with a center tap.  If you get that, just clip off the center pin and it'll work fine.  I really ought to just modify the footprint to allow for the middle pin if it's there but I haven't.

As described in the README file, D4 can be jumpered if you don't want that functionality and the sense loop wire can be run directly rather than through the DCC screw terminal.

![mss-crossover](https://github.com/dabridgham/MSS-Crossover/assets/25225521/f800917d-786b-4166-8d80-da4a7477e75c)
