Se não consegue ligar a 3DS, por favor veja a secção relevante ao seu problema e siga as instruções apresentadas. Se a solução apresentada funcionar, continue a seguir o guia principal.

(Esta secção é um pouco extensa, tente usar o atalho Ctrl+F e procure pelo seu problema.)

**Se mesmo assim não consegue resolver o seu problema e precisa de alguém que o ajude, por favor faça upload de todos os ficheiros .log da raíz do seu cartão SD para [Up1](https://up1.ca/) e peça ajuda com toda a informação detalhada que possuir acerca do seu problema e o que tentou.**


## <a name="ts_bs_rednand" />Ecrã preto quando inicia a RedNAND

1. Restaure um backup da sua RedNAND. *(Deve ter um destes)*

## <a name="ts_otphelper_verify_fail" />O OTPHelper falha a verificação da minha NAND

Repita os passos para voltar a ter o erro que teve.

####"FIRM0 hash mismatch!"

1. **PARE; NÃO TOQUE EM NADA; UMA REINICIALIZAÇÃO NESTE MOMENTO PODERÁ BRICKAR A SUA CONSOLA SE UM FIRM INCORRETO FOR INSTALADO NA SYSNAND**
3. Descarregue o [firm.bin](https://mega.nz/#!R0NHBBhZ!R8EjGr9aL5iL_OFoGmDpXxtoIk4bLlFxE68ioo4zLEQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVm55N1dhNmsyZjQ/view?usp=sharing))
2. Na sua 3DS, pressione B até ver o menu principal
3. **Gentilmente** pressione o botão **SELECT** e ejete o cartão SD
4. **SEM DESLIGAR A SUA 3DS,** retire o cartão SD e coloque-o no computador
5. Copie o `firm.bin` para a raíz do cartão SD
6. Reinsira o cartão SD na sua 3DS
7. Pressione **B** até ver o menu principal
8. Selecione "FIRM Dump & Inject..."
9. Selecione "EmuNAND FIRM0 Inject" de `firm.bin`
11. Selecione "EmuNAND FIRM1 Inject" de `firm.bin`
12. Pressione B até ver o menu principal
13. Execute o "One Click Setup"
14. Se mesmo assim falhar, restaure a SysNAND a partir do backup `SysNAND_original.bin`, restaure a RedNAND do backup `emuNAND_formatted.bin` e recomece a partir da Parte 4 - Secção II - Passo 9.

####"Validation Stage 1: FAILED" and "Validation Stage 2: FAILED"  

1. Verifique `otphelper.log` para ver quais são os títulos onde a hash TMD são diferentes
2. Descarregue a versão mais recente do [GodMode9](https://github.com/d0k3/GodMode9/releases)
3. Copie a pasta `GodMode9` do zip `GodMode9` para a pasta `/3ds/` na raíz do cartão SD
4. Entre no Homebrew Launcher na SysNAND através do ponto de entrada da sua escolha
5. Abra o GodMode9 **(Tenha MUITO cuidado com esta ferramenta, pode brická-lo se apagar algo importante com ela)**
6. Selecione (no ecrã de baixo) `emuNAND CTRNAND`
7. Selecione `title`
8. Selecione a pasta que tem os 8 caracteres no que aparecem no início do título que tinha a hash diferente *(por exemplo, se o erro ocorreu após `Checking title 0004013000003202...` então deve escolher a pasta `00040130`)*
9. Selecione a pasta que tem os 8 caracteres no que aparecem no fim do título que tinha a hash diferente *(fpor exemplo, se o erro ocorreu após `Checking title 0004013000003202...` então deve escolher a pasta `00003202`)*
10. Selecione `content`

A versão mais recente do OTPHelper raramente apresenta falsos positivos, mas se quiser verificar manualmente, tem essa opção. Para fazer isso, copie a pasta dos ficheiros `.tmd` para o seu cartão SD (o botão Y copia e cola) e compare manualmente para ver se pelo menos um dos ficheiros `.tmd` files em cada pasta corresponde ao Sha256Sum [desta](https://gist.github.com/Plailect/a6789c6a87a2eee575da) lista.

Se em cada pasta, **pelo menos um** dos ficheiros `.tmd` corresponder a um hash na lista, isto foi um falso positivo e pode usar os seguintes passos:

1. **Se for uma New 3DS, deve fazer unbrick da EmuNAND primeiro.** 
2. Vá a "NAND Backup & Restore" e depois selecione a opção "Clone RedNAND to SysNAND" 
3. Selecione "NAND Validation Options" e depois a opção "Validate SysNAND Downgrade"
4. Confirme se a sua SysNAND tem o mesmo erro que a EmuNAND
5. **Se tiver um NOVO erro após clonar a RedNAND para a SysNAND, restaure a SysNAND a partir do backup `SysNAND_original.bin`, restaure a RedNAND a partir do backup `emuNAND_formatted.bin` e volte a fazer a Parte 4 - Secção II - Passo 9**
6. **Se não tiver um erro NOVO, continue o guia, ignorando o erro**

Se em qualquer pasta, **nenhum** dos ficheiros `.tmd` tiver correspondência, então isto foi um erro legítimo de downgrade e foi salvo de ter um brick; Deve restaurar a RedNAND a partir do backup `emuNAND_formatted.bin` e tentar novamente a partir da Parte 4 - Secção II - Passo 9

Verifique todos os títulos que não tiverem correspondência com o mesmo método.

####"Validation Stage 1: SUCCESS" and "Validation Stage 2: FAILED"

Isto acontece devido a uma NAND fragmentada (causada por várias coisas como a injeção do FBI feita pelo RxTools ou algum software da Gateway). O OTPHelper não pode verificar os ficheiros de uma NAND fragmentada, mas se teve um  "Validation Stage 1: SUCCESS", então "Validation Stage 2: FAILED" raramente irá ser outra coisa que não um falso positivo.

Pode flashar a SysNAND por sua conta e risco, ou tentar desfragmentar a NAND usando o Decrypt9 para fazer dump da partição CTRNAND, depois monte-a no PC usando algo como o [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) e desfragmente a CTRNAND montada usando algo como o [Defraggler](https://www.piriform.com/defraggler/download/standard).

## <a name="ts_bs_ctrnand" />Ecrã preto quando a SysNAND inicia após injetar a CTRNAND

O Plailect errou numa versão mais antiga do guia e alguns utilizadores fizeram backup antes de atualizar e não ao contrário, o que leva a que o CFW esteja à espera de uma NAND 10.2+ e tem uma 9.2.

#####Luma3DS

1. Descarregue o [patched_firmware_sys.bin](https://up1.ca/#BBTyUYm47YF3hBwBYhKGsA)
2. Apague o `patched_firmware_sys.bin` da pasta `/luma/` na raíz do cartão SD se existir
3. Copie o `patched_firmware_sys.bin` que descarregou para a pasta `/luma/` que está na raíz do cartão SD
4. Continue o resto da Parte 5, após atualizar a RedNAND para a versão mais recente, apague o  `patched_firmware_sys.bin` da pasta `/luma/` na raíz do seu cartão SD para gerar um novo ficheiro


## <a name="ts_otp_helper" />O OTPHelper/Decrypt9 não restaura / não encontra o meu backup da NAND

1. Certifique-se que não tem uma pasta chamada "Decrypt9" na **raíz** do seu cartão SD
2. Tente descarregar novamente e copiar os ficheiros do OTPHelper
3. Tente verificar o sistema de ficheiros do seu cartão SD por algo como `fsck.vfat <caminho da partição SD>` (no *nix) ou `CHKDSK <letra do cartão SD> /F` (no Windows)
4. Tente fazer backup dos ficheiros do cartão SD e depois formatar o cartão, copiando os ficheiros de volta no final
5. Tente outro cartão SD

## <a name="ts_sys_down" />Ecrã preto na SysNAND após fazer downgrade

1. Tente ligar  3DS sem o cartão SD e depois reinseri-lo após a consola ligar.
   1. Desligue a consola carregando no botão de energia.
   2. Retire o cartão SD.
   3. Ligue a 3DS.
   4. Quando o menu inicial aparecer, reinsira o cartão SD.

2. Se tiver um hardmod ou um backup da NAND, faça flash de um backup novamente na sysNAND.

3. Tente iniciar o modo de recuperação e atualizar o sistema.
   *Isto provavelmente não vai funcionar com uma Old 3DS que teve um downgrade para 2.1.0*    
   **Isto VAI brickar uma New 3DS que teve um downgrade para 2.1.0**
   1. Desligue a consola carregando no botão de energia.
   2. Carregue no L+R+A+Up.
   3. Ligue a 3DS.
   4. Se entrar no modo seguro, atualize a 3DS *apenas se tiver um ponto de entrada para a versão mais recente do firmware e que seja possível downgrade nessa versão* e tente fazer downgrade novamente.

4. A sua 3DS pode estar brickada. Para suporte em tempo real, contacte o Plailect ou outro operador do canal  [#3dshacks no Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_a9lh" />Ecrã preto na SysNAND quando inicia após instalar o Arm9LoaderHax

1. Verifique que tem um payload funcional.
   1. Verifique se existe um `arm9loaderhax.bin` na raíz do cartão SD.
      1. Verifique se `/luma/firmware.bin` existe;
      2. Verifique se `/luma/firmware.bin` é o correto para a sua consola.

2. Teste abrir o Decrypt9
   1. Carregue no Start quando ligar a consola
2. Tente [este](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing))payload de teste.
   1. Renomeie `/arm9loaderhax.bin`, se existir para outra coisa.
   2. Coloque o `arm9loaderhax.bin` do arquivo acima na raíz do cartão SD.
   3. Insira o cartão SD na 3DS e ligue-a.
   4. Pressione A. A sua 3DS deve desligar; Isto significa que o Arm9LoaderHax está a funcionar e outra coisa é que não está funcional; A sua consola **não** está brickada.

3. A sua 3DS poderá estar brickada. Para suporte em tempo real, contacte o Plailect ou outro operador do canal  [#3dshacks no Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_blue" />Ecrã azul quando a 3DS liga (erro de bootrom)

1. A  tua 3DS está brickada.
2. Vai precisar de um [hardmod](https://gbatemp.net/threads/414498/) ou reparação / substituição da sua consola.
