# CPUtil Skins

Skins for [CPUtil][cputil], a MacOS app showing the CPU load.
Each skin is a `.cputil` folder (MacOS bundle) in
the [`skins`](skins) folder, holding its
images and a `manifest.json`.

| Skin | All-in-one | Efficiency Cores | Performance Cores |
| :--- | :---: | :---: | :---: |
| [Nixie](skins/nixie.cputil) | ![Nixie](gifs/nixie.gif) | ![Nixie, efficiency cores](gifs/nixie-e.gif) | ![Nixie, performance cores](gifs/nixie-p.gif) |
| [Companion](skins/companion.cputil) | / | ![Companion, efficiency cores](gifs/companion-e.gif) | ![Companion, performance cores](gifs/companion-p.gif) |
| [Star Ship](skins/starship.cputil) | / | ![Star Ship, efficiency cores](gifs/starship-e.gif) | ![Star Ship, performance cores](gifs/starship-p.gif) |
| [Superhero](skins/superhero.cputil) | / | ![Superhero, efficiency cores](gifs/superhero-e.gif) | ![Superhero, performance cores](gifs/superhero-p.gif) |

## Previews

The GIFs in [`gifs`](gifs) are made with [`cputil-skin-gif`](cputil-skin-gif)
(needs ImageMagick 7 and `jq`), for example:

```sh
./cputil-skin-gif -f efficiency skins/nixie.cputil gifs/nixie-e.gif
```

Run `./cputil-skin-gif --help` for all the options.

[cputil]: https://github.com/So-Cool/CPUtil
