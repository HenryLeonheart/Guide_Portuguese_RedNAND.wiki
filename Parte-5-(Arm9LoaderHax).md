Não pode usar o OTP de outra consola ou vai brickar GARANTIDAMENTE.

Este guia irá servir para instalar o atual CFW mais usado, neste caso o Luma3DS. Poderá instalar outros CFW se procurar no site Gbatemp. Não é aconselhável instalar o RxTools pois não tem Patches do FIRM que são necessários para poder atualizar a consola sem brická-la.

O Luma3DS tem mais funcionalidades que os outros CFW e é mais fácil de utilizar que outros CFWs, portanto é recomendado a novatos.

Atualmente o Luma3DS tem patches para jogar qualquer jogo de qualquer região, patches do AGB_FIRM e TWL_FIRM, o que permite instalar jogos de GBA e homebrew da DSi, entre outros.


# **Instalar o Luma3DS**

O passo final deste guia é instalar o Arm9LoaderHax e configurar o Luma3DS para executar milissegundos após o iniciar da consola. Isto é feito com o SafeA9LHInstaller da AuroraWright.

Isto vai instalar a versão do Arm9LoaderHax do [Delebile](https://github.com/delebile/arm9loaderhax)

Se seguiu uma versão antiga deste guia que não incluia SysNAND atualizada e quer mudar para esta configuração, siga o guia por completo exceto a "Secção II - Instalar o Arm9LoaderHax"

**Se neste momento tem uma SysNAND atualizada com outro CFW que suporte A9LH e quer mudar para o Luma3DS, siga apenas "Trabalho Preparatório".**

Este guia utiliza o modo "SysNAND atualizada", onde copia-se a RedNAND para a SysNAND (para manter os jogos instalados, etc.) e instala o Arm9LoaderHax para ter hax na SysNAND permanente e sem RedNAND.

Também vai ser configurado o Decrypt9 para ser executado no iniciar da consola caso seja necessário, o que nos dá a funcionalidade de poder restaurar a consola sempre que algo correr mal ou bloquear.


### O que é necessário

+ [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
+ [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
+ [slot0x05KeyY.bin](https://mega.nz/#!E9VDBApA!QJandFwHWGSGM6SRRwlUodL63ynKrYY9rJp98YXy6Ss) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDekc3YVVjN3dUTWs/view?usp=sharing))(opcional com a versão mais recente do Decrypt9WIP)
+ [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
+ [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
+ [slot0x1BKeyX.bin](https://mega.nz/#!opEjwCAL!6OryL37QQO_K_1UP6QG9hRnWvsWKiGSJjHXFcCCEaOI) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDY0RFYm0zdWFUWDQ/view?usp=sharing))
+ Versão mais recente do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
+ Versão mais recente do [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
+ Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
+ Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
+ Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
+ Versão mais recente do [Uncart para o arm9loaderhax](https://github.com/AuroraWright/uncart/releases) 
+ Versão mais recente do [Luma3DS Updater](https://mega.nz/#!4scyhIgC!TZuJBYYvF0tpGkPeG8_G1VQYWTx9IWVX8DZJahkCrWw) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDeFY0VzFGX0g1d0U/view?pref=2&pli=1)) 
+ [Firmware.bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zipado para o NTR da New 3DS   
+ [Firmware.bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zipado para o NTR da Old 3DS

###Instruções

####Secção I - Trabalho Preparatório

1. Apague a pasta `Decrypt9` da raíz do cartão SD se tiver uma
2. Copie a pasta `a9lh` do `data_input.zip` para a raíz do cartão SD
3. Copie e substitua a pasta `a9lh` do `payload_input.zip` para a raíz do cartão SD
4. **Copie o seu `OTP.bin` especifico (o que obteu na Parte 4) para a pasta /a9lh/ na a raíz do cartão SD**
5. Copie e substitua a pasta `3ds` do zip do SafeA9LHInstaller para a raíz do cartão SD
6. Copie o `SafeA9LHInstaller.dat` do zip do SafeA9LHInstaller para a raíz do cartão SD
7. Copie o `hblauncher_loader.cia` do zip do `hblauncher_loader` para a raíz do cartão SD
8. Copie o `arm9loaderhax.bin` e a pasta `luma` do zip do Luma3DS para a raíz do cartão SD
10. Dentro da pasta `/luma/payloads`, renomeie o `Decrypt9WIP.bin` para `start_Decrypt9WIP.bin`
11. Copie e substitua a pasta `3DS` do zip do EmuNAND9 para a raíz do cartão SD
12. Copie o `EmuNAND9.bin` do zip do EmuNAND9 para a pasta `/luma/payloads/` no cartão SD
13. Dentro da pasta `/luma/payloads`, renomeie o `EmuNAND9.bin` para `y_EmuNAND9.bin`
14. Copie o `arm9loaderhax.bin` do zip do Uncart para a pasta `/luma/payloads/` no cartão SD
15. Dentro da pasta `/luma/payloads`, renomeie o `arm9loaderhax.bin` para `x_Uncart.bin`
16. Copie o `slot0x05KeyY.bin`, `slot0x11key96.bin`, `slot0x1BKeyX.bin`, e `slot0x25keyX.bin` para a raíz do cartão SD
17. Copie o `firmware.bin` from do zip do Firmware NTR da sua consola para a pasta `/luma/` na raíz do cartão SD (opcional) 
18. Copie o backup `emuNAND_original.bin` da Secção I para a raíz do cartão SD

####Secção II - Instalar o Arm9LoaderHax

1. Reinsira o cartão SD na sua 3DS
3. Inicie o SafeA9LHInstaller
4. "Exploiting arm9" deverá ser quase instantâneo, se ficar bloqueado, reinicie e tente outra vez
5. Selecione Full Install
6. O instalador irá agora instalar o Arm9LoaderHax na sua consola (isto é muito rápido)
7. A sua consola deverá reiniciar e irá aparecer o menu de configuração do Luma3DS menu. Se tiver um ecrã preto, por favor siga o guia de resolução de problemas.

####Secção III - Configurar o Luma3DS

1. Carregue no botão A button e no botãoD-Pad para escolher as seguintes opções:
      1. "Autoboot SysNAND"
      2. "Show current NAND in System Settings" (opcional)
      3. "Show GBA boot screen in patched AGB_FIRM" (opcional, pode causar problemas com alguns jogos GBA)
2. Se tiver uma New 3DS, também pode usar a seguinte opção:
      1. Mude a opção "New 3DS CPU" para "Clock+L2(x)" para melhorar o desempenho dos jogos
3. Pressione Start para guardar e reiniciar

####Secção IV - Copiar os dados da RedNAND para a SysNAND

1. Reinicie e abra o Decrypt9 a paritr do arm9loaderhax pressionando Start quando a consola está a iniciar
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
8. Pressione Select no menu principal para ejetar o cartão SD
9. Volte a colocar os ficheiros no cartão SD que guardou préviamente

####Secção VI - Finalizar a configuração

1. Do menu EmuNAND Manager Options, faça um backup da SysNAND chamado `sysNAND.bin`
2. Pressione Select no menu principal para ejetar o cartão SD e coloque-o no computador
3. Renomeie `sysNAND.bin` para `sysNAND-A9LHAX.bin` e copie-o para um local seguro no seu computador; este é um backup que já inclui o Arm9LoaderHax **(O seu backup deve ter o tamanho exato que aparece [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; se não for igual, apague o backup e faça um de novo!)**
4. Apague `sysNAND-A9LHAX.bin` do seu cartão SD
5. Reinsira o cartão SD na 3DS e pressione Start para reiniciar
6. Atualize a sua SysNAND para a versão mais recente
7. Abra a aplicação Saúde & Segurança (que agora é o FBI)
8. Navegue até `hblauncher_loader.cia` e pressione A para instalar
9. Navegue até `lumaupdate_1.1.2.cia` e pressione A para instalar
10. Execute o Homebrew Launcher a partir do ícone do menu principal pelo menos uma vez para descarregar o payload

Se tudo correu de acordo com o plano, o Arm9LoaderHax foi instalado na sua consola, a sua RedNAND foi copiada para a sua SysNAND, já não vai precisar da RedNAND, tem um instalador de CIAs e pode executar homebrews através do Homebrew Launcher que esta no seu menu principal. A sua consola agora entra automaticamente no CFW


+ Já não poderá iniciar a consola sem o cartão SD. É normal.
+ Agora irá sempre iniciar a consola na SysNAND por defeito.
+ Pode carregar no Select quando liga a consola para iniciar o menu de configuração do Luma3DS.
+ Pode carregar no Select quando liga a consola para iniciar o Decrypt9, uma ferramenta completa da NAND.
+ Pode carregar no Select quando liga a consola para iniciar o EmuNAND9, uma ferramenta completa para gerir a RedNAND e o cartão SD.
+ Pode carregar no Select quando liga a consola para iniciar o Uncart, uma ferramenta para converter jogos físicos em ficheiros executáveis.
+ Pode remover os ficheiros extra da raíz do cartão SD que não estejam nesta imagem.

![SD Card](https://camo.githubusercontent.com/e6e8e2594d153faa5f1d085d31dbbf988faaf392/687474703a2f2f692e696d6775722e636f6d2f4f786a5843314f2e706e67)

