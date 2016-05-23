**Não pode usar o OTP de outra consola ou vai brickar GARANTIDAMENTE.**

O passo final deste guia é instalar o Arm9LoaderHax e configurar o Luma3DS para executar milissegundos após o iniciar da consola. Isto é feito com o SafeA9LHInstaller da [AuroraWright](https://github.com/AuroraWright/).

Isto vai instalar a versão do Arm9LoaderHax do [Delebile](https://github.com/delebile/arm9loaderhax)

**Se neste momento tem uma SysNAND atualizada + Cakes e quer mudar para o Luma3DS, siga apenas "Trabalho Preparatório".**

Este guia utiliza o modo "SysNAND atualizada", onde copia-se a RedNAND para a SysNAND (para manter os jogos instalados, etc.) e instala o Arm9LoaderHax para ter hax na SysNAND permanente e sem RedNAND.

Também vai ser configurado o Decrypt9 para ser executado no iniciar da consola caso seja necessário, o que nos dá a funcionalidade de poder restaurar a consola sempre que algo correr mal ou bloquear.

### Visão geral dos passos

Nesta secção, chegamos ao culminar de todo o processo feito até agora: instalar o arm9loaderhax.

Este é quase o melhor exploit no dispositivo que se pode ter porque é instalável permanentemente nas partições FIRM  da NAND e é executado muito antes do sistema operativo iniciar, permitindo não sóq ue funcione em _todas_ as versões instaladas como também proteger e recuperar de quase todas as situações que poderiam causar um bloqueio da consola numa consola sem o exploit como um menu principal não funcional ou um título não instalado corretamente.

Após instalar o payload que usa o OTP obtido na parte 4, configura-se o CFW para utilizar este exploit. O ficheiro 
`arm9loaderhax.bin` é o que é executado pelo arm9loaderhax depois de ser carregado pela NAND e pode ser qualquer payload válido arm9. Este ficheiro pode ser substituido a qualquer altura, no entanto o Luma3DS permite a execução de outros payloads através do pressionar de um botão.

Neste caso vai ser usado o Luma3DS da [AuroraWright](https://github.com/AuroraWright/) para abrir a SysNAND corrigida diretamente, o que permite dar a volta à necessidade de utilizar uma RedNAND, simplificando o processo de usar uma 3DS hackeada e também poupando espaço no cartão SD.

Assim que o arm9laoderhax é instalado e o Luma3DS é configurado com as definições corretas, irá ser feito um backup do cartão SD e formatá-lo usando o EmuNAND9 para remover qualquer RedNAND obsoleta e recuperar o espaço ocupado pela mesma anteriormente.

Durante este processo, também vão ser configurados alguns programas como: 

* **FBI** _(instala CIAs de jogos e aplicações)_
* **Luma3DS Updater** _(atualiza o CFW facilmente)_
* **Uncart** _(converte jogos de cartucho físicos em ficheiros digitais CIA)_
* **Decrypt9** _(permite restaurar as NANDs e outros antes do arranque do SO e permite recuperar de bloqueios da consola)_
* **EmuNAND9** _(gere instalações de RedNANDs entre outras funcionalidades)._


### O que é necessário

+ [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
+ [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
+ [slotkey_input.zip](https://mega.nz/#!R0VQGDLJ!LIUoz_ErqmbXpOO2cBsmyG6KGCgBdR5xjOg7EPci5Ao) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDN0ZaTjFfQkpNc3M/view?pref=2&pli=1))
+ Versão mais recente do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
+ Versão mais recente do [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
+ Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
+ Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
+ Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
+ Versão mais recente do [Uncart para o arm9loaderhax](https://github.com/AuroraWright/uncart/releases) 
+ Versão mais recente do [Star Updater](https://github.com/astronautlevel2/StarUpdater/releases)
+New 3DS:
+ [Firmware.bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zipado para o NTR da New 3DS   
+ O payload 11.0.0 para o Homebrew Launcher da sua região:
+ [ New 3DS - EUR](mega:///#!BwsB3ApC!T495cC4EoG74BxKuqxSeCr6xpToYT2IdtCbnbazx6ds) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDWjR2aHg2NEtZX3c/view?pref=2&pli=1))
+ [New 3DS - JPN](mega:///#!w9c2WIIB!TJtxWqENoid5evPZaZnvh0uAyfeRinR-167_9TFuAgE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDdnV4QWl4VzJveWs/view?pref=2&pli=1))
+ [New 3DS - USA](mega:///#!Y5FQFLwZ!aYqnCSB5hZcscObePMcN_1oJ8l70zPcMVI86XRFmnYM) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDY0s1Y0dTMXhieDA/view?pref=2&pli=1))

+Old 3DS:
+ [Firmware.bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zipado para o NTR da Old 3DS
+ O payload 11.0.0 para o Homebrew Launcher da sua região: 
+ [Old 3DS - EUR](mega:///#!go1XRRoK!CRUBgEAV5gAA95W3bK8yi78mRacXtANXrpUKrJOFCIA) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDcHliR0QxeTdBcUE/view?pref=2&pli=1))
+ [Old 3DS - JPN](mega:///#!RpFyGIbZ!IYjVxnSu33-kL28riaC5SoBR_f832QlgvNKmA721Vhc) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0JkMVpYZmc2T0k/view?pref=2&pli=1))
+ [Old 3DS - EUA](mega:///#!R1tGQKhK!Xi7IvjULTVzAkNU3s0opGtGbWLY_clL00BoCwQqk-Zo) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ3NMZURLa01lbTA/view?pref=2&pli=1))

###Instruções

####Secção I - Trabalho Preparatório

1. Apague a pasta `Decrypt9` da raíz do cartão SD se tiver uma
2. Apague a pasta `EmuNAND9` da raíz do cartão SD se tiver uma
3. Copie a pasta `a9lh` do `data_input.zip` para a raíz do cartão SD
4. Copie e substitua a pasta `a9lh` do `payload_input.zip` para a raíz do cartão SD
5. **Copie o seu `OTP.bin` especifico (o que obteu na Parte 4) para a pasta /a9lh/ na a raíz do cartão SD**
6. Copie e substitua a pasta `3ds` do zip do SafeA9LHInstaller para a raíz do cartão SD
7. Copie o `SafeA9LHInstaller.dat` do zip do SafeA9LHInstaller para a raíz do cartão SD
8. Copie o `hblauncher_loader.cia` do zip do `hblauncher_loader` para a raíz do cartão SD
9. Copie o `StarUpdater.cia` para a raíz do cartão SD
10. Copie o `arm9loaderhax.bin` e a pasta `luma` do zip do Luma3DS para a raíz do cartão SD
11. Copie o `Decrypt9WIP.bin`da pasta Decrypt9WIP para a pasta `/luma/payloads/` no seu cartão SD
12. Dentro da pasta `/luma/payloads`, renomeie o `Decrypt9WIP.bin` para `start_Decrypt9WIP.bin`
13. Copie e substitua a pasta `3DS` do zip do EmuNAND9 para a raíz do cartão SD
14. Copie o `EmuNAND9.bin` do zip do EmuNAND9 para a pasta `/luma/payloads/` no cartão SD
15. Dentro da pasta `/luma/payloads`, renomeie o `EmuNAND9.bin` para `y_EmuNAND9.bin`
16. Copie o `arm9loaderhax.bin` do zip do Uncart para a pasta `/luma/payloads/` no cartão SD
17. **Dentro da pasta `/luma/payloads`, renomeie o `arm9loaderhax.bin` para `x_Uncart.bin`**
18. Copie os conteúdos do ficheiro zipado `slotkey_input` para a raíz do cartão SD
19. Copie o `firmware.bin` from do zip do Firmware NTR da sua consola para a pasta `/luma/` na raíz do cartão SD (opcional) 
20. **Copie o payload para o Homebrew Launcher da versão 11.0.0 para a raíz do cartão SD**
21. Copie o backup `emuNAND_original.bin` da Secção I para a raíz do cartão SD

####Secção II - Instalar o Arm9LoaderHax

1. Reinsira o cartão SD na sua 3DS
2. Abra o Homebrew Launcher a partir da SysNAND através do ponto acesso da sua escolha
3. Inicie o SafeA9LHInstaller
4. Selecione Full Install
5. O instalador irá agora instalar o Arm9LoaderHax na sua consola (isto é muito rápido)
6. Pressione o botão Select quando ligar a consola para entrar no menu de configuração do Luma3DS.
+ Se se deparou com um ecrã preto, [siga este guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_sys_a9lh).
+ Se iniciar o SafeA9LHInstaller, [siga este guia de resolução de problemas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Resolu%C3%A7%C3%A3o-de-Problemas#ts_safe_a9lh).

####Secção III - Configurar o Luma3DS

1. Carregue no botão A button e no botão D-Pad para escolher as seguintes opções:
      1. "Autoboot SysNAND"
      2. "Show current NAND in System Settings" (opcional)
      3. "Show GBA boot screen in patched AGB_FIRM" (opcional, pode causar problemas com alguns jogos GBA)
      4. "Force A9LH detection"
2. Se tiver uma New 3DS, também pode usar a seguinte opção:
      1. Mude a opção "New 3DS CPU" para "Clock+L2(x)" para melhorar o desempenho dos jogos
3. Pressione Start para guardar e reiniciar

####Secção IV - Copiar os dados da RedNAND para a SysNAND

1. Reinicie e abra o Decrypt9 a paritr do arm9loaderhax pressionando Start quando a consola está a iniciar
2. Vá a "SysNAND Options"
3. Vá a "SysNAND Backup/Restore..."
4. Selecione "NAND Restore **(keep a9lh)**"
5. Confirme e restaure o `emuNAND_original.bin`

####Secção V - Remover a RedNAND do cartão SD

1. Pressione Select no menu principal para ejetar o cartão SD
2. Apague `emuNAND_original.bin` da raíz do cartão SD
3. **Faça backup de todos os ficheiros que estão no cartão SD para uma pasta no seu computador, todos os ficheiros irão ser apagados no próximo passo** (se seguiu a parte 3 deste guia, pode apagar o backup que já tinha feito e substituir por este)
4. Reinsira o cartão SD na 3DS.
5. Carregue no botão Y para executar o EmuNAND9
6. Vá a "SD Format Options", e depois "Format SD..."
7. Selecione a opção "Format SD Without EmuNAND"
8. Ignore a mensagem sobre o `starter.bin` e continue
9. Pressione Select no menu principal para ejetar o cartão SD
10. Volte a colocar os ficheiros no cartão SD que guardou previamente

####Secção VI - Finalizar a configuração

1. Reinsira o cartão SD na 3DS
2. A partir do menu "EmuNAND Manager Options", faça um backup da SysNAND chamado `sysNAND.bin`
3. Pressione Select no menu principal para ejetar o cartão SD e coloque-o no computador
4. Renomeie `sysNAND.bin` para `sysNAND-A9LHAX.bin` e copie-o para um local seguro no seu computador; este é um backup que já inclui o Arm9LoaderHax **(O seu backup deve ter o tamanho exato que aparece [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; se não for igual, apague o backup e faça um de novo!)**
5. Apague `sysNAND-A9LHAX.bin` do seu cartão SD
6. Reinsira o cartão SD na 3DS e pressione Start para reiniciar
7. Atualize a sua SysNAND para a versão mais recente através das definições do sistema
8. Abra a aplicação Saúde & Segurança (que agora é o FBI)
9. Selecione "SD"
10. Navegue até `hblauncher_loader.cia` e pressione A para instalar
11. Navegue até `StarUpdater.cia` e pressione A para instalar
12. Saia com o botão do menu principal
13. Execute o Homebrew Launcher a partir do ícone do menu principal pelo menos uma vez para descarregar o payload
14. Saia do Homebrew Launcher através de pressionar o botão Start e inicie o Star Updater
15. Selecione "Update unstable Luma3DS" para instalar o commit mais recente do CFW 
16. Reinicie!

Se tudo correu de acordo com o plano, o Arm9LoaderHax foi instalado na sua consola, a sua RedNAND foi copiada para a sua SysNAND, já não vai precisar da RedNAND, tem um instalador de CIAs e pode executar homebrews através do Homebrew Launcher que esta no seu menu principal. A sua consola agora entra automaticamente no CFW

Pode usar o Star Updater para atualizar o Luma3DS para a versão mais atualizada bastando para isso abrir e pressionar o botão A _(isto não é o mesmo que uma atualização do sistema; só descarrega e extrai os novos ficheiros do Luma3DS)_


+ Já não poderá iniciar a consola sem o cartão SD. É normal.
+ Agora irá sempre iniciar a consola na SysNAND por defeito.
+ Pode carregar no Select quando liga a consola para iniciar o menu de configuração do Luma3DS.
+ Pode carregar no Select quando liga a consola para iniciar o Decrypt9, uma ferramenta completa da NAND.
+ Pode carregar no Select quando liga a consola para iniciar o EmuNAND9, uma ferramenta completa para gerir a RedNAND e o cartão SD.
+ Pode carregar no Select quando liga a consola para iniciar o Uncart, uma ferramenta para [converter jogos físicos em ficheiros executáveis](https://www.reddit.com/r/3dshacks/comments/4hwuhf/).
+ Pode remover os ficheiros extra da raíz do cartão SD que não estejam nesta imagem.

![SD Card](https://camo.githubusercontent.com/e6e8e2594d153faa5f1d085d31dbbf988faaf392/687474703a2f2f692e696d6775722e636f6d2f4f786a5843314f2e706e67)

