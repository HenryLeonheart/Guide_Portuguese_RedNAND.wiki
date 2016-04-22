A Maioria das aplicações CFW para a 3DS  e software são feitas para usar uma SysNAND entre a versão 9.0.0 e 9.2.0. Se estiver numa versão anterior a 9.0.0, irá precisar de usar este guia para atualizar a 3DS sem ir para a versão mais recente do firmware.
  
Se está entre a versão 9.0.0 e 10.7.0, pode seguir [estas](https://github.com/Plailect/plailect.github.io/wiki/Get-Started) instruções.

Se já tem um setup com RedNAND ou EmuNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções que se apliquem na SysNAND. 

Note que os termos EmuNAND e RedNAND referem-se a ligeiramente diferentes maneiras de implementação do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

**Esta secção do guia não irá funcionar numa versão anterior a 4.0.0 provavelmente, atualize com um cartucho que 
[contenha a versão](http://www.3dsdb.com/) 4.0.0 ou superior.**


#### O que é preciso

* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* [rxTools 2.5.2](https://github.com/roxas75/rxTools/releases/download/2.5.2/release.rar) ([Mirror](http://rxtools.net/php/downloads.php?dl=rxTools%20v2.5.2))
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* Versão mais recente do [sysUpdater](https://github.com/profi200/sysUpdater/releases/)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/tag/1.4.17)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* O Ficheiro do pack de firmware 9.2.0 zipado para a sua consola ou região:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))    
 ~
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instruções

1. Se já estiver instalado o Menuhax anteriormente, deve removê-lo. Basta mudar de tema para um outro qualquer
2. Copiar `slot0x25keyX.bin` para a raíz do cartão SD
2. Copiar `rxTools.dat` da pasta zipada rxTools para a raíz do cartão SD
3. Copiar `Launcher.dat` da pasta zipada Decrypt9WIP para a raíz do cartão SD
5. Apagar qualquer pasta `updates` do cartão SD se existir alguma
6. Copiar a `updates` do zip com o firmware 9.2.0 para a raíz do cartão SD
7. Copiar sysUpdater.cia from the sysUpdater zip para a raíz do cartão SD
8. Ejetar o cartão SD e voltar a colocá-lo na 3DS 
9. Abrir o browser e ir à página `http://www.reboot.ms/3ds/load.html?Launcher.dat`
10. Se o exploit for bem sucedido, a consola irá reiniciar para o Decrypt9
11. Ir à opção SysNAND File Options, selecionar Dump Health & Safety option para fazer dumpdo ficheiro `hs.app`
12. Pressione Select para ejetar o cartão SD e voltar a inserir no computador
13. Extrair o Universal Inject Generater, copiar tanto o `hs.app` do cartão SD e o `FBI.cia` do zip do FBI para a pasta `input`
14. Duplo clique em `go.bat`
15. Copiar `FBI_inject_with_banner.app` para a raíz do cartão SD e reinserir o cartão SD na 3DS
16. Pressione B no Decrypt9, ir a SysNAND File Options e selecionar a opção Inject Health & Safety
17. Pressione para baixo e selecione `FBI_inject_with_banner.app`, depois pressione A para injetar
18. Volte a RedNAND file options no menu do Decrypt9 *(Se existir)*
19. Faça Backup da RedNAND para `emuNAND.bin` *(Se existir)*
19. Vá ao menu SysNAND file options no menu principal
29. Faça Backup da SysNAND para `sysNAND.bin`

30. Press Select on the main menu to eject your SD card
31. Put your SD card in your computer, then rename `sysNAND.bin` and `emuNAND.bin` *(If you have one)* to `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)*
32. Copiar over `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)* to a safe folder on your computer in case you ever want to revert to this version
33. Delete `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)* from your SD card
34. Reinsert your SD card into your 3DS, then press Start to restart your 3DS
35. Open the browser and go to `http://www.reboot.ms/3ds/load.html?rxTools.dat`
36. If the exploit was successful, you will have booted into rxTools and it will prompt you to press the R button, which you should do
37. Let it install any files it needs to
38. Select `Devmode`
39. Your 3DS will reboot back into the home menu
40. Launch the Health and Safety Application (which is now FBI)
41. Navigate to `sysUpdater.cia` and press A to install
42. If you get a database error, it is because you have never accessed the eShop before. To fix this, you will need to insert your SD card into your computer, then open the `Nintendo 3DS` folder. From here you will need to go into the first ID folder, then the second ID folder. The IDs will have random looking names. Now go to the `dbs` folder and create two empty files called `title.db` and `import.db` in this folder. Insert your SD card back into your 3DS then go to Settings > 3DS > Software. The system will tell you the database needs to be rebuilt. Allow it to do this, then redo steps 9 through 17.
43. Press the home button to go to the home menu, then open the sysUpdater application and press the A button to install

You can now follow the rest of this guide from [here](https://github.com/Plailect/Guide/wiki/Get-Started).
