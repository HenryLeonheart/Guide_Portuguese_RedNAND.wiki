A Maioria das aplicações CFW para a 3DS  e software são feitas para usar uma SysNAND entre a versão 9.0.0 e 9.2.0. Se estiver numa versão anterior a 9.0.0, irá precisar de usar este guia para atualizar a 3DS sem ir para a versão mais recente do firmware.
  
Se está entre a versão 9.0.0 e 10.7.0, pode seguir [estas](https://github.com/Plailect/plailect.github.io/wiki/Get-Started) instruções.

Se já tem a consola configurada com uma RedNAND ou EmuNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções que se apliquem à SysNAND. 

Note que os termos EmuNAND e RedNAND referem-se a ligeiramente diferentes maneiras de implementação do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

**Esta secção do guia não irá funcionar numa versão anterior a 4.0.0 provavelmente, atualize com um cartucho que 
[contenha a versão](http://www.3dsdb.com/) 4.0.0 ou superior.**


#### O que é necessário

* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* [rxTools 2.5.2](https://github.com/roxas75/rxTools/releases/download/2.5.2/release.rar) ([Mirror](http://rxtools.net/php/downloads.php?dl=rxTools%20v2.5.2))
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* Versão mais recente do [sysUpdater](https://github.com/profi200/sysUpdater/releases/)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/tag/1.4.17)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* Os ficheiros zipados da versão 9.2.0 para a sua consola e região: 
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))    
 ~
 +    [Old 3DS ou 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS ou 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS ou 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instruções

1. Se já estiver instalado o Menuhax anteriormente, deve removê-lo. Basta mudar de tema para um outro qualquer
2. Copie `slot0x25keyX.bin` para a raíz do cartão SD
2. Copie `rxTools.dat` da pasta zipada rxTools para a raíz do cartão SD
3. Copie `Launcher.dat` da pasta zipada Decrypt9WIP para a raíz do cartão SD
5. Apague qualquer pasta `updates` do cartão SD se existir alguma
6. Copie a `updates` do zip com o firmware 9.2.0 para a raíz do cartão SD
7. Copie sysUpdater.cia from the sysUpdater zip para a raíz do cartão SD
8. Ejete o cartão SD e volte a colocá-lo na 3DS 
9. Abra o browser e vá à página `http://www.reboot.ms/3ds/load.html?Launcher.dat`
10. Se o exploit for bem sucedido, a consola irá reiniciar para o Decrypt9
11. Vá à opção SysNAND File Options e selecione Dump Health & Safety option para extrair o ficheiro `hs.app`
12. Pressione Select para ejetar o cartão SD e volte a inserir no computador
13. Extraia o Universal Inject Generater e copie tanto o `hs.app` do cartão SD e o `FBI.cia` do zip do FBI para a pasta `input`
14. Faça duplo clique em `go.bat`
15. Copie `FBI_inject_with_banner.app` para a raíz do cartão SD e reinsira o cartão SD na 3DS
16. Pressione B no Decrypt9 e vá à SysNAND File Options, selecione a opção Inject Health & Safety
17. Pressione para baixo e selecione `FBI_inject_with_banner.app`, depois pressione A para injetar
18. Volte a RedNAND file options no menu do Decrypt9 *(Se existir)*
19. Faça Backup da RedNAND para `emuNAND.bin` *(Se existir)*
19. Vá ao menu SysNAND file options no menu principal
29. Faça Backup da SysNAND para `sysNAND.bin`
30. Pressione Select no menu principal para ejetar o cartão SD
31. Coloque o cartão SD no computador e renomeie `sysNAND.bin` e `emuNAND.bin` *(Se existir)* para `sysNAND-OLD.bin` e `emuNAND-OLD.bin` *(Se existir)*
32. Copie `sysNAND-OLD.bin` e `emuNAND-OLD.bin` *(Se exitir)* para um local seguro no computador no caso de querer voltar atrás para esta versão
33. Apague `sysNAND-OLD.bin` e `emuNAND-OLD.bin` *(Se existir)* do cartão SD
34. Reinsira o cartão SD na 3DS e pressione Start para reiniciar a 3DS
35. Abra o browser e vá a `http://www.reboot.ms/3ds/load.html?rxTools.dat`
36. Se o exploit for bem sucedido, irá ter iniciado o rxTools e irá pedir para pressionar o botão R, que deve fazer
37. Deixe instalar os ficheiros que precisa
38. Selecione `Devmode`
39. A sua 3DS irá reiniciar para o menu principal
40. Inicie a aplicação de Saúde & Segurança (que agora é o FBI)
41. Procure `sysUpdater.cia` e pressione A para instalar
42. Se tiver um erro de base de dados, é porque a 3DS nunca foi à e-shop anteriormente. Para resolver isto, retire o cartão SD da consola e coloque no computador, abra a pasta Nintendo 3DS. A partir daqui, vá à primeira pasta com um ID, depois à segunda pasta com um ID. Os IDs vão ter nomes aparentemente aleatórios. Agora vá à pasta`dbs` e crie dois ficheiros vazios chamados `title.db` e `import.db`. Insira o cartão SD na 3DS e vá a Definições > 3DS > Software. O sistema irá dizer que a base de dados tem de ser reconstruída. Permita que seja reconstruída e refaça os passos 9 até ao 17.
43. Pressione o botão Home e vá ao menu principal, abra o sysUpdater e pressione o botão A para instalar

Pode seguir o resto do guia a partir [daqui](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Get-Started).

