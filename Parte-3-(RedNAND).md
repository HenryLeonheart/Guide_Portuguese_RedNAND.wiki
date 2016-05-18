Esta parte do guia usa dois termos que já lhe devem ser familiares de maneira a que possa entender o que se está a passar: SysNAND e RedNAND (chama-se assim por ser uma NAND redirecionada). O termo SysNAND refere-se ao chip físico dentro da sua 3DS que contem todo o software do sistema, o Sistema Operativo, bootloader, e por aí em diante (jogos, temas, savegames, etc.). Fazer algo inseguro na SysNAND, mesmo que seja apenas remover um programa do sistema, pode resultar numa consola bloqueada (uma consola que não serve para nada).

Devido a isto, mantém-se a SysNAND na versão 9.2.0 como está mas copiamo-la para uma partição do cartão SD e depois redirecionamo-la para um Custom Firmware (Firmware Personalizado ou CFW) que a inicia. Usando este método, é possível desvincular as duas NANDs e ter um sistema utilizável na versão 9.2.0 do sistema e um sistema operativo secundário com a versão mais recente que depois é atualizado para permitir exploits.

Se a sua SysNAND alguma vez deixar de funcionar, tem um sistema bloqueado, mas se tiver uma RedNAND não funcional, apenas vai ter esta bloqueada, o que é facilmente corrigido. Um bloqueio da SysNAND pode ser apenas recuperado soldando alguns componentes internos da consola e copiando um backup previamente feito para a memória interna a partir do computador (ou usando o Arm9LoaderHax), mas um bloqueio da RedNAND pode ser recuperado usando apenas aplicações homebrew como o EmuNAND9 para restaurar o backup da RedNAND.

A RedNAND como é totalmente separada da SysNAND, pode ser atualizada para a versão mais recente, o que permite que possam jogar jogos num sistema "exploited"

**Infelizmente a RedNAND tem algumas [desvantagens](https://www.reddit.com/r/3dshacks/comments/49qj9w/arm9loaderhax_if_you_dont_like_sysnand_permahax/d0ud80d) e por isso é que apenas se vai utilizar a RedNAND para adquirir o OTP de forma segura e configurar o Arm9LoaderHax, que é superior.**

Esta parte do guia irá guiá-lo através de todo o processo de configurar a RedNAND e CFW no seu cartão SD e consola, depois formatar uma das NANDs para as desvincular uma da outra.

Note que os termos EmuNAND e RedNAND referem-se a maneiras ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

#### Visão geral dos passos

Esta seção irá guiá-lo através dos passos para estabelecer um CFW ("Custom Firmware"), mais especificamente o Luma3DS da [AuroraWright](https://github.com/AuroraWright/), que pode arrancar uma partição da RedNAND do cartão SD. Tal requer acesso ao kernel arm9 e é uma das razões para termos realizado o downgrade anteriormente.

A criação efetiva da RedNAND é gerida por uma aplicação chamada EmuNAND, de d0k3, que formata o seu cartão SD para conter uma partição neste que armazena uma cópia da memória interna do seu sistema (Chip NAND).

A NAND não contém quaisquer dos seus conteúdos de utilizados (jogos, gravações dlc, temas, etc), mas apenas todos os títulos do sistema, alguns ficheiros únicos para a consola e uma "ligação" para a pasta no seu cartão SD que realmente contém todo o seu conteúdo de utilizador. Esta "ligação" é que o é substituída durante uma formatação do sistema, o que faz com que a 3DS procure conteúdo numa nova pasta (com uma chave de encriptação diferente para que as outras NAND não a consigam utilizar).

Neste processo iremos copiar a NAND que contém esta ligação para a sua RedNAND e formatar a SysNAND, realizando um processo chamado "desconetar", que acontece quando se formata uma NAND para efetivamente parar as NAND uma da outra, garantido que estas não utilizam a mesma pasta do cartão SD, que pode causar vários efeitos secundários estranhos.

De seguida, atualizaremos a RedNAND para a versão mais recente, mas não a SysNAND, pois ainda necessitamos de aceder à mesma para explorar o kernel arm9.




#### O que é necessário

* [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Versão mais recente do [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Versão mais recente do [CakesFW](https://github.com/mid-kid/CakesForeveryWan/releases) (the .zip file)
* *New 3DS:*
   + Ficheiro zipado [firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) do NTR para o Luma3DS
* *Old 3DS:*
    + Ficheiro zipado [firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) do NTR para o Luma3DS

#### Instruções

1. Copie ambos os ficheiros `slot0x11key96.bin` e `slot0x25keyX.bin` para a raíz do cartão SD
2. Copie os conteúdos do ficheiro zipado CakesFW para a raíz do cartão SD
3. Copie os ficheiros zipados `firmware.bin` e `firmkey.bin` para a pasta `Cakes` no cartão SD
4. Copie e substitua a pasta `3ds` do ficheiro zipado EmuNAND9 zip para a raíz do cartão SD
5. Copie a pasta `TinyFormat` do ficheiro zipado TinyFormat para a pasta `/3ds/` no cartão SD
6. **Faça Backup de todos os ficheiros no cartão SD para o computador, todos os ficheiros serão eliminados no próximo passo**
7. Reinsira o cartão SD na 3DS, abra o Homebrew Launcher com o ponto de entrada à sua escolha
8. Abra o EmuNAND9 **(Isto pode ter de ser repetido algumas vezes - se mesmo assim não funcionar, tente refazer o downgrade para verificar que está tudo bem)**
9. Selecione a opção "Complete RedNAND setup"
10. Ignore a mensagem sobre o `starter.bin` e pressione A para continuar
11. Confirme e aguarde pelo fim do processo
12. Pressione Select no menu principal para ejetar o cartão SD
13. Coloque o cartão SD no computador e copie os ficheiros de volta para o cartão SD
14. Reinsira o cartão SD na 3DS e pressione Start para reiniciar 
15. Abra o Homebrew Launcher através do ponto de entrada que preferir
16. Abra o CakesFW **(Isto pode ter de ser repetido algumas vezes)**
17. Selecione a opção "Select Patches"
18. Ative as opções "Enable EmuNAND" e "Disable Signature Checks" e pressione Start para continuar
19. Selecione "Boot CFW" para entrar na RedNAND (tem de executar o CakesFW a partir do Homebrew Launcher sempre que quiser entrar na RedNAND)
20. Se iniciar o menu principal, está na RedNAND
21. Reinicie a consola para ir para a SysNAND e vá de novo ao Homebrew Launcher através do ponto de entrada que preferir (o menuhax irá sempre abrir o Homebrew Launcher a partir da SysNAND)
22. Abra o TinyFormat
23. Pressione o botão Y para formatar a sua SysNAND (Não se preocupe, está tudo guardado na RedNAND)
24. Faça a configuração inicial sem vincular o seu NNID, ele tem de continuar vinculado à RedNAND para evitar problemas
25. Crie uma pasta chamada "SysNAND" na primeira página do menu principal
26. Siga a Parte 1 para reinstalar o menuhax na SysNAND dado que a formatação removeu-o
27. Inicie a RedNAND e mude o tema da RedNAND para desinstalar o menuhax da RedNAND; ele pode causar problemas se não retirar e ter temas diferentes ajuda a distinguir as duas NANDs
28. **Se vir uma pasta SysNAND, então não está na RedNAND. NÃO ATUALIZE, DESCUBRA O QUE CORREU MAL**
29. Atualize a sua **RedNAND** para a versão mais atualizada usando as definições de sistema da 3DS (**Quando sair das Definições do sistema / Gestão de Dados, irá voltar à SysNAND peloq ue tenha a certeza de que está na RedNAND antes de atualizar!**)
30. A 3DS neste momento está configurada, deve abrir o CakesFW a partir do Homebrew Launcher sempre que quiser entrar na RedNAND; No final deste guia, irá iniciar a consola na SysNAND através de CFW por defeito em vez da SysNAND normal
