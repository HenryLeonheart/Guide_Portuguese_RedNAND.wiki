Esta é uma secção complementar do guia para mudar de região numa SysNAND com arm9loaderhax. Isto pode ser feito com a instalação de CIAs para injetar o ficheiro SecureInfo_A da região pretendida. Esta secção assume que já tenham CFW SysNAND; Se não tiverem, sigam  [esta](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Part-5-%28arm9loaderhax%29) secção primeiro.

**É NECESSÁRIO ter completado a parte 5 e instalado o Arm9loaderhax ou vai BRICKAR.**

**É ACONSELHÁVEL ter backups funcionais da NAND (como por exemplo `sysNAND-A9LHAX.bin`) no caso de algo errado acontecer.**

A e-shop não funciona desta maneira para quem mudar de região. Quando um método que permita que a e-shop funcione apareça, esta secção irá ser atualizada.

Note que a mudança de regiões é experimental e pode fazer com que vários coisas deixem de funcionar.

Mudar de região é quase desnecessário dado que o Luma3DS agora permite instalações livres de regiões.


#### O que é necessário

* Um editor hexidecimal:
    - Windows: [HxD](https://mh-nexus.de/en/hxd/)
    - Mac: [Hex Fiend](http://ridiculousfish.com/hexfiend/)
    - Linux: [Bless](http://home.gna.org/bless/index.html)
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
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCN   

#### Instruções

1. Copie o `GodMode9.bin` da zip do GodMode9 para a pasta `/luma/payloads` no cartão SD
2. Renomeie `GodMode9.bin` na pasta `/luma/payloads` para `up_GodMode9.bin`
3. Copie o `sysUpdater.cia` do zip do sysUpdater para a raíz do cartão SD
4. Copie o `FBI.cia` do zip do FBI para a raíz do cartão SD
5. Apague qualquer pasta `updates` do seu cartão SD se tiver alguma
6. Copie a pasta `updates` do zip do firmware 9.2.0 para a raíz do cartão SD
7. Ejete o cartão SD e coloque-o na 3DS
8. Use o FBI para instalar o `sysUpdater.cia` e o `FBI.cia` *(tome nota de qual FBI foi instalado como CIA e qual foi injetado na Saúde & Segurança)*
9. Volte ao menu principal e abra o sysUpdater
10. Pressione Y para fazer downgrade para a região que pretende mudar
11. Se tiver algum erro antes da instalação, desligue a consola ao carregar no botão de energia e tente novamente (isto pode levar algumas tentativas até funcionar)
12. Se o programa deixar de responder na frase "Rebooting in 10 seconds" por mais de 10 segundos, pode desligar a consola no botão de energia
13. Inicie o Decrypt9 ao pressionar Start quando a consola ligar
14. Vá a "SysNAND Options" e depois "File Dump..."
15. Escolha "Dump SecureInfo_A" para `SecureInfo_A`
16. Pressione Select no menu principal para ejetar o cartão SD
17. Coloque o cartão SD no seu computador e renomeie `SecureInfo_A` para `SecureInfo_C` e copie o ficheiro para uma pasta segura no seu computador
18. Apague `SecureInfo_C` da raíz do seu cartão SD
19. Abra `SecureInfo_C` no seu computador usando o editor hexadecimal
20. Vá ao inicio da linha 00000100 e mude o primeiro par de números para um dos seguintes pares que correspondem à *região que pretende mudar*:
    - "00" : JPN
    - "01" : USA
    - "02" : EUR
21. Guarde o ficheiro e copie o ficheiro editado `SecureInfo_C` para a raíz do cartão SD
22. Reinsira o cartão SD na sua 3DS e pressione Start para reiniciar, carregando no botão para cima para iniciar o GodMode9  
**(Tenha MUITO cuidado com esta ferramenta, ela pode bloquear a sua consola se a manusear incorretamente, mesmo com o arm9loaderhax instalado!)**
23. Navegue para `SDCARD`
24. Pressione Y no ficheiro `SecureInfo_C` para copiá-lo
25. Pressione B para voltar ao menu principal
26. Navegue para `SYSNAND CTRNAND` -> `rw` -> `sys`
27. Pressione Y na pasta para colar `SecureInfo_C` e substituir o `SecureInfo_C` existente se algum existir
28. Pressione Start para reiniciar
29. Inicie o FBI que foi instalado via CIA
30. Navegue para o menu "Titles"

Scroll past the green titles until you see the red ones begin. These are system titles installed to the internal flash memory of your device, not to the SD card. Many, but not all, of these red system titles will have a "Product Code" on the top screen.



**Any red system title that either does not have a Product Code, or has the Product Code "CTR-P-CTAP" should be ignored for the following instructions!**

Look at the following list and determine the letter that corresponds to your PREVIOUS device region. This should be the one from *BEFORE* the region change.

+ "E" : USA
+ "J" : JPN
+ "P" : EUR

Use the FBI title menu to delete any title whose product code *ends* in the letter corresponding to your previous device region. This will remove leftover system programs designed for your previous region which will cause issues if left installed.

**Remember that any red system title that either does not have a Product Code, or has the Product Code "CTR-P-CTAP" (even though it ends in "P") should be ignored!**

You can now update your region changed CFW SysNAND to the latest version

If you experience any strange bugs (especially any related to Super Smash Bros and Monster Hunter 4 if you are on an Old 3DS), you should make a SysNAND backup, then backup your SD card, then try performing a System Format.
