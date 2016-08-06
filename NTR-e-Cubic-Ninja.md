A Maioria das aplicações CFW e software foram feitos para usar uma versão da SysNAND entre 9.0.0 e 9.2.0. Se está numa versão anterior a 9.0.0, vai precisar de usar este guia para atualizar a sua 3DS sem ir para a versão mais recente.

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.     

Se já tem uma RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções através da mesma ou da SysNAND.

Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

Esta secção do guia faz parte da secção [Atualização para 9.2.0](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0)


#### O que é necessário

* [Cubic Ninja](http://www.amazon.com//dp/B004SG211I)
* <a href="https://plailect.github.io/Guide/3ds-private-update-server.torrent" target="_blank">3ds-private-update-server.zip</a> ([mirror](https://mega.nz/#!pgESgZYB!7ijunOSRA3kLF4BUOptrU6etNhuSHOddUvv1gCmdcAU)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDUmFNaUVFQVBtQzQ))
* [WAMPSERVER (PHP 5.5) 2.5](http://www.wampserver.com/en/#download-wrapper)
* [node.exe](http://nodejs.org/dist/latest/win-x86/node.exe)
* <a href="https://plailect.github.io/Guide/update.torrent" target="_blank">`update.php`</a> ([mirror](https://gist.githubusercontent.com/Plailect/caaf720be3e131de15d9a335e17cd21e/raw/503077b992ec7ca9a085f69cf9990ae011aa2de9/update.php))
* Versão 3.2 do [NTR CFW](https://github.com/44670/BootNTR/releases/tag/3.2)
* Versão mais recente <a href="https://plailect.github.io/Guide/NTR%20Debugger.torrent" target="_blank">NTR Debugger</a> ([mirror](https://mega.nz/#!R1FRhLwa!5QzqrSQJoo7ZSJN0jyPeHcArtUTGbSrixDUEqEH2qY4)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDVndWRkFLV0ZsbVk))

* Os ficheiros zipados da versão 9.2.0 para a sua consola e região:
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))


#### Instruções

##### Secção I - Trabalho Preparatório

1. Instale o WAMP para o diretório por defeito
2. Copie os conteúdos do ficheiro zipado `3ds-private-update-server.zip` para `C:\wamp\www\` (substitua quaisquer ficheiros existentes)
3. Copie `index.php` para `C:\wamp\www\` (substitua quaisquer ficheiros existentes)
4. Copie a pasta `updates` do ficheiro zipado do firmware 9.2.0 para `C:\wamp\www\`
5. Mova `node.exe` para `C:\wamp\www\updates`
6. Mova `C:\wamp\www\CdnCiaUnpack.js` para `C:\wamp\www\updates`
7. No diretório `C:\wamp\www\updates`, arraste `CdnCiaUnpack.js` para cima de `node.exe` para criar `GetSystemUpdate.partial.xml`
8. Mova `node.exe`, `CdnCiaUnpack.js` e `GetSystemUpdate.partial.xml` de volta para `C:\wamp\www\`
9. Clique no ícone do WAMP na sua barra de iniciar e clique em "Put Online"
10. Use o comando "ipconfig" na Linha de Comandos do seu computador para ver o endereço IPv4 do seu computador, irá precisar dele em breve
11. Copie `ntr.bin` para a raíz do cartão SD

##### Secção II - Atualizar

1. Inicie a 3DS no modo de recuperação pressionando os botões L+R+A+Cima enquanto liga a consola
2. Rejeite e reinicie a consola
3. Abra o Cubic Ninja (se já tiver o NinjHax instalado, pressione L+R+X+Y no menu principal para fazer reset)
4. Selecione "Create", depois "QR Code" e por fim "Scan QR Code"
5. Scaneie o código QR no ficheiro zipado do NTR CFW da sua região
6. Abra o menu principal e pressione Y e X ao mesmo tempo para abrir o menu do NTR
7. Ative o debugger e feche o menu
8. Use a página web do seu router para obter o IP da 3DS (procure no google se não sabe como, todos os routers são diferentes)
9. Inicie o NTR Debugger no seu computador
10. Digite os seguintes comandos (substitua o endereço 192.168.1.100 com o IP da sua 3DS e 192.168.1.200 com o endereço do seu computador)    
    + `connect("192.168.1.100", 8000)`
    + `write(0x15E424, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
    + `write(0x15E0EC, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
    + `write(0x15E463, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
12. Atualize a sua 3DS abrindo as Definições de Sistema, depois a "Outras opções", depois vá até à última opção e escolha "Atualização do sistema"

Agora pode seguir o resto do guia a partir da Parte 3 [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-3-%28RedNAND%29).
