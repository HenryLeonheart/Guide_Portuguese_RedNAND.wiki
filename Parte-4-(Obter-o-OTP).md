**Se por alguma razão ficar preso no 2.1.0, leia todas as informações [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/3DS-Presa-%282.1.0-Sem-Browser-Funcional%29) página antes de tentar o quer que seja. Pode salvá-lo de bloquear a consola!**

O OTP é uma região única da consola de onde aparentemente derivam chaves específicas da consola, apesar de não se saber como. 

O OTP é necessário para usar o Arm9LoaderHax, que lhe permite, entre outras coisas, uma arranque completo 100% das vezes, velocidade de arranque da RedNAND quase tão rápida como uma sysNAND normal (ao utilizar algo como o Luma3DS) e um acesso ao Arm9 bastante antecipado. Também permite através do mesmo acesso ao Arm9, executar aplicações como o Decrypt9 para recuperar a consola de qualquer tipo de brick ou fazer modificações, Uncart para descarregar os conteúdos de cartuchos de jogos para um formato digital e até mesmo uma distribuição de Linux básica para a 3DS entre outras ferramentas!

Desde a versão 3.0 que o OTP é selado na fase inicial do arranque da sysNAND. Existe um exploit que funciona na versão 9.6 da New 3DS mas requer hardware extra. A solução que está a ser usada é fazer downgrade da RedNAND (para garantir que não há um downgrade parcial) para 2.1 e depois fazer flash da RedNAND na SysNAND para obter o OTP.

Se já tiver uma EmuNAND, pode seguir esta parte sem trocar para a RedNAND bastando seguir todos os passos relativos à RedNAND como se se referissem à sua EmuNAND.

Mais informações [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Informa%C3%A7%C3%B5es-sobre-o-OTP)  e [aqui](https://3dbrew.org/wiki/OTP_Registers).

**A sua RedNAND TEM ser da mesma região que a SysNAND ou irá BRICKAR Se alterou a região da sua RedNAND, TEM de criar uma RedNAND NOVA ou irá BRICKAR**

**TEM de fazer o downgrade com o pack correto para a região da sua consola ou irá BRICKAR**


#### O que é necessário

* Uma RedNAND funcional e um CFW (que deve ter obtido na parte 3)
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Versão mais recente do [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Versão mais recente do [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Versão mais recente do [OTPHelper](https://github.com/d0k3/OTPHelper/releases/)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* O Pacote de ficheiros zipado 2.1.0 para a sua consola e região:
 +    [New 3DS / Old 3DS ou 2DS 2.1.0 - EUR](https://mega.nz/#!MhcxXJKA!xcx62RvFiu7oKzCveqxUlDX1icv9UI-7BB1MoiWfn-Q) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDajdOM1QyQlhjRUk/view?usp=sharing))    
 +    [New 3DS / Old 3DS ou 2DS 2.1.0 - JAP](https://mega.nz/#!Ix9Fnb6Q!33ujhZnFLL48aY6mE_jEXuMFtCB7cugdg1eRH1geK94) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDYzBIckVEcW5IcW8/view?usp=sharing))   
 +    [New 3DS / Old 3DS ou 2DS 2.1.0 - USA](https://mega.nz/#!EpExwB6K!jfMSznN3_aT14N7LyM_BDBonBQz0mQTs0fx5pURoneU) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDWWtBODVzQWxpZ3c/view?usp=sharing))    

#### Instruções

##### Secção I - Trabalho Preparatório

1. **Agora é uma boa altura para usar um [gestor de saves]([save manager](https://github.com/meladroit/svdt/releases)) para fazer backup de quaisquer saves importantes (siga os passos 10 - 18 e depois instale o CIA do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases))**
2. Copie ambas as pastas `OTPHelper` e `Decrypt9WIP` dos ficheiros zip respetivos e coloque na pasta `/3ds/` do cartão SD
3. Copie o `PlaiSysUpdater.cia` do zip do PlaiSysUpdater, `TinyFormat.cia` do zip do TinyFormat, e ambos o ficheiros bin `arm11.bin` e `arm9.bin` do zip do OTPHelper para a raíz do cartão SD
4. Copie e substitua a pasta `3DS` do zip do FBI com a pasta que está na raíz do cartão SD
5. Reinsira o cartão SD na 3DS, pressione Start e inicie a 3DS na RedNAND usando qualquer CFW (se seguiu a parte 3 deste guia, pode fazer isso através da CakesFW no Homebrew Launcher)
6. **CERTIFIQUE-SE QUE SE ENCONTRA NA RedNAND (SE SEGUIU A PARTE 3, CONFIRME QUE NÃO TEM UMA PASTA CHAMADA SYSNAND)**
7. Atualize a sua **RedNAND** para a versão mais recente usando as definições do sistema se já não estiver atualizado (**NÃO ENTRE NA GESTÃO DE DADOS OU SAIA DAS DEFINIÇÕES DO SISTEMA PORQUE SE NÃO, IRÁ REINICIAR PARA A SYSNAND**)
8. Reinicie para a SysNAND
9. **Tenha a certeza que a Wi-Fi está ligada (que não tenha sido desligada nas definições do menu principal), não vai poder ligar a Wi-Fi no firmware 2.1**
10. Abra o Homebrew Launcher na SysNAND através do ponto de entrada da sua escolha
11. Abra o Decrypt9 **(Poderá ter de repetir várias vezes)**, vá à opção "EmuNAND Options" e selecione a opção "Health & Safety Dump" para extrair a aplicação Saúde & Segurança chamada `hs.app` **(Pode usar o botão para Cima / Baixo e Esquerda / Direita para mudar o nome)**
12. Pressione Select para ejetar o cartão SD e colocá-lo no computador
13. Extraia o Universal Inject Generater e copie o ficheiro `hs.app` do cartão SD e o `FBI.cia` do zip do FBI para a pasta `input`
14. Faça duplo clique no`go.bat` *(ou execute `go.sh` no Terminal com o Linux / Mac)*
15. Copie o ficheiro `FBI_inject_with_banner.app` para a raíz do cartão SD e reinsira o cartão na 3DS
16. Pressione B no Decrypt9, vá a "EmuNAND Options" e selecione"Health & Safety Inject"
17. Pressione para baixo e selecione `FBI_inject_with_banner.app`, depois pressione A para injetar
18. Vá ao menu principal e pressione Stat para reiniciar
19. Entre no Homebrew Launcher na sysNAND através do ponto de entrada da sua escolha
20. Abra o OTPHelper
21. Vá a "NAND Backup & Restore"
22. Faça backup da EmuNAND para o ficheiro `emuNAND_original.bin` **(Pode usar o botão para Cima / Baixo e Esquerda / Direita para mudar o nome)**
23. Vá às opções da SysNAND no menu principal
24. Faça backup da SysNAND para o ficheiro `sysNAND_original.bin`
25. Pressione Select no menu principal para ejetar o cartão SD
26. Coloque o cartão SD no computador, copie `sysNAND_original.bin` e `emuNAND_original.bin` para um local seguro no seu computador, vai precisar dos ficheiros mais tarde **(Os seus backups devem ter um tamanho idêntico aos [desta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; se não tiver o mesmo tamanho, deve apagá-los e fazer novos backups!)**
27. Apague `emuNAND_original.bin` e `sysNAND_original.bin` do seu cartão SD
28. Reinsira o cartão SD na 3DS, pressione Start e o botão direito ao mesmo tempo para reiniciar, inicie a 3DS e vá para a RedNAND usando qualquer CFW (se seguiu a parte 3 deste guia, deve fazer issoutlizando o CakesFW a partir do Homebrew Launcher)
29. Inicie a aplicação de Saúde e Segurança (que agora é o FBI) na RedNAND
30. Navegue até `TinyFormat.cia` e pressione A para instalar
31. Pressione o botão Home para sair do FBI e depois abra o TinyFormat usando o ícone do menu principal
32. Pressione Y para formatar a **RedNAND**
33. Reinicie e volte à RedNAND e complete a configuração do sistema inicial *sem* vincular um Nintendo Network ID
34. **Repita os passos 29 até 33, isto não é opcional (por outras palavras, tem de formatar a RedNAND duas vezes com o TinyFormat - se não o fizer, a sua consola pode brickar quando fizer o downgrade)**
35. Remova qualquer modificação feitas à TWL ou o PlaiSysUpdater poderá dar erro
36. Inicie a aplicação de Saúde e Segurança (que agora é o FBI)
37. Navegue até `PlaiSysUpdater.cia` e pressione A para instalar

##### Secção II - Fazer o Downgrade
1. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
2. Open OTPHelper, then go to "NAND Backup and Restore", then select the "EmuNAND Backup" option
3. Backup your RedNAND to `emuNAND_formatted.bin`
4. Press Select on the main menu to eject your SD card
5. Put your SD card in your computer, then copy over `emuNAND_formatted.bin` to a safe folder on your computer
6. Delete any existing `updates` folder from your SD card root that may be left over from a previous downgrade or update
7. Copy the `updates` folder from the 2.1.0 firmware zip to the root of your SD card
8. Reinsert your SD card into your 3DS, press Start and right at the same time to reboot, then boot your 3DS into RedNAND using any CFW
9. Open PlaiSysUpdater **on RedNAND**
10. Press X to downgrade RedNAND to 2.1.0
11. If you encounter an error at any point during the downgrade, restore your RedNAND backup from `emuNAND_formatted.bin` using OTPHelper through the Homebrew Menu on SysNAND. Afterwards, you can retry the downgrade on RedNAND, restoring from backup whenever it fails until it goes through successfully. *This downgrade process can take many many tries in some situations, just keep trying until it works*     
12. **RedNAND will be bricked by the downgrade on New 3DS (not on Old 3DS), but you will no longer be able to get into it on either since no current CFW can boot a 2.1.0 RedNAND (a black screen when you try to load RedNAND is normal)**
13. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
14. Open OTPHelper
15. Select "One Click Setup" and confirm. This can take a while.         
**(If this fails or gives you an error do NOT continue or you may BRICK; you should [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
16. Cross your fingers
17. Reboot
18. If you get a black screen, boot with the SD card remove then reinsert when you see the home menu. If this fails, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)

##### Section III - Getting the OTP

*(On 2DS at 2.1.0, the screen being stretched is normal)*

1. Go to `http://dukesrg.github.io/2xrsa.html?arm11.bin` on your 3DS
2. OTPHelper will launch, then select the "Dump otp.bin (0x100)" option
3. Press Select on the main menu to eject your SD card
4. Put your SD card in your computer, then copy over `otp.bin` to a safe folder on your computer.		
5. Ensure that `otp.bin` is 256 bytes
6. Backup `otp.bin` to multiple locations (such as online file storage)

##### Section IV - Restoring the System
1. Copy your `sysNAND_original.bin` backup from Section I to the root of your SD card
2. Reinsert your SD card into your 3DS then press B to return to the main menu
3. Go to "NAND Backup & Restore"
4. Restore SysNAND from `sysNAND_original.bin`
5. Cross your fingers
6. Reboot!
