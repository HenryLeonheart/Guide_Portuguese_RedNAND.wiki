Devido a muitos utilizadores usarem a flashcart Gateway e não quererem a versão do arm9loaderhax da Gateway, alguns utilizadores do GBAtemp conseguiram encontrar uma maneira de usar CFW ou Gateway quando se liga a consola. 

**É altamente recomndável que tenha um hardmod feito!**

### Visão geral dos passos

Com esta modificação, vai poder pressionar a combinação abaixo indicada para entrar no modo Gateway quando quiser ou com outra combinação para CFW.

Stage 2 | Botão | Setor | Offset | Caminho | Ficheiro que abre
:---: | :---: | :---: | :---: | :---: | :---: 
<sub>payload_stage2.bin</sub> | <sub>Default</sub> | <sub>Sector 5C000</sub> | <sub>(5C000 * 200 hex) Offset | <sub> \ </sub> | <sub>arm9loaderhax.bin</sub>
<sub>payload_stage2_2.bin</sub> | <sub>X + Y</sub> | <sub>Sector 5A000</sub> | <sub>(5A000 * 200 hex) Offset B400000</sub> | <sub> \ </sub> | <sub>launcher.dat</sub>
<sub>payload_stage2_3.bin</sub> | <sub>X + A</sub> | <sub>Sector 5A100</sub> | <sub>(5A100 * 200 hex) Offset B420000</sub> | <sub> \a9lh </sub> | <sub>arm9loaderhax.bin</sub>

### O que é necessário

+ [Pack]( https://mega.nz/#!Qh0TGBoS!lRbxhKL6uukOdRtG6UmUrLTxWHXiHiIXmvMsvx9zayY) para atualizar a instalação do A9LH
+ Ficheiros OTP.bin (**O seu OTP.bin**), firm9.bin, firm1.bin, secret_sector.bin

###Instruções

1. Extraia o ficheiro rar para o seu cartão SD
2. Copie os seguintes ficheiros para a pasta A9LH que está na raíz do seu cartão SD
 + OTP.bin, 
 + firm9.bin, 
 + firm1.bin, 
 + secret_sector.bin
3. Extraia o `arm9loaderhax.bin` do ficheiro zip do `Three Stage2 - Toshiba and Samsung` e renomei-o para `up_safea9lhinstaller.bin`
4. Coloque o cartão SD na consola
5. Ligue a consola enquanto pressiona o botão para Cima no D-Pad para abrir o SafeA9LHInstaller
6. Pressione Select para atualizar o payload

**Restaurar a NAND**

Para restaurar a NAND, pode utilizar o Decrypt9/EmuNAND9 para reinstalar o seu backup da NAND.bin ou usar uma versão **não modificada** do SafeA9LHInstaller para atualizar a instalação atual.

**Problemas por resolver**

Todos os _bugs_ que existem no `Launcher.dat` mas isso está fora do espectro desta secção do guia.

Exemplo: O Launcher.dat não deteta a região corretamente do backup da NAND.bin que vai restaurar.
