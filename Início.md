**Antes de iniciar o guia, deve conhecer os riscos de fazer hacking na 3DS: SEMPRE que modificar o sistema, existe a possibilidade de bloquear a sua 3DS SEM POSSÍVEL RECUPERAÇÃO. São raras as vezes que acontecem mas são uma possibilidade na mesma por isso sigam TODAS as instruções TAL COMO ESTÃO APRESENTADAS.**

Cada parte deste guia foi feita de maneira a que possa ser usada independentemente das outras partes, portanto qualquer pessoa pode começar na parte que se aplique à sua situação. O resultado disto é que o software poderá ser listado mais do que uma vez em diferentes secções "O que é necessário?" Não é necessário descarregar o mesmo software várias vezes.

Este guia vai ser divido em duas grandes categorias: New 3DS e Old 3DS / 2DS.

A New 3DS é uma consola mais complicada de realizar esta instalação dado que nunca foi feita para ter o firmware 2.1.0 que é necessário fazer downgrade para como parte do processo para ter o Arm9LoaderHax (ver [Informações sobre o OTP](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Informa%C3%A7%C3%B5es-sobre-o-OTP) porquê caso esteja interessado em saber).

As Old 3DS e 2DS são extremamente semelhantes internamente. A única grande diferença que interessa neste guia é que apesar de nunca dito neste guia, nunca se deve fazer uma formatação do sistema da 2DS enquanto estiver num firmware anterior a 6.0.0 ou nunca conseguirá terminar a configuração inicial da consola.

**O seu cartão SD deve ser [MBR, not GPT](http://www.howtogeek.com/245610/)**.

###O seguinte aplica-se a todas as consolas:

**<9.0.0 [COM BROWSER]**: You can find instructions for updating to 9.2.0-20 [here](https://github.com/Plailect/Guide/wiki/9.2.0-Update). Browserhax (used in Part 1) does not support versions below 9.0.0.

**9.0.0 - 9.2.0 (with an existing CFW)**: Change menuhax to type 1, set your menuhax trigger to D-Pad down, then start the guide at Part 3

**9.0.0 - 9.2.0 (without an existing CFW) [WITH BROWSER]**: Start on "Part 1 - Homebrew" then skip most of "Part 2 - 9.2.0 Downgrade" (more info on that page).    
  + (9.0.0 and 9.1.0 are virtually identical to 9.2.0)

**9.3.0 - 9.8.0 [WITH BROWSER]**: Start on "Part 1 - Homebrew," but skip changing the date and time and initializing savedata in the beginning.

**9.9.0 - 10.6.0 [WITH BROWSER]**: Start on "Part 1 - Homebrew"

**\>=9.0.0 [WITHOUT BROWSER] (indicated by the last number in the version, such as 11.0.0*-33*, being *-0*):** Use the following instructions for various alternate entrypoints in place of Part 1
  + [Ninjhax](http://smealum.github.io/ninjhax2/) (requires Cubic Ninja)    
  + [smashbroshax](https://gbatemp.net/threads/397194/) (requires Super Smash Bros. and **only works on New 3DS**)
  + [oot3dhax](https://github.com/yellows8/oot3dhax) (requires Ocarina of Time 3D and either a powersaves or another 3DS which has the HomeBrew Launcher)       
  + [supermysterychunkhax](https://smd.salthax.org/) (requires Pokemon Super Mystery Dungeon and another 3DS which has the HomeBrew Launcher)
  + [freakyhax](http://plutooo.github.io/freakyhax/) (requires Freakyforms Deluxe)
  + [basehaxx](http://mrnbayoh.github.io/basehaxx/) (requires Pokemon Omega Ruby/Alpha Sapphire ver 1.0/1.4 with the ability to have a secret base and another 3DS which has the HomeBrew Launcher)
  + [BASICSploit](https://mrnbayoh.github.io/basicsploit/) (requires SmileBASIC)
  + [smilehax](https://plutooo.github.io/smilehax/) (requires SmileBASIC)
  + [stickerhax](https://github.com/yellows8/stickerhax) (requires Paper Mario: Sticker Star and another 3DS which has the HomeBrew Launcher)\

**\>=10.7.0 [WITH BROWSER]**: Start on "Part 1 - Homebrew"
  + **Set your primary DNS to `107.211.140.065` so as not to trigger the browser version check.**
  + If on this browser version, you ever receive a message to update your browser, you will need an alternate entry point from below as your browser will have detected it is not running the latest version.
  + Once this message appears for the first time, it is impossible to get rid of it so you must get an alternate entrypoint.

**11.0.0**: [Downgrade your firmware](https://github.com/Plailect/Guide/wiki/Firmware-Downgrade), then follow the >=10.7.0 instructions above.

**If you are using a game for hax because your browser version is incompatible, you will need to enter HomeBrew Launcher using it and install menuhax. After installing menuhax, you no longer need the game to complete the rest of the guide.**