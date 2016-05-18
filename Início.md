**Antes de iniciar o guia, deve conhecer os riscos de fazer hacking na 3DS: SEMPRE que modificar o sistema, existe a possibilidade de bloquear a sua 3DS SEM POSSÍVEL RECUPERAÇÃO. São raras as vezes que acontecem mas são uma possibilidade na mesma por isso sigam TODAS as instruções TAL COMO ESTÃO APRESENTADAS.**

Cada parte deste guia foi feita de maneira a que possa ser usada independentemente das outras partes, portanto qualquer pessoa pode começar na parte que se aplique à sua situação. O resultado disto é que o software poderá ser listado mais do que uma vez em diferentes secções "O que é necessário?" Não é necessário descarregar o mesmo software várias vezes.

Este guia vai ser divido em duas grandes categorias: New 3DS e Old 3DS / 2DS.

A New 3DS é uma consola mais complicada de realizar esta instalação dado que nunca foi feita para ter o firmware 2.1.0 que é necessário fazer downgrade para como parte do processo para ter o Arm9LoaderHax (ver [Informações sobre o OTP](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Informa%C3%A7%C3%B5es-sobre-o-OTP) porquê caso esteja interessado em saber).

As Old 3DS e 2DS são extremamente semelhantes internamente. A única grande diferença que interessa neste guia é que apesar de nunca dito neste guia, nunca se deve fazer uma formatação do sistema da 2DS enquanto estiver num firmware anterior a 6.0.0 ou nunca conseguirá terminar a configuração inicial da consola.

Se precisar de formatar um novo cartão SD, pode usar [esta](http://www.ridgecrop.demon.co.uk/index.htm?guiformat.htm) ferramenta e colocar a alocação de memória como 32K.

*O seguinte aplica-se a todas as consolas:*

**Se já tiver CFW instalado numa versão entre 9.0.0 e 9.2.0, mude o trigger do menuhax para type 1 no D-Pad para baixo, depois siga o guia a partir da parte 4. Tome nota que onde quer que diga "RedNAND", pode fazer de conta que diz "EmuNAND". Eles são semelhantes e as instruções são iguais.**

Se a sua versão for anterior a 9.0.0, siga as instruções da página "Atualização 9.2.0" para atualizar diretamente para 9.2.0.

Se a sua versão for entre 9.0.0 e 9.1.0, não é preciso mudar nada e pode prosseguir do início. É idêntico ao 9.2.0.

Se a sua versão for entre 9.0.0 e 9.2.0, comece na "Parte 1 - Homebrew" e passe à frente a maioria da "Parte 2 - Fazer Downgrade" (mais informações nessa página.)

Se a sua versão estiver entre 9.3.0 e 10.7.0, comece na "Parte 1 - Homebrew" e siga todas as instruções.

**Se seguiu uma versão antiga deste guia que não incluia a SysNAND atualizada e quer mudar para esta + Luma3DS, basta restaurar o backup que fez antes de instalar o Arm9LoaderHax *(como por exemplo `sysNAND_original.bin`)* usando o Decrypt9 e seguindo o guia a partir da parte 5.**