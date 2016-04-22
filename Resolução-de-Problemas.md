Se não consegue ligar a 3DS, por favor veja a secção releavante ao seu problema e siga as instruções apresentadas. Se a solução apresentado funcionar, continue a seguir o guia principal.

(Esta secção é um pouco extensa, tente usar o Ctrl+F e procure pelo seu problema.)

**Se mesmo assim não consegue resolver o seu problema e precisa de alguém que o ajude, por favor faça upload de todos os ficheiros .log da raíz do seu cartão SD para [Up1](https://up1.ca/) e peça ajuda com toda a informação detalhada que possuir acerca do seu problema e o que tentou.**


## <a name="ts_bs_rednand" />Ecrã preto quando inicia a RedNAND

1. Restaure um backup na sua RedNAND. *(Deve ter um destes)*

## <a name="ts_otphelper_verify_fail" />O OTPHelper falha a verificação da minha NAND

Repita os passos para voltar a ter o erro que teve.

####"FIRM0 hash mismatch!"

1. **PARE; NÃO TOQUE EM NADA; UMA REINICIALIZAÇÃO NESTE MOMENTO PODERÁ BRICKAR A SUA CONSOLA SE UM FIRM INCORRETO FOR INSTALADO NA SYSNAND**
3. Descarregue o [firm.bin](https://mega.nz/#!R0NHBBhZ!R8EjGr9aL5iL_OFoGmDpXxtoIk4bLlFxE68ioo4zLEQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVm55N1dhNmsyZjQ/view?usp=sharing)) firm
2. Na sua 3DS, pressione B até ver o menu principal
3. **Gentilmente** pressione o botão **SELECT** e ejete o cartão SD
4. **SEM DESLIGAR A SUA 3DS,** tire o cartão SD e coloque no computador
5. Copie `firm.bin` para a raíz do cartão SD
6. Reinsira o cartão SD na sua 3DS
7. Pressione **B** até ver o menu principal
8. Selecione "FIRM Dump & Inject..."
9. Selecione "EmuNAND FIRM0 Inject" de `firm.bin`
11. Selecione "EmuNAND FIRM1 Inject" de `firm.bin`
12. Pressione B até ver o menu principal
13. Execute o "One Click Setup"
14. Se mesmo assim falhar, restaure a SysNAND do `SysNAND_original.bin`, restaure a RedNAND de `emuNAND_formatted.bin` e recomece a partir da Parte 4 - Secção II - Passo 9.

####"Validation Stage 1: FAILED" and "Validation Stage 2: FAILED"  

1. Verifique `otphelper.log` para ver quais são os títulos onde a hash TMD são diferentes
2. Descarregue a versão mais recente de [GodMode9](https://github.com/d0k3/GodMode9/releases)
3. Copie a pasta `GodMode9` do zip `GodMode9` para a pasta `/3ds/` na raíz do cartão SD
4. Entre no Homebrew Launcher na SysNAND através do ponto de entrada da sua escolha
5. Abra o GodMode9 **(Tenha MUITO cuidado com esta ferramenta, pode brická-lo se apagar algo importante com ela)**
6. Selecione (no ecrã de baixo) `emuNAND CTRNAND`
7. Selecione `title`
8. Selecione a pasta que tem os 8 caracteres no que aparecem no início do título que tinha a hash diferente *(por exemplo, se o erro ocorreu após `Checking title 0004013000003202...` então deves escolher a pasta `00040130`)*
9. Selecione a pasta que tem os 8 caracteres no que aparecem no fim do título que tinha a hash diferente *(fpor exemplo, se o erro ocorreu após `Checking title 0004013000003202...` então deves escolher a pasta `00003202`)*
10. Selecione `content`

A versão mais recente do OTPHelper raramente mostra falsos positivos, mas se quiser verificar manualmente, tem essa opção. Para fazer isso, copie a pasta dos ficheiros `.tmd` para o seu cartão SD (o botão Y copia e cola) e compare manualmente para ver se pelo menos um dos ficheiros `.tmd` files em cada pasta corresponde ao Sha256Sum desta [lista](https://gist.github.com/Plailect/a6789c6a87a2eee575da).

Se em cada pasta, **pelo menos um** dos ficheiros `.tmd` corresponder a um hash na lista, isto foi um falso positivo e pode usar os seguintes passos:

1. **Se for uma New 3DS, deve fazer unbrick da EmuNAND primeiro.** 
2. Vá a "NAND Backup & Restore" e depois selecione a opção "Clone RedNAND to SysNAND" 
3. Selecione "NAND Validation Options" e depois a opção "Validate SysNAND Downgrade"
4. Confirme se a sua SysNAND tem o mesmo erro que a EmuNAND
5. **Se tiver um NOVO erro após clonar a RedNAND para a SysNAND, restaure a SysNAND a partir de `SysNAND_original.bin`, restaure a RedNAND a partir de `emuNAND_formatted.bin` e volte a fazer a Parte 4 - Secção II - Passo 9**
6. **Se não tiver um NOVO erro, continue o guia, ignorando o erro**

Se em qualquer pasta, **nenhum** dos ficheiros `.tmd` tiver correspondência, então isto foi um erro legítimo de downgrade e foi salvo de ter um brick; Deve restaurar a RedNAND a partir de `emuNAND_formatted.bin` e tentar novamente a partir da Parte 4 - Secção II - Passo 9

Verifique todos os títulos que não tiverem correspondência com o mesmo método.

####"Validation Stage 1: SUCCESS" and "Validation Stage 2: FAILED"

Isto acontece devido a uma NAND fragmentada (causada por várias coisas como a injeção do FBI feita pelo RxTools ou algum software da Gateway). O OTPHelper não pode verificar os ficheiros de uma NAND fragmentada, mas se teve um  "Validation Stage 1: SUCCESS", então "Validation Stage 2: FAILED" raramente irá ser outra coisa que não um falso positivo.

Pode flashar a SysNAND por sua conta e risco, ou tentar desfragmentar a NAND usando o Decrypt9 para fazer dump da partição CTRNAND, depois monte-a no PC usando algo como o [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) e desfragmente a CTRNAND montada usando algo como o [Defraggler](https://www.piriform.com/defraggler/download/standard).

## <a name="ts_bs_ctrnand" />Ecrã preto quando a SysNAND inicia após injetar a CTRNAND

O Plailect errou numa versão mais antiga do guia e alguns utilizadores fizeram backup antes de atualizar e não ao contrário, o que leva a que o CFW esteja à espera de uma NAND 10.2+ e tem uma 9.2.

#####AuReiNand

1. Descarregue o [patched_firmware_sys.bin](https://up1.ca/#BBTyUYm47YF3hBwBYhKGsA)
2. Apague o `patched_firmware_sys.bin` da pasta `/aurei/` na raíz do cartão SD se existir
3. Copie o `patched_firmware_sys.bin` que descarregou para a pasta `/aurei/` que está na raíz do cartão SD
4. Continue o resto da Parte 5, após atualizar a RedNAND para a versão mais recente, apague o  `patched_firmware_sys.bin` da pasta `/aurei/` na raíz do seu cartão SD para gerar um novo ficheiro


## <a name="ts_otp_helper" />O OTPHelper/Decrypt9 não restaura / não encontra o meu backup da NAND

1. Make sure you do not have any folder named "Decrypt9" on **the root** of your SD card
1. Try redownloading and recopying the OTPHelper files
3. Try checking your SD card file system with something like `fsck.vfat <sd partition path>` (on *nix) or `CHKDSK <sd drive letter> /F` (on Windows)
2. Try backing up your SD card files, then formatting it and copying them back
5. Try a different SD card

## <a name="ts_sys_down" />Ecrã preto na SysNAND após fazer downgrade

1. Try booting with your SD card out, and then reinserting it after booting.
   1. Power off your 3DS by holding down the power button.
   2. Take out the SD card.
   3. Power on the 3DS.
   4. When the home menu appears, reinsert your SD card.
2. If you have a hardmod and a NAND backup, flash the backup back to SysNAND.
3. Try booting into recovery mode and updating your system.    
   *This probably will not work for an Old 3DS downgraded to 2.1.0*    
   **This will BRICK a New 3DS downgraded to 2.1.0**
   1. Power off your 3DS by holding down the power button.
   2. Hold L+R+A+Up.
   3. Power on the 3DS.
   4. If you enter safe mode, update your 3DS *only if you have an entrypoint for the latest FW version and it is possible to downgrade from it* and attempt the downgrade again.
4. Your 3DS may be bricked. For real time support, contact me or any other channel operator at [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_a9lh" />Ecrã preto na SysNAND quando inicia após instalar o Arm9LoaderHax

1. Ensure you have a working payload.
   1. Check for the existence of `arm9loaderhax.bin` in the root of your SD card.
   2. If you are following the AuReiNand guide, check that
      1. `/aurei/firmware.bin` exist; and
      2. `/aurei/firmware.bin` is the correct one for your console.
   3. If you are following the CakesFW guide, check that
      1. `/arm9bootloader.bin` exists;
      2. `/Cakes/firmware.bin` and `/Cakes/firmkey.bin` exist and are the correct ones for your console; and
      3. `/boot_config.ini` exists.
2. Test booting Decrypt9
   1. On CakesFW, hold X on boot
   2. On AuReiNand, hold Start on boot
2. Try [this test payload](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing)).
   1. Rename `/arm9loaderhax.bin`, if it exists, to something else.
   2. Place the `arm9loaderhax.bin` from the archive linked above in your SD root.
   3. Insert your SD card into your 3DS and power on.
   4. Press A. Your 3DS should power off; this means arm9loaderhax is working and something else is broken; your device is **not** bricked.
3. Your 3DS may be bricked. For real time support, contact me or any other channel operator at [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_blue" />Ecrã azul quando a 3DS liga (erro de bootrom)

1. A  tua 3DS está brickada.
2. Vais precisar de um [hardmod](https://gbatemp.net/threads/414498/) ou reparação / subtituição da tua consola.
