**SE TEN UMA NEW 3DS E DE ALGUMA FORMA ESTÁ NO 2.1 SEM ALGUM BACKUP OU UM BROWSER NÃO FUNCIONAL, NÃO ATUALIZE. SE ATUALIZAR DE UMA NEW 3DS NO 2.1 PARA UMA VERSÃO ACIMA DE 6.X, VAI TER UM _BRICK_. PARA AGORA, TEN DE RESTAURAR O SEU SISTEMA A PARTIR DE UM BACKUP DA NAND DE ALGUMA FORMA.**

Se fez downgrade para a versão 2.1.0 **numa Old 3DS ou New 3DS** mas por algum motivo tem um *browser não funcional**, este guia é para si. 

Se fez downgrade para 2.1.0 **numa Old 3DS ou 2DS** mas por algum motivo não tem **um backup funcional da NAND** (com ou sem um browser funcional), pode atualizar para 9.2.0 através de um cartucho com a atualização 4.X e depois seguir [isto](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

Se fez downgrade para 2.1.0 **numa New 3DS** mas por algum motivo não tem **backups funcionais da NAND** (com ou sem um browser funcional), o Plailect está a trabalhar numa possível solução que envolve EmuNAND + NCSD / truques de Criptografia. 

Se fez downgrade para 2.1.0 numa **2DS** e **deixou o botão de comunicação wireless desligado** (com ou sem um browser funcional), pode atualizar para 9.2.0 se atualizar com um cartucho para qualquer versão acima de 6.X (possívelmente 4.X também, leia o parágrafo da New 3DS abaixo deste) e siga [isto](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

Se fez downgrade para 2.1.0 **numa New 3DS** e **deixou o botão de comunicação wireless desligado** (com ou sem um browser funcional), *talvez* poderá seguir este guia **(NÃO ATUALIZE, APENAS RESTAURE A NAND)**. Durante testes, foi descoberto que uma New 3DS no 2.1.0 com o botão de Comunicação Wireless desligado no menu inicial pode voltar a ligar após atualizar através de um cartucho para 4.X *(apesar de que esta opção não deveria ser possível dado a primeira consola a não ter um botão de Wireless físico ser a 2DS que só vinha com o firmware 6.X no mínimo; Qualquer dispositivo com um botão wireless físico não tem esta opção)*. Isto foi apenas testado numa consola portanto os resultados podem variar.

#### O que é necessário

* Um [cartucho](http://www.3dsdb.com/) que contenha a atualização 4.X
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* Um backup válido da NAND.

#### Instruções

1. Copie `Launcher.dat` do zip do Decrypt9WIP para a raíz do cartão SD
2. Copie o teu backup da NAND para o cartão SD
3. Abra o jogo do cartucho que contém a atualização para **4.X**
4. Aceite a atualização quando pedido
5. Espere que a consola reinicie
6. Abra o browser e vá a `http://www.reboot.ms/3ds/load.html?Launcher.dat`
7. Se o exploit for bem sucedido, irá reinciar para o Decrypt9
8. Abra a opção SysNAND File Options e selecione NAND Restore
9. Restaure o `sysNAND_original.bin`
