A instalação atual do arm9loaderhax consiste na instalação de payloads dentro da partição do firmware no chip da NAND, que é soldado na própria placa-mãe. Estes payloads são atualizados raramente e serve somente para iniciar o `arm9loaderhax.bin` do cartão SD, que neste caso é o Luma3DS.

Até agora, o arm9loaderhax só foi atualizado uma vez.

A versão antiga do arm9loaderhax (às vezes apelidada "v1" porque foi instalada com o SafeA9LHInstaller v1) era a versão mais recente da [implementação inicial do Delebile](https://github.com/delebile/arm9loaderhax).

A nova versão do arm9loaderhax (às vezes apelidada "v2" porque é instalada usando o SafeA9LHInstaller v2 ou FIRM81 devido ao uso dos ficheiros do firmware 8.1 para haver mais espaço para payloads maiores) é a versão mais recente da versão do arm9loaderhax da [AuroraWright](https://github.com/AuroraWright/arm9loaderhax) vinda da [implementação inicial do Delebile](https://github.com/delebile/arm9loaderhax).

As vantagens de atualizar neste momento são diminutas e só asseguram compatibilidade com futuros ficheiros `arm9loaderhax.bin`, portanto é completamente opcional.

Os utilizadores do CtrBootManager9 têm de usar [esta](https://github.com/OperationNT414C/CtrBootManager/releases/) versão do CtrBootManager que é compatível com a nova versão.

Os payloads com screen-init do arm9loaderhax ligam o ecrã antes de passar o controlo para o arm9loaderhax.bin (o que faz com que funcione com todos os ficheiros arm9loaderhax.bin), enquanto que os payloads que não têm screen-init (o que permite o arm9loaderhax.bin controlar a luminosidade durante o arranque e faz com que a consola inicie como uma consola sem modificações). Pode escolher qualquer um dos dois (o guia costumava ter só payloads com screen-init).

#### O que é necessário

* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([mirror](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* Versão mais recente do [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)

#### Instruções

1. Copie o `arm9loaderhax.bin` do ficheiro zip do SafeA9LHInstaller para a pasta `/luma/payloads` que está na raíz do seu cartão SD
2. Renomeie o `arm9loaderhax.bin` na pasta `/luma/payloads` para `down_safea9lhinstaller.bin`
3. Copie a pasta `a9lh` do ficheiro zip `data_input_v2.zip` para a raíz do seu cartão SD
4. Copie os ficheiros `payload_stage1.bin` e `payload_stage2.bin` do ficheiro zip do arm9loaderhax zip para a pasta `a9lh` no seu cartão SD
5. Reinsira o cartão SD na sua 3DS
6. Inicie a consola enquanto pressiona o botão para baixo do D-Pad
7. Pressione Select para atualizar o arm9loaderhax
8. Desligue a consola e coloque o cartão SD no seu computador
9. Apague a pasta `a9lh` da raíz do seu cartão SD
10. Apague o ficheiro `down_safea9lhinstaller.bin` da pasta `/luma/payloads`
11. Reinsira o cartão SD na sua 3DS e inicie a consola
