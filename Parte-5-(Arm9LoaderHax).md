**Não pode usar o OTP de outra consola ou vai bloquear a consola GARANTIDAMENTE.**

O passo final deste guia é instalar o Arm9LoaderHax e configurar o Luma3DS para executar milissegundos após o iniciar da consola. Isto é feito com o SafeA9LHInstaller da [AuroraWright](https://github.com/AuroraWright/).

Isto vai instalar a versão do Arm9LoaderHax da [AuroraWright](https://github.com/AuroraWright/arm9loaderhax)

Este guia utiliza o modo "SysNAND atualizada", onde copia-se a RedNAND para a SysNAND (para manter os jogos instalados, etc.) e instala o Arm9LoaderHax para ter hax na SysNAND permanente e sem RedNAND.

Também vão ser configurados alguns payloads para usar com o arm9loaderhax, o que nos permite recuperar a consola de algum bloqueio na SysNAND.

#### Visão geral dos passos

Nesta secção, chegamos ao culminar de todo o processo feito até agora: instalar o arm9loaderhax.

Este é quase o melhor exploit no dispositivo que se pode ter porque é instalável permanentemente nas partições FIRM  da NAND e é executado muito antes do sistema operativo iniciar, permitindo não só que funcione em _todas_ as versões instaladas como também proteger e recuperar de quase todas as situações que poderiam causar um bloqueio da consola numa consola sem o a9lh como um menu principal não funcional ou um título não instalado corretamente.

O ficheiro `arm9loaderhax.bin` é o que é executado pelo arm9loaderhax depois de ser carregado pela NAND e pode ser qualquer payload válido arm9. Este ficheiro pode ser substituido a qualquer altura, no entanto o Luma3DS permite a execução de outros payloads através do pressionar de um botão.

Neste caso vai ser usado o Luma3DS da [AuroraWright](https://github.com/AuroraWright/) para abrir a SysNAND modificada diretamente, o que permite dar a volta à necessidade de utilizar uma RedNAND, simplificando o processo de usar uma 3DS hackeada e também poupando espaço no cartão SD.

Assim que o arm9loaderhax é instalado e o Luma3DS é configurado com as definições corretas, irá ser feito um backup do cartão SD e formatá-lo usando o EmuNAND9 para remover qualquer RedNAND obsoleta e recuperar o espaço ocupado pela mesma anteriormente.

Assim que o arm9loaderhax estiver instalado e o Luma3DS configurado com as opções corretas, faz-se um backup do cartão SD e formata-se usando o EmuNAND9 para remover a RedNAND obsoleta e recuperar o espaço no cartão SD préviamente utilizado.

Durante este processo, também vão ser configurados alguns programas como: 

* **FBI** _(instala CIAs de jogos e aplicações)_
* **Luma3DS Updater** _(atualiza o CFW facilmente)_
* **Decrypt9** _(Ferramentas da NAND e permite decriptar cartuchos para converter para ficheiros CIA digitais)
* **Hourglass9** _(permite restaurar as NANDs e outros antes do arranque do SO e permite recuperar de bloqueios da consola)_
* **EmuNAND9** _(gere instalações de RedNANDs entre outras funcionalidades)._

Os payloads com screen-init do arm9loaderhax ligam o ecrã antes de passar o controlo para o arm9loaderhax.bin (o que faz com que funcione com todos os ficheiros arm9loaderhax.bin), enquanto que os payloads que não têm screen-init (o que permite o arm9loaderhax.bin controlar a luminosidade durante o arranque e faz com que a consola inicie como uma consola sem modificações). Pode escolher qualquer um dos dois (o guia costumava ter só payloads com screen-init).

#### O que é necessário

* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([mirror](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* <a href="https://plailect.github.io/Guide/aeskeydb.torrent" target="_blank">aeskeydb.bin</a> ([mirror](https://mega.nz/#!lhMnnDRJ!1ss7wJNU6ep02nCzEBHLytZd6he79UAnvq7G9hzL2uk)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdGRPbzltTzJTRzg))
* Versão mais recente do [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
  + Ver os parágrafos acima sobre a explicação sobre "screeninit" e "noscreeninit"
* Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Versão mais recente do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Versão mais recente do [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* Versão mais recente do [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Versão mais recente do [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases)
* Versão mais recente do [DspDump](https://github.com/Cruel/DspDump/releases)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/)
* Versão mais recente do [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) de Homebrew

####Instruções

##### Secção I - Trabalho Preparatório

1. **Copie os ficheiros `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin` e `firm0firm1.xorpad` da raíz do cartão SD para um local seguro no seu computador e faça backup deles em vários locais (como por exemplo em sites de armazenamento na nuvem); eles não substituem os backups da NAND mas no caso de perda de backups, eles podem salvá-lo de uma perda total de dados (depois de que a investigação neste campo esteja terminada)**
2. Apague os ficheiros `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin` e `firm0firm1.xorpad` do seu cartão SD
3. Apague a pasta `EmuNAND9` da raíz do cartão SD se tiver uma
4. Apague a pasta `3ds` da raíz do cartão SD
5. Copie os conteúdos da pasta `starter` do zip do `starter.zip` para a raíz do cartão SD
   + *(isto vai fazer reset às aplicações do Homebrew Launcher para as existentes por defeito dado não precisar das anteriores)*
6. Copie a pasta `a9lh` do `data_input_v2.zip` para a raíz do cartão SD
7. Copie os ficheiros `payload_stage1.bin` e `payload_stage2.bin` do ficheiro zip do arm9loaderhax para a pasta `a9lh` na raíz do cartão SD
8. Copie os ficheiros `arm11.bin` e `arm9.bin` do ficheiro zip do SafeA9LHInstaller zip para a raíz do cartão SD
9. Copie o `hblauncher_loader.cia` do zip do `hblauncher_loader` para a raíz do cartão SD
10. Copie o `lumaupdater.cia` do zip do Luma3DS Updater para a raíz do cartão SD
11. Copie o `FBI.cia` do zip do  FBI para a raíz do cartão SD
12. Copie o `arm9loaderhax.bin` e a pasta `luma` do zip do Luma3DS para a raíz do cartão SD
13. Copie o `Hourglass9.bin`do zip do Hourglass9 para a pasta `/luma/payloads/` no seu cartão SD e renomeie o ficheiro `Hourglass9.bin` para `start_Hourglass9.bin`
14. Copie o `EmuNAND9.bin` do zip do EmuNAND9 para a pasta `/luma/payloads/` no cartão SD e renomeie o `EmuNAND9.bin` para `y_EmuNAND9.bin`
15. Copie o Decrypt9WIP.bin` do zip do Decrypt9WIP para a pasta `/luma/payloads/` no cartão SD e renomeie o `Decrypt9WIP.bin` para `x_Decrypt9WIP.bin`
16. Copie o ficheiro `aeskeydb.bin` para a raíz do cartão SD
17. Copie o ficheiro `DspDump.3dsx` para a pasta `/3ds/` do seu cartão SD
18. Copie o backup `emuNAND_original.bin` e o `emuNAND_original.sha` da Secção II da Parte 4 para a raíz do cartão SD

##### Secção II - Instalar o Arm9LoaderHax

1. Reinsira o cartão SD na sua 3DS na versão 2.1.0
2. Vá ao site `http://dukesrg.github.io/2xrsa.html?arm11.bin` na sua 3DS
    + Se tiver um erro, [siga este guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_browser)
    + Se tiver um ecrã "glitched", [siga este guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_safe_a9lh_screen)
3. Selecione Full Install
4. O instalador irá agora instalar o Arm9LoaderHax na sua consola (isto é muito rápido)
5. A seguir a isto, vai iniciar a consola com um ecrã preto que é normal (O Luma3DS não cosnegue iniciar uma NAND na versão 2.1.0)
6. Copie o `OTP.bin` especifico da sua consola da pasta `/a9lh/` para um local seguro no seu computador e faça backup dele em vários locais (como por exemplo, armazenamento online)

##### Secção III - Configurar o Luma3DS

1. Pressione o botão Select quando inicia a consola para abrir o menu do Luma3DS
  + Se tiver um ecrã preto, siga este guia de [resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolução-de-Problemas#ts_sys_a9lh).    
  + Se iniciar o SafeA9LHInstaller, siga este guia de [resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolução-de-Problemas#ts_safe_a9lh).
2. Carregue no botão A button e no botão D-Pad para escolher as seguintes opções:
      + "Autoboot SysNAND"
      + "SysNAND is updated"
      + "Force A9LH detection"
      + "Show current NAND in System Settings" (opcional a não ser que tenha uma RedNAND)
      + "Show GBA boot screen in patched AGB_FIRM" (opcional, pode causar problemas com alguns jogos GBA)
3. Se tiver uma New 3DS, também *pode* usar a seguinte opção:
      1. Mude a opção "New 3DS CPU" para "Clock+L2(x)" para melhorar o desempenho dos jogos
4. Pressione Start para guardar e reiniciar
5. A seguir a isto, vai iniciar a consola com um ecrã preto que é normal (O Luma3DS não cosnegue iniciar uma NAND na versão 2.1.0)


##### Secção IV - Copiar os dados da RedNAND para a SysNAND

1. Reinicie e abra o Hourglass9 a paritr do arm9loaderhax pressionando Start quando a consola está a iniciar
2. Vá a "SysNAND Backup/Restore..."
3. Selecione "SysNAND Restore"
4. Confirme e restaure o `emuNAND_original.bin`
5. A sua consola agora deve ligar-se corretamente.
  + Se tiver um ecrã preto, [siga este guia de resolução de problemas](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-a-black-screen-on-boot-with-an-old-3ds-which-has-been-downgraded-from-the-gateway-menu-in-the-past)

##### Secção V - Remover a RedNAND do cartão SD

1. Pressione Select no menu principal para ejetar o cartão SD
2. Apague os ficheiros `emuNAND_original.bin` e `emuNAND_original.sha` da raíz do cartão SD
3. **Faça backup de todos os ficheiros que estão no cartão SD para uma pasta no seu computador, todos os ficheiros irão ser apagados no próximo passo** (se seguiu a parte 3 deste guia, pode apagar o backup que já tinha feito e substituir por este)
4. Reinsira o cartão SD na 3DS.
5. Carregue no botão Y para executar o EmuNAND9
6. Vá a "SD Format Options", e depois "Format SD..."
7. Selecione a opção "Format SD (No EmuNAND)"
8. Pressione Select no menu principal para ejetar o cartão SD
9. Volte a colocar os ficheiros no cartão SD que guardou previamente

##### Secção VI - Finalizar a configuração

1. Reinsira o cartão SD na 3DS
2. A partir do menu "EmuNAND Manager Options", faça um backup da SysNAND chamado `sysNAND.bin`
3. Pressione Select no menu principal para ejetar o cartão SD e coloque-o no computador
4. Renomeie `sysNAND.bin` para `sysNAND-A9LHAX.bin` e `sysNAND.sha` para `sysNAND-A9LHAX.sha` e copie ambos para um local seguro no seu computador; este é um backup que já inclui o Arm9LoaderHax **(O seu backup deve ter o tamanho exato que aparece [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; se não for igual, apague o backup e faça um de novo!)**
5. Apague `sysNAND-A9LHAX.bin` e `sysNAND-A9LHAX.sha` do seu cartão SD
6. Reinsira o cartão SD na 3DS e pressione Start para reiniciar
7. Atualize a sua SysNAND para a versão mais recente através das definições do sistema
8. Abra a aplicação Informações sobre Saúde e Segurança (que agora é o FBI)
9. Selecione "SD"
10. Navegue até `FBI.cia` e pressione A para instalar
11. Navegue até `hblauncher_loader.cia` e pressione A para instalar
12. Navegue até `lumaupdater.cia` e pressione A para instalar
13. Saia com o botão do menu principal
14. Execute o Homebrew Launcher a partir do ícone do menu principal pelo menos uma vez para descarregar o payload
15. Selecione o "DSP Dump"
16. Pressione Start quando pedir para sair
17. Reinicie e mantenha pressionado o botão Start para iniciar o Hourglass9
18. Vá a "SysNAND Backup/Restore" e selecione "Health&Safety Inject"
19. Selecione o ficheiro `hs.app` (o original da Parte 4) e pressione A para confirmar a injeção
20. Pressione Start no menu principal para reiniciar!

Se tudo correu de acordo com o plano, o Arm9LoaderHax foi instalado na sua consola, a sua RedNAND foi copiada para a sua SysNAND, já não vai precisar da RedNAND, tem um instalador de CIAs e pode executar homebrews através do Homebrew Launcher que esta no seu menu principal. A sua consola agora entra automaticamente no CFW

Pode usar o Luma3DS Updater para atualizar o Luma3DS para a versão mais atualizada bastando para isso abrir e pressionar o botão A _(isto não é o mesmo que uma atualização do sistema; só descarrega e extrai os novos ficheiros do Luma3DS)_


+ Já não poderá iniciar a consola sem o cartão SD. É normal.
+ Agora irá sempre iniciar a consola na SysNAND com um Firmware Personalizado por defeito.
+ Pode carregar no Select quando liga a consola para iniciar o menu de configuração do Luma3DS.
+ Pode carregar no Start quando liga a consola para iniciar o Hourglass9, uma ferramenta completa da NAND.
+ Pode carregar no Y quando liga a consola para iniciar o EmuNAND9, uma ferramenta completa para gerir a RedNAND e o cartão SD.
+ Pode carregar no X quando liga a consola para iniciar o Decrypt9, uma ferramenta completa da NAND + ferramenta de decriptação que permite [converter um cartucho físico](https://www.reddit.com/r/3dshacks/comments/4qgap3/) num ficheiro instalável.

Pode atualizar a sua instalação do arm9loaderhax no futuro seguindo as seguintes instruões na página para [atualizar o arm9loaderhax](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualizar-o-Arm9LoaderHax)

Para utilizar o NTR CFW, descarregue o `ntr.bin` [desta](https://github.com/44670/BootNTR/releases) página e copie o ficheiro para a raíz do cartão SD, depois instale o BootNTR.bin [desta](https://github.com/astronautlevel2/BootNTR/releases/) página.

![SD Card](http://i.imgur.com/TbXejSM.png)

