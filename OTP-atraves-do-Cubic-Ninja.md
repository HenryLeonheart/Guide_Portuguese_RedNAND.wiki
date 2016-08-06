A Maioria das aplicações CFW e software foram feitos para usar uma versão da SysNAND entre 9.0.0 e 9.2.0. Se está numa versão anterior a 9.0.0, vai precisar de usar este guia para atualizar a sua 3DS sem ir para a versão mais recente.

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.     

Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

Esta secção do guia faz parte da secção [Atualização para 9.2.0](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0)

#### O que é necessário
   
* [Cubic Ninja](http://www.amazon.com//dp/B004SG211I)
* <a href="https://plailect.github.io/Guide/code.torrent" target="_blank">code.bin</a> ([mirror](https://mega.nz/#!90ExEJBa!_w5KYJIEM4NX0C5YwjCNSkt0nR2Bj-wc9C58fB3dFu0)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdjBMRGV5TW85aVk))
* <a href="https://plailect.github.io/Guide/load.torrent" target="_blank">load.bin</a> ([mirror](https://mega.nz/#!lss0VQwY!eDBMwrbpw3wapA82cNOYCJOAxYQPoHZz0AuW-dMOIqo)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDeF9NbVZOTjdKRlU))
* O código QR do Cubic Ninja para a sua versão:    
  + [1.0.0 QR](https://i.imgur.com/7Q35Tuy.png) (<a href="https://plailect.github.io/Guide/1.0.0_qr.torrent" target="_blank">mirror</a>)    
  + [1.1.0 QR](https://i.imgur.com/vq8D7Mz.png) (<a href="https://plailect.github.io/Guide/1.2.0_qr.torrent" target="_blank">mirror</a>)    
  + [2.1.0 QR](https://i.imgur.com/VP1D8vt.png) (<a href="https://plailect.github.io/Guide/2.1.0_qr.torrent" target="_blank">mirror</a>)    
  + [2.2.0 QR](https://i.imgur.com/hGnRAq8.png) (<a href="https://plailect.github.io/Guide/2.2.0_qr.torrent" target="_blank">mirror</a>)    
  


#### Instruções

1. [**Coloque o windows a mostrar as extensões**](https://support.microsoft.com/en-us/kb/865219) (para utilizadores do Windows)
2. Crie um ficheiro de texto em branco chamado `otp.txt` na raíz do cartão SD
3. Renomeie `otp.txt` para `otp.bin` na raíz do cartão SD (tenha a certeza que o está a fazer através de `clique com o botão direito -> Propriedades` e que **NÃO** se chama `otp.txt.bin`)
4. Copie o `code.bin` para a raíz do cartão SD
5. Copie o `load.bin` para a raíz do cartão SD
6. Abra o Cubic Ninja
7. Selecione "Create", depois "QR Code" e por fim "Scan QR Code"
8. Scaneie o código QR da secção "O que é necessário" que se refere à sua versão da consola
9. Coloque o cartão SD no seu computador
10. Verifique que o `otp.bin` tem 256 bytes (fazendo `clique com o botão direito -> Propriedades` e que **NÃO** se chama `otp.txt.bin`)
11. Copie `otp.bin` para um local seguro no seu computador
12. Faça backup do `otp.bin` para vários locais (como por exemplo, armazenamento na nuvem online)


Pode fazer agora o seguinte **nesta ordem**:
+ Atualizar para 9.2.0 através de um dos métodos na secção da tabela de atualização para o 9.2.0 relevante [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualização-para-9.2.0) 
+ Faça a [Parte 1 (Homebrew)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-1-%28Homebrew%29)
+ Faça a [Parte 4 (Downgrade 2.1.0)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-4-(Downgrade-2.1.0)) (**apenas** a Secção I - Trabalho preparatório)
+ Faça a [Parte 5 Arm9LoaderHax (A9LH)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-5-%28Arm9LoaderHax%29) 
    + Copie a pasta do SafeA9LHInstaller em vez dos ficheiros arm9 e arm11
    + Copie `otp.bin` para a pasta `/a9lh/`
    + Abra o SafeA9LHInstaller a partir do menu de Homebrew em vez do browser
    + Passe à frente os passos relacionados com os ficheiros de emergência
    + Passe à frente os passos relacionados com "RedNAND"
    + Passe à frente os passos da Secção IV e Secção V
    + Atualize para a versão mais recente do sistema após terminar a secção VI