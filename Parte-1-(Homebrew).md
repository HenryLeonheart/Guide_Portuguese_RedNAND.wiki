O Homebrew Launcher tem vários pontos de entrada diferentes, ou métodos de arranque. O mais comum é o browserhax, que arranca o Homebrew Launcher utilizando apenas o navegador incluído. Este pode então ser usado para instalar o menuhax, que permite carregar num botão enquanto a consola arranca para executar o Homebrew Launcher antes de iniciar o resto do sistema.

Se se encontra entre as versões 9.0.0 e 9.8.0, deve seguir este guia, mas saltar os passos de alterar a data e a hora no início.

Se se encontra entre as versões 9.9.0 e 10.5.0, deve seguir este guia tal como se encontra.

Se se encontra entre as versões 10.6.0 e 11.0.0 ou tem uma versão do browser (o último número do firmware como por exemplo 11.0.0**-33**) mais baixo que **-20**, tem de usar as seguintes instruções para pontos de acesso alternativos em vez da parte 1

+ [freakyhax](https://plutooo.github.io/freakyhax/) **(Atualmente o único ponto de entrada para hax que está totalmente funcional na versão 11.0.0)**
+ [ninjhax](http://smealum.github.io/ninjhax2/) **(está temporariamente não funcional na versão 11.0.0; espere por uma atualização; isto não se aplica aos utilizares com hardmod)**
+ [oot3dhax](https://github.com/yellows8/oot3dhax) (requer uo jogo Ocarina of Time 3D e ou um Powersaves ou outra 3DS que já tenha o Homebrew Launcher) **(está temporariamente não funcional na versão 11.0.0; espere por uma atualização; isto não se aplica aos utilizares com hardmod)**
+ [supermysterychunkhax](https://smd.salthax.org/) (requer o jogo Pokémon Super Mystery Dungeon e outra 3DS que tenha o Homebrew Launcher)
+ [smashbroshax](https://gbatemp.net/threads/tutorial-using-smashhax-with-linux.397194/) (requer o Super Smash Bros e **só funciona na New 3DS**)

**Se está na versão 11.0.0, TEM de ter ter feito um downgrade através de um hardmod para poder completar a parte 2 a seguir.**

O browserhax e o menuhax foram corrigidos na versão 10.6.0 e não irão funcionar.

Se se encontra numa versão inferior à 9.0.0, pode encontrar instruções para atualizar para a 9.2.0-20 [aqui](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Atualiza%C3%A7%C3%A3o-9.2.0). O browserhax não é compatível com versões inferiores à 9.0.0.

Se utiliza um jogo como método de entrada, necessita de entrar no Homebrew Launcher através dele em vez do browserhax ou menuhax enquanto estiver na versão 10.6.0/10.7.0. Após completar o downgrade inicial para a versão 9.2.0, já não necessita do jogo para completar o resto do guia.

#### Visão geral dos passos

Esta secção irá guiá-lo desde o descarregamento do Starter Pack do Homebrew Launcher do [Smealum](https://github.com/smealum) que inclui o ficheiro necessário para executar o Homebrew Launcher (`boot.3dsx`) como também outras aplicações uteis (as apps estão dentro de `/3ds/`).

Todos os pontos de acesso *hax (sendo os mais usados o Ninjhax, oot3dhax, menuhax e browserhax) após iniciarem o código exploit, iniciam um ficheiro chamado boot.3dsx que neste caso é o Homebrew Laucher. O ficheiro em questão pode ser qualquer homebrew `.3dsx` válido mas o Homebrew Launcher é preferível porque permite executar outros programas homebrew quando iniciado.

Este guia usa o browserhax que inicia o Homebrew Launcher através de um site, para instalar o menuhax que usa os temas da 3DS como exploit e é executado quando a consola inicia, sendo que se tiver a consola numa versão acima de 10.6.0, vai precisar de um dos pontos de acesso alternativos descritos acima.

Todas as versões acima de 9.9.0 incluem uma versão do browser que não permite aceder a qualquer site sem atualizar a consola primeiro, oq ue significa que normalmente seria necessário atualizar para executar o browserhax mas isso significaria corrigir o exploit.

A [alternativa](https://yls8.mtheall.com/3dsbrowserhax.php) para isto foi descoberta pelo [yellows8](https://github.com/yellows8) que consiste em mudar o relógio da 3DS e data para a especificada abaixo e iniciar os dados do browser rapidamente (antes da 3DS ligar-se à Nintendo para verificar a versão do browser). A partir daqui, pode-se continuar a usar o browser normalmente até o relógio atingir o dia seguinte ou que se saia do browser usando o botão do menu principal.

Seguindo isto, configura-se o menuhax (um exploit que usa temas personalizados) para iniciar o `boot.3dsx` (neste caso o Homebrew Launcher) quando pressionamos o botão D-Pad para baixo no momento em que ligamos a consola.


#### O que é necessário

+ O [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) de Homebrew
+ Uma ligação à Internet configurada na 3DS

#### Instruções

1. Copie os conteúdos da pasta `starter` em `starter.zip` para a raíz do cartão SD.
2. Abra o menu de temas, altere o tema para um diferente e depois altere para o original. Isto é necessário para inicializar os dados de temas.
3. Abra a aplicação Definições
4. Altere a data para `1 de Janeiro de 2000`
5. Altere a hora para  `00:00`
6. Inicie o navegador web e depois abra as definições do navegador o mais depressa possível
7. Desça para baixo e carregue em Inicializar Dados (também pode-se chamar Limpar Todos os dados) o mais rápido possível
8. Navegue para `http://yls8.mtheall.com/3dsbrowserhax_auto.php` na sua 3DS ou scaneie o código QR abaixo(se aparecer um cursor de deslocamento, aumente o zoom até ao máximo e toque no extremo direito do mesmo; tal pode requerer algumas tentativas)

![](https://camo.githubusercontent.com/da5d9c0980ff208ed585f74907be962c2681e593/68747470733a2f2f796c73382e6d746865616c6c2e636f6d2f33647362726f777365726861785f6175746f5f7172636f64652e706e67)

9. A sua consola deverá abrir o homebrew menu
10. Abra a aplicação menuhax_manager 
11. Carregue no botão A para instalar, pode apresentar alguns erros, mas não há problema desde que apresente “Success” no fim
12. Volte ao menu menuhax_manager e selecione "Configure/check haxx trigger..."
13. Carregue no botão A para continuar e selecione "Type1"
14. Carregue no botão inferior do D-Pad e depois toque no ecrã tátil; este é o botão recomendado para iniciar o menuhax neste guia porque não interfere com quaisquer outras funções de ferramentas que vamos utilizar
15. Regresse ao menu principal do menuhax_manager, pressione B seguido de Start para voltar ao Homebrew Launcher
16. Utilize o botão Start para reiniciar
17. Pode agora carregar no botão inferior do D-Pad enquanto o Sistema arranca para iniciar o menu de homebrew
