# Segurança

O servidor fica dentro de casa e não tem nenhuma porta aberta para a internet. Mesmo assim, configurei o básico como se estivesse exposto.

Os IPs e faixas de rede abaixo são exemplos.

## SSH

Acesso só com chave Ed25519. No `/etc/ssh/sshd_config`:

```
PasswordAuthentication no
PubkeyAuthentication yes
```

Antes de reiniciar o SSH depois de mexer nesse arquivo, vale rodar `sudo sshd -t`. Ele aponta erros de sintaxe e evita ficar sem acesso ao servidor.

## Firewall (UFW)

Tudo que entra é bloqueado por padrão. Libero só a rede de casa e a interface do Tailscale:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.0.0/24      # rede de casa (exemplo)
sudo ufw allow in on tailscale0         # acesso pelo Tailscale
sudo ufw enable
```

## fail2ban

Monitora as tentativas de login no SSH e bloqueia por um tempo o IP que erra várias vezes seguidas.

## Atualizações automáticas

O unattended-upgrades instala as atualizações de segurança do Debian sozinho, sem eu precisar entrar no servidor.

## Segredos

Senhas e tokens dos serviços ficam em arquivos `.env` só no servidor. Eles estão no `.gitignore` e nunca entram neste repositório.