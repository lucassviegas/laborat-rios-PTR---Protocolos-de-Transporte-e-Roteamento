# PTR — Protocolos de Transporte e Roteamento (ENE0025)

Repositório com os relatórios dos laboratórios práticos da disciplina **ENE0025 – Protocolos de Transporte e Roteamento**, do curso de Engenharia de Redes de Comunicação da **Universidade de Brasília (UnB)**.

- **Aluno:** Lucas de Souza Viegas
- **Professor:** Prof. Dr. Laerte Peotta de Melo
- **Ambiente prático:** [PNetLab](https://pnetlab.com/), com roteadores Cisco (IOS/IOL)
- **Roteiros oficiais da disciplina:** [github.com/peotta/PTR](https://github.com/peotta/PTR)

## Sobre a disciplina

PTR aborda os fundamentos e a prática de roteamento e transporte em redes de computadores: desde a diferença entre encaminhamento (*forwarding*) e roteamento (*routing*), passando pela configuração de roteadores Cisco (endereçamento IP, SSH, listas de acesso), até protocolos de roteamento dinâmico como **RIPv2**, o roteamento **multicast** com **PIM** e o roteamento externo com **BGP**. Os laboratórios são realizados em topologias emuladas no PNetLab, seguindo os roteiros publicados pelo professor no repositório [peotta/PTR](https://github.com/peotta/PTR).

## Laboratórios

| # | Título | Tema principal | Status |
| --- | --- | --- | --- |
| 01 | [Configuração inicial no PNetLab](labs/lab01.md) | Diferença entre roteamento e encaminhamento; rota default | ✅ Concluído |
| 02 | [Configuração básica de roteadores no PNetLab](labs/lab02.md) | Configuração inicial de roteador Cisco, SSH, endereçamento IP | ✅ Concluído |
| 03 | [Multicast IP com PIM-DM em topologia controlada](labs/lab03.md) | Roteamento multicast (PIM Dense Mode), IGMP | ⚠️ Parcial — pendência na entrega fim a fim do tráfego multicast |
| 04 | [RIPv2 e Análise de Convergência](labs/lab04.md) | RIPv2, convergência de rede após falha de enlace | ✅ Concluído |
| 06 | [Roteamento Externo via BGP](labs/lab06.md) | eBGP com dois provedores, sessão entre loopbacks (`ebgp-multihop`, `update-source`) e anúncio do prefixo 200.18.245.64/27 | ⚠️ Parcial — sem captura no Wireshark (questões 7 e 8 respondidas pela configuração e pelo log) |
| 07 | [Configuração dos Provedores (BGP Externo)](labs/lab07.md) | ISP1, ISP2 e ISP3 com sessões eBGP `Established`, propagação de 181–185/8 e teste de ping com origem no bloco público | ✅ Concluído — questão 5 respondida sem teste de queda do enlace |
| 10 | [Firewall de Filtragem de Pacotes (stateless) com iptables](labs/lab10.md) | Roteamento com `ip_forward`, `tcpdump`, política `FORWARD DROP` | ⚠️ Parcial — remontado a partir dos prints; sem evidências das regras explícitas |
| 11 | [Firewall Stateful com iptables e conntrack](labs/lab11.md) | Regras `ESTABLISHED,RELATED` e `NEW`; comparação com o filtro stateless | ✅ Concluído |
| 12 | [Implementação de WAF com ModSecurity e OWASP CRS](labs/lab12.md) | Nginx como proxy reverso com ModSecurity e OWASP CRS; fluxo HTTP legítimo e auditoria | ✅ Concluído |
| 13 | [Testes de Ataques Web e Análise de Logs no WAF](labs/lab13.md) | SQL Injection, XSS e Path Traversal bloqueados (HTTP 403); correlação dos logs do Nginx e do ModSecurity | ✅ Concluído |
| 14 | [Detecção de Intrusão com Suricata (IDS)](labs/lab14.md) | Suricata 7 com regras Emerging Threats; instalação e diário de erros | ⚠️ Parcial — IDS em execução, sem alertas coletados |

📝 Material de apoio: [Notas de aula — RIP e roteamento dinâmico](labs/notas-aula-rip.md) (inclui gravação da aula)

## Estrutura do repositório

```
.
├── README.md
├── labs/
│   ├── lab01.md
│   ├── lab02.md
│   ├── lab03.md
│   ├── lab04.md
│   ├── lab06.md
│   ├── lab07.md
│   ├── lab10.md
│   ├── lab11.md
│   ├── lab12.md
│   ├── lab13.md
│   ├── lab14.md
│   └── (PDFs originais dos Labs 12 e 13)
└── assets/
    ├── lab01/   # capturas de tela do Laboratório 01
    ├── lab02/   # capturas de tela do Laboratório 02
    ├── lab03/   # capturas de tela do Laboratório 03
    ├── lab04/   # capturas de tela do Laboratório 04
    ├── lab06/   # capturas de tela do Laboratório 06
    ├── lab07/   # capturas de tela do Laboratório 07
    └── lab10/ … lab14/   # capturas de tela dos Laboratórios 10 a 14
```

Cada relatório em `labs/` foi convertido para Markdown a partir dos relatórios originais em `.docx`, mantendo objetivos, topologia, configurações aplicadas, evidências de teste e conclusões de cada laboratório. Os relatórios dos Laboratórios 12 e 13 também estão em PDF (`labs/lab12.pdf`, `labs/lab13.pdf`). O Laboratório 10 foi remontado a partir dos prints (o `.docx` original não foi preservado) e o Laboratório 14 está marcado como parcial.

## Referência

Os enunciados e roteiros originais dos laboratórios são de autoria do Prof. Dr. Laerte Peotta de Melo e estão disponíveis em [github.com/peotta/PTR](https://github.com/peotta/PTR). Este repositório contém apenas os relatórios de execução produzidos pelo aluno a partir desses roteiros.
