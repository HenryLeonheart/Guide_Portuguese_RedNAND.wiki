[**Todas** as variações do sysUpdater, _incluindo_ o PlaiSysUpdater, têm uma _pequenissima_ chance de causa um "soft brick" assim que o downgrade estiver completo e a consola reinicie. Isto vai fazer com que o sistema inicie diretamente para o ecrã de erro da Nintendo dizendo aos utilizadores para desligar a consola.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[A razão de isto acontecer é desconhecida mas pode ser evitada ao formatar o sistema antes de fazer downgrade. Acontece com mais frequência a quem tem uma consola de embaixador ou com DSiWare instalado.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Assim que este erro acontece, só pode ser resolvido através da inicialização do modo de segurança (A + R + L + Cima no D-Pad) para atualizar para a versão do sistema mais recente.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Neste momento, a versão mais recente é a 11.0.0 que bloqueou completamente todos os meios de fazer downgrade por software e se alguém se deparar com este erro, não vão poder fazer downgrade a não ser que façam um downgrade do firmware](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

***

_Se se deparar com este erro e não conseguir usar o modo de recuperação, pode editar as definições da ligação à internet  desde que a 3DS falhe a ligar-se a qualquer ponto de acesso (como por exemplo o sinal não ter alcance ou desligar o router)_

Esta versão do PlaiSysUpdater (que é compatível com sistemas posteriores ao 9.2.0) usa um exploit instável e por causa disso, pode levar algumas tentativas até aparecerem os botões de escolha.

Se o PlaiSysUpdater deixar de responder em algum ponto durante o downgrade ou deixar de funcionar (que pode acontecer ocasionalmente), deve desligar a 3DS usando o botão de energia. Irá ficar com o que se chama de um "downgrade parcial" ou "parcial" que é recuperável.

Apesar de um sistema que foi downgraded poder mostrar no sistema 9.2.0, poderá não está feito. Deve reiniciar do início e fazer um downgrade uma segunda vez para instalar os ficheiros que estão em falta caso algo falhe a instalar. O Browserhax vai funcionar em downgrades parciais desde que esteja a utilizar a versão recomendada do PlaiSysUpdater.

**TEM de fazer downgrade com o pacote correto para a sua consola/região ou vai brickar.**

**Se estiver na versão 11.0.0, TEM de fazer um downgrade através de um hardmod para completar esta parte com sucesso.**

**Se tiver uma consola de embaixador com jogos GBA e/ou DSiWare, formate a consola primeiro para evitar que a consola fique bloqueada parcialmente ou totalmente bloqueada**

**Se tiver uma consola sem dados como saves, ou temas ou algo do género e não se importar de formatar, faça-o porque reduz imenso a probabilidade de ter um bloqueio parcial (antes de formatar, retire o cartão SD e desligue a net da consola)**

#### Visão geral dos passos

A 3DS tem dois processadores incorporados, o arm9 e o arm11. O processador arm11 é o que executa os jogos e aplicações enquanto que o arm9 trata das funcionalidades de segurança como as chaves criptográficas e verificação de assinaturas.

Para ter acesso ao Homebrew Launcher, a camada exterior do sistema de segurança da 3DS foi quebrada, a zona do utilizador do arm11. Isto significa que agora é possível operar com os mesmos privilégios que qualquer outro jogo ou aplicação. Indo mais fundo.

O último exploit do kernel arm9 que funciona sem passos extras ou hardware foi corrigido na versão 9.3.0, o que significa que de maneira a que seja possível termos os níveis mais altos de acesso que permitem a instalação do A9LH, é preciso fazer downgrade para um firmware anterior ao 9.3.0.

Neste caso, vai-se aproveitar o exploit de kernel arm11 chamado de "[svchax](https://github.com/aliaspider/svchax)" para conseguir instalar e desinstalar títulos do sistema que são componentes do sistema operativo. Isto permite desinstalar os títulos do sistema atuais e substitui-los com títulos mais antigos que possibilitam novamente a utilização de exploits já corrigidos como o exploit do kernel <9.2.0.

Para uma explicação mais detalhada sobre a segurança da 3DS, veja [esta](http://yifan.lu/2016/04/06/the-3ds-cryptosystem/) publicação do [Yifan Lu](https://github.com/yifanlu/).


#### O que é necessário

* O Homebrew Launcher e um ponto de entrada instalado (como o menuhax)
* Versão mais recente do [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Os ficheiros zipados da versão 9.2.0 para a sua consola e região: 
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))  
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))    
~
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Instruções
**Se já estiver no firmware 9.2.0-20, avance para o passo 18.**

1. **Agora é uma boa altura para usar um [gestor de saves](https://github.com/meladroit/svdt/releases) para fazer backup de quaisquer saves importantes (no caso de algo acontecer de errado inesperadamente)**
2. Copie e substitua a pasta `3ds` do zip do PlaiSysUpdater para a raíz do cartão SD
3. Copie e substitua a pasta `3ds` do zip do EmuNAND9 para a raíz do cartão SD
4. Apague qualquer pasta `updates` existente no cartão SD se houver alguma
5. Copie a pasta `updates` do pacote do firmware 9.2.0 para a raíz do cartão SD
6. Ejete o cartão SD e coloque-o na 3DS
7. Inicie o Homebrew Launcher (se seguiu a parte anterior, pode fazer isto pressionando o D-Pad para baixo quando se liga a consola)
**Se estiver a usar o supermysterychunchhax ou o smashbroshax como o seu ponto de entrada, deve abrir uma outra aplicação homebrew primeiro (como o menuhax_manager) e fechá-la novamente para que o svchax possa ser iniciado corretamente. (este problema ocorre devido aos conteúdos de memória não ficarem corrigidos)**
8. Abra o PlaiSysUpdater
9. Se não vir as opções de escolha com botões, desligue a consola no botão de energia e tente outra vez (Poderá ter de repetir várias vezes)
10. Se vir as opções que podem escolhidas com um botão, prossiga
11. Pressione o botão Y para fazer downgrade para 9.2.0
12. Se está preso onde diz "HAX INIT", desligue a consola ao pressionar o botão de energia e tente outra vez (isto pode ter de ser repetido várias vezes)
13. Espere; Não toque em nada mesmo que pareça que está bloqueado
14. Se mesmo depois de 30 segundo ainda estiver bloqueado, pode desligar a consola e tentar de novo
15. Se tiver um erro antes da instalação, desligue a consola e tente outra vez (Poderá ter de repetir várias vezes)
16. Se tiver um erro a meio da instalação, siga as instruções no inicio para downgrades parciais
17. Se bloquear na linha "Rebooting in 10 seconds" por mais de 10 segundos, pode desligar a 3DS em segurança
18. Se tiver um ecrã preto depois de fazer downgrade, siga este [guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_sys_down)
19. Quando iniciar a consola, mude o tema para qualquer outro tema, depois mude de volta para remover o menuhax
20. Reinstale o menuhax usando o browserhax e o HomeBrew Launcher (não precisa de reconfigurar nada, basta pressionar para instalar no menuhax_manager)
21. Verifique a sua versão nas Definições da Consola, deve estar no 9.2.0
22. Inicie o Homebrew Launcher usando o ponto de entrada da sua escolha (como o menuhax)
23. Abra o EmuNAND9 **(Isto pode ter de ser repetido algumas vezes)**
24. Vá a "EmuNAND Manager Options", escolha a opção "Backup SysNAND to file" e faça backup da SysNAND para `sysNAND.bin`
25. Pressione Select no menu principal para ejetar o cartão SD
27. Coloque o cartão SD no computador e copie `sysNAND.bin` para um local seguro; faça backups em várias localizações; este backup vai salvá-lo de um brick se algo correr mal no futuro **(O seu backup deve ter um tamanho igual ao que aparece [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; se não for igual, apague o backup e faça um de novo!)**
28. Pode apagar `sysNAND.bin` do cartão SD depois de copiado para o computador
29. Reinsira o cartão SD na 3DS e pressione Start para reiniciar