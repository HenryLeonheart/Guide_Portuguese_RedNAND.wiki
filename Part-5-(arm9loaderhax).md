Não pode usar o OTP de outra consola ou vai brickar GARANTIDAMENTE.

Este guia irá servir para instalar o atual CFW mais usado, neste caso o Luma3DS. Poderá instalar outros CFW se procurar no site Gbatemp. Não é aconselhável instalar o RxTools pois não tem Patches do FIRM que são necessários para poder atualizar a consola sem brická-la.

O Luma3DS tem mais funcionalidades que os outros CFW e é mais fácil de utilizar que outros CFWs, portanto é recomendado a novatos.

Atualmente o Luma3DS tem patches para jogar qualquer jogo de qualquer região, patches do AGB_FIRM e TWL_FIRM, o que permite instalar jogos de GBA e homebrew da DSi, entre outros.


# **Instalar o Luma3DS**

O passo final deste guia é instalar o Arm9LoaderHax e configurar o Luma3DS para executar milissegundos após o iniciar da consola. Isto é feito com o SafeA9LHInstaller da AuroraWright.

Isto vai instalar a versão do Arm9LoaderHax do [Delebile](https://github.com/delebile/arm9loaderhax)

Se seguiu uma versão antiga deste guia que não incluia SysNAND atualizada e quer mudar para esta configuração, siga o guia por completo exceto a "Secção II - Instalar o Arm9LoaderHax"

Se neste momento tem uma SysNAND atualizada com outro CFW que suporte A9LH e quer mudar para o Luma3DS, siga apenas "Trabalho Preparatório".

Este guia utiliza o modo "SysNAND atualizada", onde copia-se a RedNAND para a SysNAND (para manter os jogos instalados, etc.) e instala o Arm9LoaderHax para ter hax na SysNAND permanente e sem RedNAND.

Também vai ser configurado o Decrypt9 para ser executado no iniciar da consola caso seja necessário, o que nos dá a funcionalidade de poder restaurar a consola sempre que algo correr mal ou brickar.


#### O que é necessário

+ [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
+ [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
+ [slot0x05KeyY.bin](https://mega.nz/#!E9VDBApA!QJandFwHWGSGM6SRRwlUodL63ynKrYY9rJp98YXy6Ss) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDekc3YVVjN3dUTWs/view?usp=sharing))
+ [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
+ [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
+ [slot0x1BKeyX.bin](https://mega.nz/#!opEjwCAL!6OryL37QQO_K_1UP6QG9hRnWvsWKiGSJjHXFcCCEaOI) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDY0RFYm0zdWFUWDQ/view?usp=sharing))
+ Versão mais recente do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
+ Versão mais recente do [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
+ Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
+ Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
+ Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
+ Versão mais recente do [Uncart para o arm9loaderhax](https://github.com/AuroraWright/uncart/releases) 
+ [Firmware.bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zipado para o NTR da New 3DS   
+ [Firmware.bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zipado para o NTR da Old 3DS

Instructions
Section I - Preparatory work

    Delete the Decrypt9 folder from the root of your SD card if you have one
    Copy the a9lh folder from data_input.zip to the root of your SD Card
    Copy and merge the a9lh folder from payload_input.zip to the root of your SD Card
    Copy your console specific OTP.bin (the one you got in Part 4) to the /a9lh/ folder on the root of your SD card
    Copy and merge the 3ds folder from the SafeA9LHInstaller zip to the root of your SD card
    Copy SafeA9LHInstaller.dat from the SafeA9LHInstaller zip to the root of your SD card
    Copy hblauncher_loader.cia from the hblauncher_loader zip to the root of your SD card
    Copy arm9loaderhax.bin and the luma folder from the Luma3DS zip to the root of your SD card
    Copy Decrypt9WIP.bin from the Decrypt9WIP zip to the /luma/payloads/ folder on your SD card
    In the /luma/payloads folder, rename Decrypt9WIP.bin to def_Dec9.bin
    Copy and merge the 3DS folder from the EmuNAND9 zip to the root of your SD card
    Copy EmuNAND9.bin from the EmuNAND9 zip to the /luma/payloads/ folder on your SD card
    In the /luma/payloads folder, rename EmuNAND9.bin to y_EmuN9.bin
    Copy arm9loaderhax.bin from the Uncart zip to the /luma/payloads/ folder on your SD card
    In the /luma/payloads folder, rename arm9loaderhax.bin to x_Uncart.bin
    Copy slot0x05KeyY.bin, slot0x11key96.bin, slot0x1BKeyX.bin, and slot0x25keyX.bin to the root of your SD card
    Copy firmware.bin from the Luma3DS NTR Firmware zip to the /luma/ folder on your SD card
    Copy your emuNAND_original.bin backups from Section I to the root of your SD card

Section II - Installing arm9loaderhax

    Reinsert your SD card into your 3DS
    Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
    Launch SafeA9LHInstaller
    "Exploiting arm9" should be nearly instant, if you get stuck restart and try again
    Select Full Install
    The installer will now install arm9loaderhax on your device (this is very fast)
    Your 3DS should reboot into the Luma3DS menu. If you get a black screen, follow this troubleshooting guide.

Section III - Configuring Luma3DS

    Use the A button and the D-Pad to turn on the following:
        "Autoboot SysNAND"
        "Use SysNAND FIRM as default (A9LH-only)"
        "Force A9LH detection"
        "Show current NAND in System Settings"
        "Show GBA boot screen in patched AGB_FIRM"
    If you are using a New 3DS, you should also enable the following:
        Toggle "New 3DS CPU" to "CLock+L2(x)" for improved game performance
    Press Start to save and reboot

Section IV - Copying RedNAND data to SysNAND

    Reboot, then open Decrypt9 from arm9loaderhax by holding Start on boot
    Go to "SysNAND Options"
    Go to "SysNAND Backup/Restore..."
    Select "NAND Restore (keep a9lh)"
    Confirm and restore from emuNAND_original.bin

Section V - Removing RedNAND from your SD

    Press Select on the main menu to eject your SD card
    Delete emuNAND_original.bin from the root of your SD card
    Backup every file on your SD card to a folder on your computer, all files will be deleted in the next step
    (if you followed Part 3 of this guide, you can delete the SD card backup from that - this will replace it)
    Reinsert your SD card into your 3DS.
    Hold Y on boot to launch EmuNAND9
    Go to "SD Format Options", then "Format SD..."
    Select the "Format SD Without EmuNAND" option
    Press Select on the main menu to eject your SD card
    Put your SD card in your computer, then copy all your files back into it

Section VI - Finalising setup

    From EmuNAND Manager Options, make a backup of SysNAND to sysNAND.bin
    Press Select on the main menu to eject your SD card, then put it in your computer
    Rename sysNAND.bin to sysNAND-A9LHAX.bin and copy it to a safe location on your computer; this is a SysNAND backup containing arm9loaderhax (Your backup should match one of the sizes on this page; if it does not, you should delete it and make a new one!)
    Delete sysNAND-A9LHAX.bin from your SD card
    Reinsert your SD card into your 3DS then press Start to reboot
    Update your CFW SysNAND to the latest version using system settings
    Open Health and Safety (which is now FBI)
    Navigate to hblauncher_loader.cia and press A to install
    Exit with the home button
    Launch the HomeBrew Launcher from the home menu icon at least once to download the payload

If everything has gone according to plan, arm9loaderhax will be installed to your device, your RedNAND will have been copied to your SysNAND, you will no longer need RedNAND, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into CFW SysNAND.

You will no longer be able to boot without the SD card in, that is normal.
You will now boot a Custom Firmware based SysNAND by default.
You can now hold Select on boot to launch the Luma3DS configuration menu.
You can now hold Start on boot to launch Decrypt9, a full featured NAND tool.
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.
You can now hold X on boot to launch Uncart, a tool for converting a physical game cart to an installable file. (in the linked guide, replace Brahma with arm9loaderhax)
You can remove any extra files from the root of the SD card that are not in the image. 

![SD Card](https://camo.githubusercontent.com/e6e8e2594d153faa5f1d085d31dbbf988faaf392/687474703a2f2f692e696d6775722e636f6d2f4f786a5843314f2e706e67)

