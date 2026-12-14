# Laboratório 11 — Firewall Stateful com iptables e conntrack

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

| **Campo**       | **Informação**                                                                   |
|-----------------|----------------------------------------------------------------------------------|
| Disciplina      | ENE0025 – Protocolos de Transporte e Roteamento                                  |
| Professor       | Prof. Dr. Laerte Peotta de Melo                                                  |
| Aluno           | Lucas de Souza Viegas                                                            |
| Tema            | Filtragem stateful com iptables e conntrack, em continuação ao Laboratório 10    |
| Ambiente        | PNetLab: 2 × Linux Desktop 18.04 (clientes) e 1 × Ubuntu 24.04 Server (firewall) |
| Data da prática | 09/11/2026                                                                       |

## 1. Objetivo e ambiente

O laboratório trocou as regras stateless do Laboratório 10 por regras stateful com iptables e conntrack, no mesmo firewall Ubuntu 24.04, de modo que as respostas das conexões autorizadas passem automaticamente, sem regras de retorno.

A topologia e o endereçamento são os do Laboratório 10: Cliente 1 –– Firewall –– Cliente 2, com o Cliente 1 ligado à interface e0 do firewall e o Cliente 2 à e1.

| **Dispositivo** | **Imagem no PNetLab**      | **Interface** | **Endereço IP**  | **Gateway**  |
|-----------------|----------------------------|---------------|------------------|--------------|
| Linux Cliente 1 | linux-ubuntu-18.04-desktop | ens3          | 192.168.10.10/24 | 192.168.10.1 |
| Linux Firewall  | linux-ubuntu-24.04-server  | ens3 (e0)     | 192.168.10.1/24  | –            |
| Linux Firewall  | linux-ubuntu-24.04-server  | ens4 (e1)     | 192.168.20.1/24  | –            |
| Linux Cliente 2 | linux-ubuntu-18.04-desktop | ens3          | 192.168.20.10/24 | 192.168.20.1 |

Como no Laboratório 10, os clientes usam a imagem Linux Desktop (usuário eve) em vez do Tinycore, e as interfaces se chamam ens3 e ens4. As máquinas foram reiniciadas entre os dois laboratórios e a configuração de rede foi refeita (seção 3).

![Figura 1](../assets/lab11/fig01.png)

**Figura 1 –** *Topologia no PNetLab, reaproveitada do Laboratório 10 (Cliente 1 e Cliente 2 ligados às interfaces e0 e e1 do firewall).*

![Figura 2](../assets/lab11/fig02.png)

**Figura 2 –** *Configuração IP do Cliente 1 (ens3, 192.168.10.10/24, rota padrão via 192.168.10.1), registrada no Laboratório 10 e refeita com os mesmos comandos em 09/11.*

![Figura 3](../assets/lab11/fig03.png)

**Figura 3 –** *Configuração IP do Cliente 2 (ens3, 192.168.20.10/24, rota padrão via 192.168.20.1), registrada no Laboratório 10 e refeita com os mesmos comandos em 09/11.*

![Figura 4](../assets/lab11/fig04.png)

**Figura 4 –** *Configuração IP do firewall (ens3 com 192.168.10.1/24 e ens4 com 192.168.20.1/24), registrada no Laboratório 10 e refeita com os mesmos comandos em 09/11.*

## 2. Conceitos: filtro de pacotes e firewall stateful

O filtro de pacotes do Laboratório 10 olha cada pacote isoladamente e exige uma regra para a ida e outra para a volta. O firewall stateful consulta a tabela de conexões do conntrack e classifica cada pacote por estado, de modo que a volta de uma conexão já autorizada passa sozinha.

| **Estado**  | **Significado**                            | **No laboratório**                                                  |
|-------------|--------------------------------------------|---------------------------------------------------------------------|
| NEW         | Primeiro pacote de uma conexão nova        | SYN do HTTP e primeiro echo request do ping, vindos do Cliente 1    |
| ESTABLISHED | Pacote de uma conexão já existente         | Respostas do ping e do HTTP, e os pacotes seguintes de cada fluxo   |
| RELATED     | Pacote relacionado a uma conexão existente | Não ocorreu neste laboratório (por exemplo, mensagens de erro ICMP) |

## 3. Preparação do firewall após o reinício

Ao iniciar o Laboratório 11, o ip -br a do firewall mostrava a ens3 só com endereço IPv6, a ens4 DOWN e o ip_forward em 0, porque as máquinas tinham sido reiniciadas e a configuração não é persistente. Os endereços e o roteamento foram refeitos nos três Linux:

> \# Firewall
>
> sudo ip addr add 192.168.10.1/24 dev ens3
>
> sudo ip addr add 192.168.20.1/24 dev ens4
>
> sudo ip link set ens3 up
>
> sudo ip link set ens4 up
>
> sudo sysctl -w net.ipv4.ip_forward=1
>
> \# Cliente 1
>
> sudo systemctl stop NetworkManager
>
> sudo ip addr flush dev ens3
>
> sudo ip addr add 192.168.10.10/24 dev ens3
>
> sudo ip link set ens3 up
>
> sudo ip route add default via 192.168.10.1
>
> \# Cliente 2 (igual, com 192.168.20.10/24 e gateway 192.168.20.1)
>
> sudo ip addr add 192.168.20.10/24 dev ens3
>
> sudo ip route add default via 192.168.20.1

Em seguida, as regras antigas foram removidas e a política da cadeia FORWARD foi posta em DROP:

> sudo iptables -F
>
> sudo iptables -X
>
> sudo iptables -Z
>
> sudo iptables -P FORWARD DROP

![Figura 5](../assets/lab11/fig05.png)

**Figura 5 –** *Firewall: estado após o reinício (ens3 sem IPv4, ens4 DOWN, ip_forward = 0) e limpeza das regras com política FORWARD DROP aplicada.*

## 4. Regras stateful

Três regras substituem as cinco do Laboratório 10: uma libera o retorno de qualquer conexão já autorizada e duas liberam apenas o início (NEW) do ICMP e do HTTP, ambos do Cliente 1 para o Cliente 2.

> sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
>
> sudo iptables -A FORWARD -s 192.168.10.10 -d 192.168.20.10 -p icmp -m conntrack --ctstate NEW -j ACCEPT
>
> sudo iptables -A FORWARD -s 192.168.10.10 -d 192.168.20.10 -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT

| **\#** | **Regra**                                 | **Função**                                                                     |
|--------|-------------------------------------------|--------------------------------------------------------------------------------|
| 1      | ESTABLISHED,RELATED → ACCEPT              | Libera o retorno de todas as conexões já autorizadas, em qualquer direção      |
| 2      | 10.10 → 20.10, ICMP, NEW → ACCEPT         | Permite que o Cliente 1 inicie ping para o Cliente 2                           |
| 3      | 10.10 → 20.10, TCP dport 80, NEW → ACCEPT | Permite que o Cliente 1 inicie conexões HTTP com o Cliente 2                   |
| –      | Política FORWARD DROP                     | Descarta todo o resto, incluindo qualquer conexão nova iniciada pelo Cliente 2 |

![Figura 6](../assets/lab11/fig06.png)

**Figura 6 –** *Aplicação das regras 1 e 2 no firewall (ESTABLISHED,RELATED e ICMP NEW).*

![Figura 7](../assets/lab11/fig07.png)

**Figura 7 –** *Verificação intermediária com iptables -L -n -v e -S: regras 1 e 2 instaladas, política FORWARD DROP e contadores zerados (a regra 3, de HTTP, foi adicionada em seguida).*

## 5. Testes práticos

Os seis testes seguiram o roteiro do laboratório e o resultado foi o esperado em todos: o Cliente 1 consegue iniciar ping e HTTP para o Cliente 2, e o Cliente 2 não consegue iniciar nada para o Cliente 1.

| **\#** | **Teste**                             | **Origem** | **Esperado**    | **Resultado obtido**               |
|--------|---------------------------------------|------------|-----------------|------------------------------------|
| 1      | ping -c 4 192.168.20.10               | Cliente 1  | Funciona        | 4/4 respostas, 0% de perda, ttl=63 |
| 2      | ping -c 4 192.168.10.10               | Cliente 2  | Falha           | 100% de perda                      |
| 3      | sudo python3 -m http.server 80        | Cliente 2  | Sobe o servidor | Serving HTTP on 0.0.0.0 port 80    |
| 4      | wget -O- http://192.168.20.10         | Cliente 1  | Funciona        | 200 OK, 1474 bytes                 |
| 5      | nc -vz -w 3 192.168.10.10 80          | Cliente 2  | Falha           | timed out                          |
| 6      | nc -vz -w 3 192.168.20.10 23 (Telnet) | Cliente 1  | Falha           | timed out                          |

## 5.1 Tráfego iniciado pelo Cliente 1: permitido

![Figura 8](../assets/lab11/fig08.png)

**Figura 8 –** *Cliente 1: ping -c 4 192.168.20.10 com 4/4 respostas, 0% de perda e ttl=63 (as duas primeiras linhas, “Network is unreachable”, são de antes de a rede ser refeita).*

![Figura 9](../assets/lab11/fig09.png)

**Figura 9 –** *Cliente 2: servidor HTTP no ar na porta 80 (sudo python3 -m http.server 80).*

![Figura 10](../assets/lab11/fig10.png)

**Figura 10 –** *Cliente 1: wget -O- http://192.168.20.10 conecta na porta 80 e recebe 200 OK, 1474 bytes (captura recortada antes da listagem de arquivos).*

## 5.2 Tráfego bloqueado

![Figura 11](../assets/lab11/fig11.png)

**Figura 11 –** *Cliente 2: ping -c 4 192.168.10.10 com 100% de perda, porque nenhuma regra libera conexões novas iniciadas por ele (a primeira linha, “Network is unreachable”, é de antes de a rede ser refeita).*

![Figura 12](../assets/lab11/fig12.png)

**Figura 12 –** *Cliente 2: nc -vz -w 3 192.168.10.10 80 termina em timeout; o Cliente 2 não consegue iniciar conexão para o Cliente 1.*

![Figura 13](../assets/lab11/fig13.png)

**Figura 13 –** *Cliente 1: nc -vz -w 3 192.168.20.10 23 (Telnet) termina em timeout; a porta 23 cai na política DROP.*

## 5.3 Contadores do iptables

Na segunda listagem abaixo (depois dos testes 1, 2, 5 e 6), a regra ESTABLISHED,RELATED acumulou 7 pacotes sem que nenhuma regra de retorno tenha sido escrita.

![Figura 14](../assets/lab11/fig14.png)

**Figura 14 –** *iptables -L -n -v no firewall: primeiro com as 3 regras e contadores zerados e, depois dos testes, com os contadores acumulados.*

| **Regra**                    | **Pacotes** | **Bytes** | **Leitura**                                                                                    |
|------------------------------|-------------|-----------|------------------------------------------------------------------------------------------------|
| 1\. ESTABLISHED,RELATED      | 7           | 588       | 4 replies do ping e 3 requests seguintes do mesmo fluxo (7 × 84 B)                             |
| 2\. ICMP NEW (10.10 → 20.10) | 1           | 84        | Só o primeiro echo request é um pacote novo                                                    |
| 3\. TCP dpt:80 NEW           | 0           | 0         | Nesse momento o HTTP ainda não tinha sido testado; ele foi comprovado pelo 200 OK da Figura 10 |
| Política FORWARD DROP        | 8           | 576       | 4 pings do Cliente 2 (4 × 84 B) e 4 SYNs dos testes de nc nas portas 80 e 23 (4 × 60 B)        |

## 5.4 Rastreamento de conexões

A listagem das conexões rastreadas não foi obtida: sudo conntrack -L não está instalado no firewall e o arquivo /proc/net/nf_conntrack não existe neste kernel. O roteiro prevê essa alternativa (“se disponível”), e o funcionamento do rastreamento de estado fica demonstrado pelos contadores acima, em que a regra ESTABLISHED,RELATED recebe os retornos.

## 6. Comparação: Laboratório 10 e Laboratório 11

| **Item**                             | **Lab 10 (filtro de pacotes)**                                                                                 | **Lab 11 (stateful)**                          |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| Ping do Cliente 1                    | Permitido                                                                                                      | Permitido                                      |
| Ping do Cliente 2                    | A regra ICMP 20.10 → 10.10 também permitiria o ping iniciado pelo Cliente 2 (não testado após as regras)       | Bloqueado, 100% de perda                       |
| Tráfego de retorno                   | Regra explícita (ICMP inverso e --sport 80)                                                                    | Automático, pela regra ESTABLISHED,RELATED     |
| HTTP Cliente 1 → Cliente 2           | Permitido, com 2 regras (ida e volta)                                                                          | Permitido, com 1 regra NEW                     |
| Conexão nova do Cliente 2 (porta 80) | Bloqueada                                                                                                      | Bloqueada                                      |
| Telnet (porta 23)                    | Bloqueado (regra DROP explícita e política)                                                                    | Bloqueado pela política DROP                   |
| Número de regras                     | 5                                                                                                              | 3                                              |
| Facilidade de administração          | Mais regras e risco de esquecer a volta; no Lab 10 a regra de volta do HTTP saiu com --dport em vez de --sport | Menos regras e lógica por estado, mais legível |

Em resumo, o filtro de pacotes decide cada pacote sozinho e, por isso, precisa de uma regra para cada sentido de cada serviço. O firewall stateful lembra das conexões já autorizadas e libera o retorno sozinho, o que reduz as regras, evita erros de retorno e impede que o lado externo inicie conexões, já que só pacotes NEW com regra explícita atravessam.

## 7. Diário de erros e correções

Foram 8 erros, quase todos de digitação ou de ambiente; a lista traz o sintoma, a causa e a correção de cada um.

| **\#** | **Etapa**                | **Sintoma**                                                                             | **Causa**                                                                                                          | **Correção**                                                             |
|--------|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| 1      | Início do laboratório    | ens3 sem IPv4, ens4 DOWN e ip_forward = 0; ping, wget e nc com “Network is unreachable” | Reinício das VMs: IP, rotas e roteamento não são persistentes; o erro é de rota local, não de bloqueio do firewall | Refazer IPs e rotas nos 3 Linux e sysctl ip_forward=1; repetir os testes |
| 2      | sudo no firewall         | “Sorry, try again” e “3 incorrect password attempts”                                    | Senha digitada errada (a do laboratório é Test123)                                                                 | Digitar a senha de novo                                                  |
| 3      | IP do firewall           | ip addr add 192.168.10/24 colocou 192.168.0.10/24 na ens3                               | Endereço incompleto: o Linux completou o octeto que faltava                                                        | ip addr del 192.168.0.10/24 e aplicar 192.168.10.1/24                    |
| 4      | Ativar interface         | link: extra operand ‘ens3’                                                              | Faltou o ip e a ordem estava trocada (link set up ens3 up)                                                         | sudo ip link set ens3 up                                                 |
| 5      | Zerar contadores         | unknown option "-z"                                                                     | Opção digitada em minúscula                                                                                        | sudo iptables -Z                                                         |
| 6      | Primeira listagem        | Só 2 regras e contador de HTTP em 0                                                     | A regra de HTTP ainda não tinha sido aplicada                                                                      | Adicionar a regra 3 (TCP dport 80, NEW)                                  |
| 7      | Teste de HTTP            | wget -O- http://192.168.10.10 80: “Network is unreachable” e “Connection refused”       | O IP é o do próprio Cliente 1 e o 80 solto foi tratado como outra URL                                              | wget -O- http://192.168.20.10                                            |
| 8      | Rastreamento de conexões | conntratck: command not found; /proc/net/nf_conntrack: No such file                     | Nome do comando digitado errado e o conntrack não está instalado; o kernel não expõe o arquivo                     | Usar os contadores do iptables como evidência do estado                  |

Lições: configuração de rede feita com ip não sobrevive a reinício; “Network is unreachable” indica falta de rota, enquanto bloqueio de firewall aparece como perda de pacotes ou timeout; e os contadores de iptables -L -n -v mostram qual regra casou.

## 8. Respostas às questões para análise

1.  **O que distingue um firewall stateful de um filtro de pacotes simples?** O filtro de pacotes analisa cada pacote isoladamente, pelos campos do cabeçalho. O stateful também guarda o estado das conexões (tabela do conntrack) e decide com base nele, de modo que o retorno de uma conexão autorizada é reconhecido sem regra própria.

2.  **Qual a função de -m conntrack --ctstate ESTABLISHED,RELATED?** Faz a regra casar só com pacotes de conexões já conhecidas (ESTABLISHED) ou relacionadas a elas (RELATED). Com ela no topo da cadeia, as respostas de tudo que foi autorizado passam automaticamente.

3.  **Por que o retorno do HTTP não precisou de regra reversa?** O SYN do Cliente 1 foi aceito pela regra NEW e criou a entrada na tabela de conexões. A resposta do servidor pertence a essa entrada, então é ESTABLISHED e casa com a regra 1. No Lab 10, o mesmo retorno exigiu a regra --sport 80.

4.  **O que caracteriza um pacote no estado NEW?** É o primeiro pacote de uma conexão que ainda não está na tabela, como o SYN de uma conexão TCP ou o primeiro echo request de um ping. No laboratório, o ping do Cliente 1 gerou 1 pacote NEW (84 bytes) na regra 2.

5.  **Qual a principal vantagem das regras stateful em relação ao Lab 10?** Menos regras (3 contra 5), retorno automático e menor risco de erro, como a regra de volta do HTTP que saiu com --dport no Lab 10. Além disso, só o que o Cliente 1 inicia atravessa o firewall.

6.  **Por que o Cliente 2 não conseguiu iniciar conexões para o Cliente 1?** Pacotes iniciados pelo Cliente 2 são NEW e nenhuma regra NEW os libera; só a regra ESTABLISHED,RELATED, que exige conexão já existente, poderia aceitá-los. Eles caem na política DROP, o que se viu no ping com 100% de perda, no timeout do nc e nos 8 pacotes descartados.

7.  **O que mudou na quantidade e na lógica das regras entre os Labs 10 e 11?** A quantidade caiu de 5 para 3. A lógica deixou de listar cada sentido (ida e volta por IP e porta) e passou a ser por estado: uma regra para os retornos e uma regra NEW por serviço iniciado pelo Cliente 1. Sumiram a regra de volta do ICMP, a regra --sport 80 e o DROP explícito de Telnet.

8.  **Em que ambiente um firewall stateful é mais indicado?** Em redes onde clientes internos acessam serviços externos e o lado de fora não deve iniciar conexões, como a borda de redes corporativas e domésticas, e na proteção de servidores. O custo é memória e processamento da tabela de conexões; em enlaces de altíssima vazão, ACLs stateless ainda são usadas.

9.  **O firewall stateful elimina a necessidade de política padrão de bloqueio?** Não. A regra ESTABLISHED,RELATED só libera retornos. Sem a política DROP, qualquer pacote NEW sem regra seria aceito. No laboratório, o Telnet e as conexões do Cliente 2 foram barrados justamente pela política DROP, combinada com as regras NEW explícitas.

10. **O que a atividade comparativa mostrou com mais clareza sobre os dois modelos?** Para os fluxos permitidos o resultado é o mesmo (ping e HTTP do Cliente 1 funcionam), mas o stateful chega a ele com menos regras e com controle sobre quem inicia a conexão, já que o retorno depende do estado e não de uma regra espelhada.

## 9. Conclusão

O firewall stateful com iptables e conntrack permitiu que o Cliente 1 iniciasse ping e HTTP para o Cliente 2, com as respostas liberadas automaticamente pela regra ESTABLISHED,RELATED, e bloqueou o que o Cliente 2 tentou iniciar e o Telnet. Em relação ao filtro de pacotes do Laboratório 10, a política ficou menor (3 regras contra 5), mais legível e menos sujeita a erro, e a política DROP continuou sendo a base de segurança.
