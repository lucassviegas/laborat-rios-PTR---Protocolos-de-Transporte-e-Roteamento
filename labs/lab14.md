# Laboratório 14 — Detecção de Intrusão com Suricata (IDS)

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR — lab14](https://github.com/peotta/PTR/blob/main/labs/lab14.md)
> [⬅ Voltar ao README](../README.md)

---

**Aluno:** Lucas de Souza Viegas · **Status:** ⚠️ Parcial — IDS instalado e em execução, **sem alertas de detecção coletados** (ver seção 6)

## 1. Objetivo

Instalar o Suricata 7.0.3 em modo IDS no firewall Ubuntu, carregar as regras Emerging Threats Open e gerar tráfego a partir de um cliente para verificar a geração de alertas.

## 2. Topologia e endereçamento

Cliente 1 –(e0)– Firewall –(e1)– Cliente 2. O firewall tem uma terceira interface (e2) ligada a uma nuvem ("Net") usada **somente** para instalar pacotes; ela recebe IP por DHCP e o NAT é feito com `iptables -t nat -A POSTROUTING -o ens5 -j MASQUERADE`.

![Topologia](../assets/lab14/topologia.png)

*Figura 1 — Topologia no PNetLab.*

| Dispositivo | Interface | Endereço IP |
|---|---|---|
| Cliente 1 (Ubuntu Server 24.04) | ens3 | 192.168.10.10/24, gateway 192.168.10.1 |
| Firewall | ens3 | 192.168.10.1/24 |
| Firewall | ens4 | 192.168.20.1/24 |
| Firewall | ens5 (nuvem) | DHCP, 172.16.40.x/23 |
| Cliente 2 | ens3 | 192.168.20.10/24, gateway 192.168.20.1 |

Os IPs configurados com `ip addr add` não são persistentes e são perdidos a cada reinício de rede.

## 3. Configuração dos nós

![Cliente 1](../assets/lab14/cliente_1.png)

*Figura 2 — Cliente 1.*

![Cliente 2](../assets/lab14/cliente_2.png)

*Figura 3 — Cliente 2.*

![Firewall](../assets/lab14/firewal.png)

*Figura 4 — Firewall (ens3, ens4 e `ip_forward`).*

Interface para a nuvem (arquivo do systemd-networkd, que funcionou onde o netplan digitado no console falhou):

```bash
printf '[Match]\nName=ens5\n[Network]\nDHCP=ipv4\n' | sudo tee /etc/systemd/network/10-ens5.network
sudo ip link set ens5 up
sudo systemctl restart systemd-networkd
sudo sysctl -w net.ipv4.ip_forward=1
```

## 4. Instalação do Suricata e das regras

```bash
sudo apt update && sudo apt install -y suricata
sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml
```

`suricata-update` baixou o Emerging Threats Open (5.680.137 bytes): 69.583 regras carregadas, 14 desabilitadas, 136 habilitadas por dependência de flowbits e 53.607 habilitadas, gravadas em `/var/lib/suricata/rules/suricata.rules`. O teste de configuração terminou com "Configuration provided was successfully loaded".

![suricata-update](../assets/lab14/suricata_update.png)

*Figura 5 — `suricata-update` concluído.*

Início do motor, em modo IDS na `ens3`:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -i ens3 -k none -D
```

O log mostrou 53.612 assinaturas processadas, "ens3: creating 2 threads" e o motor iniciado em 2026-12-07 16:08:01 UTC. A opção `-i ens3` sobrepõe a interface `eth0` que permaneceu no `suricata.yaml` (erro de digitação em um `sed`).

![Suricata iniciado](../assets/lab14/suricata_start.png)

*Figura 6 — Motor Suricata em execução.*

## 5. Validação e testes

Antes de o Suricata iniciar, a rede funcionava: Cliente 1 → 192.168.10.1 (ttl 64) e → 192.168.20.10 (ttl 63), `curl` com a página padrão do Nginx, `ip_forward = 1` no firewall.

![Cliente 1](../assets/lab14/val_cli1.png)

*Figura 7 — Validação a partir do Cliente 1.*

![Cliente 2](../assets/lab14/val_cli2.png)

*Figura 8 — Validação a partir do Cliente 2.*

![Firewall](../assets/lab14/val_fw.png)

*Figura 9 — Validação no firewall.*

Depois de o motor iniciar, os testes do Cliente 1 falharam: `Destination Host Unreachable` vindo de 192.168.10.10, `curl: (7) Failed to connect`, `nc: No route to host`, `nmap -sV` com "Host seems down" e `nmap -sS` exigindo root.

![Tráfego](../assets/lab14/trafego.png)

*Figura 10 — Tentativas de tráfego a partir do Cliente 1.*

![nmap](../assets/lab14/nmap.png)

*Figura 11 — `nmap` sem alvo alcançável.*

![Log](../assets/lab14/log.png)

*Figura 12 — Estatísticas do Suricata (`stats.log`/`eve.json`).*

As estatísticas mostram 53.607 regras carregadas, 0 regras com falha e 17 fluxos (12 UDP/DHCP e 5 ICMPv6; **0 TCP e 0 ICMPv4**). O `grep '"alert"'` só casou o contador `"alert":0`.

## 6. Limitações e resultados

- **Nenhum alerta real foi obtido.** O IDS foi instalado, validado (`-T`) e executado, mas a conectividade do Cliente 1 caiu depois do início do motor e o tráfego de teste não chegou à interface monitorada (ICMPv4 e TCP zerados).
- **A causa da perda de conectividade não foi confirmada.** Hipótese: a reconfiguração do systemd-networkd removeu o 192.168.10.1 da `ens3` do firewall (IPs adicionados com `ip addr add` somem). Não foram coletados `ip -br a`, `ip neigh` e `networkctl` para confirmar.
- Próxima tentativa sugerida: reaplicar os IPs, conferir `ip -br a` no firewall e repetir `ping`, `curl`, `nmap`, lendo `fast.log`/`eve.json`, mais uma regra local de ICMP (sid 1000001) para garantir um alerta.

## 7. Diário de erros

| Erro | Causa | Correção |
|---|---|---|
| `suricata-update` com *Segmentation fault*; `dpkg` com status 139 em postinst/prerm | Python 3.12 quebrado na VM (o `dmesg` mostrou segfault em `python3.12` e em apport/unattended-upgrades) | Neutralização dos scripts de manutenção (`exit 0`) e, por fim, *Wipe* do nó do firewall; depois disso o `suricata-update` funcionou |
| `apt` sem resolver nomes ("Falha temporária a resolver") | Interface `ens5` (nuvem) em DOWN | `ip link set ens5 up` mais arquivo do systemd-networkd com `DHCP=ipv4` (ens5 recebeu 172.16.40.246/23) |
| YAML do netplan e heredocs corrompidos no console | O console do PNetLab altera a colagem de várias linhas | Comandos de uma linha com `printf`/`echo` e arquivo `.network` |
| Cliente 2 com IP 192.168.20.1 | Digitação | Corrigido para 192.168.20.10 |
| `sed` com erro de digitação deixou `eth0` no YAML | Digitação | Uso de `-i ens3` na linha de comando |
| IPs somem após `systemctl restart systemd-networkd` | `ip addr add` não é persistente | Reaplicar os IPs após o restart |

![Segfault](../assets/lab14/err_segfault.png)

*Figura 13 — Segfault do `suricata-update`.*

![dmesg](../assets/lab14/err_dmesg.png)

*Figura 14 — `dmesg` com o segfault do Python.*

![ens5](../assets/lab14/err_ens5.png)

*Figura 15 — `ens5` DOWN e correção.*
