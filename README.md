# Pokémon Versão Branca (Português, unofficial)

**Unofficial.** This is a conversion of **Pokémon Versão Branca 1.0**, the Portuguese translation of Pokémon White by
**Elite dos Quatro Traduções**, into an eidos mod. Elite dos Quatro translated the game. They did not make this
conversion and do not support it. Please do not ask them for help with it.

## Credits

- **Game translation:** Elite dos Quatro Traduções,
  [Pokémon Versão Branca](https://e4t.com.br/downloads/arquivo/20-pokemon-versao-branca/)
- **Conversion to an eidos mod:** [bryanalvesov-sys](https://github.com/bryanalvesov-sys/Tradu-o-Pokemon-Black-port-pc-),
  with kenon. The game files here are the ones from that repository, unchanged.
- **eidos's own interface in Portuguese:** [lucasliet](https://github.com/lucasliet), from
  [pokemon-bw-ptbr](https://github.com/lucasliet/pokemon-bw-ptbr), via
  [Versão Preta](https://github.com/lucasliet/versao-preta/blob/9eb3103afbabd346bb129f35065392f3b3e4d463/mod/ui_text.txt).
  Elite dos Quatro did not translate the interface.

## What the mod changes

- The game's text and the pictures that contain text, in Portuguese.
- eidos's own menus and settings use the Brazilian Portuguese [interface text](mod/ui_text.txt) ([MIT](LICENSE.ui_text)).

## Changes from the first conversion (1.0.0)

- The package holds the translated files. The 1.0.0 package had only its manifest and one Wi-Fi file, so the game
  stayed in English.
- `dwc/utility.bin` is left out: it differed from the game's own file by one byte and holds no translation.

## Needs

- eidos and Pokémon White. On Pokémon Black the mod shows as Unavailable and is not loaded.
- Tested with the English version of Pokémon White.

## License of the conversion

bryanalvesov-sys published the conversion under the MIT License ([LICENSE](LICENSE)). It does not cover the
translation or the game.
