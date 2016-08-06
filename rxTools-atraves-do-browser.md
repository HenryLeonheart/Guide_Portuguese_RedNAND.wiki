A Maioria das aplicações CFW e software foram feitos para usar uma versão da SysNAND entre 9.0.0 e 9.2.0. Se está numa versão anterior a 9.0.0, vai precisar de usar este guia para atualizar a sua 3DS sem ir para a versão mais recente.

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.     

Se já tem uma RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções através da mesma ou da SysNAND.

Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

Esta secção do guia faz parte da secção [Atualização para 9.2.0](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0)

#### O que é necessário

* <a href="https://plailect.github.io/Guide/slot0x25KeyX.torrent" target="_blank">slot0x25keyX.bin</a> ([mirror](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* [rxTools 2.5.2](https://github.com/roxas75/rxTools/releases/download/2.5.2/release.rar) ([Mirror](http://rxtools.net/php/downloads.php?dl=rxTools%20v2.5.2))
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)
* Versão mais recente do [sysUpdater](https://github.com/profi200/sysUpdater/releases/)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* Os ficheiros zipados da versão 9.2.0 para a sua consola e região:
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full).torrent" target="_blank">Old 3DS ou 2DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Instruções

1. Copie o ficheiro `slot0x25keyX.bin` para a raíz do cartão SD
2. Copie o ficheiro `rxTools.dat` do ficheiro zipado rxTools para a raíz do cartão SD
3. Copie os ficheiros `Launcher.dat` e `Decrypt9WIP.dat` do ficheiro zipado Decrypt9WIP para a raíz do cartão SD
4. Apague qualquer pasta `updates` que tenha no cartão SD se existe alguma
5. Copie a pasta `updates` do ficheiro zipado do firmware 9.2.0 para a raíz do cartão SD
6. Copie o sysUpdater.cia do ficheiro zip do sysUpdater para a raíz do cartão SD
7. Ejete o cartão SD e coloque-o na sua 3DS
8. Abra o browser e abra um dos seguintes URLs na sua 3DS
    + `http://go.gateway-3ds.com/`
    + `http://www.reboot.ms/3ds/load.html?Launcher.dat`
    + `http://dukesrg.github.io/?Decrypt9WIP.dat`
9. Se o exploit tiver sido bem sucedido, o Decrypt9 deve ter sido aberto com sucesso
10. Vá a "SysNAND File Options", depois "Miscellaneous..." e selecione "Health & Safety Dump" para descarregar o ficheiro `hs.app`
11. Pressione Select para ejetar o cartão SD e coloque-o no computador
12. Extraia o Universal Inject Generator e copie ambos os ficheiros `hs.app` do seu cartão SD e o `FBI.cia` da ficheiro zipado do FBI para a pasta `input`
13. Faça duplo clique no ficheiro `go.bat` *(ou execute o ficheiro `go.sh` com o Terminal no Linux, ou faça duplo cliqueno ficheiro `Mac_inject_launcher.app` no Mac)*
14. Copie o ficheiro `FBI_inject_with_banner.app` para a raíz do cartão SD e reinsira o cartão SD na sua 3DS
15. Pressione B no Decrypt9 e vá a "SysNAND Options", depois  "Miscellaneous..." e selecione "Health & Safety Inject"
16. Pressione o botão para baixo uma vez e selecione `FBI_inject_with_banner.app`, depois pressione A para injetar
17. Volte a "EmuNAND Options" no Decrypt9, depois "EmuNAND Backup Restore..." e por fim "NAND Backup"
18. Faça backup da EmuNAND para `emuNAND.bin`
19. Vá a "SysNAND Options" no menu principal, depois "SysNAND Backup Restore..." e por fim "NAND Backup"
20. Faça backup da SysNAND para sysNAND.bin`
21. Pressione Select no menu principal para ejetar o seu cartão SD
22. Coloque o cartão SD no seu computador e renomeie `sysNAND.bin` e `emuNAND.bin` *se tiver uma* para `sysNAND-OLD.bin` e 
`emuNAND-OLD.bin`
23. Copie `sysNAND-OLD.bin` e `emuNAND-OLD.bin` *se tiver uma* para um local seguro no seu computador no caso de alguma vez querer voltar a esta versão
24. Apague `sysNAND-OLD.bin` e `emuNAND-OLD.bin` *se tiver uma* do seu cartão SD
25. Reinsira o seu cartão SD na 3DS e pressione Start para reiniciar a sua 3DS
26. Abra o browser e vá a `http://www.reboot.ms/3ds/load.html?rxTools.dat`
27. Se o exploit tiver sido bem sucedido, terá iniciado o rxTools e irá pedir-lhe para pressionar o botão R, o que deve fazer
28. Deixe instalar os ficheiros que precisa
29. Selecione `Devmode`
30. A sua 3DS irá reiniciar para o menu principal
31. Inicie a aplicação Informações sobre Saúde e Segurança (que agora é o FBI)
32. Navegue para `sysUpdater.cia` e pressione A para instalar
33. Pressione o botão do menu principal e abra a aplicação sysUpdater pressionando A para instalar

Agora pode seguir o resto do guia a partir [daqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio).