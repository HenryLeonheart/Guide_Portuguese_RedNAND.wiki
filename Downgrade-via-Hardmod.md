A versão usada no guia do autofirm foi modificada da versão do [Raugo](https://gbatemp.net/members/356694/) do [Reboot.ms](https://www.reboot.ms/forum/threads/2403/), está a ser hospedada [com permissão](https://www.reddit.com/r/3dshacks/comments/4ipeuh/guide_downgrade_from_110_to_92_via_hardmod/d30ipdf?context=1).

Se está no 11.0.0, tem de seguir este guia para fazer downgrade do seu NATIVE_FIRM usando um hardmod de maneira a extrair e restaurar a sua NAND diretamente.

Se está numa versão inferior a 9.0.0 então pode seguir [este](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-9.2.0) guia para atualizar.    

Se está numa versão entre o 9.0.0 e o 10.7.0, pode simplesmente seguir as instruções [aqui](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio).    

**Um guia excelente para fazer um hardmod pode ser encontrado [aqui](https://gbatemp.net/threads/414498/).**

Esta é uma implementação funcional de um exploit chamado "FIRM partitions known-plaintext" que é detalhado [aqui](https://www.3dbrew.org/wiki/3DS_System_Flaws).

Isto funciona tanto na New 3DS como na Old 3DS/2DS.

#### O que é necessário

* A sua NAND 11.0.0 extraída com o seu [hardmod](https://gbatemp.net/threads/414498/)
* <a href="https://plailect.github.io/Guide/autofirm_Reboot_11.0.torrent" target="_blank">Autofirm 11.0 - Reboot edition</a> ([mirror](https://mega.nz/#!dl8ASTjB!2jsKbAYTAlspHhxYCt9Wzvia74xEvgtzGQxGLe3TJiM)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRTlwYUQ1NDJoVlk))
* Os CIAs do NATIVE_FIRM da sua consola das versões 10.4.0 e 11.0.0:
    + <a href="https://plailect.github.io/Guide/o3DS%2010.4.torrent" target="_blank">Old 3DS 10.4.0 - 0004013800000002 v23341</a> ([mirror](https://mega.nz/#!I5EmyCZC!pU-bG9Esg30LINlasTP43Sei6aDNnTIzh1ojwECKOrU)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDUGxYbmkwVThSUHc))    
    + <a href="https://plailect.github.io/Guide/o3DS%2011.0.torrent" target="_blank">Old 3DS 11.0.0 - 0004013800000002 v24368</a> ([mirror](https://mega.nz/#!AgUGAbKD!0iNXI1ioLM7mBzACfBrPLotYk8g-LzcdTgcuTsQCmHQ)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaG1jbERyQ1BGcHc))    
    + <a href="https://plailect.github.io/Guide/n3DS%2010.4.torrent" target="_blank">New 3DS 10.4.0 - 0004013820000002 v23341</a> ([mirror](https://mega.nz/#!1xcEAApQ!anu5UenuD-uEm6z14n680rQThEgViAsytWh5ZuTa_hc)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRHlOTWJZNGtxVkk))
    + <a href="https://plailect.github.io/Guide/n3DS%2011.0.torrent" target="_blank">New 3DS 11.0.0 - 0004013820000002 v24368</a> ([mirror](https://mega.nz/#!dk8BgZaJ!8EM0Wk4NHl6-_O4hhcatIpAx-vfkjMKZs7uQh__OKRw)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDeVhnUU1semtNQjQ))
#### Instruções

1. Extraia o ficheiro `autofirm_Reboot_11.0.zip` para a pasta chamada `autofirm_Reboot_11.0`
2. Coloque uma cópia do seu backup da NAND (chamado `nand.bin`) na pasta `autofirm_Reboot_11.0`
4. Coloque ambos os CIAs do NATIVE_FIRM que correspondem à sua consola na pasta `autofirm_Reboot_11.0`
7. Execute o ficheiro "autofirm_ENG.bat" e selecione para qual consola é que o backup da NAND é destinado
8. Espere enquanto o script está ser executado
8. Se tudo tiver funcionado como devido, irá ter um `nand.bin` modificado que contém o NATIVE_FIRM da versão 10.4.0 na versão 11.0.0
9. Faça flash deste `nand.bin` na sua consola com o seu hardmod

O número da sua versão *não* terá mudado nas definições mas o exploit funcionou.

**Pode seguir o resto do guia a partir da [Parte 1 (Homebrew)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-1-%28Homebrew%29). Lembre-se que vai precisar de um ponto de entrada alternativo para poder entrar no Homebrew Launcher e fazer downgrade.**
