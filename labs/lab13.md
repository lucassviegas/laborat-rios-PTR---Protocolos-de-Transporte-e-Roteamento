# Laboratório 13 — Testes de Ataques Web e Análise de Logs no WAF

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

**Aluno:** Lucas de Souza Viegas

## 1. Objetivo

Continuação do Lab 12 (Nginx como proxy reverso com ModSecurity v3 e OWASP CRS v3.3.5). Realizar testes controlados com requisições legítimas e maliciosas (SQL Injection, XSS e Path Traversal), correlacionar os bloqueios com o `access.log` do Nginx e o log de auditoria do ModSecurity e mostrar a diferença entre permitir uma conexão TCP/80 e autorizar o conteúdo de uma requisição HTTP.

## 2. Topologia e cenário

Os mesmos três nós Ubuntu 24.04 do Lab 12, com `net.ipv4.ip_forward = 0` no WAF-Proxy e `SecRuleEngine On`.

![Figura](../assets/lab13/topologia.png)

*Figura 1 — Topologia no PNetLab.*

| Dispositivo | Interface | Endereço IP | Máscara | Gateway / papel |
|---|---|---|---|---|
| Cliente-Web | e0 / ens3 | 192.168.10.10 | /24 | 192.168.10.1 (origem dos testes) |
| WAF-Proxy | e0 / ens3 | 192.168.10.1 | /24 | Proxy reverso :80 |
| WAF-Proxy | e1 / ens4 | 192.168.20.1 | /24 | Interface interna |
| Web-Interno | e0 / ens3 | 192.168.20.10 | /24 | 192.168.20.1 (backend :80) |

## 3. Execução dos testes

### 3.1 Tráfego legítimo

```
user@user1:~$ curl -i http://192.168.10.1
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 33

<h1>Servidor Web Interno OK</h1>
```

![Figura](../assets/lab13/validacao.png)

*Figura 2 — Validação inicial: 200 OK.*

### 3.2 Requisições suspeitas

| # | Ataque | Comando | Resultado | Regras CRS |
|---|---|---|---|---|
| 1 | SQL Injection | `curl -i -G --data-urlencode "id=1' OR '1'='1" http://192.168.10.1/` | 403 Forbidden | família 942xxx |
| 2 | XSS | `curl -i "http://192.168.10.1/?q=<script>alert(1)</script>"` | 403 Forbidden | família 941xxx |
| 3 | Path Traversal direto | `curl -i --path-as-is "http://192.168.10.1/../../../etc/passwd"` | 400 Bad Request (o parser do Nginx rejeita a URI antes do proxy) | — |
| 4 | Path Traversal codificado | `curl -i "http://192.168.10.1/?file=%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd"` | 403 Forbidden (o ModSecurity decodifica e normaliza) | família 930xxx |

![Figura](../assets/lab13/ataques.png)

*Figura 3 — SQLi, XSS e Path Traversal direto.*

![Figura](../assets/lab13/path-codificado.png)

*Figura 4 — Path Traversal codificado bloqueado com 403.*

### 3.3 Análise dos logs

No `access.log`, às 17:35:42 (-0300) `GET /../../../etc/passwd` recebeu 400 (166 bytes) e às 17:37:10 `GET /?file=%2e%2e%2f...` recebeu 403 (162 bytes). No `modsec_audit.log`, a transação `DM1VDII0` (17:37:10) registra na Seção A origem 192.168.10.10:42706 e destino 192.168.10.1:80, na Seção B os cabeçalhos da requisição e nas Seções E e F a resposta 403 gerada pelo proxy.

```
192.168.10.10 - - [28/Nov/2026:17:35:42 -0300] "GET /../../../etc/passwd HTTP/1.1" 400 166 "-" "-"
192.168.10.10 - - [28/Nov/2026:17:37:10 -0300] "GET /?file=%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd HTTP/1.1" 403 162 "-" "curl/7.74.0"
```

![Figura](../assets/lab13/logs.png)

*Figura 5 — access.log e modsec_audit.log (transação DM1VDII0).*

A filtragem do log de auditoria mostra alertas do OWASP_CRS/3.3.5, entre eles a regra `920350` (`REQUEST-920-PROTOCOL-ENFORCEMENT.conf`, "Host header is a numeric IP address", severidade 4, paranoia 1), que soma pontos de anomalia por causa do IP literal no cabeçalho `Host`.

![Figura](../assets/lab13/regras-crs.png)

*Figura 6 — Regras CRS acionadas.*

## 4. Diagnóstico comparativo

Conectividade IP e TCP/80 permaneceram íntegras durante todo o laboratório. O WAF atuou na camada 7, e a conexão foi permitida enquanto o conteúdo foi avaliado.

| Situação | Firewall de pacotes | Stateful | WAF |
|---|---|---|---|
| Liberar ou bloquear TCP/80 | Sim | Sim | Sim |
| Acompanhar conexão já estabelecida | Não | Sim | Indiretamente |
| Analisar conteúdo da URL | Não | Não | Sim |
| Identificar padrão de XSS | Não | Não | Sim |
| Identificar padrão de SQLi | Não | Não | Sim |
| Bloquear requisição web suspeita sem fechar a porta 80 | Não | Não | Sim |

## 5. Questões para análise e discussão

### 1. O que diferencia um WAF de um firewall stateful?

Um firewall stateful opera nas camadas de rede e transporte (Camadas 3 e 4 do modelo OSI), rastreando o estado das sessões TCP/UDP/ICMP por meio de tabelas de conexão (conntrack) e decidindo com base em endereços IP, portas e flags de sessão, sem inspecionar o conteúdo útil (payload). Já o WAF opera na camada de aplicação (Camada 7), encerrando a sessão HTTP como proxy reverso e analisando sintática e semanticamente URIs, métodos, cabeçalhos, parâmetros e corpos de requisição contra regras de segurança como o OWASP CRS.

### 2. Por que a requisição pode ser bloqueada mesmo com a porta 80 aberta?

Porque abrir a porta TCP 80 apenas autoriza o estabelecimento da conexão de transporte até o servidor web. Uma vez que o handshake TCP é concluído, a requisição HTTP trafega dentro dessa sessão válida e passa pela inspeção de Camada 7 do WAF. Ao identificar assinaturas maliciosas (como SQLi ou XSS) no payload HTTP, o ModSecurity bloqueia a transação e devolve HTTP 403 Forbidden sem precisar fechar a porta 80 para os demais usuários.

### 3. O que o WAF consegue observar que o iptables não observa?

O WAF enxerga a estrutura semântica completa do protocolo HTTP/HTTPS: métodos (GET, POST), caminhos (URIs), parâmetros de consulta (query strings), cabeçalhos (Host, User-Agent, Cookie), codificações percentuais (URL encoding, como %2e%2e%2f) e o corpo das requisições, elementos invisíveis ao iptables tradicional, que se restringe aos cabeçalhos IP, TCP/UDP e ICMP.

### 4. Qual foi o comportamento do ambiente diante de tráfego legítimo?

Diante de requisições normais (como GET / sem parâmetros maliciosos), o WAF validou o conteúdo contra o OWASP CRS sem atingir o limiar de bloqueio, encaminhou o pedido ao servidor backend (192.168.20.10) e entregou a página HTML ao cliente com status HTTP/1.1 200 OK, registrando o acesso normalmente no /var/log/nginx/access.log.

### 5. Qual foi o comportamento do ambiente diante de tráfego suspeito?

Diante dos padrões de SQL Injection (?id=1' OR '1'='1), XSS (?q=<script>alert(1)</script>) e Path Traversal codificado (?file=%2e%2e%2f...), o motor ModSecurity/OWASP CRS detectou as anomalias e bloqueou as requisições antes que atingissem o servidor interno, respondendo HTTP/1.1 403 Forbidden. Já no Path Traversal direto na URI (/../../../etc/passwd), o próprio parser HTTP do Nginx rejeitou a requisição malformada com HTTP/1.1 400 Bad Request.

### 6. O que os logs do Nginx mostram?

O arquivo /var/log/nginx/access.log registra a visão resumida de cada transação HTTP: endereço IP de origem (192.168.10.10), data e hora exata, método e recurso solicitado, código de status HTTP retornado (200 para requisições permitidas, 400 para requisições malformadas e 403 para bloqueios do WAF), tamanho da resposta em bytes e o campo User-Agent.

### 7. O que os logs do ModSecurity mostram?

O log de auditoria (/var/log/modsec_audit.log) fornece a análise forense detalhada de cada transação interceptada, dividida em seções (A, B, E, F, H): identificadores únicos da transação, endereços e portas de origem/destino, cabeçalhos e corpo completos da requisição, resposta gerada, identificadores exatos das regras OWASP CRS acionadas (como id 920350), mensagens descritivas, severidade e pontuação de anomalia acumulada.

### 8. Um bloqueio HTTP significa necessariamente falha da rede?

Explique. Não. Códigos de erro HTTP como 403 Forbidden ou 400 Bad Request comprovam justamente que a infraestrutura de rede (Camadas 1 a 4) está funcionando perfeitamente: houve resolução de rota, handshake TCP concluído na porta 80, processamento pelo servidor proxy e entrega de uma resposta HTTP válida ao cliente. O bloqueio é uma decisão intencional de segurança na Camada 7.

### 9. O WAF substitui a necessidade de correção de vulnerabilidade na aplicação?

Explique. Não. O WAF atua como uma camada compensatória de mitigação perimetral (virtual patching), reduzindo a superfície de exposição contra ataques conhecidos e varreduras automatizadas, mas não corrige a falha lógica no código-fonte da aplicação. Técnicas avançadas de evasão ou falhas de lógica de negócio podem contornar assinaturas genéricas, tornando indispensável o desenvolvimento seguro, a validação rigorosa de entradas e o uso de consultas parametrizadas no backend.

### 10. Qual foi a principal evidência prática de que o WAF atua na camada de aplicação?

A principal evidência prática foi o fato de requisições originadas do mesmo IP (192.168.10.10), destinadas ao mesmo servidor (192.168.10.1) e utilizando exatamente a mesma porta TCP 80 receberem tratamentos opostos exclusivamente em função do texto contido na URI e nos parâmetros GET: requisições limpas receberam HTTP 200 OK, enquanto requisições contendo payloads de SQLi, XSS ou Path Traversal codificado foram barradas com HTTP 403 Forbidden.

## 6. Conclusão

A execução dos testes controlados no ambiente Nginx + ModSecurity + OWASP CRS permitiu comprovar na prática a atuação de um Web Application Firewall na camada de aplicação. Observou-se que a liberação da porta TCP 80 e o funcionamento normal da rede não impedem que o WAF inspecione o conteúdo semântico das requisições HTTP e bloqueie padrões de SQL Injection, Cross-Site Scripting e Path Traversal com respostas HTTP 403 Forbidden. A correlação entre o access.log do Nginx e o modsec_audit.log do ModSecurity demonstrou a importância da auditoria detalhada para investigação forense de incidentes e ajuste fino de regras, consolidando a distinção prática entre permitir uma conexão de rede e autorizar uma requisição web. 