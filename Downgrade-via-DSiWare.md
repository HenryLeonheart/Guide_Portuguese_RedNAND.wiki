#### O Fieldrunners funciona apenas com a região EUA devido à falta de saves de outras regões. Se *alguém* tiver o fieldrunhax instalado numa DSi da região EUR, por favor extraia o save usando [esta ferramenta](https://gbatemp.net/attachments/dsi_sav_extract-zip.22221/), faça upload e crie um "Issue" no Github com o link.

A versão do autofirm usada neste guia do [Raugo](https://gbatemp.net/members/356694/) é uma versã modificada do autofirm do [Reboot.ms](https://www.reboot.ms/forum/threads/2403/), está a ser rehospedada [com permissão](http://archive.is/KOrWp).

Se está na versão 11.0.0, deve seguir este guia para fazer downgrade do seu NATIVE_FIRM usando DSiWare e uma segunda 3DS que já tenha Custom Firware instalado nela de modo a que posso descarregar e restaurar a sua NAND.

Se está numa versão anterior a 9.0.0, deve seguir [esta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0) página para atualizar para 9.2.0.    

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.  

Este método, é uma implementação do exploit "FIRM partitions known-plaintext" detalhado [aqui](https://www.3dbrew.org/wiki/3DS_System_Flaws).

Este guia vai assumir que já tem uma 3DS com CFW com o arm9laoderhax já configurado com este guia, mas irá funcionar (com algumas modificações) em sistemas que tenham uma EmuNAND ou RedNAND.

Este explot requer que faça uma [Transferência de dados](https://www.nintendo.pt/Assistencia/New-Nintendo-3DS-e-New-Nintendo-3DS-XL/Transferencia-de-dados-entre-consolas/Guia-de-transferencia-de-dados-passo-a-passo/Guia-de-transferencia-de-dados-passo-a-passo-956502.html) de uma 3DS com CFW para uma 3DS stock como parte dos passos. Transferências de dados **apenas** podem ser feitas nos seguintes sentidos:
  + New 3DS -> New 3DS
  + Old 3DS -> Old 3DS
  + Old 3DS -> New 3DS

Ambos os sistemas TÊM de ser da mesma região.

As Transferências de dados podem ser feitas apenas uma vez por semana.

**Depois de seguir estas instruções na versão 11.0.0, deve ter um ponto de acesso alternativo como um dos detalhados no 
[Início](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) de maneira a que possa entrar no Homebrew Launcher para fazer downgrade.**

#### O que é necessário

* Duas 3DS
  + **3DS #1**: Esta 3DS têm de ter algum Custom Firmware (arm9loaderhax ou EmuNAND/RedNAND)
  + **3DS #2**: Esta 3DS tem de ser stock (sem modificações)
* Uma compra legitima de um dos seguintes jogos na **3DS #1** (uma cópia pirateada do jogo **irá** funcionar)
  + **Fieldrunners**: Funciona na região **USA** (save da região EUR ainda não existe e nunca foi lançada uma versão para a região JPN)
  + **Legends of Exidia**: Funciona na região **USA** (título da região JPN retirado da eShop)
* Um save com o exploit para o seu jogo e região:
  + Fieldrunners Região USA: [`public.sav`](https://mega.nz/#!I5ljGDiD!wIVzpWxMVmj1u-n4do_5qRleawwCVySyYAx11ydt3UA) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDTk1oOW9od09OVWM))
  + Fieldrunners Região EUR: `MISSING!`
  + Legends of Exidia TODAS as regiões: [`public.sav`](https://mega.nz/#!FxNDBDDJ!mLAhdDyd5HcMFYaqcOI0ydiDDzTQ4VWPh_DE5kmEpXs) ([mirror](https://drive.google.com/open?id=0B32_U2tx5LXfdmNGMU03dkNoWWM))
* Versão mais recente do [GodMode9](https://github.com/d0k3/GodMode9/releases)
* fwTool 1.6.0: [`boot.nds`](https://mega.nz/#!A09F1LqZ!J2Co681BrnDiMe9LCdiemUCU-70pKx4aITYek2XkxII) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDZlNVR2x4VzBoVG8))
* [Autofirm 11.0 - Reboot edition](https://mega.nz/#!dl8ASTjB!2jsKbAYTAlspHhxYCt9Wzvia74xEvgtzGQxGLe3TJiM) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRTlwYUQ1NDJoVlk))
* Os CIAs do NATIVE_FIRM da sua consola das versões 10.4.0 e 11.0.0:
    + [Old 3DS 10.4.0 - 0004013800000002 v23341](https://mega.nz/#!I5EmyCZC!pU-bG9Esg30LINlasTP43Sei6aDNnTIzh1ojwECKOrU) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDUGxYbmkwVThSUHc))    
    + [Old 3DS 11.0.0 - 0004013800000002 v24368](https://mega.nz/#!AgUGAbKD!0iNXI1ioLM7mBzACfBrPLotYk8g-LzcdTgcuTsQCmHQ) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaG1jbERyQ1BGcHc))    
    + [New 3DS 10.4.0 - 0004013820000002 v23341](https://mega.nz/#!1xcEAApQ!anu5UenuD-uEm6z14n680rQThEgViAsytWh5ZuTa_hc) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDRHlOTWJZNGtxVkk))
    + [New 3DS 11.0.0 - 0004013820000002 v24368](https://mega.nz/#!dk8BgZaJ!8EM0Wk4NHl6-_O4hhcatIpAx-vfkjMKZs7uQh__OKRw) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDeVhnUU1semtNQjQ))

#### Instruções

##### Secção I - Trabalho Preparatório

1. **Use um [gestor de saves](https://github.com/J-D-K/JKSM/releases) para fazer backup de quaisquer saves que lhe interesse na 3DS #2 (vai ser formatada!)**
2. **Faça backup de todos os ficheiros em ambos os cartões da 3DS para duas pastas separadas no seu computador, todos os ficheiros vão ser apagados!**
3. Copie `public.sav` para a raíz do cartão SD da **3DS #1**
4. Copie o `GodMode9.bin` do ficheiro zip do GodMode9 zip para a pasta `/luma/payloads` no cartão SD da **3DS #1**
5. Renomeie o ficheiro `GodMode9.bin` na pasta `/luma/payloads` do cartão SD da **3DS #1** SD card para `up_GodMode9.bin`
6. Inicie o seu jogo DSiWare na **3DS #1** e jogue o suficiente para criar um save

##### Secção II - Instalar o save

2. Inicie o GodMode9, ligando a 3DS com o botão para Cima pressionado
**(Tenha MUITO cuidado com esta ferramenta, ela pode bloquear a sua consola se a manusear incorretamente, mesmo com o arm9loaderhax instalado!)**
3. Navegue até `SD`
4. Pressione Y no ficheiro `public.sav` para copiá-lo
5. Pressione B para voltar ao menu principal
6. Navegue até à pasta do seu jogo e região:
  + Fieldrunners Região USA: `SYSNAND TWLN` -> `title` -> `00030004` -> `4b464445` -> `data`
  + ~~Fieldrunners Região EUR: `SYSNAND TWLN` -> `title` -> `00030004` -> `4b464445` -> `data`~~
  + Legends of Exidia Região USA: `SYSNAND TWLN` -> `title` -> `00030004` -> `4b4c4545` -> `data`
  + Legends of Exidia Região EUR: `SYSNAND TWLN` -> `title` -> `00030004` -> `4b4c4556` -> `data`
7. Pressione Y para colar a cópia do `public.sav`
8. Selecione "Copy path(s)"
9. Pressione A para desbloquear a escrita na SysNAND e depois pressione a combinação de teclas dada
10. Selecione "Overwrite file(s)"
11. Pressione Start para reiniciar

##### Secção III - Transferência de dados

1. Pressione Start para iniciar o Hourglass9
2. Se não tem um `sysNAND-A9LHAX.bin` no seu computador feito durante a Parte 5, faça o seguinte:
  + Vá a "SysNAND Backup/Restore" e faça backup da SysNAND para `sysNAND.bin`
  + Pressione Select no menu principal para ejetar o seu cartão SD, depois coloque-o no seu computador
  + Renomeie `sysNAND.bin` para `sysNAND-A9LHAX.bin`, `sysNAND.bin.sha` e `sysNAND-A9LHAX.bin.sha`, depois copie ambos para um local seguro no seu computador; este é o backup da SysNAND que contem o arm9loaderhax **(O seu backup deve ter um dos seguintes tamanhos [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; Se não tiver, deve apagar e fazer um nova!)**
3. Pressione Select no menu principal para ejetar o cartão SD da **3DS #1** e coloque-o no seu computador
4. Ponha o cartão SD da **3DS #2** no seu computador
5. **Faça backup de todos os ficheiros em ambos os cartões SD em duas pastas separadas no seu computador (crie as pastas de modo a que as consiga distinguir)!**
6. Reinsira cada cartão SD de volta nas consolas correspondentes
7. Pressione Start para reiniciar
8. Se a **3DS #2** tiver um Nintendo Network ID associado, deve formatar a consola usando as Definições da Consola:
  + Vá à quinta página da opção "Outras Definições" e selecione "Formatar Memória", depois siga todas as instruções
9. Vá a [este link](http://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Transfer-ecirc-ncia-de-dados-entre-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Como-efetuar-uma-transferencia-de-dados-com-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Como-efetuar-uma-transferencia-de-dados-com-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL-592194.html) ou [este vídeo](http://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Transfer-ecirc-ncia-de-dados-entre-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Video-demonstrativo-Transferencia-de-dados-entre-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Video-demonstrativo-Transferencia-de-dados-entre-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL-592201.html) e siga as instruções oficiais da Nintendo para transferir um sistema para outro tendo em conta o seguinte:
  + A sua 3DS com CFW = 3DS #1 = "Sistema Original"
  + A sua 3DS Stock = 3DS #2 = "Sistema Alvo"
  + Quando pedido, não apague os conteúdos do cartão SD da consola alvo
  + Tenha a certeza que nenhuma das baterias das consolas irá terminar durante a transferência
10. Copie quaisquer ficheiros removidos de volta ao cartão SD das consolas

##### Secção IV - Restaurar a 3DS #1

1. Se a **3DS #1** tinha préviamente um Nintendo Network ID vinculado, deve fazer login novamente nela e terminar a configuração inicial antes de restaurar a NAND no próximo passo
2. Reinicie a **3DS #1** enquanto pressione o botão Start para iniciar o Hourglass9
3. Vá a "SysNAND Backup/Restore" e restaure a SysNAND através do backup `sysNAND-A9LHAX.bin`

##### Secção V - Fazer backup da NAND da 3DS #2
1. Copie `boot.nds` para a raíz do cartão SD da **3DS #2's**
2. Inicie o jogo DSiWare na **3DS #2**
3. Inicie o fwTool 1.6.0 usando o jogo DSiWare
  + Fieldrunners: Toque no botão "Scores" no menu principal
  + Legends of Exidia: Depois de pressionar A ou Start nos dois menus iniciais, selecione a primeira slot de gravação e pressione "Continue"
4. Use o fwTool para fazer backup da NAND da **3DS #2** (isto demora *muito* tempo)
  + New 3DS: selecione "N3DS_NAND.bin backup"
  + Old 3DS: selecione "O3DS_NAND.bin backup"
5. Tome nota da localização do backup da sua NAND

##### Secção VI - Fazer Downgrade do Firmware
1. Extraia o ficheiro `autofirm_Reboot_11.0.zip` para uma pasta chamada `autofirm_Reboot_11.0`
2. Coloque uma cópia do seu backup da NAND da **3DS #2** (chamado `nand.bin`) na pasta `autofirm_Reboot_11.0`
3. Coloque ambos os CIAs do NATIVE_FIRM que correspondem à sua consola na pasta `autofirm_Reboot_11.0`
4. Execute o ficheiro "autofirm_ENG.bat" e selecione para qual consola é que o backup da NAND é destinado
5. Espere enquanto o script está ser executado
6. Se tudo tiver funcionado como devido, irá ter um `nand.bin` modificado que contém o NATIVE_FIRM da versão 10.4.0 na versão 11.0.0
7. Renomeie o backup modificado para o nome original que ele tinha antes de ser modificado
8. Coloque o backup modificado na mesma pasta onde estava o backup que se encontrava no cartão SD da **3DS #2** (substitua o original)
9. Inicie o jogo DSiWare na **3DS #2**
10. Inicie o fwTool 1.6.0 usando o seu jogo DSiWare
  + Fieldrunners: Toque no botão "Scores" no menu principal
  + Legends of Exidia: Depois de pressionar A ou Start nos dois menus iniciais, selecione a primeira slot de gravação e pressione "Continue"
11. Use o fwTool para restaurar o backup da NAND da **3DS #2** (isto demora *muito* tempo)
  + New 3DS: selecione "N3DS_NAND.bin backup"
  + Old 3DS: selecione "O3DS_NAND.bin backup"

Formate a **3DS #2** no final deste guia para remover o NNID da **3DS #1**

A sua versão de software **não** terá mudado nas Definições da Consola mas o exploit funcionou

**Pode seguir o resto do guia a partir da [Parte 1 (Homebrew)](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Parte-1-%28Homebrew%29). Lembre-se que vai precisar de um ponto de entrada alternativo para poder entrar no Homebrew Launcher e fazer downgrade como um dos detalhados na página [Início](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio).**
