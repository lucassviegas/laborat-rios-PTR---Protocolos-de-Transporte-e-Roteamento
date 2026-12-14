# Laboratório 07 — Configuração dos Provedores (BGP Externo)

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

**Aluno:** Lucas de Souza Viegas

## 1. Objetivo

O objetivo é configurar os provedores ISP1 (AS 100), ISP2 (AS 200) e ISP3 (AS 300) para que o BGP externo funcione de ponta a ponta com o R1 (AS 1000), na topologia montada no Lab 06. Ao final, as quatro sessões eBGP (R1–ISP1, R1–ISP2, ISP1–ISP3 e ISP2–ISP3) ficam em `Established`, o R1 aprende os prefixos 181.0.0.0/8 a 185.0.0.0/8 e os provedores aprendem o prefixo da empresa, 200.18.245.64/27.

## 2. Topologia e endereçamento

A topologia é a do Lab 06: quatro roteadores Cisco c7200 e um switch no PNetLab, todos ligados no momento do print.

![Figura](../assets/lab07/topologia.png)

*Figura 1 — Topologia no PNetLab com R1, ISP1, ISP2, ISP3 e SW1 ligados*

| Enlace | Rede | Lado A | Lado B |
| --- | --- | --- | --- |
| LAN | 192.168.0.0/24 | R1 e1/0 (.1) | SW1 e1/0 |
| R1–ISP1 (enlace 1) | 10.1.0.0/30 | R1 e1/1 (.1) | ISP1 e1/0 (.2) |
| R1–ISP1 (enlace 2) | 10.1.0.4/30 | R1 e1/2 (.5) | ISP1 e1/1 (.6) |
| R1–ISP2 | 10.2.0.0/30 | R1 e1/3 (.1) | ISP2 e1/0 (.2) |
| ISP1–ISP3 | 191.1.0.0/30 | ISP1 e1/2 (.1) | ISP3 e1/1 (.2) |
| ISP2–ISP3 | 191.2.0.0/30 | ISP2 e1/1 (.1) | ISP3 e1/0 (.2) |

Sistemas autônomos: R1 = AS 1000, ISP1 = AS 100, ISP2 = AS 200, ISP3 = AS 300. A senha de todas as sessões é `SENHA`. As loopbacks são: R1 `Loopback1` 11.11.11.11/32 (origem da sessão com o ISP1) e `Loopback2` 200.18.245.65/32 (origem dos testes de ping); ISP1 `Loopback1` 10.10.10.10/32; ISP3 `Loopback181` a `Loopback185` (181.0.0.1 a 185.0.0.1, máscara /8). O roteiro usa portas `g0/x`; no c7200 do PNetLab elas aparecem como `e1/x`.

## 3. Configuração dos provedores

Os provedores seguem a ordem do roteiro: ISP3, ISP1 e ISP2. Em relação ao Lab 06, o Lab 07 acrescentou no ISP1 o anúncio da própria loopback (`network 10.10.10.10 mask 255.255.255.255`) e, no R1, uma `Loopback2` para os testes de ping. O restante do R1 (BGP com 10.10.10.10 e 10.2.0.2, rotas estáticas para 10.10.10.10 e a rota `Null0` para 200.18.245.64/27) permanece como no Lab 06.

### ISP3 (AS 300)

```
no ip domain lookup
interface Ethernet1/0
 ip address 191.2.0.2 255.255.255.252
 no shutdown
interface Ethernet1/1
 ip address 191.1.0.2 255.255.255.252
 no shutdown
interface Loopback181
 ip address 181.0.0.1 255.0.0.0
! Loopback182 a Loopback185: 182.0.0.1 a 185.0.0.1, máscara 255.0.0.0
!
router bgp 300
 bgp log-neighbor-changes
 neighbor 191.1.0.1 remote-as 100
 neighbor 191.1.0.1 password SENHA
 neighbor 191.2.0.1 remote-as 200
 neighbor 191.2.0.1 password SENHA
 network 181.0.0.0 mask 255.0.0.0
 network 182.0.0.0 mask 255.0.0.0
 network 183.0.0.0 mask 255.0.0.0
 network 184.0.0.0 mask 255.0.0.0
 network 185.0.0.0 mask 255.0.0.0
```

### ISP1 (AS 100)

```
interface Loopback1
 ip address 10.10.10.10 255.255.255.255
interface Ethernet1/0
 ip address 10.1.0.2 255.255.255.252
 no shutdown
interface Ethernet1/1
 ip address 10.1.0.6 255.255.255.252
 no shutdown
interface Ethernet1/2
 ip address 191.1.0.1 255.255.255.252
 no shutdown
!
ip route 11.11.11.11 255.255.255.255 10.1.0.1
ip route 11.11.11.11 255.255.255.255 10.1.0.5
!
router bgp 100
 bgp log-neighbor-changes
 neighbor 11.11.11.11 remote-as 1000
 neighbor 11.11.11.11 password SENHA
 neighbor 11.11.11.11 ebgp-multihop 2
 neighbor 11.11.11.11 update-source Loopback1
 neighbor 191.1.0.2 remote-as 300
 neighbor 191.1.0.2 password SENHA
 network 10.10.10.10 mask 255.255.255.255
```

![Figura](../assets/lab07/isp1-network.png)

*Figura 2 — ISP1: comando network 10.10.10.10 aplicado em router bgp 100 e configuração salva*

### ISP2 (AS 200)

```
interface Ethernet1/0
 ip address 10.2.0.2 255.255.255.252
 no shutdown
interface Ethernet1/1
 ip address 191.2.0.1 255.255.255.252
 no shutdown
!
router bgp 200
 bgp log-neighbor-changes
 neighbor 10.2.0.1 remote-as 1000
 neighbor 10.2.0.1 password SENHA
 neighbor 191.2.0.2 remote-as 300
 neighbor 191.2.0.2 password SENHA
```

### R1 (AS 1000): acréscimo do Lab 07

Os provedores não anunciam os enlaces de interconexão: o ISP3 só tem rota para 10.10.10.10/32 dentro de 10.0.0.0/8 (ver `show ip route` do ISP3 abaixo). Por isso o R1 ganhou uma loopback dentro do bloco público, que o ISP3 sabe alcançar, para servir de origem nos testes.

```
interface Loopback2
 ip address 200.18.245.65 255.255.255.255
 no shutdown
```

![Figura](../assets/lab07/r1-loopback2.png)

*Figura 3 — R1: criação da Loopback2 com 200.18.245.65/32 e configuração salva*

## 4. Análise do fluxo de anúncios

Três prefixos circulam no cenário: o bloco da empresa (originado no R1), os cinco /8 do ISP3 e a loopback do ISP1. A tabela mostra, para cada um, como cada roteador o enxerga nos prints.

| Prefixo | Origem | ISP1 | ISP2 | ISP3 | R1 |
| --- | --- | --- | --- | --- | --- |
| 200.18.245.64/27 | R1 (AS 1000) | via 11.11.11.11 | via 10.2.0.1 | 2 caminhos: `200 1000` (melhor, 191.2.0.1) e `100 1000` (191.1.0.1) | origem local (weight 32768) |
| 181.0.0.0/8 a 185.0.0.0/8 | ISP3 (AS 300) | via 191.1.0.2 | via 191.2.0.2 | origem local (weight 32768) | 2 caminhos: `200 300` (melhor, 10.2.0.2) e `100 300` (10.10.10.10) |
| 10.10.10.10/32 | ISP1 (AS 100) | conectada (Loopback1) | via 191.2.0.2 | via 191.1.0.1 (`100`) | rota estática vence; os caminhos BGP ficam em RIB-failure (`r`) |

O que a análise mostra:

- **Os dois provedores aprendem o bloco da empresa diretamente do R1,** e o ISP3 aprende o mesmo prefixo pelos dois lados. Os dois caminhos têm AS\_PATH de mesmo tamanho; a escolha do caminho via ISP2 é compatível com o desempate pelo caminho eBGP mais antigo (no R1, a sessão com o ISP2 está no ar há 00:20:16 e a do ISP1 há 00:13:49). Não há `local-preference` nem `route-map` configurados.
- **Ida e volta passam pelo AS 200.** O R1 prefere o ISP2 para 181 a 185 e o ISP3 prefere o ISP2 para o bloco da empresa, o que bate com o `traceroute` (10.2.0.2 e depois 191.2.0.2). O caminho via ISP1 fica como reserva nas duas tabelas.
- **A rota estática para 10.10.10.10/32 vence a BGP.** No R1, os caminhos BGP para esse prefixo aparecem com `r` (RIB-failure) porque a estática tem distância administrativa 1 e a BGP, 20. Isso é o desejado: o vizinho 10.10.10.10 continua alcançado pelos enlaces físicos, e não por uma rota aprendida pela própria sessão.
- **O R1 reanuncia rotas dos provedores.** Ele origina um único prefixo, mas o ISP1 recebe 6 prefixos dele e o ISP2 recebe 2 (`State/PfxRcd` nos prints). Como o roteiro não pede filtros, o R1 está reanunciando rotas aprendidas de um provedor ao outro. Em um cenário real, uma saída filtrada (`prefix-list` e `route-map`) anunciaria só 200.18.245.64/27, para a empresa não virar trânsito entre os provedores.

## 5. Evidências de verificação

As quatro sessões eBGP estão em `Established` e os prefixos esperados aparecem em todas as tabelas. O resumo abaixo vem dos `show ip bgp summary` de cada roteador; os prints seguem por roteador.

| Roteador | Vizinho | AS | Tempo ativo | Prefixos recebidos |
| --- | --- | --- | --- | --- |
| R1 | 10.2.0.2 (ISP2) | 200 | 00:20:16 | 6 |
| R1 | 10.10.10.10 (ISP1, loopback) | 100 | 00:13:49 | 6 |
| ISP1 | 11.11.11.11 (R1, loopback) | 1000 | 00:11:48 | 6 |
| ISP1 | 191.1.0.2 (ISP3) | 300 | 00:23:44 | 6 |
| ISP2 | 10.2.0.1 (R1) | 1000 | 00:18:41 | 2 |
| ISP2 | 191.2.0.2 (ISP3) | 300 | 00:24:06 | 6 |
| ISP3 | 191.1.0.1 (ISP1) | 100 | 00:24:22 | 2 |
| ISP3 | 191.2.0.1 (ISP2) | 200 | 00:24:18 | 1 |

### R1

![Figura](../assets/lab07/r1-bgp-summary-tabela.png)

*Figura 4 — R1: show ip bgp summary e show ip bgp*

Duas sessões `Established`; as rotas 181 a 185 chegam por dois caminhos (o melhor, via 10.2.0.2) e o bloco 200.18.245.64/27 aparece com origem local.

![Figura](../assets/lab07/r1-show-ip-route.png)

*Figura 5 — R1: show ip route*

Rota estática para 10.10.10.10/32 por 10.1.0.2 e 10.1.0.6 (uma por enlace), rota `Null0` para 200.18.245.64/27 e rotas BGP 181 a 185 via 10.2.0.2.

![Figura](../assets/lab07/r1-neighbor-loopback.png)

*Figura 6 — R1: show ip bgp neighbors 10.10.10.10, filtrado*

Sessão `Established` com origem na loopback (`Local host: 11.11.11.11`) e vizinho a até 2 saltos (`ebgp-multihop 2`).

### ISP1

![Figura](../assets/lab07/isp1-bgp-summary.png)

*Figura 7 — ISP1: show ip bgp summary*

Sessões com 11.11.11.11 (AS 1000) e 191.1.0.2 (AS 300) em `Established`.

![Figura](../assets/lab07/isp1-show-ip-route.png)

*Figura 8 — ISP1: show ip route*

Estáticas para 11.11.11.11/32 por 10.1.0.1 e 10.1.0.5, loopback 10.10.10.10/32 conectada, 181 a 185 via 191.1.0.2 e o bloco da empresa via 11.11.11.11.

### ISP2

![Figura](../assets/lab07/isp2-bgp-summary.png)

*Figura 9 — ISP2: show ip bgp summary*

Sessões com o R1 (10.2.0.1) e o ISP3 (191.2.0.2) em `Established`.

![Figura](../assets/lab07/isp2-show-ip-route.png)

*Figura 10 — ISP2: show ip route*

Bloco da empresa via 10.2.0.1; 181 a 185 e 10.10.10.10/32 via 191.2.0.2.

### ISP3

![Figura](../assets/lab07/isp3-bgp-summary.png)

*Figura 11 — ISP3: show ip bgp summary*

Sessões com o ISP1 (191.1.0.1) e o ISP2 (191.2.0.1) em `Established`, com 2 e 1 prefixos recebidos.

![Figura](../assets/lab07/isp3-bgp-tabela.png)

*Figura 12 — ISP3: show ip bgp e show ip bgp 200.18.245.64*

Tabela BGP com o bloco da empresa por dois caminhos (`100 1000` e `200 1000`, o melhor via 191.2.0.1). Este é o print do entregável sobre o aprendizado de 200.18.245.64/27.

![Figura](../assets/lab07/isp3-show-ip-route.png)

*Figura 13 — ISP3: show ip route*

181 a 185 como redes conectadas (Loopback181 a Loopback185), 10.10.10.10/32 via 191.1.0.1 e o bloco da empresa via 191.2.0.1.

## 6. Teste de conectividade

O ping do R1 para os prefixos do ISP3, com origem na `Loopback2` (200.18.245.65), teve 100% de sucesso, e o `traceroute` mostra o caminho pelo ISP2.

![Figura](../assets/lab07/r1-ping-traceroute.png)

*Figura 14 — R1: ping para 181.0.0.1 e 185.0.0.1 e traceroute para 181.0.0.1, todos com origem na Loopback2*

| Teste | Resultado |
| --- | --- |
| `ping 181.0.0.1 source Loopback2` | 5/5 (100%), 20/22/32 ms (mínimo/médio/máximo) |
| `ping 185.0.0.1 source Loopback2` | 5/5 (100%), 12/18/20 ms |
| `traceroute 181.0.0.1 source Loopback2` | salto 1: 10.2.0.2 (ISP2); salto 2: 191.2.0.2 (ISP3); uma das três sondas do salto 2 expirou |

O caminho do `traceroute` coincide com o melhor caminho da tabela BGP do R1 (via 10.2.0.2, AS\_PATH `200 300`). A volta funciona porque o ISP3 conhece 200.18.245.64/27 (via 191.2.0.1), que contém a origem 200.18.245.65.

## 7. Questões para análise

### 1. Por que os provedores não anunciam suas redes internas de enlace e gerência para clientes ou para a Internet?

Por três motivos. Segurança: sem rota para as interfaces de infraestrutura, ninguém fora do AS alcança ou ataca diretamente os roteadores do provedor pelos IPs dos enlaces. Escalabilidade: cada /30 de enlace anunciado incharia a tabela global com prefixos específicos que não se agregam. Estabilidade e endereçamento: os enlaces usam endereços privados (10.0.0.0/8), que não são roteáveis na Internet, e mudanças internas não devem gerar atualizações BGP para outros sistemas autônomos.

No laboratório, o `show ip route` do ISP3 mostra que dentro de 10.0.0.0/8 só existe 10.10.10.10/32, a loopback do ISP1 que o roteiro manda anunciar; os enlaces 10.1.0.0/30, 10.1.0.4/30 e 10.2.0.0/30 não aparecem. Por isso o teste de ping usa como origem a `Loopback2`, dentro do bloco público que o ISP3 sabe alcançar.

### 2. Qual a importância técnica e econômica do peering direto entre ISP1–ISP3 e ISP2–ISP3 para latência e tráfego?

Tecnicamente, o peering direto dá caminhos curtos: o AS\_PATH até o bloco da empresa tem apenas dois ASes (`200 1000` e `100 1000`), e o `traceroute` do R1 até 181.0.0.1 tem 2 saltos, com tempos de 20 a 60 ms por sonda. Ele também traz redundância: o ISP3 tem dois caminhos para o bloco da empresa e o R1 tem dois caminhos para os /8 do ISP3, então a perda de um provedor não isola ninguém.

Economicamente, em geral o tráfego trocado diretamente entre dois provedores não precisa passar por um terceiro que cobra trânsito, o que reduz custo por Mbps e a dependência de um único upstream. A interconexão direta tende a ter custo fixo e previsível (porta e cabo), em vez de custo variável por volume.

### 3. Qual a diferença operacional entre a sessão com o ISP1 (via loopback e múltiplos enlaces) e a sessão com o ISP2 (enlace único)?

| Aspecto | ISP1 | ISP2 |
| --- | --- | --- |
| Endereço do vizinho | Loopback 10.10.10.10 | Interface 10.2.0.2 |
| Origem da sessão no R1 | `update-source Loopback1` (11.11.11.11) | IP da interface (10.2.0.1) |
| Configuração extra | `ebgp-multihop 2` e 2 rotas estáticas (10.1.0.2 e 10.1.0.6) | Nenhuma |
| Enlaces físicos | 2 | 1 |
| Se um enlace cai | A sessão continua pelo outro | A sessão cai |
| Manutenção | Estáticas e rota de volta mantidas à mão nos dois lados | Mínima |

A sessão com o ISP1 é mais resiliente, mas mais trabalhosa: o `show ip bgp neighbors` do R1 mostra `Local host: 11.11.11.11` e vizinho “a até 2 saltos”, e o `show ip route` mostra as duas estáticas para 10.10.10.10/32. A sessão com o ISP2 é a mais simples, mas depende de um enlace só.

### 4. No ISP3, como a rota para 200.18.245.64/27 foi aprendida, e quais são o AS-Path e o Next Hop exibidos em `show ip bgp`?

O ISP3 aprendeu a rota por eBGP, de dois vizinhos, a partir do `network` configurado no R1:

| Caminho | Vizinho | AS\_PATH | Next Hop | Situação |
| --- | --- | --- | --- | --- |
| 1 | ISP2 (191.2.0.1) | `200 1000` | 191.2.0.1 | Melhor (`*>`) |
| 2 | ISP1 (191.1.0.1) | `100 1000` | 191.1.0.1 | Alternativo (`*`) |

O `show ip bgp 200.18.245.64` confirma 2 caminhos disponíveis e o melhor é o #2, ambos com origem IGP (`i`, gerada pelo `network`), `localpref 100` e `external`. A rota instalada no `show ip route` é `B 200.18.245.64 [20/0] via 191.2.0.1`; a distância 20 indica eBGP, e o Next Hop é o endereço do vizinho que enviou a rota.

### 5. O que acontece com o tráfego da empresa se o enlace R1–ISP1 cair fisicamente, e como o BGP reage?

Esta resposta vem da configuração e dos prints; o teste de queda de enlace não foi executado no laboratório.

Se cair **um** dos dois enlaces (e1/1 ou e1/2), a rota estática que usava aquele next hop sai da tabela, a outra continua, e a sessão com 10.10.10.10 permanece em `Established`. O BGP nem percebe, e o tráfego segue pelo enlace restante.

Se caírem **os dois**, o R1 perde a rota para 10.10.10.10/32. Como a sessão é multihop, não há derrubada imediata pela interface: o BGP detecta a falha pela expiração do hold time (180 s por padrão, com keepalive de 60 s). Depois disso, o R1 retira as rotas aprendidas do ISP1 e o ISP1 retira o bloco da empresa.

O impacto para a empresa é pequeno, porque o ISP1 já é o caminho reserva: o R1 usa o ISP2 para 181 a 185 e o ISP3 prefere o caminho pelo AS 200 para o bloco da empresa. Na janela até o hold time expirar, o tráfego que ainda fosse enviado ao R1 pelo ISP1 seria perdido.

## 8. Conclusão

Com os provedores configurados, o cenário ficou completo: as quatro sessões eBGP estão em `Established`, o R1 aprende 181.0.0.0/8 a 185.0.0.0/8 (pelo ISP2 e pelo ISP1) e os provedores aprendem 200.18.245.64/27, que o ISP3 enxerga por dois caminhos. O ping do R1 com origem no bloco público alcançou 181.0.0.1 e 185.0.0.1 com 100% de sucesso, pelo caminho via ISP2.
