# Laboratório 12 — Implementação de WAF com ModSecurity e OWASP CRS

> Disciplina: ENE0025 - Protocolos de Transporte e Roteamento (UnB) · Prof. Dr. Laerte Peotta de Melo
> Roteiro de referência: [peotta/PTR](https://github.com/peotta/PTR)
> [⬅ Voltar ao README](../README.md)

---

**Aluno:** Lucas de Souza Viegas

## 1. Objetivo

Transformar uma máquina Linux posicionada entre um cliente e um servidor web interno em um Web Application Firewall (WAF) operando como proxy reverso, usando Nginx integrado ao ModSecurity e ao OWASP Core Rule Set (CRS). O serviço interno é publicado de forma controlada pelo WAF, mantendo `net.ipv4.ip_forward = 0` e validando o fluxo HTTP legítimo com os registros de auditoria.

## 2. Topologia e endereçamento

Três hosts Ubuntu Server no PNetLab (Cliente-Web, WAF-Proxy e Web-Interno). O WAF-Proxy liga a rede externa (192.168.10.0/24, `ens3`/e0) à rede interna (192.168.20.0/24, `ens4`/e1). Com o encaminhamento L3 desabilitado, toda a comunicação passa pelo proxy reverso na camada de aplicação.

![Figura](../assets/lab12/topologia.png)

*Figura 1 — Topologia no PNetLab.*

| Dispositivo | Interface (PNetLab / SO) | Endereço IP | Máscara | Gateway / Função |
|---|---|---|---|---|
| Cliente-Web | e0 / ens3 | 192.168.10.10 | /24 | 192.168.10.1 |
| WAF-Proxy | e0 / ens3 | 192.168.10.1 | /24 | Face externa, escuta HTTP :80 |
| WAF-Proxy | e1 / ens4 | 192.168.20.1 | /24 | Face interna, upstream |
| Web-Interno | e0 / ens3 | 192.168.20.10 | /24 | 192.168.20.1 (backend HTTP :80) |

## 3. Configuração dos nós

### Cliente-Web (192.168.10.10/24)

```bash
sudo ip addr add 192.168.10.10/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 192.168.10.1
```

![Figura](../assets/lab12/cliente-web.png)

*Figura 2 — Endereçamento e rota padrão do Cliente-Web.*

### Web-Interno / backend (192.168.20.10/24)

Nginx na porta 80 com página própria e `iptables` local aceitando HTTP somente a partir do WAF (192.168.20.1).

```bash
sudo ip addr add 192.168.20.10/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 192.168.20.1
echo "<h1>Servidor Backend - Lab 12 OK</h1>" | sudo tee /var/www/html/index.html
sudo iptables -A INPUT -p tcp --dport 80 -s 192.168.20.1 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo systemctl restart nginx
```

![Figura](../assets/lab12/web-interno.png)

*Figura 3 — Configuração do Web-Interno e regras de iptables.*

![Figura](../assets/lab12/backend-index.png)

*Figura 4 — Página do backend.*

### WAF-Proxy: Nginx, ModSecurity e OWASP CRS

Pacotes instalados: `nginx`, `libnginx-mod-http-modsecurity` e `modsecurity-crs`. Motor em modo de bloqueio (`SecRuleEngine On`).

```bash
sudo ip addr add 192.168.10.1/24 dev ens3
sudo ip addr add 192.168.20.1/24 dev ens4
sudo sysctl -w net.ipv4.ip_forward=0
```

`/etc/nginx/modsec/main.conf`:

```
Include /etc/nginx/modsec/modsecurity.conf
Include /etc/modsecurity/crs/crs-setup.conf
Include /usr/share/modsecurity-crs/rules/*.conf
```

`/etc/nginx/sites-available/default`:

```nginx
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
location / {
    proxy_pass http://192.168.20.10;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

![Figura](../assets/lab12/waf-ips.png)

*Figura 5 — Interfaces do WAF-Proxy, ip_forward = 0 e nginx -t.*

## 4. Fluxo Cliente → WAF → Servidor Web

1. **Sessão externa:** o cliente abre TCP/80 com 192.168.10.1 e envia `GET /`.
2. **Inspeção L7:** o Nginx aciona o ModSecurity, que avalia método, URI, cabeçalhos, parâmetros e payload contra as 914 regras do CRS.
3. **Sessão interna:** requisição legítima gera nova conexão a partir de 192.168.20.1 para 192.168.20.10:80, preservando `X-Real-IP` e `X-Forwarded-For`.
4. **Retorno:** o WAF entrega o `HTTP 200 OK` ao cliente, ocultando a topologia do backend.

### Firewall tradicional × stateful × WAF

| Modelo / Lab | Camadas | Mecanismo | Limitação / alcance |
|---|---|---|---|
| Stateless (Lab 10, iptables) | 3 e 4 | Avalia cada pacote isolado por IP, protocolo e portas; exige regras de ida e volta | Não rastreia sessões nem vê o conteúdo HTTP; exige `ip_forward=1` |
| Stateful (Lab 11, conntrack) | 3 e 4 com tabela de estados | NEW/ESTABLISHED/RELATED; libera o retorno automaticamente | Libera qualquer payload na porta 80 permitida |
| WAF (Lab 12, ModSecurity + CRS) | 7 (HTTP/HTTPS) | Proxy reverso que termina a conexão e inspeciona a semântica HTTP | Bloqueia SQLi, XSS e Path Traversal com a porta 80 aberta e oculta o servidor interno |

## 5. Evidências de verificação

| Comando | Dispositivo | Resultado |
|---|---|---|
| `ip -br addr` / `ip route` | Cliente-Web | ens3 UP com 192.168.10.10/24 e default via 192.168.10.1 |
| `ip -br addr` / `iptables` / nginx | Web-Interno | ens3 UP com 192.168.20.10/24, INPUT restrito a 192.168.20.1, Nginx ativo |
| `ip -br addr` / `sysctl` / `nginx -t` | WAF-Proxy | ens3 e ens4 corretas, ip_forward=0, ModSecurity-nginx v1.0.3 com 914 regras (syntax is ok) |
| `curl -i http://192.168.10.1` | Cliente-Web | `HTTP/1.1 200 OK` por nginx/1.24.0 com o HTML do backend |
| `tail -n 20 /var/log/nginx/access.log` | WAF-Proxy | Acessos de 192.168.10.10 com 200 (e um 502 inicial antes de o backend subir) |

### Validação do Nginx e do ModSecurity / CRS

```
nginx: [notice] ModSecurity-nginx v1.0.3 (rules loaded inline/local/remote: 0/914/0)
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

![Figura](../assets/lab12/nginx-t.png)

*Figura 6 — nginx -t com 914 regras carregadas.*

### Acesso do cliente via WAF

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 34

<h1>Servidor Web Interno OK</h1>
```

![Figura](../assets/lab12/curl-200.png)

*Figura 7 — curl -i http://192.168.10.1 retornando 200 OK.*

### Logs

O `access.log` mostra primeiro um 502 (15:46:18, backend ainda reiniciando) e depois dois 200 (15:52:15 e 15:52:21). Como o tráfego foi só legítimo, `/var/log/modsec_audit.log` não registrou bloqueios.

```
192.168.10.10 - - [28/Nov/2026:15:46:18 +0000] "GET / HTTP/1.1" 502 568 "-" "curl/8.5.0"
192.168.10.10 - - [28/Nov/2026:15:52:15 +0000] "GET / HTTP/1.1" 200 34 "-" "curl/8.5.0"
192.168.10.10 - - [28/Nov/2026:15:52:21 +0000] "GET / HTTP/1.1" 200 34 "-" "curl/8.5.0"
```

![Figura](../assets/lab12/access-log.png)

*Figura 8 — access.log do WAF-Proxy.*

## 6. Questões para análise

### 1. Qual é a diferença principal entre um firewall de filtragem de pacotes (Labs 10 e 11) e um Web Application Firewall (WAF)?

Enquanto os firewalls de filtragem de pacotes (stateless no Lab 10 e stateful no Lab 11) operam nas camadas 3 e 4 do modelo OSI tomando decisões baseadas apenas em endereços IP, protocolos, portas e estados de conexão TCP/UDP, o WAF opera na camada 7 (Aplicação). Ele compreende a semântica do protocolo HTTP/HTTPS e inspeciona profundamente o conteúdo das requisições — como URIs, métodos, cabeçalhos, cookies e parâmetros de formulários — para identificar e bloquear padrões de ataques web (como SQL Injection e Cross-Site Scripting) mesmo quando o tráfego utiliza uma porta legitimamente aberta, como a porta 80.

### 2. Por que o encaminhamento IP (ip_forward) não precisa estar ativado neste laboratório?

Porque o WAF-Proxy não atua como um roteador de camada 3 encaminhando pacotes IP diretamente entre as sub-redes 192.168.10.0/24 e 192.168.20.0/

### 24. Em vez disso, ele opera como um proxy reverso na camada de aplicação: o Cliente-Web encerra sua conexão TCP na interface externa do WAF (192.168.10.1), e o próprio processo do Nginx estabelece uma segunda conexão TCP independente a partir de sua interface interna (192.168.20.1) rumo ao servidor backend (192.168.20.10). Manter net.ipv4.ip_forward=0 reforça o isolamento, impedindo que qualquer pacote contorne o proxy reverso via roteamento IP.?



### 3. Qual é o papel do Nginx como proxy reverso nessa arquitetura?

O Nginx funciona como ponto único de entrada (intermediário reverso) para a aplicação web publicada. Ele recebe as solicitações dos clientes externos, submete cada requisição à inspeção do módulo ModSecurity antes de repassá-la ao servidor interno, encaminha apenas o tráfego validado ao backend, oculta o endereço IP real e a arquitetura interna do servidor web (que fica protegido em uma rede isolada) e devolve a resposta HTTP ao cliente.

### 4. O que é o ModSecurity e qual é sua função no WAF?

O ModSecurity é um motor de firewall de aplicação web (WAF engine) de código aberto integrado ao servidor web (neste caso, via conector libnginx-mod-http-modsecurity). Sua função é interceptar as transações HTTP em tempo real, decodificar e normalizar os dados da requisição e da resposta, avaliá-los contra um conjunto de regras de segurança configuradas e executar a ação definida (registrar em log de auditoria, permitir ou bloquear com erro HTTP 403) conforme a política estabelecida (SecRuleEngine On).

### 5. Qual é a função do OWASP Core Rule Set (CRS) quando integrado ao ModSecurity?

O OWASP Core Rule Set (CRS) fornece um conjunto genérico, padronizado e amplamente testado de regras de detecção de ameaças para o ModSecurity (no laboratório, 914 regras carregadas). Como o ModSecurity sozinho é apenas o motor de execução, o CRS oferece a inteligência pronta para identificar as principais vulnerabilidades da lista OWASP Top 10 — incluindo SQL Injection (SQLi), Cross-Site Scripting (XSS), Local/Remote File Inclusion (LFI/RFI) e execução remota de código — calculando pontuações de anomalia sem exigir que o administrador escreva assinaturas do zero.

### 6. Por que o cliente envia a requisição para 192.168.10.1 em vez de acessar diretamente 192.168.20.10?

Por razões de segurança, isolamento de rede e controle centralizado. O servidor backend (192.168.20.10) reside em uma rede interna não roteável diretamente a partir do cliente (ip_forward=0 no WAF) e protegida por firewall local que só aceita conexões vindas de 192.168.20.

### 1. Ao apontar o cliente para o IP público/externo do WAF (192.168.10.1), garante-se que 100% do tráfego destinado à aplicação passe obrigatoriamente pela inspeção HTTP do ModSecurity e oculta-se a infraestrutura real do servidor interno.?



### 7. Que informações úteis os logs do Nginx e do ModSecurity fornecem para administração e diagnóstico?

Os logs de acesso do Nginx (/var/log/nginx/access.log) registram o IP de origem do cliente, data/hora, método e URI solicitados, código de status HTTP retornado (permitindo distinguir falhas de upstream como 502 Bad Gateway de acessos bem-sucedidos 200 OK ou bloqueios 403 Forbidden) e o User- Agent. Já os logs de erro do Nginx e de auditoria do ModSecurity (/var/log/modsec_audit.log) fornecem o diagnóstico detalhado das regras acionadas (ID da regra CRS), o trecho exato da requisição que disparou a assinatura, a pontuação de anomalia e falhas de comunicação com o backend, sendo essenciais para investigar incidentes e ajustar falsos positivos.

### 8. Por que uma porta TCP aberta (como a porta 80) não significa necessariamente que a aplicação está protegida?

Porque firewalls de camada 3 e 4 apenas verificam se a porta de destino está autorizada a receber conexões; uma vez que a porta 80 é liberada para permitir o acesso público ao site, todo o conteúdo transportado dentro do protocolo HTTP passa livremente até a aplicação. Atacantes exploram justamente portas legítimas abertas para enviar cargas maliciosas na camada de aplicação (como injeção de comandos SQL ou scripts XSS), razão pela qual a proteção efetiva exige inspeção de camada 7 por meio de um WAF.

### 9. Em um ambiente real de produção, que cuidados adicionais seriam importantes ao implantar um WAF?

Em produção, é fundamental: (a) habilitar HTTPS/TLS no WAF para inspecionar tráfego criptografado e proteger os dados em trânsito; (b) realizar um período inicial em modo apenas de detecção (DetectionOnly) e efetuar o tuning das regras do OWASP CRS para eliminar falsos positivos antes de ativar o bloqueio definitivo; (c) aplicar limitação de taxa (rate limiting) contra força bruta e DDoS de camada 7; (d) manter as regras do CRS e o sistema operacional constantemente atualizados; e (e) configurar alta disponibilidade e rotação/centralização segura dos logs de auditoria.

## 7. Conclusão

Com a implantação do Nginx em modo de proxy reverso integrado ao ModSecurity e ao OWASP Core Rule Set (914 regras ativas), o cenário proposto foi concluído com sucesso. A arquitetura validou na prática como o WAF atua na camada de aplicação para inspecionar o tráfego HTTP e proteger um servidor web isolado em rede interna, complementando os mecanismos de filtragem de pacotes stateless e stateful estudados anteriormente. Os testes de acesso legítimo a partir do Cliente-Web retornaram HTTP 200 OK e foram devidamente auditados nos logs do sistema, preparando a infraestrutura para os testes de exploração e bloqueio de ataques previstos na continuidade da disciplina. 