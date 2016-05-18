+ <a name="faq_latestfw" />**Q:** *Estou no firmware mais recente, a minha consola pode ser hackeada?*    
  **A:** Ver [isto](https://www.reddit.com/r/3dshacks/comments/4iry4s/).

+ <a name="faq_n3ds" />**Q:** *Tenho de fazer algo de diferente para a New 3DS vs Old 3DS ou 2DS?*    
  **A:** Todos os modelos são feitos da mesma maneira; O OTPHelper deteta automaticamente que modelo é que está a usar e executa a ação correta através da opção `One Click Setup`, incluindo desbloquear a RedNAND na New 3DS.

+ <a name="faq_updatecfw" />**Q:** *Como é que atualizo o Luma3DS?*    
  **A:** Use o Luma3DS Updater

+ <a name="faq_rednand" />**Q:** *Qual é a diferença entre RedNAND e EmuNAND?*    
  **A:** A RedNAND e a EmuNAND são ambas diferentes tipos de  [redirecionamento da NAND ](http://3dbrew.org/wiki/NAND_Redirection) com algumas diferenças na maneira como funcionam. A maior vantagem em usar a RedNAND em vez da EmuNAND é que a RedNAND vai ter *sempre* um [espaço](https://github.com/Plailect/Guide/wiki/NAND-Size) ocupado inferior à EmuNAND, independentemente do tamanho do chip da SysNAND. Por exemplo, um utilizador com uma New 3DS com uma NAND interna de 1.8GB vai ter um backup da RedNAND de 1.2GB.

+ <a name="faq_gatewaysky" />**Q:** *Ouvi falar nesta coisa que é preciso pagar (Gateway, Sky3DS, etc), é algo necessário?*    
  **A:** Não. O Arm9LoaderHax é um método superior de iniciar o hax que funciona no inicio do sistema e permite coisas como firmware personalizado verdadeiro.

+ <a name="faq_need" />**Q:** *O que é que é preciso para seguir este guia?*    
  **A:** Este guia pode ser feito sem qualquer custo com software gratuito e **(se estiver no 10.6.0 ou 10.7.0)** um jogo compatível como por exemplo **([Ocarina of Time 3D](http://www.nintendo.com/games/detail/the-legend-of-zelda-ocarina-of-time-3d-3ds) + um [PowerSaves Pro](http://www.amazon.com/dp/B00IVJ1M7M/) ou uma 3DS já hackeada)** OU **([Cubic Ninja](http://www.amazon.com/dp/B004SG211I) (funciona sem qualquer extra))**    
    *Nota: Se está a usar um jogo para hacks, vai precisar de entrar no Homebrew Launcher através desse jogo em vez do Menuhax ou Browserhax se estiver na versão 10.6.0/10.7.0. Após terminar o downgrade para 9.2.0 inicial, já não irás necessitar do jogo para completar o resto do guia.*

+ <a name="faq_risky" />**Q:** *Quão arriscado é hackear a minha consola?*    
  **A:** Brickar a consola é agora *basicamente* impossível a não ser que não sigam todas as verificações de segurança.

+ <a name="faq_piracy" />**Q:** *Posso piratear jogos com isto?*    
  **A:** Sim, mas não é explicado neste guia.

+ <a name="faq_piracy_online" />**Q:** *Posso jogar jogos pirateados online sem ser banido?*    
  **A:**Se está a jogar por flashcart, poderá ser banido, se for por outra maneira existente, não.

+ <a name="faq_piracy_header" />**Q:** *Preciso de algo chamado Private Header?*    
  **A:** Só é necessário para flashcarts.

+ <a name="faq_homebrew" />**Q:** *Posso utilizar homebrew e emuladores com isto?*    
  **A:** Sim! Os Firmwares personalizados não só permitem usar o Homebrew Launcher como também permitem a possibilidade de jogar hackroms de jogos que encontre na net legalmente mesmo que hajam atualizações.

+ <a name="faq_updates" />**Q:** *Is it safe to update CFW SysNAND?*    
  **A:** Yes, but if you are feeling apprehensive you can wait until there is confirmation it works.

+ <a name="faq_regionfree" />**Q:** *Posso usar isto para jogar jogos de outras regiões?*    
  **A:** O Luma3DS suporta patches de desbloqueio de regiões, o que permite aos utilizadores jogar jogos de outras regiões sem qualquer modificação ou passos extra.

+ <a name="faq_updates" />**Q:** *É seguro atualizar a SysNAND com um CFW?*    
  **A:** Sim, mas se se sentir apreensivo a cerca de atualizar, espere por uma confirmação no GbaTemp ou outras comunidades de hacking.

+ <a name="faq_support" />**Q:** *Onde me posso dirigir para suporte?*    
  **A:** Para suporte, contacte o Plailect ou outro operador de canal do [#3dshacks no Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

+ <a name="faq_le4gbsd" />**Q:** *Posso fazer isto com um cartão SD de 4GB (ou menos)*    
  **A:** Poderá fazer isto com um cartão de 4GB mas menos que isso é demasiado arriscado porque a EmuNAND irá ocupar um 1GB ou 2GB se for na New 3DS por exemplo. Poderá ter de desmontar o SD váras vezes para transferir os ficheiros para o computador e do computador para a 3DS mais vezes do que o guia indica. Nesse caso, fica a seu próprio risco.

+ <a name="faq_ge128gbsd" />**Q:** *Posso usar um cartão SD de 128GB (ou maior)?*    
  **A:** Sim, mas alguns utilizadores reportaram abrandamentos quando usam tamanhos tão grandes. Note que não se pode formatar estes cartões como exFAT; É necessário formatá-los como FAT32 e encher o cartão com dados até ter menos de 100GB.

+ <a name="faq_movesd" />**Q:** *Como movo os meus ficheiros para um novo cartão SD no final disto?*    
  **A:** Basta copiar os ficheiros para um novo cartão SD.

+ <a name="faq_NNID" />**Q:** *Posso continuar a utilizar o meu NNID?*    
  **A:** Se começou o guia com um NNID já vinculado e seguir todos os passos, vai continuar com o seu NNID.

+ <a name="faq_systransfer" />**Q:** *E Transferências de sistemas?*    
  **A:** Assim que terminar o guia, pode fazer uma transferência de sistema para uma consola com ou sem A9LH como se fosse uma consola regular; Os saves vão se manter mesmo para jogos perdidos.

+ <a name="faq_nopc" />**Q:** *Posso fazer isto sem um computador? (e.g. Um telemóvel Android)?*    
  **A:** Poderá completar até à parte 3 do guia (colocar a EmuNAND a funcionar). No entanto a partir da parte 4 neste momento, é necessário um computador para injetar o FBI no programa de Saúde & Segurança.

+ <a name="faq_problem" />**Q:** *Ajudem-me! Algo aconteceu e agora não consigo ligar a consola...*    
  **A:** Por favor veja a página [Resolução de Problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas).
