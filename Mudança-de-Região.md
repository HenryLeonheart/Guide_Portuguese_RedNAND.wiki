Esta é uma secção complementar do guia para mudar de região numa SysNAND com arm9loaderhax. Isto pode ser feito com a instalação de CIAs para injetar o ficheiro SecureInfo_A da região pretendida. Esta secção assume que já tenham CFW SysNAND; Se não tiverem, sigam  [esta](https://github.com/HenryLeonheart/Guia_PT-PT/wiki/Part-5-%28arm9loaderhax-&-AuReiNAND%29) secção primeiro.

**É NECESSÁRIO ter completado a parte 5 e instalado o Arm9loaderhax ou vais BRICKAR.**

**É ACONSELHÁVEL ter backups funcionais da NAND (como por exemplo `sysNAND-A9LHAX.bin`) no caso de algo errado acontecer.**

A e-shop não funciona desta maneira para quem mudar de região. Quando um método que permita que a e-shop funcione apareça, esta secção irá ser atualizada.

Note que a mudança de regiões é experimental e pode fazer com que vários coisas deixem de funcionar.

Mudar de região é quase desnecessário dado que o AuReiNand agora permite instalações livres de regiões.


#### O que é necessário

* [SecureInfo_A.zip](https://mega.nz/#!4wdwlZpY!yPFb8D7lAFR-dz7yVYg0HeFfak1kge7KB0BvoWe0CHw) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDMlNVa3VJT2N1UFk/view?usp=sharing))
* Versão mais recente do [sysUpdater](https://github.com/profi200/sysUpdater/releases)
* Versão mais recente do [downgrade_check](https://github.com/svanheulen/downgrade_check/releases)
* O Ficheiro do pack de firmware 9.2.0 zipado que quer mudar para:    
**Note que os packs da New 3DS 9.2.0 não são os mesmos do pack da Part 2**
 +    [New 3DS 9.2.0 (Mudança de Região) - EUR](https://mega.nz/#!Rg8XlZaR!-q7Xe_GHyt2MEWrLzKc3rxY2fE47QMFk-VN_3PE5i4w) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDSDdEY1d1Zkg3eDg/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Mudança de Região) - JAP](https://mega.nz/#!x0c3CKBA!zJCScD9i_pVyu3s35N8ap4nLLC6M0GmDyz_VdNunGms) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDTHlWNmlKaFRBM2s/view?usp=sharing))    
 +    [New 3DS 9.2.0 (Mudança de Região) - USA](https://mega.nz/#!1oc0XASa!kAeUYyKEKFwdnE31c2hNHjvavSkE5HThDNLpMqXHH4o) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDUURZUmc2d0VSVW8/view?usp=sharing))    
 ~
 +    [Old 3DS ou 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS ou 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS ou 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    

#### Instruções

1. Copie e combinar a pasta `3ds` do zip downgrade_check na raíz do cartão SD
1. Copie `sysUpdater.cia` do zip sysUpdater para a raíz do cartão SD
2. Copie `SecureInfo_A` da pasta da região que quer mudar dentro do zip `SecureInfo_A.zip` para a raíz do cartão SD
2. Apague qualquer pasta`updates` existente do cartão SD se existir uma
3. Copie a pasta `updates` do zip com o firmware 9.2.0 para a raíz do cartão SD
4. Ejete o cartão SD e volte a colocá-lo na 3DS
5. Use o FBI para instalar o `sysUpdater.cia`
6. Volte ao menu principal e abra o sysUpdater
7. Pressione o botão Y para fazer downgrade para a região que quer mudar
8. Se tiver algum erro antes da instalação, desligue a 3DS pressionando o botão de energia e tente outra vez (pode demorar algumas vezes)
9. Se parar na linha "Rebooting in 10 seconds" por mais de 10 segundos, pode desligar a 3DS no botão de energia em segurança
10. Inicie o Decrypt9 através do Arm9LoaderHax pressionando L+R ou Select no AuReiNand quando ligar a consola (irá iniciar a consola e aparecerá um ecrã preto de outra forma)
11. Vá a "SysNAND Options" e depois "File Dump..."
12. "Dump SecureInfo_A" para `sysSecureInfo_A` de modo a que tenha um backup do seu SecureInfo_A original
13. Volte para "SysNAND Options" e depois "File Inject..."
14. "Inject SecureInfo_A" de `SecureInfo_A` 
15. Pressione Select no menu principal para ejetar o cartão SD
16. Coloque o cartão SD no computador, e renomeie `sysSecureInfo_A` para `SecureInfo_A-BACKUP`, copie `SecureInfo_A-BACKUP` para um local seguro no seu computador no caso de precisar no futuro
17. Apague `SecureInfo_A-BACKUP` da raíz do cartão SD
18. Reinsira o cartão SD na sua 3DS e pressione Start para reiniciar
19. Abra o HomeBrew Launcher e abra depois o Downgrade Check
20. Pressione A para verificar os títulos
21. Quaisquer títulos extras podem ser removidos com o FBI dado serem restos de uma região antiga (isto é opcional)
22. Quaisquer títulos que estejam em falta podem ser descarregados como CIAs através do [3DNUS](https://github.com/zoltx23/3DNUS/releases) e instalados com o FBI
23. Atualize a sua SysNAND para a versão mais recente.