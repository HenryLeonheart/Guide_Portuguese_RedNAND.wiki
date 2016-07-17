O Homebrew Launcher tem vários pontos de entrada diferentes, ou métodos de arranque. O mais comum é o browserhax, que arranca o Homebrew Launcher utilizando apenas o navegador incluído. Este pode então ser usado para instalar o menuhax, que permite carregar num botão enquanto a consola arranca para executar o Homebrew Launcher antes de iniciar o resto do sistema.

<9.0.0: Pode encontrar informações de como atualizar para 9.2.0-20 [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0). O Browserhax não em suporte nas versões anteriores a 9.0.0.


9.0.0 e 9.8.0: deve seguir este guia, mas saltar os passos de alterar a data e a hora e inicializar os dados do browser no início.

9.9.0 e 10.5.0: deve seguir este guia tal como se encontra.

10.6.0 e 11.0.0, ou tem uma versão do browser (o último número do firmware como por exemplo 11.0.0**-33**) mais baixo que **-20**: Tem de usar as seguintes instruções para pontos de acesso alternativos em vez da parte 1.

Use as seguintes instruções para os vários pontos de acesso alternativos _em vez_ da Parte 1 (dado que o Browserhax e o Menuhax foram corrigidos na versão 10.6.0 e versões com menos do que -20 não podem ser usadas com o Browserhax.)

+ [ninjhax](http://smealum.github.io/ninjhax2/) (requer o jogo Cubic Ninja)
+ [smashbroshax](https://gbatemp.net/threads/tutorial-using-smashhax-with-linux.397194/) (requer o Super Smash Bros e **só funciona na New 3DS**)
+ [oot3dhax](https://github.com/yellows8/oot3dhax) (requer o jogo Ocarina of Time 3D e ou um Powersaves ou outra 3DS que já tenha o Homebrew Launcher)
+ [supermysterychunkhax](https://smd.salthax.org/) (requer o jogo Pokémon Super Mystery Dungeon e outra 3DS que tenha o Homebrew Launcher)
+ [freakyhax](https://plutooo.github.io/freakyhax/) (requer o jogo Freakyforms Deluxe)
+ [basehaxx](https://mrnbayoh.github.io/basehaxx/) (requer o Pokémon Omega Ruby/Alpha Sapphire entre a versão 1.0 e 1.4 com acesso às bases secretas e outra 3DS que tenha o Homebrew Launcher)
+ [BASICSploit](https://mrnbayoh.github.io/basicsploit/) (requer o SmileBASIC)

**11.0.0: TEM de ter ter feito um downgrade através de um hardmod para poder completar a parte 2 a seguir.**

<9.0.0: Pode encontrar instruções para atualizar para o firmware 9.2.0-20 [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0). O Browserhax não funciona nas versões anteriores a 9.0.0.

Se utiliza um jogo como método de entrada, necessita de entrar no Homebrew Launcher através dele em vez do browserhax ou menuhax enquanto estiver na versão 10.6.0/10.7.0. Após completar o downgrade inicial para a versão 9.2.0, já não necessita do jogo para completar o resto do guia.

#### Visão geral dos passos

Esta secção irá guiá-lo desde o descarregamento do Starter Pack do Homebrew Launcher do [Smealum](https://github.com/smealum) que inclui o ficheiro necessário para executar o Homebrew Launcher (`boot.3dsx`) como também outras aplicações uteis (as apps estão dentro de `/3ds/`).

Todos os pontos de acesso *hax (sendo os mais usados o Ninjhax, oot3dhax, menuhax e browserhax) após iniciarem o código exploit, iniciam um ficheiro chamado boot.3dsx que neste caso é o Homebrew Laucher. O ficheiro em questão pode ser qualquer homebrew `.3dsx` válido mas o Homebrew Launcher é preferível porque permite executar outros programas homebrew quando iniciado.

Este guia usa o browserhax que inicia o Homebrew Launcher através de um site, para instalar o menuhax que usa os temas da 3DS como exploit e é executado quando a consola inicia, sendo que se tiver a consola numa versão acima de 10.6.0, vai precisar de um dos pontos de acesso alternativos descritos acima.

Todas as versões acima de 9.9.0 incluem uma versão do browser que não permite aceder a qualquer site sem atualizar a consola primeiro, o que significa que normalmente seria necessário atualizar para executar o browserhax mas isso significaria corrigir o exploit.

A [alternativa](https://yls8.mtheall.com/3dsbrowserhax.php) para isto foi descoberta pelo [yellows8](https://github.com/yellows8) que consiste em mudar o relógio da 3DS e data para a especificada abaixo e iniciar os dados do browser rapidamente (antes da 3DS ligar-se à Nintendo para verificar a versão do browser). A partir daqui, pode-se continuar a usar o browser normalmente até o relógio atingir o dia seguinte ou que se saia do browser usando o botão do menu principal.

Seguindo isto, configura-se o menuhax (um exploit que usa temas personalizados) para iniciar o `boot.3dsx` (neste caso o Homebrew Launcher) quando pressionamos o botão D-Pad para baixo no momento em que ligamos a consola.


#### O que é necessário

+ O [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) de Homebrew
+ Uma ligação à Internet configurada na 3DS

#### Instruções

1. Copie os conteúdos da pasta `starter` em `starter.zip` para a raíz do cartão SD.
2. Abra o menu de temas, altere o tema para um diferente e depois altere para o original. Isto é necessário para inicializar os dados de temas.
3. Abra a aplicação Definições da Consola, depois vá a "Outras Definições" e carregue em "Data e Hora"
4. Altere a data para `1 de Janeiro de 2000`
5. Altere a hora para  `00:00`
6. Inicie o navegador web e depois abra as definições do navegador o mais depressa possível
7. Desça para baixo e carregue em "Apagar os Dados Guardados" o mais rápido possível
8. Navegue para `http://yls8.mtheall.com/3dsbrowserhax_auto.php` na sua 3DS ou scaneie o código QR abaixo (se aparecer um barra de deslocamento, faça zoom até ao máximo e toque no extremo direito do mesmo; tal pode requerer algumas tentativas)

![browserhax_auto](https://yls8.mtheall.com/3dsbrowserhax_auto_qrcode.png)
    
+ Se tiver algum erro, siga [este guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_browser)


9. A sua consola deverá abrir o homebrew menu
10. Abra a aplicação menuhax_manager 
11. Carregue no botão A para instalar, pode apresentar alguns erros, mas não há problema desde que apresente “Success” no fim
12. Volte ao menu menuhax_manager e selecione "Configure/check haxx trigger..."
13. Carregue no botão A para continuar e selecione "Type1"
14. Carregue no botão inferior do D-Pad e depois toque no ecrã tátil; este é o botão recomendado para iniciar o menuhax neste guia porque não interfere com quaisquer outras funções de ferramentas que vamos utilizar
15. Regresse ao menu principal do menuhax_manager, pressione B seguido de Start para voltar ao Homebrew Launcher
16. Utilize o botão Start para reiniciar
17. Pode agora carregar no botão inferior do D-Pad enquanto o Sistema arranca para iniciar o menu de homebrew
