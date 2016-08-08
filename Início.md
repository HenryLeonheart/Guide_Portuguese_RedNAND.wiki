**Antes de iniciar o guia, deve conhecer os riscos de fazer hacking na 3DS: SEMPRE que modificar o sistema, existe a possibilidade de bloquear a sua 3DS SEM POSSÍVEL RECUPERAÇÃO. São raras as vezes que acontecem mas são uma possibilidade na mesma por isso sigam TODAS as instruções TAL COMO ESTÃO APRESENTADAS.**

Cada parte deste guia foi feita de maneira a que possa ser usada independentemente das outras partes, portanto qualquer pessoa pode começar na parte que se aplique à sua situação. O resultado disto é que o software poderá ser listado mais do que uma vez em diferentes secções "O que é necessário?" Não é necessário descarregar o mesmo software várias vezes.

Este guia vai ser divido em duas grandes categorias: New 3DS e Old 3DS / 2DS.

A New 3DS é uma consola mais complicada de realizar esta instalação dado que nunca foi feita para ter o firmware 2.1.0 que é necessário fazer downgrade para como parte do processo para ter o Arm9LoaderHax (ver [Informações sobre o OTP](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Informa%C3%A7%C3%B5es-sobre-o-OTP) porquê caso esteja interessado em saber).

As Old 3DS e 2DS são extremamente semelhantes internamente. A única grande diferença que interessa neste guia é que apesar de nunca dito neste guia, nunca se deve fazer uma formatação do sistema da 2DS enquanto estiver num firmware anterior a 6.0.0 ou nunca conseguirá terminar a configuração inicial da consola.

**O seu cartão SD deve ser [MBR, not GPT](http://www.howtogeek.com/245610/)**.

###O seguinte aplica-se a todas as consolas:

**<9.0.0 [COM BROWSER]**: Pode encontrar instruções para atualizar para 9.2.0-20 [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0). O Browserhax (usado na Parte 1) não é suportado nas versões inferiores a 9.0.0.

**9.0.0 - 9.2.0 (com um CFW existente)**: Mude o menuhax para "type 1", coloque o trigger como o botão D-Pad para baixo e inicie o guia na Parte 3

**9.0.0 - 9.2.0 (sem um CFW) [COM BROWSER]**: Comece na "Parte 1 - Homebrew" e passe à frente a maior parte da "Parte 2 - Downgrade 9.2.0" (mais informações nessa página).    
  + (As versões 9.0.0 e 9.1.0 são virtualmente idênticas à 9.2.0)

**9.3.0 - 9.8.0 [COM BROWSER]**: Comece na "Parte 1 - Homebrew", mas passe à frente a parte de mudar a data e a hora e "Apagar os Dados Guardados" no ínicio.

**9.9.0 - 10.6.0 [COM BROWSER]**: Comece na "Parte 1 - Homebrew"

**\>=9.0.0 [SEM BROWSER] (indicado pelo último número na versão, como por exemplo 11.0.0*-33*, sendo *-0*):** Use as seguintes instruções para os vários pontos de acesso alternativos em vez da Parte 1
  + [Ninjhax](http://smealum.github.io/ninjhax2/) (requer o Cubic Ninja)  
  + [smashbroshax](https://gbatemp.net/threads/397194/) requer o Super Smash Bros e **só funciona na New 3DS**)
  + [oot3dhax](https://github.com/yellows8/oot3dhax) (requer o Ocarina of Time 3D e ou um Powersaves ou outra 3DS que já tenha o Homebrew Launcher)
  + [supermysterychunkhax](https://smd.salthax.org/) (requer o Pokémon Super Mystery Dungeon e outra 3DS que tenha o Homebrew Launcher)
  + [freakyhax](http://plutooo.github.io/freakyhax/) (requer o Freakyforms Deluxe)
  + [basehaxx](http://mrnbayoh.github.io/basehaxx/) (requer o Pokémon Omega Ruby/Alpha Sapphire entre a versão 1.0 e 1.4 com acesso às bases secretas e outra 3DS que tenha o Homebrew Launcher)
  + [BASICSploit](https://mrnbayoh.github.io/basicsploit/) (requires SmileBASIC)
  + [smilehax](https://plutooo.github.io/smilehax/) (requer o SmileBASIC)
  + [stickerhax](https://github.com/yellows8/stickerhax) (requer o Paper Mario: Sticker Star e outra 3DS que tenha o Homebrew Launcher)

**\>=10.7.0 [WITH BROWSER]**: Comece na "Parte 1 - Homebrew"
  + **Coloque o seu DNS primário como `107.211.140.065` para não ativar o verificador da versão do browser.**
  + Se estiver nesta versão do browser e alguma vez receber uma mensagem para atualizar o seu browser, vai precisar de um ponto de acesso alternativo como um dos acima pois o browser deteteu que não está na versão mais recente.
  + Assim que esta mensagem aparece pela primeira vez, é impossível removê-la portanto necessita de um ponto de acesso alternativo.

**11.0.0**: [Downgrade do Firmware](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Downgrade-do-Firmware), e depois siga as instruções para >=10.7.0 acima.

**If you are using a game for hax because your browser version is incompatible, you will need to enter HomeBrew Launcher using it and install menuhax. After installing menuhax, you no longer need the game to complete the rest of the guide.**