Esta é uma secção complementar do guia para mudar de região numa SysNAND com arm9loaderhax. Isto pode ser feito com a instalação de CIAs para injetar o ficheiro SecureInfo_A da região pretendida.

**É NECESSÁRIO ter completado a parte 5 e instalado o Arm9loaderhax + Luma3DS para fazer isto.**

**É ACONSELHÁVEL ter backups funcionais da NAND (como por exemplo `sysNAND-A9LHAX.bin`) no caso de algo errado acontecer.**

_Para a eShop estar funcional (Apenas para a Old 3DS/2DS, as New 3DS não conseguem aceder a eShop depois de mudar a região), TEM de apagar a [sua conta da eShop](https://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Utiliza-ccedil-atilde-o/Nintendo-eShop/Apagar-a-conta-na-Nintendo-eShop/Apagar-a-conta-na-Nintendo-eShop-241407.html) e depois formatar o sistema assim que tiver terminado todos os passos. Vai perder todos os dados como jogos, DLC, temas e saves (a não ser que os guarde com algo como [JK Save Manager](https://gbatemp.net/threads/release-jks-savemanager-homebrew-cia-save-manager.413143/)). Tenha atenção que mudar de região é experimental e pode colocar tornar várias funcionalidades inutilizáveis._

**Mudar de região é quase desnecessário dado que o Luma3DS agora permite instalações sem bloqueio regional e [emulação regional por título](https://github.com/AuroraWright/Luma3DS/wiki/Options-and-usage).**


#### O que é necessário

* Versão mais recente do [sysUpdater](https://github.com/profi200/sysUpdater/releases)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases)
* Versão mais recente do [GodMode9](https://github.com/d0k3/GodMode9/releases)
* Os ficheiros zipados da versão 9.2.0 para a sua consola e região e os da região que pretende:    
**Tome nota que os packs 9.2.0 da New 3DS 9.2.0 não são os mesmos da Parte 2**
 +    [New 3DS 9.2.0 (Mudança de Região) - EUR](https://mega.nz/#!Rg8XlZaR!-q7Xe_GHyt2MEWrLzKc3rxY2fE47QMFk-VN_3PE5i4w) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDSDdEY1d1Zkg3eDg/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Mudança de Região) - JAP](https://mega.nz/#!x0c3CKBA!zJCScD9i_pVyu3s35N8ap4nLLC6M0GmDyz_VdNunGms) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDTHlWNmlKaFRBM2s/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Mudança de Região) - USA](https://mega.nz/#!1oc0XASa!kAeUYyKEKFwdnE31c2hNHjvavSkE5HThDNLpMqXHH4o) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDUURZUmc2d0VSVW8/view?usp=sharing))    
 ~
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instruções

**Algumas consola têm um ficheiro `SecureInfo_B` em vez de `SecureInfo_A`; Isto não causa qualquer problema e deve usar o `SecureInfo_B` nos passos relevantes.**

1. Copie o `GodMode9.bin` da zip do GodMode9 para a pasta `/luma/payloads` no cartão SD
2. Renomeie `GodMode9.bin` na pasta `/luma/payloads` para `up_GodMode9.bin`
3. Copie o `sysUpdater.cia` do zip do sysUpdater para a raíz do cartão SD
4. Copie o `FBI.cia` do zip do FBI para a raíz do cartão SD
5. Apague qualquer pasta `updates` do seu cartão SD se tiver alguma
6. Copie a pasta `updates` do zip do firmware 9.2.0 para a raíz do cartão SD
7. Ejete o cartão SD e coloque-o na 3DS
8. Use o FBI para instalar o `sysUpdater.cia` e o `FBI.cia`
9. Volte ao menu principal e abra o sysUpdater
10. Pressione Y para fazer downgrade para a região que pretende mudar
11. Se tiver algum erro antes da instalação, desligue a consola ao carregar no botão de energia e tente novamente (isto pode levar algumas tentativas até funcionar)
12. Se o programa deixar de responder na frase "Rebooting in 10 seconds" por mais de 10 segundos, pode desligar a consola no botão de energia
13. Inicie o GodMode9 através do arm9loaderhax pressionando o botão para Cima
**(Tenha MUITO cuidado com esta ferramenta, ela pode bloquear a sua consola se a manusear incorretamente, mesmo com o arm9loaderhax instalado!)**
14. Navegue para `SYSNAND CTRNAND` -> `rw` -> `sys`
15. Pressione Y no ficheiro `SecureInfo_A` para copiá-lo
16. Pressione Y para colar uma cópia do `SecureInfo_A`
17. Selecione "Copy path(s)"
18. Pressione A para desbloquear a escrita na SysNAND e depois pressione a combinação de teclas dada
19. Selecione "Choose new name"
20. Use o D-Pad para renomear o ficheiro  para `SecureInfo_C`, pressionando A quando estiver pronto (substitua qualquer `SecureInfo_C` existente)
21. Faça scroll até o `SecureInfo_C` que acabou de colar
22. Pressione A no `SecureInfo_C` e selecione "Show in Hexeditor"
23. Pressione A para continuar
24. Pressione A para entrar no modo de edição
25. Vá ao início da linha 00000100 e pressione A
26. Mantenha carregado o botão A enquanto pressiona para Cima ou para Baixo no D-Pad para editar o número
27. Vá ao inicio da linha 00000100 e mude o primeiro par de números para um dos seguintes pares que correspondem à *região que pretende mudar*:
    - "00" : JPN
    - "01" : USA
    - "02" : EUR
28. Pressione B para sair do modo de edição e pressione B novamente para voltar ao diretório
29. Deve ver um `SecureInfo_A` e um `SecureInfo_C` se tudo tiver sido feito corretamente (`SecureInfo_C` é usado em vez do `SecureInfo_A` quando usa o Luma3DS se detetar o ficheiro quando a consola inicia)
30. Pressione Start para reiniciar
31. Inicie o FBI
32. Navegue para o menu "Titles"

Faça scroll passado os títulos verdes até ver os títulos a vermelho. Estes são os títulos do sistema instalados na mem´roia flash do seu dispositivo, não no cartão SD. Para muitos, mas não todos, estes títulos do sistema a vermelho vão ter um "Código" no ecrã superior.

**Qualquer título de sistema vermelho que não tenha um código associado, ou tem o código "CTR-P-CTAP" deve ser ignorado nas seguintes instruções!**

Veja a seguinte lista e determine que letra corresponde à região associada ao seu dispositivo ANTERIOR à mudança de região.

+ "E" : USA
+ "J" : JPN
+ "P" : EUR

Use o menu de títulos do FBI para apagar qualquer título em que o código *termine* na letra correspondente à região anterior à mudança de região. Isto vai remover os programas feitos para a região anntigaque causará problemas se continuarem instalados.

**Lembre-se que qualquer título de sistema vermelho que não tenha um código ou qe tenha o código "CTR-P-CTAP" (mesmo que acabe em "P") deve ser ignorado!**

Pode atualizar a sua consola agora para a versão mais recente no seu CFW SysNAND

Se tiver algum erro estranho (especialmente se relacionado com o Super Smash Bros ou Monster Hunter 4 se estiver numa Old 3DS), faça um backup da SysNAND, depois faça backup do cartão SD e tente fazer uma formatação do sistema.

_Para a eShop estar funcional (Apenas para a Old 3DS/2DS, as New 3DS não conseguem aceder a eShop depois de mudar a região), TEM de apagar a [sua conta da eShop](https://www.nintendo.pt/Assistencia/Nintendo-3DS-e-Nintendo-2DS/Utiliza-ccedil-atilde-o/Nintendo-eShop/Apagar-a-conta-na-Nintendo-eShop/Apagar-a-conta-na-Nintendo-eShop-241407.html) e depois formatar o sistema assim que tiver terminado todos os passos. Vai perder todos os dados como jogos, DLC, temas e saves (a não ser que os guarde com algo como [JK Save Manager](https://gbatemp.net/threads/release-jks-savemanager-homebrew-cia-save-manager.413143/))_