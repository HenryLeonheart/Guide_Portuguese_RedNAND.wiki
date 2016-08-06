A Maioria das aplicações CFW e software foram feitos para usar uma versão da SysNAND entre 9.0.0 e 9.2.0. Se está numa versão anterior a 9.0.0, vai precisar de usar este guia para atualizar a sua 3DS sem ir para a versão mais recente.

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.     

Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

Esta secção do guia faz parte da secção [Atualização para 9.2.0](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0)

#### O que é necessário

* Versão mais recente do [OTPHelper](https://github.com/d0k3/OTPHelper/releases/)

#### Instruções
1. Copiar o `arm11.bin` e `arm9.bin` do ficheiro zip do OTPHelper para a raíz do cartão SD
1. Abrir a URL `http://dukesrg.github.io/2xrsa.html?arm11.bin` na sua 3DS
2. O OTPHelper vai iniciar , depois selecione a opção "Dump otp.bin (0x100)"
3. Pressione Select no menu principal para ejetar o cartão SD
4. Coloque o cartão SD no seu computador e copie o `otp.bin` para um local seguro no seu computador
5. Verifique que o `otp.bin` tem 256 bytes
6. Faça backup do `otp.bin` para vários locais (como por exemplo, armazenamento na nuvem online)

Pode fazer agora o seguinte **nesta ordem**:
+ Atualizar para 9.2.0 através de um dos métodos na secção da tabela de atualização para o 9.2.0 relevante [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualização-para-9.2.0) 
+ Faça a [Parte 1 (Homebrew)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-1-%28Homebrew%29)
+ Faça a [Parte 4 (Downgrade 2.1.0)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-4-(Downgrade-2.1.0)) (**apenas** a Secção I - Trabalho preparatório)
+ Faça a [Parte 5 Arm9LoaderHax (A9LH)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-5-%28Arm9LoaderHax%29) 
    + Copie a pasta do SafeA9LHInstaller em vez dos ficheiros arm9 e arm11
    + Abra o SafeA9LHInstaller a partir do menu de Homebrew em vez do browser
    + Passe à frente os passos relacionados com os ficheiros de emergência
    + Passe à frente os passos relacionados com "RedNAND"
    + Passe à frente os passos da Secção IV e Secção V
    + Atualize para a versão mais recente do sistema após terminar a secção VI