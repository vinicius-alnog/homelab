# Decisões

## Reaproveitar um notebook antigo

**O que fiz:** usei um notebook que estava parado em vez de comprar um mini PC ou pagar um servidor na nuvem.

**O que ganhei:** custo zero de hardware e um consumo de energia baixo para uma máquina ligada o tempo todo.

**O que custou:** 8 GB de memória limitam quantos serviços posso rodar juntos, o HD é mais lento que um SSD e só existe um disco, então não tenho redundância.

## Debian sem interface gráfica

**O que fiz:** instalei o Debian 13 só com o terminal.

**O que ganhei:** sobra mais memória e processador para os serviços, e eu pratico a administração por linha de comando, que é como se trabalha com servidores.

**O que custou:** toda configuração é feita pelo terminal, por SSH.

## Um Docker Compose por serviço

**O que fiz:** cada serviço tem a própria pasta em `/opt/stacks/` com o seu `compose.yml`.

**O que ganhei:** consigo atualizar, parar ou recriar um serviço sem mexer nos outros, e a configuração fica em arquivos que posso versionar.

**O que custou:** mais uma camada para entender quando algo dá errado (rede e volumes do Docker).

## Separar configuração, dados e arquivos grandes

**O que fiz:** compose files em `/opt/stacks`, dados das aplicações em `/srv/appdata` e arquivos grandes numa partição separada, `/srv/dados`.

**O que ganhei:** posso reinstalar o sistema ou apagar um container sem perder dados, e sei exatamente o que precisa entrar num backup.

## Tailscale para contornar o CGNAT

**O que fiz:** como a internet de casa fica atrás de CGNAT, não dava para abrir portas no roteador. Usei o Tailscale como subnet router e exit node.

**O que ganhei:** acesso ao servidor e à rede de casa de qualquer lugar, sem nenhuma porta aberta para a internet.

**O que custou:** dependo do serviço de coordenação do Tailscale para os aparelhos se encontrarem.

## Caddy com endereços .casa

**O que fiz:** coloquei o Caddy como proxy reverso e criei no AdGuard regras de DNS rewrite que apontam os endereços `.casa` para o servidor.

**O que ganhei:** em vez de decorar IP e porta de cada serviço, acesso pelo nome, como `ha.casa`.

**O que custou:** esses nomes só funcionam dentro da rede de casa ou pelo Tailscale.

## DNS-over-TLS no AdGuard

**O que fiz:** o AdGuard consulta o DNS externo por uma conexão criptografada.

**O que ganhei:** o provedor de internet não consegue ver quais sites os aparelhos da casa consultam pelo DNS.