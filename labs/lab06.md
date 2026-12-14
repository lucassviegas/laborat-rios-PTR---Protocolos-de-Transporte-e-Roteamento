# Laboratório 06 — Roteamento Externo via BGP

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

**Aluno:** Lucas de Souza Viegas

## 1. Objetivo

O objetivo é configurar o BGP no roteador R1 (AS 1000) para anunciar o prefixo público 200.18.245.64/27 à Internet por meio de dois provedores: o ISP1 (AS 100) e o ISP2 (AS 200). A sessão com o ISP1 é feita entre loopbacks, com `update-source` e `ebgp-multihop 2`; a sessão com o ISP2 usa os endereços das interfaces diretamente conectadas. O ISP3 (AS 300) completa o cenário e origina os prefixos 181.0.0.0/8 a 185.0.0.0/8.

## 2. Topologia e endereçamento

O cenário tem quatro roteadores Cisco c7200 (IOS 15.2(4)S6) e um switch no PNetLab, distribuídos em quatro sistemas autônomos. A senha de todas as sessões BGP é `SENHA`.

![Figura](../assets/lab06/topologia.png)

*Figura 1 — Topologia no PNetLab (R1, ISP1, ISP2, ISP3 e SW1).*

| Enlace | Rede | Lado A | Lado B |
| --- | --- | --- | --- |
| LAN | 192.168.0.0/24 | R1 e1/0 (.1) | SW1 e1/0 |
| R1–ISP1 (enlace 1) | 10.1.0.0/30 | R1 e1/1 (.1) | ISP1 e1/0 (.2) |
| R1–ISP1 (enlace 2) | 10.1.0.4/30 | R1 e1/2 (.5) | ISP1 e1/1 (.6) |
| R1–ISP2 | 10.2.0.0/30 | R1 e1/3 (.1) | ISP2 e1/0 (.2) |
| ISP1–ISP3 | 191.1.0.0/30 | ISP1 e1/2 (.1) | ISP3 e1/1 (.2) |
| ISP2–ISP3 | 191.2.0.0/30 | ISP2 e1/1 (.1) | ISP3 e1/0 (.2) |

Sistemas autônomos: R1 = AS 1000, ISP1 = AS 100, ISP2 = AS 200, ISP3 = AS 300. A loopback do R1 é 11.11.11.11/32 e a do ISP1 é 10.10.10.10/32, ambas em `Loopback1`. O ISP3 usa as loopbacks 181 a 185 (x.0.0.1/8) como prefixos originados.

## 3. Comandos executados

R1 e ISP1 concentram a configuração relevante; ISP2 e ISP3 só precisam das interfaces e das sessões diretas. Todas as interfaces foram ativadas com `no shutdown`, e o SW1 atua como switch de camada 2 da LAN, sem configuração específica.

### R1 (AS 1000)

```
interface Loopback1
 ip address 11.11.11.11 255.255.255.255
interface Ethernet1/0
 ip address 192.168.0.1 255.255.255.0
interface Ethernet1/1
 ip address 10.1.0.1 255.255.255.252
interface Ethernet1/2
 ip address 10.1.0.5 255.255.255.252
interface Ethernet1/3
 ip address 10.2.0.1 255.255.255.252
!
router bgp 1000
 bgp log-neighbor-changes
 neighbor 10.10.10.10 remote-as 100
 neighbor 10.10.10.10 password SENHA
 neighbor 10.10.10.10 ebgp-multihop 2
 neighbor 10.10.10.10 update-source Loopback1
 neighbor 10.2.0.2 remote-as 200
 neighbor 10.2.0.2 password SENHA
 network 200.18.245.64 mask 255.255.255.224
!
ip route 10.10.10.10 255.255.255.255 10.1.0.2
ip route 10.10.10.10 255.255.255.255 10.1.0.6
ip route 200.18.245.64 255.255.255.224 Null0
```

![Figura](../assets/lab06/r1-config-interfaces.png)

*Figura 2 — R1: configuração das interfaces (Loopback1, e1/0 a e1/3).*

![Figura](../assets/lab06/r1-config-bgp.png)

*Figura 3 — R1: configuração do BGP, rotas estáticas para 10.10.10.10 e rota Null0.*

### ISP1 (AS 100)

```
interface Loopback1
 ip address 10.10.10.10 255.255.255.255
interface Ethernet1/0
 ip address 10.1.0.2 255.255.255.252
interface Ethernet1/1
 ip address 10.1.0.6 255.255.255.252
interface Ethernet1/2
 ip address 191.1.0.1 255.255.255.252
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
```

### ISP2 (AS 200)

```
interface Ethernet1/0
 ip address 10.2.0.2 255.255.255.252
interface Ethernet1/1
 ip address 191.2.0.1 255.255.255.252
!
router bgp 200
 bgp log-neighbor-changes
 neighbor 10.2.0.1 remote-as 1000
 neighbor 10.2.0.1 password SENHA
 neighbor 191.2.0.2 remote-as 300
 neighbor 191.2.0.2 password SENHA
```

![Figura](../assets/lab06/isp2-config.png)

*Figura 4 — ISP2: configuração das interfaces e do BGP.*

### ISP3 (AS 300)

```
interface Ethernet1/0
 ip address 191.2.0.2 255.255.255.252
interface Ethernet1/1
 ip address 191.1.0.2 255.255.255.252
interface Loopback181
 ip address 181.0.0.1 255.0.0.0
! (Loopback182 a Loopback185 seguem o mesmo padrão: 182.0.0.1 a 185.0.0.1, máscara 255.0.0.0)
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

![Figura](../assets/lab06/isp3-config.png)

*Figura 5 — ISP3: configuração das interfaces (loopbacks 181 a 185), do BGP e dos anúncios.*

## 4. Evidências de verificação

Todas as vizinhanças BGP do R1, do ISP1 e do ISP2 estão em `Established`, e os prefixos esperados aparecem nas tabelas BGP (saídas de `show ip bgp summary` e `show ip bgp`).

| Roteador | Vizinho | AS | Prefixos recebidos | Tempo ativo |
| --- | --- | --- | --- | --- |
| R1 | 10.2.0.2 (ISP2) | 200 | 5 | 00:42:27 |
| R1 | 10.10.10.10 (ISP1, loopback) | 100 | 5 | 00:09:47 |
| ISP1 | 11.11.11.11 (R1, loopback) | 1000 | 6 | 00:11:02 |
| ISP1 | 191.1.0.2 (ISP3) | 300 | 6 | 00:09:42 |
| ISP2 | 10.2.0.1 (R1) | 1000 | 1 | 00:20:43 |
| ISP2 | 191.2.0.2 (ISP3) | 300 | 5 | 00:06:10 |

Caminhos observados nas tabelas BGP:

- **R1:** os prefixos 181.0.0.0/8 a 185.0.0.0/8 chegam por dois caminhos, via 10.2.0.2 (AS\_PATH 200 300, o melhor) e via 10.10.10.10 (AS\_PATH 100 300). O prefixo próprio 200.18.245.64/27 aparece com next hop 0.0.0.0, weight 32768 e origem `i`. Como os dois caminhos têm o mesmo comprimento de AS\_PATH, o desempate favorece o caminho eBGP mais antigo, o do ISP2.
- **ISP1:** os prefixos 181 a 185 /8 têm como melhor caminho o ISP3 (191.1.0.2, AS\_PATH 300) e como alternativa o R1 (1000 200 300). O prefixo 200.18.245.64/27 tem como melhor caminho o R1 (AS\_PATH 1000); a alternativa via ISP3 é 300 200 1000.
- **ISP2:** aprende 200.18.245.64/27 do R1 (next hop 10.2.0.1, AS\_PATH 1000) e os prefixos 181 a 185 /8 do ISP3 (next hop 191.2.0.2, AS\_PATH 300).
- **ISP3:** origina os prefixos 181 a 185 /8 (weight 32768) e aprende 200.18.245.64/27 com AS\_PATH 200 1000.

Durante a configuração, a sessão R1–ISP1 ficou caindo e subindo com a mensagem `peer in wrong AS`, causada por um `remote-as` incorreto em um dos lados. Depois da correção e de um `clear ip bgp *`, a sessão ficou em `Established`.

![Figura](../assets/lab06/isp1-log-wrong-as.png)

*Figura 6 — Log do ISP1 durante o erro `peer in wrong AS` (OPEN do R1 visível no `MSGDUMP`).*

![Figura](../assets/lab06/r1-run-bgp.png)

*Figura 7 — R1: `show run | section router bgp` com o vizinho 10.10.10.10 (remote-as 100, multihop 2, update-source Loopback1).*

### Saídas dos comandos (transcritas dos prints)

**R1**

```
R1>show ip bgp summary
BGP router identifier 11.11.11.11, local AS number 1000
BGP table version is 7, main routing table version 7
6 network entries using 864 bytes of memory
11 path entries using 880 bytes of memory
3/2 BGP path/bestpath attribute entries using 408 bytes of memory
2 BGP AS-PATH entries using 48 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 2200 total bytes of memory
BGP activity 6/0 prefixes, 11/0 paths, scan interval 60 secs

Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.2.0.2        4   200      54      50        7    0    0 00:42:27        5
10.10.10.10     4   100      15      17        7    0    0 00:09:47        5

R1>show ip bgp
BGP table version is 7, local router ID is 11.11.11.11

     Network          Next Hop            Metric LocPrf Weight Path
 *   181.0.0.0/8      10.10.10.10                            0 100 300 i
 *>                   10.2.0.2                               0 200 300 i
 *   182.0.0.0/8      10.10.10.10                            0 100 300 i
 *>                   10.2.0.2                               0 200 300 i
 *   183.0.0.0/8      10.10.10.10                            0 100 300 i
 *>                   10.2.0.2                               0 200 300 i
 *   184.0.0.0/8      10.10.10.10                            0 100 300 i
 *>                   10.2.0.2                               0 200 300 i
 *   185.0.0.0/8      10.10.10.10                            0 100 300 i
 *>                   10.2.0.2                               0 200 300 i
 *>  200.18.245.64/27 0.0.0.0                  0         32768 i
```

![Figura](../assets/lab06/r1-show-bgp.png)

*Figura 8 — R1: `show ip bgp summary` e `show ip bgp`.*

**ISP1**

```
ISP1#show ip bgp summary
BGP router identifier 10.10.10.10, local AS number 100
BGP table version is 12, main routing table version 12
6 network entries using 864 bytes of memory
12 path entries using 960 bytes of memory
4/2 BGP path/bestpath attribute entries using 544 bytes of memory
4 BGP AS-PATH entries using 96 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 2464 total bytes of memory
BGP activity 6/0 prefixes, 12/0 paths, scan interval 60 secs

Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
11.11.11.11     4  1000      19      16       12    0    0 00:11:02        6
191.1.0.2       4   300      17      19       12    0    0 00:09:42        6

ISP1#show ip bgp
BGP table version is 12, local router ID is 10.10.10.10

     Network          Next Hop            Metric LocPrf Weight Path
 *>  181.0.0.0/8      191.1.0.2                0             0 300 i
 *                    11.11.11.11                            0 1000 200 300 i
 *>  182.0.0.0/8      191.1.0.2                0             0 300 i
 *                    11.11.11.11                            0 1000 200 300 i
 *>  183.0.0.0/8      191.1.0.2                0             0 300 i
 *                    11.11.11.11                            0 1000 200 300 i
 *>  184.0.0.0/8      191.1.0.2                0             0 300 i
 *                    11.11.11.11                            0 1000 200 300 i
 *>  185.0.0.0/8      191.1.0.2                0             0 300 i
 *                    11.11.11.11                            0 1000 200 300 i
 *   200.18.245.64/27 191.1.0.2                              0 300 200 1000 i
 *>                   11.11.11.11              0             0 1000 i
```

![Figura](../assets/lab06/isp1-show-bgp.png)

*Figura 9 — ISP1: `show ip bgp summary` e `show ip bgp`.*

**ISP2**

```
ISP2>show ip bgp summary
BGP router identifier 191.2.0.1, local AS number 200
BGP table version is 7, main routing table version 7
6 network entries using 864 bytes of memory
6 path entries using 480 bytes of memory
2/2 BGP path/bestpath attribute entries using 272 bytes of memory
2 BGP AS-PATH entries using 48 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 1664 total bytes of memory
BGP activity 6/0 prefixes, 6/0 paths, scan interval 60 secs

Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.2.0.1        4  1000      27      29        7    0    0 00:20:43        1
191.2.0.2       4   300      13      14        7    0    0 00:06:10        5

ISP2>show ip bgp
BGP table version is 7, local router ID is 191.2.0.1

     Network          Next Hop            Metric LocPrf Weight Path
 *>  181.0.0.0/8      191.2.0.2                0             0 300 i
 *>  182.0.0.0/8      191.2.0.2                0             0 300 i
 *>  183.0.0.0/8      191.2.0.2                0             0 300 i
 *>  184.0.0.0/8      191.2.0.2                0             0 300 i
 *>  185.0.0.0/8      191.2.0.2                0             0 300 i
 *>  200.18.245.64/27 10.2.0.1                 0             0 1000 i
```

![Figura](../assets/lab06/isp2-show-bgp.png)

*Figura 10 — ISP2: `show ip bgp summary` e `show ip bgp`.*

**ISP3** (capturado antes de a sessão R1–ISP1 estabilizar, por isso o ISP1 ainda não enviava prefixos)

```
ISP3#show ip bgp summary
BGP router identifier 185.0.0.1, local AS number 300
BGP table version is 7, main routing table version 7
6 network entries using 864 bytes of memory
6 path entries using 480 bytes of memory
2/2 BGP path/bestpath attribute entries using 272 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 1640 total bytes of memory
BGP activity 6/0 prefixes, 6/0 paths, scan interval 60 secs

Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
191.1.0.1       4   100      12      14        7    0    0 00:07:59        0
191.2.0.1       4   200      15      14        7    0    0 00:07:10        1

ISP3#show ip bgp
BGP table version is 7, local router ID is 185.0.0.1

     Network          Next Hop            Metric LocPrf Weight Path
 *>  181.0.0.0/8      0.0.0.0                  0         32768 i
 *>  182.0.0.0/8      0.0.0.0                  0         32768 i
 *>  183.0.0.0/8      0.0.0.0                  0         32768 i
 *>  184.0.0.0/8      0.0.0.0                  0         32768 i
 *>  185.0.0.0/8      0.0.0.0                  0         32768 i
 *>  200.18.245.64/27 191.2.0.1                              0 200 1000 i
```

![Figura](../assets/lab06/isp3-show-bgp.png)

*Figura 11 — ISP3: `show ip bgp summary` e `show ip bgp` (antes de a sessão R1–ISP1 estabilizar).*

## 5. Sessão com loopback e análise de TTL

A sessão R1–ISP1 é uma conexão TCP na porta 179 entre as loopbacks 11.11.11.11 e 10.10.10.10, e funciona porque os dois lados têm três coisas: `update-source Loopback1`, `ebgp-multihop 2` e rotas estáticas para a loopback do vizinho. As duas rotas estáticas de cada lado, uma por enlace físico, fazem a sessão continuar de pé se um dos cabos cair. O R1 também aceita a vizinhança de volta porque o ISP1 tem `neighbor 11.11.11.11`, o endereço que o R1 usa como origem.

A sessão com o ISP2 é direta: o vizinho é o IP da interface (10.2.0.2), a origem é o IP da interface local e não há rotas estáticas nem multihop.

| Sessão | Origem do TCP | TTL esperado nos pacotes BGP |
| --- | --- | --- |
| R1–ISP2 (direta) | 10.2.0.1 | 1 |
| R1–ISP1 (loopback, multihop 2) | 11.11.11.11 | 2 |

A captura no Wireshark não foi realizada; os valores de TTL acima são os esperados pela configuração, e não há print de pacote neste relatório. O motivo está na resposta 8.

## 6. Questões para análise

### 1. Qual é a função do BGP nesse cenário?

O BGP troca rotas entre sistemas autônomos. Aqui, o R1 usa eBGP para anunciar 200.18.245.64/27 ao ISP1 e ao ISP2 e para aprender os prefixos 181.0.0.0/8 a 185.0.0.0/8 do AS 300. Assim a empresa fica alcançável por dois provedores e pode escolher por onde sair.

### 2. Por que a sessão com o ISP1 usa endereço de loopback?

Uma loopback não cai enquanto o roteador estiver ligado e houver algum caminho até ela. R1 e ISP1 têm dois enlaces (10.1.0.0/30 e 10.1.0.4/30), então a sessão sobrevive à queda de um deles. Com endereços físicos, a sessão dependeria de um único enlace.

### 3. Por que foi necessário configurar `ebgp-multihop 2`?

Por padrão, o eBGP espera o vizinho em uma rede diretamente conectada e envia os pacotes com TTL 1. A loopback 10.10.10.10/32 não está em nenhuma rede conectada ao R1, então a sessão não subiria. O comando desativa essa verificação e faz o BGP sair com TTL 2.

### 4. Qual a função do `update-source Loopback1`?

Faz o R1 originar a conexão TCP da porta 179 a partir de 11.11.11.11, e não do IP da interface de saída. O ISP1 só aceita a sessão de quem corresponde a `neighbor 11.11.11.11`; sem o comando, o R1 usaria 10.1.0.1 ou 10.1.0.5 e o ISP1 não reconheceria o vizinho.

### 5. Por que foi criada a rota `ip route 200.18.245.64 255.255.255.224 Null0`?

O comando `network` só anuncia um prefixo que exista na tabela de roteamento com o mesmo endereço e a mesma máscara. O /27 não está configurado em nenhuma interface do R1, então a rota estática para `Null0` cria essa entrada e libera o anúncio. Os pacotes para endereços do bloco sem destino mais específico são descartados, o que evita loops. No `show ip bgp` do R1, o prefixo aparece com next hop 0.0.0.0, weight 32768 e origem `i`.

### 6. Qual a diferença entre o pareamento com o ISP1 e com o ISP2?

| Aspecto | ISP1 | ISP2 |
| --- | --- | --- |
| Endereço do vizinho | Loopback 10.10.10.10 | Interface 10.2.0.2 |
| Origem da sessão | `update-source Loopback1` (11.11.11.11) | IP da interface (10.2.0.1) |
| Configuração extra | `ebgp-multihop 2` e duas rotas estáticas | Nenhuma |
| Enlaces físicos | 2 (com redundância) | 1 |
| TTL esperado | 2 | 1 |

### 7. Qual o papel da mensagem OPEN e quais parâmetros são negociados antes do envio de rotas?

Depois do handshake TCP, cada lado envia um OPEN para se identificar e negociar a sessão; sem OPEN aceito, não há UPDATE. Os parâmetros principais são a versão do BGP, o AS do emissor (My AS), o Hold Time, o BGP Identifier e as capacidades opcionais.

O log de depuração do ISP1 (`%BGP-4-MSGDUMP`) exibiu o OPEN enviado pelo R1, que decodificado fica assim. A mensagem foi capturada durante o erro `peer in wrong AS`, já corrigido.

| Campo | Valor (hex) | Significado |
| --- | --- | --- |
| Versão | 04 | BGP-4 |
| My AS | 03E8 | 1000 |
| Hold Time | 00B4 | 180 s |
| BGP Identifier | 0B0B0B0B | 11.11.11.11 |
| Capacidades | 0601 04 00010001, 0280, 0202, 0246, 0641 04 000003E8 | MP-BGP IPv4 unicast, route refresh (formato Cisco e padrão), enhanced route refresh, AS de 4 bytes (1000) |

Log do ISP1 usado na decodificação acima (mensagens `%BGP-3-NOTIFICATION` e `%BGP-4-MSGDUMP`):

```
%BGP-3-NOTIFICATION: sent to neighbor 11.11.11.11 passive 2/2 (peer in wrong AS) 2 bytes 03E8
%BGP-4-MSGDUMP: unsupported or mal-formatted message received from 11.11.11.11:
FFFF FFFF FFFF FFFF FFFF FFFF FFFF FFFF 0039 0104 03E8 00B4 0B0B 0B0B 1C02 0601
0400 0100 0102 0280 0002 0202 0002 0246 0002 0641 0400 0003 E8
```

### 8. Por que os pacotes BGP para o ISP1 têm TTL 2 e os destinados ao ISP2 têm TTL 1?

O eBGP envia seus pacotes com TTL 1 por padrão e só aceita vizinhos em rede diretamente conectada, o que impede sessões com roteadores distantes. O ISP2 está em rede conectada (10.2.0.0/30), então a sessão usa TTL 1. O ISP1 é alcançado por uma loopback fora das redes conectadas, e o `ebgp-multihop 2` faz o R1 enviar os pacotes com TTL 2, o que permite a sessão. Este valor é o esperado pela configuração e não foi confirmado em captura.

## 7. Conclusão

O R1 anuncia 200.18.245.64/27 com sucesso aos dois provedores e aprende os prefixos 181.0.0.0/8 a 185.0.0.0/8 por dois caminhos, via ISP1 e via ISP2. A sessão entre loopbacks com o ISP1 exige `update-source`, `ebgp-multihop 2` e rotas estáticas, e ganha redundância por usar dois enlaces; a sessão direta com o ISP2 é mais simples, mas depende de um único enlace. O erro `peer in wrong AS` mostrou que o `remote-as` precisa coincidir com o AS real do vizinho nos dois lados.
