Se está na versão 11.0.0, deve seguir este guia para fazer downgrade do seu NATIVE_FIRM usando DSiWare e uma segunda 3DS que já tenha Custom Firware instalado nela de modo a que posso descarregar e restaurar a sua NAND.

Se está numa versão anterior a 9.0.0, deve seguir [esta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualiza%C3%A7%C3%A3o-para-9.2.0) página para atualizar para 9.2.0.    

Se está numa versão entre 9.0.0 e 10.7.0, pode simplesmente seguir [estas](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/In%C3%ADcio) instruções.  

Este método tira partido de um lapso por parte da Nintendo que permite os títulos DSiWare ler e escrever en qualquer parte da NAND. O exploit chama-se "FIRM partitions known-plaintext" e é detalhado [aqui](https://www.3dbrew.org/wiki/3DS_System_Flaws).

Este guia vai assumir que já tem uma 3DS com CFW com o arm9loaderhax já configurado com este guia, mas irá funcionar (com algumas modificações) em sistemas que tenham uma EmuNAND ou RedNAND.

Este explot requer que faça uma [Transferência de dados](https://www.nintendo.pt/Assistencia/New-Nintendo-3DS-e-New-Nintendo-3DS-XL/Transferencia-de-dados-entre-consolas/Guia-de-transferencia-de-dados-passo-a-passo/Guia-de-transferencia-de-dados-passo-a-passo-956502.html) de uma 3DS com CFW para uma 3DS stock como parte dos passos. Transferências de dados **apenas** podem ser feitas nos seguintes sentidos:
  + New 3DS -> New 3DS
  + Old 3DS -> Old 3DS
  + Old 3DS -> New 3DS

Ambos os sistemas TÊM de ser da mesma região.

As Transferências de dados podem ser feitas apenas uma vez por semana.

A razão pela qual compra-se o jogo num NNID descartável é que o NNID transferido não pode voltar para a consola inicial (exceto por outra transferência, o que nem sempre é possível dado que de uma O3DS para uma N3DS, o processo é irreversível)


#### O que é necessário

* Duas 3DS
  + **3DS #1**: Esta 3DS têm de ter algum Custom Firmware (arm9loaderhax ou EmuNAND/RedNAND)
  + **3DS #2**: Esta 3DS tem de ser stock (sem modificações)
* (**NÃO COMPRE O JOGO AINDA**) Vai comprar um dos seguintes jogos DSiWare com vulnerabilidades (uma cópia pirateada do jogo **irá** funcionar) **como parte das instruções**.
  + **Fieldrunners**: Funciona nas regiões **USA + EUR** (nunca saíu na região JPN)  
  + **Guitar Rock Tour**: Funciona região **EUR apenas** (o jogo foi retirado de todas as regiões, portanto já o deve ter instalado)
  + **Legends of Exidia**: Funciona nas regiões **USA + EUR** (título retirado da eShop JPN)
* Um save com o exploit para o seu jogo e região:
  + Fieldrunners Região USA: <a href="https://plailect.github.io/Guide/fieldrunners_usa_save.torrent" target="_blank">`public.sav`</a> ([mirror](https://mega.nz/#!NwkUzKSb!VUauxzpzqm3IKIh8yoaGYednbZdYhUjFWHB2zu_ALZQ)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDR2I3ME5LNW1ST2c))
  + Fieldrunners Região EUR: <a href="https://plailect.github.io/Guide/fieldrunners_eur_save.torrent" target="_blank">`public.sav`</a> ([mirror](https://mega.nz/#!ho0yyBhB!Rf0qAZ_jxfdDOWBnFfT10Se0uzPhRIqFQg3ybjEBXa8)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdnpCZ09NMGZxaVk))
 + Guitar Rock Tour Região EUR: <a href="https://plailect.github.io/Guide/grtpwn_eur_save.torrent" target="_blank">`public.sav`</a> ([mirror](https://mega.nz/#!IsFizRgJ!WU9ULl2uKHJm1VWsBWBMuDxsh_RJD2AWczZLFWin-JY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDd1luS0FpRTlZY00))  
  + Legends of Exidia TODAS as regiões: <a href="https://plailect.github.io/Guide/exidia_save.torrent" target="_blank">`public.sav`</a> ([mirror](https://mega.nz/#!JslhRIBK!35_qU_mg5tYOOQSoKBQOKUf_WTN-311RsgJC9slduuQ)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDN3pYbXI4S0pldzQ))
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* Versão mais recente do [dgTool](https://github.com/Plailect/dgTool/releases)
* O ficheiro dgTool da sua consola:
    + <a href="https://plailect.github.io/Guide/dgTool_o3ds.torrent" target="_blank">Old 3DS 11.0.0 -> 10.4.0</a> ([mirror](https://mega.nz/#!UklRTTiA!ricB9kIC2HRd6_dKvnf-9sbP1O3Q4P5sdKOWmMiY7LA)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDS1RKckFSNk9CMnc))    
    + <a href="https://plailect.github.io/Guide/dgTool_n3ds.torrent" target="_blank">New 3DS 11.0.0 -> 10.4.0</a> ([mirror](https://mega.nz/#!E4VTCCTT!nCyvAWQN20p_92j5Xuj-ESuO82CtMjOMhbbT1ofK1BU)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDZG52ODdTeFVSM1U))

#### Instruções

##### Secção I - Trabalho Preparatório

1. **Use um [gestor de saves](https://github.com/J-D-K/JKSM/releases) para fazer backup de quaisquer saves que lhe interesse na 3DS #2 (vai ser formatada!)**
2. **Faça backup de todos os ficheiros em ambos os cartões da 3DS para duas pastas separadas no seu computador, todos os ficheiros vão ser apagados!**
3. Na **3DS #1**, pressione Start quando ligar a consola para iniciar o Hourglass9
4. Se não tem um backup `sysNAND-A9LHAX.bin` no seu computador feito na Parte 5, faça o seguinte:
  + Vá a "SysNAND Backup/Restore" e faça backup da SysNAND para 'sysNAND.bin'
  + Pressione Select no menu principal para ejetar o seu cartão SD, depois coloque-o no seu computador
  + Renomeie 'sysNAND.bin' para 'sysNAND-A9LHAX.bin', 'sysNAND.bin.sha' e 'sysNAND-A9LHAX.bin.sha'
  + Copie ambos para um local seguro no seu computador; este é o backup da SysNAND que contem o arm9loaderhax **(O seu backup deve ter um dos seguintes tamanhos [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; Se não tiver, deve apagar e fazer um nova!)**
5. Pressione Select no menu principal para ejetar o cartão SD da **3DS #1** e coloque-o no seu computador
6. Ponha o cartão SD da **3DS #2** no seu computador
7. **Faça backup de todos os ficheiros em ambos os cartões SD em duas pastas separadas no seu computador (crie as pastas de modo a que as consiga distinguir)!**
8. Reinsira cada cartão SD de volta nas consolas correspondentes
9. Pressione Start para reiniciar

##### Secção II - Formatar a 3DS #1

1. Na **3DS #1**, vá à quinta página da opção "Outras Definições" e selecione "Formatar Memória", depois siga todas as instruções
2. Copie todos os ficheiros do seu backup de volta para a sua consola **exceto** a pasta `Nintendo 3DS` (só torna o processo mais lento e não é precisa)
3. Inicie a consola e termine a configuração inicial
4. Vá às Definições da Consola na **3DS #1** e crie um **novo** Nintendo Network ID (NNID)**(se usar um NNID já existente, vai ficar vinculado à 3DS #2!)**

##### Secção III - Injetar o FBI

**Se o FBI ainda está injetado na aplicação Informações sobre Saúde e Segurança (verifique agora), pode passar esta parte á frente!**

1. Pressione Start na **3DS #1** para iniciar o Hourglass9
2. Vá a "SysNAND Backup/Restore", e depois selecione a opção "Health & Safety Dump" para descarregar a aplicação de Saúde & Segurança para o ficheiro `hs.app` **(Pode usar o botão para Cima / Baixo e Esquerda / Direita para mudar o nome)**
3. Pressione Select para ejetar o cartão SD e colocá-lo no computador
4. Extraia o Universal Inject Generator e copie o ficheiro 'hs.app' do cartão SD e o 'FBI.cia' do zip do FBI para a pasta input
5. Faça duplo clique no ficheiro `go.bat` *(ou execute o ficheiro `go.sh` com o Terminal no Linux, ou faça duplo cliqueno ficheiro `Mac_inject_launcher.app` no Mac)*
6. Copie o ficheiro 'FBI_inject_with_banner.app' para a raíz do cartão SD e reinsira o cartão na 3DS
7. Pressione B no Hourglass9, vá a SysNAND Backup/Restore" e selecione "Health & Safety Inject"
8. Pressione para baixo e selecione 'FBI_inject_with_banner.app', depois pressione A para injetar
9. Volte ao menu principal e pressione Start para reiniciar

##### Secção IV - Instalar o save

1. Compre um dos seguintes jogos DSiWare com vulnerabilidades (uma cópia pirata do jogo **não** vai funcionar)
  + **Fieldrunners**: Funciona nas regiões **USA + EUR**
  + **Legends of Exidia**: Funciona nas regiões **USA + EUR**
  + **Guitar Rock Tour**: Já deve ter instalado o jogo da região **EUR**
2. Inicie o FBI na **3DS #1**
3. Navegue até `SD`
4. Pressione o botão A no ficheiro `public.sav` e copie-o
5. Pressione o botão B para voltar ao menu principal
6. Navegue até `TWL NAND` -> `title` -> `00030004`
7. Navegue até à pasta correspondente ao jogo e região:
  + Fieldrunners Região USA: `4b464445` -> `data`
  + Fieldrunners Região EUR: `4b464456` -> `data`
  + Legends of Exidia Região USA: `4b4c4545` -> `data`
  + Legends of Exidia Região EUR: `4b4c4556` -> `data`
  + Guitar Rock Tour Região EUR: `4b475256` -> `data`
8. Pressione o botão A no ficheiro `public.sav` e apague-o
9. Pressione o botão A no diretório atual e cole o ficheiro `public.sav`
10. Pressione o botão B para voltar ao menu principal
11. Pressione o botão Start para sair

##### Secção V - Transferência de dados

1. Pressione Start para iniciar o Hourglass9
2. Se não tem um `sysNAND-A9LHAX.bin` no seu computador feito durante a Parte 5, faça o seguinte:
  + Vá a "SysNAND Backup/Restore" e faça backup da SysNAND para `sysNAND.bin`
  + Pressione Select no menu principal para ejetar o seu cartão SD, depois coloque-o no seu computador
  + Renomeie `sysNAND.bin` para `sysNAND-A9LHAX.bin`, `sysNAND.bin.sha` e `sysNAND-A9LHAX.bin.sha`, 
  + Copie ambos para um local seguro no seu computador; este é o backup da SysNAND que contem o arm9loaderhax **(O seu backup deve ter um dos seguintes tamanhos [nesta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Tamanho-da-NAND) página; Se não tiver, deve apagar e fazer um nova!)**
3. Pressione Select no menu principal para ejetar o cartão SD da **3DS #1** e coloque-o no seu computador
4. Ponha o cartão SD da **3DS #2** no seu computador
5. **Faça backup de todos os ficheiros em ambos os cartões SD em duas pastas separadas no seu computador (crie as pastas de modo a que as consiga distinguir)!**
6. Reinsira cada cartão SD de volta nas consolas correspondentes
7. Pressione Start para reiniciar
8. Se a **3DS #2** tiver um Nintendo Network ID associado, deve formatar a consola usando as Definições da Consola:
  + Vá à quinta página da opção "Outras Definições" e selecione "Formatar Memória", depois siga todas as instruções
9. 
  + A sua 3DS com CFW = 3DS #1 = "Sistema Original"
  + A sua 3DS Stock = 3DS #2 = "Sistema Alvo"
  + **Mova os títulos DSiWare quando pedido!**
  + **Não** apague os conteúdos do cartão SD da consola alvo quando lhe for perguntado
  + Tenha a certeza que nenhuma das baterias das consolas irá terminar durante a transferência
10. Vá a [este link](http://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Transfer-ecirc-ncia-de-dados-entre-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Como-efetuar-uma-transferencia-de-dados-com-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Como-efetuar-uma-transferencia-de-dados-com-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL-592194.html) ou [este vídeo](http://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Transfer-ecirc-ncia-de-dados-entre-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Video-demonstrativo-Transferencia-de-dados-entre-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL/Video-demonstrativo-Transferencia-de-dados-entre-as-consolas-Nintendo-3DS-e-Nintendo-3DS-XL-592201.html) e siga as instruções oficiais da Nintendo para transferir um sistema para outro tendo em conta o que leu acima.


##### Secção VI - Restaurar a 3DS #1   

1. Complete a configuração inicial da **3DS #1**
2. Vá às Definições da Consola e loguese novamente com o seu NNID inicial antes de restaurar a NAND no próximo passo
3. Reinicie a **3DS #1** enquanto pressiona Start para iniciar Hourglass9
4. Vá a "SysNAND Backup/Restore" e restaure a SysNAND a partir do backup `sysNAND-A9LHAX.bin`

##### Secção VII - Backup do firmware da 3DS #2

1. Copie `boot.nds` para a raíz do cartão SD da **3DS #2**
2. Copie a pasta 'dgTool' para a raíz do cartão SD da **3DS #2**
3. Inicie o jogo DSiWare na **3DS #2**
4. Inicie o dgTool usando o jogo DSiWare
  + Fieldrunners: Toque no botão "Scores" no menu principal
  + Legends of Exidia: Depois de pressionar A ou Start nos dois menus iniciais, selecione a primeira slot de gravação e pressione "Continue"
  + Guitar Rock Tour: Faça scroll para baixo, depois vá a High-Scores -> Drums -> Easy
5. Use o dgTool para fazer backup da NAND da **3DS #2**
  + New 3DS: selecione "Dump F0F1_N3DS.bin"
  + Old 3DS: selecione "Dump F0F1_O3DS.bin"
6. Tome nota da localização do backup da sua NAND
7. Saia do dgTool
8. Coloque o cartão SD no seu computador, depois copie 'F0F1_N3DS.bin' ou 'F0F1_O3DS.bin' (dependendo da sua consola) para um local seguro; faça backups em vários locais; este backup vai salvá-lo de um bloqueio da consola se algo correr mal.


##### Secção VIII - Fazer flash do firmware da 3DS #2

1. Inicie o jogo DSiWare na **3DS #2**
2. Inicie o dgTool usando o jogo DSiWare
  + Fieldrunners: Toque no botão "Scores" no menu principal
  + Legends of Exidia: Depois de pressionar A ou Start nos dois menus iniciais, selecione a primeira slot de gravação e pressione "Continue"
  + Guitar Rock Tour: Faça scroll para baixo, depois vá a High-Scores -> Drums -> Easy
3. Selecione "Downgrade FIRM to 10.4" e confirme para fazer flash do firmware 10.4.0 na **3DS #2**
4. Saia do dgTool
5. Reinicie

A versão de software da **3DS #2** *não* terá mudado nas Definições da Consola mas o exploit funcionou

