**SE TENS UMA NEW 3DS E DE ALGUMA FORMA ESTÁS NO 2.1 SEM ALGUM BACKUP OU UM BROWSER NÃO FUNCIONAL, NÃO ATUALIZES. SE ATUALIZARES DE UMA NEW 3DS NO 2.1 PARA UMA VERSÃO ACIMA DE 6.X, TU VAIS TER UM PISA PAPÉIS. PARA AGORA, TENS DE RESTAURAR O TEU SISTEMA A PARTIR DE UM BACKUP DA NAND DE ALGUMA FORMA.**

Se fizeste downgrade para a versão 2.1.0 **numa Old 3DS ou New 3DS** mas por algum motivo tens um *browser não funcional**, este guia é para ti. 

Se fizeste downgrade para 2.1.0 **numa Old 3DS ou 2DS** mas por algum motivo não tens **um backup funcional da NAND** (com ou sem um browser funcional), podes atualizar para 9.2.0 ao atualizar através de um cartucho com a atualização 4.X e depois seguir [isto](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

Se fizeste downgrade para 2.1.0 **numa New 3DS** mas por algum motivo não tens um **backups funcionais da NAND** (com ou sem um browser funcional), eu estou a trabalhar numa possível solução que envolve EmuNAND + NCSD / truques de Criptografia. 

Se fizeste downgrade para 2.1.0 numa **2DS** e **deixaste o botão de comunicação wireless desligado** (com ou sem um browser funcional), podes atualizar para 9.2.0 se atualizares com um cartucho para qualquer versão acima de 6.X (possívelmente 4.X também, lê o parágrafo da New 3DS abaixo deste) e seguires [isto](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

Se fizeste downgrade para 2.1.0 **numa New 3DS** e **deixaste o botão de comunicação wireless desligado** (com ou sem um browser funcional), *talvez* poderás seguir este guia **(NÃO ATUALIZES, APENAS RESTAURA A NAND)**. Durante testes, descobrimos que uma New 3DS no 2.1.0 com o botão de Comunicação Wireless desligado no menu inicial pode voltar a ligar após atualizar através de um cartucho para 4.X *(apesar de que esta opção não devia ser possível dado que a primeira consola a não ter um botão de Wireless físico ser a 2DS que só vinha com o firmware 6.X no mínimo; Qualquer dispositivo com um botão wireless físico não tem esta opção)*. Isto foi apenas testado numa consola portanto os resultados podem variar.

#### O que precisas

* Um [cartucho](http://www.3dsdb.com/) que contenha a atualização 4.X
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* Um backup válido da NAND.

#### Instruções

1. Copiar `Launcher.dat` do zip do Decrypt9WIP para a raíz do teu cartão SD
2. Copiar o teu backup da NAND para o teu cartão SD
3. Abrir o jogo do cartucho que contém a atualização para **4.X**
4. Aceitar a atualização quando pedido
5. Esperar que a consola reinicie
6. Abrir o browser e ir a `http://www.reboot.ms/3ds/load.html?Launcher.dat`
7. Se o exploit foi bem sucedido, vais reinciar para o Decrypt9
8. Abre a opção SysNAND File Options e seleciona NAND Restore
9. Restaura o `sysNAND_original.bin`
