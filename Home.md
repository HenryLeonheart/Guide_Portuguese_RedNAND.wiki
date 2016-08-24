#Se veio foi encaminhado para este guia, siga este novo guia no seguinte [link](https://github.com/HenryLeonheart/Guia/wiki)

**Última atualização do guia: 06/08/16**

---

## Este guia precisa da _sua_ ajuda para semear [estes](https://github.com/Plailect/Guide/archive/gh-pages.zip) torrents!

#### Para usar os ficheiros [torrent](https://pt.wikipedia.org/wiki/Arquivo_de_Torrent) neste guia, irá precisar de um cliente de torrent como [este](https://sourceforge.net/projects/trqtw/).

#### Leia todas as páginas introdutórias antes de proceder.

---

### **[Guia original em inglês](https://github.com/Plailect/Guide/wiki)**

**Outras traduções**

[Para visitar este tutorial en Español, pulsa aquí (traducido por Fernando51 e Armastan).](https://github.com/Armastan/Guia/wiki)    
[Pour visiter ce tutoriel en Français, cliquez ici (traduit par Ginkyway).](https://github.com/Ginkyway/Guide/wiki/Accueil)         
[Für den Deutschen Guide klickt hier (Übersetzt von Konsolenumbau.Expert).](https://github.com/KonsoleHL/Guide/wiki)    
[如需查看本教程的中文版，请点击这里（由majia67翻译）](
https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/)

---

**Antes de iniciar o guia, deve conhecer os riscos de fazer hacking na 3DS: SEMPRE que modificar o sistema, existe a possibilidade de bloquear a sua 3DS SEM POSSÍVEL RECUPERAÇÃO. São raras as vezes que acontecem mas são uma possibilidade na mesma por isso sigam TODAS as instruções TAL COMO ESTÃO APRESENTADAS.**

Este guia foi feito de maneira a ajudar um utilizador que tenha uma 3DS sem qualquer modificação até um firmware personalizado (CFW) através do Arm9LoaderHax (que permite um controlo quase completo sobre a consola para coisas como instalar software homebrew (feito pelos utilizadores/ temas feitos por utilizadores/ etc no menu principal).

**Tem havido alguma confusão entre utilizadores sobre que consolas têm e os seus nomes. Vejam [esta](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Informa%C3%A7%C3%B5es-das-Consolas) página para ver imagens de cada tipo de 3DS.**

Este guia vai funcionar nas New 3DS, Old 3DS e 2DS das regiões Europeias, Japonesas ou Americanas no firmware 11.0.0 ou inferior.

Este guia utiliza o Arm9LoaderHax, o melhor e mais recente método de ter um firmware personalizado que nos dá quase total controlo sobre a consola apenas milissegundos após o iniciar da mesma, que é semelhante ao efeito do BootMii para a Wii. Os benefícios deste são vários e como tal, é recomendado usar este guia sobre qualquer outro que dependa de software desatualizado (como o Menuhax ou RxTools). (Usamos o RxTools no guia para atualizar a consola de firmwares mais antigos para o 9.2.0 porque é o único que suporta esses firmwares).

Este guia vai acompanhar-vos em todos os passos para obter um ponto de entrada para o _Homebrew Launcher_, fazer downgrade para o firmware 9.2.0 de maneira a reativar _exploits_ que foram bloqueados, fazer downgrade para a versão 2.1.0 para obter o OTP que é específico a cada consola, restaurar o firmware 9.2.0 e finalmente instalar o Arm9LoaderHax + Luma3DS para ter homebrew permanente na SysNAND e um firmware personalizado verdadeiro.

**Se tudo correr de acordo com o plano, não vão perder nenhum dado da consola e irão ficar com tudo como estava antes de terem iniciado o guia (NNID, saves, etc vão ser preservados).**

As regiões da China, Coreia e Taiwan vieram com a versão 4.X (após o OTP ter sido selado pela consola) pelo que não podem fazer downgrade para a versão 2.1.0 de maneira a obter o OTP e por sua vez também não podem ter o Arm9LoaderHax. 

Uma grande parte deste guia é demorosa devido a extrações da NAND e downgrades, portanto o processo pode demorar várias horas devido ao processador lento da 3DS.

As regiões C,K e T podem temporariamente mudar para U, E ou J mas isso é fora do âmbito deste guia e portanto não irá ser explicado. 

Este guia foi escrito pelo Plailect onde o processo foi refinado e o software desenvolvido pelo pessoal fantástico do #Cakey no Freenode. Veja a página de créditos para os créditos completos, este guia não existiria sem eles. 

Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>