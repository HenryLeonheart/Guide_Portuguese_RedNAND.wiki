Se não consegue ligar a 3DS, por favor veja a secção relevante ao seu problema e siga as instruções apresentadas. Se a solução apresentada funcionar, continue a seguir o guia principal.

(Esta secção é um pouco extensa, tente usar o atalho Ctrl+F e procure pelo seu problema.)

**Se mesmo assim não consegue resolver o seu problema e precisa de alguém que o ajude, por favor faça upload de todos os ficheiros .log da raíz do seu cartão SD para [Up1](https://up1.ca/) e peça ajuda com toda a informação detalhada que possuir acerca do seu problema e o que tentou.**

## <a name="ts_browser" />Um exploit baseado no browser não está a funcionar
Os exploits baseados no browser (como o browserhax ou 2xrsa) são muitas vezes instáveis e causam "crashes" frequentementem mas muitas vezes podem ser resolvidos se seguir os seguintes passos.

1. Abra o browser e depois as definições do browser
   1. Faça scroll até ao final e carregue no botão para apagar todos os dados
   2. Tente o exploit de novo

## <a name="ts_safe_a9lh" />O Sistema inicia diretamente para o SafeA9LHInstaller

Copiou o ficheiro `arm9loaderhax.bin` errado para o seu cartão SD (só era suposto copiar a pasta `3ds` e o ficheiro `SafeA9LHInstaller.dat` do zip do SafeA9LHInstaller).

1. Use o ficheiro `arm9loaderhax.bin`correto
   1. Copie o ficheiro `arm9loaderhax.bin` do ficheiro zipado do Luma3DS para a raíz do cartão SD
   2. Reinicie e pressione Select para continuar

## <a name="ts_safe_a9lh_screen" />O SafeA9LHInstaller mostra um ecrã com falhas
Isto acontece ocasionalmente, mas a razão é desconhecida. Os botões continuam a funcionar, mas o ecrã vai ter um aspeto com falhas.

1. Siga as instruções normalmente
   1. Pressione select e o arm9loaderhax vai ser instalado
   2. A consola irá reiniciar

## <a name="ts_bs_rednand" />Ecrã preto quando inicia a RedNAND

1. Tente fazer reset à configuração do Luma e corrija as opções.
   1. Apague o `/luma/config.bin` do seu cartão SD
   2. Coloque as suas opções e veja se inicia
2. Restaure um backup da sua RedNAND. *(Deve ter um destes)*

## <a name="ts_otphelper_verify_fail" />O OTPHelper falha a verificação da minha NAND

Repita os passos para voltar a ter o erro que teve.

####"FIRM0 hash mismatch!"

1. **PARE; NÃO TOQUE EM NADA; UMA REINICIALIZAÇÃO NESTE MOMENTO PODERÁ BRICKAR A SUA CONSOLA SE UM FIRM INCORRETO FOR INSTALADO NA SYSNAND**
3. Descarregue o [firm.bin] do firmware 2.1.0 (https://mega.nz/#!R0NHBBhZ!R8EjGr9aL5iL_OFoGmDpXxtoIk4bLlFxE68ioo4zLEQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVm55N1dhNmsyZjQ/view?usp=sharing))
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

A resolução deste problem era confusa e bloqueava a consola de alguns utilizadores, por isso foi removida.

Deve restaurar a SysNAND a partir do backup `sysNAND_original.bin`, restaure a RedNAND a partir do backup `emuNAND_original.bin` e recomece a partir da Parte 4 - Secção II - Passo 9.

####"Validation Stage 1: SUCCESS" and "Validation Stage 2: FAILED"

Isto acontece devido a uma NAND fragmentada (causada por várias coisas como a injeção do FBI feita pelo RxTools ou algum software da Gateway). O OTPHelper não pode verificar os ficheiros de uma NAND fragmentada, mas se teve um  "Validation Stage 1: SUCCESS", então "Validation Stage 2: FAILED" raramente irá ser outra coisa que não um falso positivo.

Pode flashar a SysNAND por sua conta e risco, ou tentar desfragmentar a NAND usando o Decrypt9 para extrair a partição CTRNAND, depois monte-a no PC usando algo como o [OSFMount](http://www.osforensics.com/tools/mount-disk-images.html) e desfragmente a CTRNAND montada usando algo como o [Defraggler](https://www.piriform.com/defraggler/download/standard).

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
   **Isto VAI bloquear uma New 3DS que teve um downgrade para 2.1.0**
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

2. Tente fazer reset à configuração do Luma e corrija as opções.
   1. Apague o `/luma/config.bin` do seu cartão SD
   2. Coloque as suas opções e veja se inicia

3. Teste abrir o Decrypt9
   1. Carregue no Start quando ligar a consola

4. Tente [este](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing))payload de teste.
   1. Renomeie `/arm9loaderhax.bin`, se existir para outra coisa.
   2. Coloque o `arm9loaderhax.bin` do arquivo acima na raíz do cartão SD.
   3. Insira o cartão SD na 3DS e ligue-a.
   4. Pressione A. A sua 3DS deve desligar; Isto significa que o Arm9LoaderHax está a funcionar e outra coisa é que não está funcional; A sua consola **não** está bloqueada.

3. A sua 3DS poderá estar bloqueada. Para suporte em tempo real, contacte o Plailect ou outro operador do canal  [#3dshacks no Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

## <a name="ts_sys_blue" />Ecrã azul quando a 3DS liga (erro de bootrom)

1. A sua 3DS está bloqueada.
2. Vai precisar de um [hardmod](https://gbatemp.net/threads/414498/) ou reparação / substituição da sua consola.
