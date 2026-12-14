# Laboratório 10 — Firewall de Filtragem de Pacotes (stateless) com iptables

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

> **Nota sobre esta versão:** o relatório original em `.docx` deste laboratório não foi preservado. Este arquivo foi remontado a partir dos prints da prática (horários visíveis nas capturas) e do histórico de execução. O que não aparece em print é dito como tal; nada foi acrescentado além das evidências.

**Aluno:** Lucas de Souza Viegas · **Ambiente:** PNetLab, 2 × Linux Desktop 18.04 (clientes, usuário `eve`) e 1 × Ubuntu 24.04 Server (firewall)

## 1. Objetivo

Usar uma máquina Linux como roteador e firewall de filtragem de pacotes (camadas 3 e 4) entre duas redes, com `iptables`: ativar o encaminhamento IP, observar o tráfego com `tcpdump` e aplicar a política `FORWARD DROP`, na qual cada fluxo permitido precisa de regra explícita de ida e de volta.

## 2. Topologia e endereçamento

Cliente 1 –(e0)– Firewall –(e1)– Cliente 2.

![Figura 1](../assets/lab10/topologia.png)

*Figura 1 — Topologia no PNetLab.*

| Dispositivo | Interface | Endereço IP | Gateway |
|---|---|---|---|
| Linux Cliente 1 | ens3 | 192.168.10.10/24 | 192.168.10.1 |
| Linux Firewall | ens3 (e0) | 192.168.10.1/24 | – |
| Linux Firewall | ens4 (e1) | 192.168.20.1/24 | – |
| Linux Cliente 2 | ens3 | 192.168.20.10/24 | 192.168.20.1 |

Os clientes usam a imagem Linux Desktop 18.04 e não o Tinycore do roteiro, e as interfaces se chamam `ens3`/`ens4`.

## 3. Configuração dos nós

### Cliente 1

```bash
sudo ip addr flush dev ens3
sudo ip addr add 192.168.10.10/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 192.168.10.1
```

![Figura 2](../assets/lab10/cliente1-ip.png)

*Figura 2 — Endereço e rota padrão do Cliente 1.*

### Cliente 2

```bash
sudo ip addr add 192.168.20.10/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 192.168.20.1
```

![Figura 3](../assets/lab10/cliente2-ip.png)

*Figura 3 — Configuração do Cliente 2, com os erros do diário (seção 6).*

### Firewall

```bash
sudo ip addr add 192.168.10.1/24 dev ens3
sudo ip addr add 192.168.20.1/24 dev ens4
sudo ip link set ens3 up
sudo ip link set ens4 up
```

![Figura 4](../assets/lab10/firewall-ip.png)

*Figura 4 — Interfaces do firewall (ens3 = 192.168.10.1/24, ens4 = 192.168.20.1/24).*

## 4. Testes e evidências

### 4.1 Conectividade com o encaminhamento ativo

O Cliente 1 alcança o firewall (ttl=64) e o Cliente 2 (ttl=63, uma passagem por roteador).

![Figura 5](../assets/lab10/ping-fw-cliente1.png)

*Figura 5 — Cliente 1 → firewall (192.168.10.1).*

![Figura 6](../assets/lab10/ping-cliente1-cliente2.png)

*Figura 6 — Cliente 1 → Cliente 2 (192.168.20.10): 4/4, ttl=63.*

![Figura 7](../assets/lab10/ping-cliente2.png)

*Figura 7 — Cliente 2: o primeiro ping (para `192.168.1`, erro de digitação) dá "Destination Net Unreachable"; o ping para 192.168.10.10 responde com ttl=63.*

### 4.2 Observação com tcpdump

`sudo tcpdump -i any -n icmp` no firewall mostra cada echo request entrando por uma interface e saindo pela outra: o firewall está roteando.

![Figura 8](../assets/lab10/tcpdump-forward.png)

*Figura 8 — tcpdump com requests e replies atravessando ens3 e ens4.*

### 4.3 Ping ao próprio firewall com `icmp_echo_ignore_all`

Por volta de 12:00, o ping para o IP do firewall deu 100% de perda enquanto o ping fim a fim para o Cliente 2 seguia funcionando. Em seguida, `net.ipv4.icmp_echo_ignore_all` foi colocado em 0 (o nome do print `sysctl -w net.ipv4.icmp_echo_ignore_all=0` indica isso), e as respostas do firewall passaram a aparecer no tcpdump. *Esta ligação entre causa e efeito é a leitura dos horários e dos nomes das capturas; o comando de ativação do valor 1 não aparece em print.*

![Figura 9](../assets/lab10/teste-icmp-ignore.png)

*Figura 9 — Cliente 1: firewall sem resposta (100% de perda) e Cliente 2 respondendo (ttl=63).*

![Figura 10](../assets/lab10/teste-cliente2-fw-falha.png)

*Figura 10 — Cliente 2 → 192.168.20.1: 100% de perda no mesmo estado.*

![Figura 11](../assets/lab10/tcpdump-ignore0.png)

*Figura 11 — tcpdump depois de `icmp_echo_ignore_all=0`: o firewall passa a responder.*

![Figura 12](../assets/lab10/ping-cliente2-fw-ok.png)

*Figura 12 — Cliente 2 → firewall: 4/4.*

![Figura 13](../assets/lab10/ping-cliente1-fw-ok.png)

*Figura 13 — Cliente 1 → firewall: 4/4.*

### 4.4 Política FORWARD DROP

`sudo iptables -F`, `sudo iptables -Z` e `sudo iptables -P FORWARD DROP` deixam a tabela vazia, com política DROP somente em FORWARD. Depois disso o Cliente 1 ainda alcança o firewall (INPUT e OUTPUT continuam em ACCEPT), mas o ping para o Cliente 2 dá 100% de perda, porque nenhum pacote pode ser encaminhado sem regra explícita.

```bash
sudo iptables -F
sudo iptables -Z
sudo iptables -P FORWARD DROP
sudo iptables -L -n -v
```

![Figura 14](../assets/lab10/iptables-vazio.png)

*Figura 14 — Tabela com FORWARD em DROP e sem regras.*

![Figura 15](../assets/lab10/forward-drop.png)

*Figura 15 — Cliente 1: firewall responde (4/4) e Cliente 2 não (100% de perda).*

![Figura 16](../assets/lab10/ping-continuo.png)

*Figura 16 — Ping contínuo ao firewall (19 pacotes, 0% de perda) durante os testes.*

### 4.5 Regras explícitas de ida e volta

O roteiro exige uma regra para cada sentido (por exemplo, `--dport 80` na ida e `--sport 80` na volta, mais ICMP echo e echo-reply) e a verificação pelos contadores de `iptables -L -n -v`. **Não há capturas desta etapa nos arquivos disponíveis**, então ela não é documentada com evidência aqui. O Lab 11 retoma o mesmo firewall com regras stateful e compara as duas abordagens.

## 5. Conclusões

- O firewall só roteia com `ip_forward=1`; o `ttl=63` entre clientes e o tcpdump comprovam o salto pelo roteador.
- No filtro stateless, a política `FORWARD DROP` bloqueia tudo o que não tiver regra, e o tráfego de retorno exige regra própria, o que motiva o firewall stateful do Lab 11.
- O tráfego destinado ao próprio firewall segue INPUT/OUTPUT, não FORWARD, e por isso continuou funcionando.

## 6. Diário de erros

| Erro | Causa | Correção |
|---|---|---|
| `Error: any valid address is expected rather than "192..168.20.1"` e `Nexthop has invalid gateway` (Cliente 2) | Ponto duplicado no IP do gateway e, depois, rota adicionada sem IP configurado | Parar o NetworkManager (`sudo systemctl stop NetworkManager`), `ip addr flush dev ens3`, reconfigurar IP, link e rota |
| `ping 192.168.1` → "Destination Net Unreachable" | IP digitado incompleto | Repetir com `192.168.10.10` |
| Ping ao firewall sem resposta com a rede OK | `icmp_echo_ignore_all` ativo no firewall | `sudo sysctl -w net.ipv4.icmp_echo_ignore_all=0` |
