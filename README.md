# Home lab

Servidor caseiro que montei num notebook antigo para estudar Linux, redes, Docker e infraestrutura na prática. Ele fica ligado 24 horas por dia e atende a rede da minha casa: resolve o DNS de todos os aparelhos, automatiza a casa e me deixa acessar tudo de fora sem abrir portas no roteador. Ainda quero colocar mais serviços nele, e os planos estão em [Próximos passos](#próximos-passos).

![Debian](https://img.shields.io/badge/Debian_13-A81D33?style=flat-square&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111827)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)

## Hardware

| Item | Detalhe |
|---|---|
| Máquina | Notebook Acer Aspire ES1-572, reaproveitado |
| Processador | Intel Core i3-6100U |
| Memória | 8 GB DDR4 |
| Disco | HD de 1 TB |
| Rede | Cabo, Gigabit |

## Como está organizado

O sistema é o Debian 13 (Trixie) sem interface gráfica. Administro tudo por SSH no meu desktop rodando CachyOS.

Cada serviço roda em Docker, com um `compose.yml` próprio. Separei o disco em três lugares:

| Caminho | O que guarda |
|---|---|
| `/opt/stacks/<servico>/` | Os arquivos do Docker Compose de cada serviço |
| `/srv/appdata/` | Configuração e banco de dados de cada aplicação |
| `/srv/dados` | Arquivos grandes, numa partição separada |

Assim consigo reinstalar o sistema ou recriar um container sem perder dados.

## Serviços

| Serviço | Para que uso |
|---|---|
| **AdGuard Home** | DNS da rede toda, com bloqueio de anúncios e rastreadores, regras por dispositivo e DNS-over-TLS para o servidor de DNS externo |
| **Home Assistant** | Automação da casa: luzes, tomadas e câmeras |
| **n8n** | Automação de tarefas com fluxos visuais |
| **Caddy** | Proxy reverso. Cada serviço tem um endereço `.casa` (por exemplo `ha.casa`), que o AdGuard resolve para o servidor |
| **Beszel** | Monitoramento de CPU, memória, disco, rede e temperatura |
| **Speedtest Tracker** | Histórico da velocidade da internet |
| **PairDrop** | Envio de arquivos entre aparelhos da rede local |
| **Serviço systemd próprio** | Reinicia sozinho se cair e registra os logs no journald |

## Arquitetura

```mermaid
flowchart TB
  casa["Aparelhos da rede de casa"] -- "consultas DNS" --> adguard
  casa -- "endereços .casa" --> caddy
  remoto["Celular ou notebook fora de casa"] -- "Tailscale" --> ts

  subgraph srv["Servidor: Debian 13 + Docker"]
    ts["Tailscale<br/>subnet router e exit node"]
    adguard["AdGuard Home"]
    caddy["Caddy<br/>proxy reverso"]
    caddy --> ha["Home Assistant"]
    caddy --> n8n["n8n"]
    caddy --> beszel["Beszel"]
    caddy --> speed["Speedtest Tracker"]
    caddy --> pair["PairDrop"]
    ts --> caddy
  end

  adguard -- "DNS-over-TLS" --> externo["DNS externo"]
```

## Rede e acesso remoto

A internet de casa fica atrás de CGNAT. Ou seja, o roteador não recebe um IP público próprio, e redirecionar portas não funciona.

Resolvi isso com o **Tailscale**. O servidor funciona como:

- **subnet router:** de fora de casa, acesso o servidor e os outros aparelhos da rede local como se estivesse em casa;
- **exit node:** posso mandar a internet do celular passar pela conexão de casa, por exemplo numa Wi-Fi pública.

Nenhuma porta fica aberta no roteador.

## Segurança

- SSH só com chave Ed25519; o login por senha está desativado
- Firewall (UFW) liberando acesso só da rede local e da interface do Tailscale
- fail2ban bloqueando IPs que erram o login várias vezes
- unattended-upgrades instalando as atualizações de segurança sozinho

Os detalhes estão em [docs/seguranca.md](docs/seguranca.md).

## Próximos passos

Mais para frente quero colocar mais serviços no servidor, estes são alguns que estou estudando:

### Serviços

| Serviço | Para que eu usaria |
|---|---|
| **Backup com Restic** | Copiar `/srv/appdata` para um HD externo e para a nuvem. Hoje só existe um disco, e se ele der defeito eu perco tudo |
| **Immich** | Backup das fotos do celular, com busca e álbuns |
| **Jellyfin** | Assistir na TV e no celular aos filmes e séries guardados em `/srv/dados` |
| **Uptime Kuma** | Me avisar no celular quando algum serviço cair |
| **Prometheus e Grafana** | Guardar o histórico das métricas e montar os meus próprios painéis |

### Roadmap de DevSecOps

Estou estudando DevSecOps e uso o servidor para praticar cada etapa do meu roadmap:

| Módulo | O que vou fazer no servidor |
|---|---|
| **Linux** | Fazer o hardening do servidor, usar o Lynis para auditar o sistema e corrigir o que ele apontar, e escrever scripts em Bash para automatizar tarefas do dia a dia |
| **Docker** | Melhorar a configuração dos containers, para cada um usar só a memória e as permissões de que precisa |
| **Redes** | Entender como o tráfego passa entre a minha casa, o servidor e o Tailscale, e usar HTTPS nos endereços `.casa` |
| **CI/CD** | Usar o GitHub Actions, com o próprio servidor rodando os jobs, para testar e gerar a imagem do projeto sozinho a cada alteração |
| **AWS** | Guardar uma cópia do backup na nuvem, num bucket S3, com acesso restrito e alerta de custo |
| **Terraform** | Criar essa parte da AWS com código, em vez de configurar tudo pelo painel |
| **Kubernetes** | Instalar uma versão leve do Kubernetes e mover alguns serviços do Docker Compose para ele |
| **Argo CD** | Fazer o servidor atualizar os serviços sozinho quando eu mudar a configuração no Git |
| **SRE** | Acompanhar se os serviços estão no ar, receber alertas quando algo cair e anotar o que aconteceu em cada problema |


## Decisões

Por que escolhi cada parte, e o que cada escolha me custou: [docs/decisoes.md](docs/decisoes.md).