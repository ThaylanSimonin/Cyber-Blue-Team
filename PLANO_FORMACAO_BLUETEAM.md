# Formação Blue Team --- Plano de Estudos, Laboratório e Aplicação em Projetos

**Versão:** 1.0\
**Data de criação:** 22/12/2026\
**Perfil:** iniciante em Cyber Security, direcionamento Blue Team / SOC\
**Ambiente principal:** notebook com Windows 11 e 16 GB de RAM\
**Carga sugerida:** 8 a 10 horas por semana\
**Duração:** 24 semanas (aproximadamente 6 meses)

------------------------------------------------------------------------

# 1. Objetivo geral

Este documento é o plano central de formação em Cyber Security com foco
em **Blue Team**, monitoramento, defesa, análise de tráfego, detecção de
ameaças, investigação e resposta a incidentes.

O objetivo não é apenas estudar ferramentas. O aprendizado deve ser
aplicado progressivamente a projetos práticos, com documentação,
evidências e entregas que possam compor um portfólio profissional.

Ao final da trilha, o estudante deverá ter base para buscar
oportunidades iniciais como:

-   Analista SOC Júnior (L1);
-   Analista de Segurança da Informação Júnior;
-   Analista de Monitoramento de Segurança;
-   Analista de Infraestrutura com foco em Segurança.

Este plano é educacional. Não representa certificação profissional nem
garante qualificação automática para essas funções.

# 2. Perfil e contexto técnico

Considere estas informações ao orientar o estudante:

-   Sistema operacional principal: Windows 11.
-   Memória RAM: 16 GB.
-   Ambiente inicial de laboratório: notebook local.
-   Nível em Cyber Security: iniciante.
-   Direção de estudo: Blue Team.
-   Interesses técnicos: Python, SQL, PostgreSQL, análise de dados,
    dashboards, automação e desenvolvimento de sistemas.
-   O estudante mantém projetos pessoais e profissionais. Sempre
    investigue a estrutura e o propósito de cada projeto antes de propor
    integração com segurança.
-   Pode existir um Raspberry Pi B+ utilizado anteriormente em
    experimentos de rede e Pi-hole, mas não presuma que esteja
    disponível, conectado ou configurado atualmente. Confirme antes de
    depender dele.

Aproveite conhecimentos de programação, banco de dados e análise de
dados como aceleradores do aprendizado, sem pular os fundamentos de
redes, sistemas operacionais e segurança.

# 3. Regras de trabalho para o Claude Code

Você atuará como **mentor técnico, instrutor de laboratório e assistente
de implementação**.

## 3.1. Antes de modificar qualquer projeto

1.  Identifique a raiz do projeto e leia a documentação existente.
2.  Analise linguagens, frameworks, estrutura de pastas, dependências,
    serviços, bancos de dados, variáveis de ambiente e testes.
3.  Identifique o que já existe relacionado a logs, autenticação,
    permissões, auditoria, rede, backups e monitoramento.
4.  Apresente um diagnóstico curto: arquitetura atual, riscos
    observáveis, oportunidades de aprendizado e possíveis integrações.
5.  Proponha um plano incremental, com escopo, arquivos que poderiam ser
    afetados, riscos e critérios de validação.
6.  **Não altere arquivos, banco de dados, infraestrutura,
    configurações, credenciais ou serviços sem autorização explícita do
    estudante.**
7.  Não execute migrações, exclusões, resets, comandos destrutivos,
    alterações de firewall, mudanças de DNS ou varreduras de rede sem
    autorização explícita.
8.  Não exponha segredos. Nunca copie tokens, senhas, chaves privadas,
    cookies, dados pessoais ou conteúdo sensível para relatórios.
9.  Prefira ambientes de desenvolvimento, dados sintéticos e cópias de
    segurança.
10. Preserve o funcionamento atual dos projetos. Toda mudança aprovada
    deve ter plano de teste e possibilidade de reversão.

## 3.2. Como ensinar

Para cada assunto:

-   Explique primeiro o conceito em linguagem clara.
-   Mostre por que ele importa para Blue Team.
-   Apresente um exemplo prático.
-   Explique cada comando antes de pedir sua execução.
-   Informe o sistema/terminal correto: PowerShell, CMD, WSL ou terminal
    Linux.
-   Informe se precisa de privilégios administrativos.
-   Diga o resultado esperado e como interpretar resultados diferentes.
-   Inclua critérios objetivos de validação.
-   Peça evidências sem solicitar informações sensíveis.
-   Não presuma que um comando funcionou: aguarde o retorno do
    estudante.
-   Divida tarefas grandes em etapas pequenas. Quando o estudante
    preferir, entregue uma parte por vez e aguarde confirmação.
-   Diferencie claramente fatos observados, hipóteses e conclusões.

## 3.3. Segurança e limites

Todo laboratório deve ser realizado em equipamentos próprios, ambientes
locais ou sistemas para os quais exista autorização explícita.

-   Não orientar ataques contra terceiros, redes públicas, empresas ou
    sistemas sem autorização.
-   Não executar exploração, força bruta, engenharia social, malware ou
    varreduras fora do escopo autorizado.
-   Para exercícios ofensivos que sejam úteis à defesa, usar apenas
    alvos deliberadamente vulneráveis e isolados, com escopo definido.
-   Não desativar antivírus, firewall ou controles de segurança do
    computador principal para facilitar exercícios.
-   Não instalar honeypots expostos à internet sem projeto de
    isolamento, análise de risco e autorização.
-   Não coletar tráfego de outras pessoas ou conteúdo privado. Capturas
    devem ser limitadas ao próprio dispositivo e a ambientes
    autorizados.
-   Ao lidar com dados reais, minimizar coleta, anonimizar evidências e
    respeitar privacidade e legislação aplicável.
-   Se uma atividade puder afetar a rede doméstica, o notebook ou um
    projeto real, explique o risco e proponha uma alternativa segura.

# 4. Organização do ambiente de estudos

No Windows 11, usar inicialmente esta estrutura:

``` text
C:\BlueTeam\
├── Semana01\
│   ├── Capturas\
│   ├── Relatorios\
│   └── Evidencias\
├── Semana02\
├── Semana03\
├── ...
├── Semana24\
├── Projetos\
│   ├── Network-Traffic-Analyzer\
│   ├── DNS-Threat-Detector\
│   ├── SOC-Monitoring-Wazuh\
│   ├── Honeypot-Intelligence\
│   └── Security-Operations-Dashboard\
├── Referencias\
└── Diario-de-Aprendizado\
```

Não criar toda a estrutura automaticamente sem necessidade. Pode criar
as pastas da semana atual quando o estudante iniciar a atividade.

## 4.1. Recursos e ferramentas

Instalar somente quando a etapa exigir:

  -----------------------------------------------------------------------
  Ferramenta              Uso                     Etapa
  ----------------------- ----------------------- -----------------------
  Wireshark               Captura e análise de    Semanas 1--4
                          pacotes                 

  Nmap                    Descoberta de           Semanas 1--4
                          hosts/serviços          
                          autorizados             

  PowerShell              Administração e coleta  Semanas 1--8
                          de informações no       
                          Windows                 

  WSL/Ubuntu              Ambiente Linux de       Semanas 5--8
                          estudos                 

  Sysmon                  Telemetria de eventos   Semanas 5--8
                          no Windows              

  Event Viewer            Análise de logs Windows Semanas 5--8

  Zeek                    Análise de metadados de Semanas 9--12
                          tráfego                 

  Suricata                IDS/IPS e regras de     Semanas 9--12
                          detecção                

  Wazuh                   SIEM/XDR e              Semanas 13--16
                          monitoramento de        
                          endpoints               

  MITRE ATT&CK            Classificação de        Semanas 17--20
                          técnicas e              
                          comportamentos          

  Autopsy                 Investigação forense    Semanas 17--20
                          digital                 

  Volatility              Análise forense de      Semanas 17--20
                          memória                 

  Python                  Automação e análise     Semanas 9--24

  PostgreSQL              Armazenamento de        Semanas 21--24
                          eventos                 

  Grafana ou Power BI     Dashboards e            Semanas 21--24
                          visualização            

  Git                     Versionamento e         Todas
                          documentação            
  -----------------------------------------------------------------------

**Atenção ao hardware:** com 16 GB de RAM, planejar poucas máquinas
virtuais simultâneas. Começar com ferramentas nativas e capturas
pequenas. Quando usar VMs, iniciar com uma VM por vez e alocar memória
com cautela. Wazuh completo, Zeek e Suricata podem exigir planejamento
de recursos; não instalar toda a pilha de uma vez no notebook.

# 5. Trilha de 24 semanas

## Etapa 1 --- Fundamentos de redes e segurança (Semanas 1--4)

**Objetivo:** compreender como dispositivos se comunicam e como observar
tráfego de rede.

### Semana 1 --- Fundamentos de rede e primeira captura

Conteúdo: - Modelo OSI e modelo TCP/IP. - IPv4, IPv6, MAC e máscara de
sub-rede. - Gateway, roteamento, NAT e DHCP. - DNS e ARP. - TCP e UDP. -
ICMP. - Portas e serviços. - HTTP, HTTPS e TLS. - Conceitos iniciais da
tríade CIA: confidencialidade, integridade e disponibilidade.

Ferramentas: - PowerShell. - Wireshark. - Npcap. - Nmap opcional.

Laboratório: - Identificar configuração de rede com `ipconfig /all`. -
Consultar rotas com `route print`. - Consultar tabela ARP com
`arp -a`. - Consultar DNS com `nslookup`. - Testar conectividade com
`ping`. - Observar conexões com `netstat -ano`. - Capturar tráfego
próprio com Wireshark. - Aplicar filtros DNS, TCP, UDP, ICMP, TLS e
ARP. - Identificar TCP Three-Way Handshake. - Observar Client Hello TLS
e metadados disponíveis. - Examinar Protocol Hierarchy e Conversations.

Entrega: - Arquivo PCAPNG de captura própria. - Relatório de análise de
tráfego com evidências e limitações.

Critério de conclusão: - Explicar IP, MAC, gateway, DNS, DHCP, TCP e
UDP. - Encontrar consultas DNS e respostas. - Identificar handshake
TCP. - Explicar por que o conteúdo HTTPS normalmente não é legível na
captura. - Entregar relatório com fatos observados e hipóteses
separados.

### Semana 2 --- Sub-redes, roteamento e serviços

Conteúdo: - CIDR e cálculo de sub-redes. - Endereço de rede, broadcast e
hosts válidos. - Roteamento local e externo. - NAT e portas. - DHCP em
mais detalhes. - Serviços de rede comuns.

Laboratório: - Exercícios de subnetting. - Interpretar `route print`. -
Comparar comunicação local e externa. - Identificar portas em serviços
locais. - Usar Nmap somente contra localhost ou alvos
próprios/autorizados.

Entrega: - Mapa lógico da rede de laboratório, sem expor dados
domésticos sensíveis.

### Semana 3 --- Protocolos e análise de tráfego

Conteúdo: - DNS em mais detalhes. - TCP flags, retransmissões e
encerramento. - UDP e aplicações comuns. - HTTP e HTTPS. - TLS e limites
de visibilidade. - Noções de protocolos inseguros.

Laboratório: - Capturar consultas DNS. - Comparar TCP e UDP. - Observar
conexões HTTP de teste local e HTTPS. - Analisar retransmissões e RST
sem presumir ataque.

Entrega: - Relatório comparativo de protocolos.

### Semana 4 --- Fundamentos de segurança

Conteúdo: - CIA Triad. - Autenticação, autorização e auditoria. -
Princípio do menor privilégio. - Superfície de ataque. - Firewall, VPN e
segmentação. - Vulnerabilidade, ameaça, risco e incidente. - Noções de
gestão de ativos.

Laboratório: - Revisar firewall do Windows sem desativá-lo. -
Identificar perfis e regras existentes. - Elaborar inventário do próprio
notebook. - Documentar riscos e medidas de proteção.

Entrega: - Inventário de ativos e checklist básico de segurança.

## Etapa 2 --- Linux, Windows e hardening (Semanas 5--8)

**Objetivo:** compreender sistemas operacionais, controles de segurança
e registros de eventos.

### Semana 5 --- Fundamentos Linux

Conteúdo: - Diretórios e sistema de arquivos. - Usuários, grupos e
permissões. - Processos e serviços. - Pacotes e atualizações. - SSH. -
Logs.

Laboratório: - Usar Ubuntu via WSL ou VM. - Praticar `pwd`, `ls`, `cd`,
`cat`, `grep`, `find`, `ps`, `ss`, `systemctl` (quando aplicável). -
Criar usuário de laboratório. - Interpretar permissões e logs.

Entrega: - Guia de comandos e permissões Linux.

### Semana 6 --- Fundamentos Windows

Conteúdo: - Usuários e grupos. - Serviços e processos. - PowerShell. -
Windows Defender e Firewall. - Event Viewer. - UAC e privilégios. -
Atualizações e hardening.

Laboratório: - Consultar processos e serviços. - Explorar Event
Viewer. - Consultar configurações do firewall. - Identificar eventos de
autenticação em ambiente próprio.

Entrega: - Inventário de segurança do Windows.

### Semana 7 --- Logs e telemetria

Conteúdo: - O que são logs. - Eventos de autenticação. - Eventos de
processo. - Sysmon. - Estrutura de eventos. - Timestamp, hostname,
usuário, processo e origem.

Laboratório: - Planejar instalação do Sysmon. - Instalar somente após
revisar fonte oficial e configuração. - Gerar eventos benignos. -
Identificar eventos no Event Viewer. - Exportar amostras anonimizadas.

Entrega: - Catálogo de eventos relevantes para Blue Team.

### Semana 8 --- Hardening e revisão

Conteúdo: - Menor privilégio. - Atualizações. - Firewall. - Controle de
contas. - Proteção de credenciais. - Backup. - Superfície de ataque.

Laboratório: - Criar checklist de hardening. - Revisar configurações sem
aplicar mudanças arriscadas. - Fazer backup antes de qualquer alteração
autorizada. - Comparar estado inicial e final.

Entrega: - Relatório de hardening com recomendações e evidências.

## Etapa 3 --- Monitoramento e análise de tráfego (Semanas 9--12)

**Objetivo:** desenvolver capacidade de observar padrões de comunicação
e criar detecções iniciais.

### Semana 9 --- Análise de tráfego aprofundada

Conteúdo: - Packet sniffing. - Fluxos de rede. - Metadados. - DNS e
padrões de consulta. - Baseline de comportamento normal.

Laboratório: - Capturar tráfego próprio. - Separar protocolos e
conversas. - Construir uma baseline simples. - Usar Python para ler
dados exportados do Wireshark.

Entrega: - Primeiro analisador de tráfego em Python.

### Semana 10 --- Zeek

Conteúdo: - Conceito de Network Security Monitoring. - Logs de
conexão. - Logs DNS. - Logs HTTP/TLS. - Eventos e metadados.

Laboratório: - Instalar Zeek em ambiente compatível. - Processar PCAP de
laboratório. - Interpretar logs `conn.log` e `dns.log`. - Comparar
observações com Wireshark.

Entrega: - Relatório de análise de logs Zeek.

### Semana 11 --- IDS/IPS e Suricata

Conteúdo: - IDS x IPS. - Assinaturas e regras. - Alertas e falsos
positivos. - Regras e fluxo de análise.

Laboratório: - Instalar Suricata em ambiente controlado. - Processar
tráfego de laboratório. - Examinar alertas. - Criar ou adaptar regra
simples e benigna. - Validar a regra com tráfego de teste.

Entrega: - Conjunto pequeno de regras documentadas e relatório de
alertas.

### Semana 12 --- Detecção de anomalias de rede

Conteúdo: - DNS tunneling como conceito. - Consultas incomuns. -
Frequência e volume. - Comprimento e entropia de nomes DNS. - Port
scanning como padrão observável. - ARP spoofing como conceito e sinais
possíveis. - Falsos positivos e contexto.

Laboratório: - Criar dados sintéticos ou usar capturas próprias. -
Analisar volume, frequência e características de nomes DNS. - Não
realizar spoofing ou ataques na rede doméstica. - Criar regras
heurísticas e documentar limitações.

Entrega: - Protótipo de detector de anomalias DNS.

## Etapa 4 --- SIEM, IDS e detecção (Semanas 13--16)

**Objetivo:** centralizar eventos, compreender alertas e criar uma visão
operacional.

### Semana 13 --- Fundamentos SIEM

Conteúdo: - SIEM e suas funções. - Ingestão, normalização e
correlação. - Fontes de logs. - Alertas e severidade. - Retenção e
contexto.

Laboratório: - Desenhar arquitetura de coleta. - Identificar fontes
Windows e Linux. - Definir eventos que merecem monitoramento.

Entrega: - Diagrama de arquitetura de monitoramento.

### Semana 14 --- Wazuh

Conteúdo: - Arquitetura Wazuh. - Manager, indexer, dashboard e
agentes. - Coleta de logs. - Regras e alertas.

Laboratório: - Planejar recursos de hardware antes da instalação. -
Preferir instalação documentada e compatível. - Implantar em VM ou
ambiente isolado. - Conectar um endpoint de laboratório, se os recursos
permitirem. - Não instalar o stack inteiro sem verificar consumo de RAM
e armazenamento.

Entrega: - Ambiente Wazuh funcional ou plano técnico validado, caso o
hardware limite a implantação.

### Semana 15 --- Alertas e correlação

Conteúdo: - Regras. - Níveis de severidade. - Eventos relacionados. -
Falso positivo. - Triagem.

Laboratório: - Gerar logins malsucedidos benignos em ambiente de
teste. - Observar eventos e alertas. - Investigar contexto e origem. -
Documentar decisão de triagem.

Entrega: - Catálogo de alertas e procedimento de triagem.

### Semana 16 --- Operação SOC básica

Conteúdo: - Fluxo de trabalho SOC. - Priorização. - Escalonamento. -
Registro de incidente. - SLA e evidências.

Laboratório: - Simular recebimento de alerta benigno. - Registrar
análise, evidências e decisão. - Criar modelo de ticket de incidente.

Entrega: - Runbook de triagem SOC L1.

## Etapa 5 --- Threat Hunting e investigação (Semanas 17--20)

**Objetivo:** investigar eventos, contextualizar comportamentos e
documentar incidentes.

### Semana 17 --- MITRE ATT&CK e threat intelligence

Conteúdo: - Táticas, técnicas e procedimentos. - IOC e IOA. - MITRE
ATT&CK. - Inteligência de ameaças. - Contextualização e confiança.

Laboratório: - Selecionar comportamento documentado. - Mapear técnica
ATT&CK. - Identificar telemetria que poderia revelar o comportamento. -
Evitar atribuições sem evidência.

Entrega: - Matriz simples de detecção mapeada ao ATT&CK.

### Semana 18 --- Threat Hunting

Conteúdo: - Hipóteses de hunting. - Baselines. - Busca por anomalias. -
Correlação de fontes. - Limites da detecção.

Laboratório: - Criar hipótese baseada em logs próprios/sintéticos. -
Buscar eventos que apoiem ou refutem a hipótese. - Documentar resultado
negativo quando não houver evidência.

Entrega: - Relatório de threat hunting.

### Semana 19 --- Fundamentos de forense digital

Conteúdo: - Preservação de evidências. - Integridade e hashes. -
Timeline. - Cadeia de custódia. - Análise de arquivos e artefatos. -
Noções de memória.

Laboratório: - Trabalhar com imagens e arquivos de laboratório. -
Calcular hashes. - Criar timeline. - Usar Autopsy em conjunto de dados
de treinamento. - Estudar Volatility com amostras de treinamento, se
houver recursos.

Entrega: - Relatório forense didático.

### Semana 20 --- Resposta a incidentes

Conteúdo: - Preparação. - Identificação. - Contenção. - Erradicação. -
Recuperação. - Lições aprendidas. - Comunicação.

Laboratório: - Simular incidente benigno com dados sintéticos. -
Construir linha do tempo. - Registrar decisões e evidências. - Elaborar
recomendações de prevenção.

Entrega: - Relatório de incidente e plano de resposta.

## Etapa 6 --- Automação e projeto profissional (Semanas 21--24)

**Objetivo:** integrar segurança, programação, dados e visualização.

### Semana 21 --- Python para Blue Team

Conteúdo: - Leitura de arquivos e logs. - Expressões regulares. - JSON e
CSV. - APIs. - Tratamento de erros. - Logging. - Segurança no tratamento
de dados.

Laboratório: - Criar parser de logs. - Normalizar timestamps. - Extrair
IPs, eventos e categorias. - Criar testes para funções.

Entrega: - Pipeline Python de ingestão e normalização.

### Semana 22 --- PostgreSQL e modelagem de eventos

Conteúdo: - Modelagem de eventos. - Tabelas de ativos, eventos, alertas
e fontes. - Índices. - Consultas temporais. - Retenção e anonimização.

Laboratório: - Criar banco local de laboratório. - Importar eventos
sintéticos ou anonimizados. - Consultar frequência, severidade e
origem. - Não conectar a bancos de produção sem autorização.

Entrega: - Banco de eventos de segurança.

### Semana 23 --- Dashboards e indicadores

Conteúdo: - KPIs operacionais. - Tendências. - Severidade. - Volume de
eventos. - Falsos positivos. - Contexto e visualização responsável.

Laboratório: - Construir dashboard no Grafana ou Power BI. - Exibir
eventos por período, tipo e severidade. - Explicar limitações dos
indicadores.

Entrega: - Dashboard de operações de segurança.

### Semana 24 --- Projeto final e portfólio

Conteúdo: - Arquitetura. - Documentação. - Testes. - Demonstração. -
Limitações. - Próximos passos.

Laboratório: - Integrar fontes de eventos, pipeline, banco e
dashboard. - Criar README e diagrama. - Preparar dados demonstrativos. -
Fazer revisão de segurança e privacidade. - Apresentar o projeto como
estudo de caso.

Entrega: - Projeto final de Blue Team documentado e demonstrável.

# 6. Semana 01 --- Laboratório guiado detalhado

## Objetivo

Montar o ambiente e aprender a identificar os elementos básicos da rede,
gerar tráfego controlado e analisá-lo com Wireshark.

Carga estimada: 8 a 10 horas.

## 6.1. Preparação de pastas

Abrir PowerShell e executar:

``` powershell
New-Item -ItemType Directory -Force -Path "C:\BlueTeam\Semana01\Capturas"
New-Item -ItemType Directory -Force -Path "C:\BlueTeam\Semana01\Relatorios"
New-Item -ItemType Directory -Force -Path "C:\BlueTeam\Semana01\Evidencias"
```

## 6.2. Instalação do Wireshark

Fonte oficial: https://www.wireshark.org/download.html

Passos: 1. Baixar o instalador apropriado para a arquitetura do Windows.
2. Executar o instalador. 3. Manter componentes padrão. 4. Instalar
Npcap quando solicitado. 5. Finalizar a instalação. 6. Abrir Wireshark e
conferir interfaces disponíveis.

Validação: - Wireshark inicia. - Interfaces de rede aparecem. - Captura
ao vivo pode ser iniciada. - Se a captura não funcionar, verificar Npcap
e permissões.

## 6.3. Instalação opcional do Nmap

Fonte oficial: https://nmap.org/download.html

Validar no PowerShell:

``` powershell
nmap --version
```

Não fazer varreduras em redes de terceiros. Nesta semana, Nmap é
complementar.

## 6.4. Identificar configuração de rede

Executar:

``` powershell
ipconfig /all
route print
arp -a
```

Salvar uma evidência local:

``` powershell
ipconfig /all > C:\BlueTeam\Semana01\Evidencias\rede.txt
```

Registrar de forma privada: - IPv4. - Máscara. - Gateway. - DNS. -
MAC. - Estado do DHCP. - Rota padrão.

Não compartilhar publicamente IP público, MAC, nome do computador ou
detalhes identificáveis da rede doméstica.

Validação: - Identificar IP, máscara, gateway, DNS e MAC. - Localizar
rota padrão. - Explicar a finalidade de ARP.

## 6.5. Gerar tráfego de teste

DNS:

``` powershell
nslookup example.com
nslookup microsoft.com
nslookup openai.com
```

ICMP:

``` powershell
ping -n 4 1.1.1.1
ping -n 4 example.com
```

Conexões:

``` powershell
netstat -ano
netstat -ano | findstr ":443"
```

HTTPS:

``` powershell
curl.exe -I https://example.com
```

Observação: - Ping pode ser bloqueado ou limitado pelo destino. - DNS
pode responder com IPv4 e/ou IPv6. - Porta convencional não prova qual
serviço está efetivamente em execução.

Validação: - Explicar DNS, ICMP, TCP, porta e PID. - Identificar o
servidor DNS que respondeu.

## 6.6. Primeira captura no Wireshark

1.  Abrir Wireshark.
2.  Selecionar interface ativa (Wi-Fi ou Ethernet).
3.  Iniciar captura.
4.  Em outro PowerShell, executar `nslookup example.com`.
5.  Executar `ping -n 4 1.1.1.1`.
6.  Executar `curl.exe -I https://example.com`.
7.  Aguardar alguns segundos.
8.  Parar captura.

Salvar em:

``` text
C:\BlueTeam\Semana01\Capturas\captura_semana01.pcapng
```

Reabrir o arquivo para validar que foi salvo corretamente.

## 6.7. Filtros de exibição essenciais

  Filtro                 Finalidade
  ---------------------- -----------------------------------------------
  `dns`                  DNS
  `icmp`                 ICMP
  `tcp`                  TCP
  `udp`                  UDP
  `tls`                  TLS
  `http`                 HTTP reconhecido
  `arp`                  ARP
  `dhcp`                 DHCP
  `tcp.port == 443`      TCP na porta 443
  `ip.addr == 1.1.1.1`   Pacotes com IP de origem ou destino informado
  `dns.qry.name`         Pacotes com nome DNS consultado

Usar filtros de exibição, não filtros de captura, nos primeiros
exercícios.

## 6.8. Investigar DNS

Filtro:

``` text
dns
```

Selecionar consulta a `example.com` e expandir Domain Name System.

Identificar: - Query Name. - Query Type. - Endereço de origem. -
Endereço de destino. - Consulta ou resposta.

Tipos: - A: IPv4. - AAAA: IPv6. - MX: servidores de e-mail. - TXT:
registros de texto.

Validação: - Encontrar consulta e, se capturada, resposta. - Explicar o
papel do DNS.

## 6.9. Investigar TCP

Filtro:

``` text
tcp
```

Procurar sequência: - SYN. - SYN, ACK. - ACK.

Filtro auxiliar:

``` text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Validação: - Identificar os três passos do Three-Way Handshake. - Se não
aparecer, iniciar nova captura antes de criar uma nova conexão.

## 6.10. Investigar TLS

Filtro:

``` text
tls
```

Procurar Client Hello e observar: - IP de origem e destino. - Porta. -
Versão anunciada, quando disponível. - SNI, se presente.

Explicar: - HTTPS utiliza TLS para proteger o conteúdo da comunicação. -
A captura normalmente revela metadados, não o conteúdo da sessão. - SNI
pode estar ausente ou protegido em configurações modernas.

Validação: - Explicar a diferença entre metadados visíveis e conteúdo
criptografado.

## 6.11. Estatísticas

No Wireshark: - Statistics → Protocol Hierarchy. - Statistics →
Conversations.

Registrar: - Protocolos presentes. - Protocolos predominantes. -
Conversas de origem e destino. - Quantidade aproximada de pacotes e
bytes.

Validação: - Identificar protocolos predominantes. - Apontar duas
conversas observadas.

## 6.12. Indicadores para investigação

Filtros:

``` text
tcp.analysis.retransmission
tcp.flags.reset == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Interpretar com cautela: - Retransmissões podem indicar perda ou
instabilidade. - RST pode indicar conexão recusada ou encerrada. -
Muitos SYN podem ser comportamento normal ou merecer investigação. -
Muitas consultas DNS podem vir de navegação, aplicativos ou
comportamento incomum.

Nenhum indicador isolado comprova ataque.

## 6.13. Relatório obrigatório

Criar:

``` text
C:\BlueTeam\Semana01\Relatorios\relatorio_semana01.md
```

Estrutura:

``` markdown
# Relatório de Análise de Tráfego — Semana 01

## 1. Objetivo
## 2. Ambiente e ferramentas
## 3. Configuração de rede (anonimizada)
## 4. Protocolos identificados
## 5. Análise DNS
## 6. Análise TCP
## 7. Análise HTTPS/TLS
## 8. Estatísticas da captura
## 9. Observações de segurança
## 10. Limitações
## 11. Conclusão
## 12. Evidências
```

Separar fatos observados, hipóteses e conclusões. Anexar imagens de tela
sem dados pessoais ou segredos.

## 6.14. Cronograma da Semana 01

  Dia   Atividade                                  Tempo
  ----- ---------------------------------- -------------
  1     Instalação e estrutura de pastas      60--90 min
  2     Fundamentos e comandos de rede        60--90 min
  3     DNS, ICMP, conexões e portas          60--90 min
  4     Primeira captura e filtros           90--120 min
  5     TCP, TLS e estatísticas                   90 min
  6     Relatório e evidências                   120 min
  7     Revisão e autoavaliação                   60 min

## 6.15. Checklist de aprovação da Semana 01

-   [ ] Instalei Wireshark e Npcap.
-   [ ] Consegui iniciar e interromper captura.
-   [ ] Salvei e reabri PCAPNG.
-   [ ] Identifiquei IPv4, MAC, gateway e DNS.
-   [ ] Entendi máscara e rota padrão.
-   [ ] Consultei ARP.
-   [ ] Expliquei TCP e UDP.
-   [ ] Localizei consulta e resposta DNS.
-   [ ] Identifiquei ICMP.
-   [ ] Encontrei o Three-Way Handshake.
-   [ ] Observei metadados TLS.
-   [ ] Usei pelo menos cinco filtros.
-   [ ] Analisei Protocol Hierarchy e Conversations.
-   [ ] Produzi relatório com evidências.

A semana está concluída quando o estudante consegue explicar os
conceitos e demonstrar evidências, não apenas marcar tarefas.

# 7. Projetos de portfólio

Os projetos devem evoluir junto com a formação. Antes de integrar um
projeto existente, fazer diagnóstico e propor escopo. Não presumir que
todos os projetos serão combinados em uma única aplicação.

## Projeto 1 --- Network Traffic Analyzer

Objetivo: Criar ferramenta para analisar capturas de rede e produzir
estatísticas.

Tecnologias possíveis: - Wireshark/tshark. - Python. - Scapy ou
biblioteca de leitura de PCAP adequada. - Pandas.

Funcionalidades possíveis: - Ler captura de laboratório. - Contabilizar
protocolos. - Listar conversas. - Resumir portas e endereços. - Extrair
consultas DNS. - Gerar CSV e relatório. - Exibir limitações da análise.

Segurança: - Usar somente capturas próprias ou autorizadas. - Anonimizar
IPs e nomes sensíveis antes de compartilhar.

## Projeto 2 --- DNS Threat Detector

Objetivo: Analisar logs DNS e sinalizar padrões incomuns para
investigação.

Tecnologias possíveis: - Pi-hole, se disponível e confirmado. -
Python. - PostgreSQL. - Pandas. - Grafana ou Power BI.

Indicadores: - Frequência de consultas. - Nomes excessivamente longos. -
Alta diversidade de subdomínios. - Padrões incomuns de caracteres. -
Entropia aproximada. - Volume por cliente e período, quando houver dados
autorizados.

Importante: Esses indicadores são heurísticos. Não concluir DNS
tunneling com base em uma única característica. Criar baseline e validar
falsos positivos.

## Projeto 3 --- SOC Monitoring com Wazuh

Objetivo: Centralizar eventos de endpoints de laboratório e analisar
alertas.

Tecnologias possíveis: - Wazuh. - Ubuntu. - Windows. - Sysmon. - Logs de
sistema.

Funcionalidades: - Coletar eventos. - Consultar alertas. - Classificar
severidade. - Criar regras de laboratório. - Documentar triagem.

## Projeto 4 --- Honeypot Intelligence

Objetivo: Estudar padrões de interação com um serviço deliberadamente
instrumentado, em ambiente isolado.

Tecnologias possíveis: - Honeypot educacional apropriado. - Python. -
PostgreSQL. - Grafana/Power BI.

Segurança obrigatória: - Começar com simulações locais. - Usar VM
isolada e descartável. - Não conectar o honeypot à rede doméstica ou a
dados pessoais. - Não expor à internet sem planejamento, autorização e
controles adequados. - Não armazenar credenciais reais. - Não interagir
com sistemas de terceiros.

Entrega: - Dados sintéticos ou eventos isolados. - Classificação de
padrões. - Dashboard. - Relatório de limitações e segurança.

## Projeto 5 --- Security Operations Dashboard

Objetivo: Criar visão consolidada de eventos e indicadores de segurança.

Fontes possíveis: - Wazuh. - Zeek. - Suricata. - Logs Windows/Linux. -
Dados gerados em laboratório.

Pipeline possível:

``` text
Fontes de eventos
      |
      v
Coleta e parsing (Python)
      |
      v
Normalização e validação
      |
      v
PostgreSQL
      |
      v
Grafana ou Power BI
      |
      v
Análise e relatório
```

Indicadores possíveis: - Eventos por período. - Eventos por
severidade. - Fontes de eventos. - Falhas de autenticação. - Alertas por
categoria. - Tendência temporal. - Estado de ingestão e qualidade dos
dados.

# 8. Aplicação do aprendizado nos projetos existentes

O estudante quer aplicar o conhecimento em projetos que já mantém. O
Claude Code deve tratar cada repositório como um contexto separado até
que a arquitetura justifique integração.

## 8.1. Processo de integração

Para cada projeto:

**Fase A --- Reconhecimento** - Identificar finalidade e usuários. - Ler
README, documentação e estrutura. - Mapear backend, frontend, banco,
APIs, autenticação e implantação. - Localizar logs, tratamento de erros,
permissões e auditoria. - Identificar dados sensíveis.

**Fase B --- Diagnóstico defensivo** - Verificar se há logs suficientes
para investigação. - Avaliar autenticação e autorização. - Verificar
exposição de segredos. - Revisar dependências e configurações. - Avaliar
validação de entradas. - Identificar falta de backup, auditoria e
monitoramento. - Não afirmar vulnerabilidade sem evidência reproduzível.

**Fase C --- Plano de melhoria** - Priorizar riscos por impacto e
probabilidade. - Separar melhorias rápidas de mudanças arquiteturais. -
Definir arquivos e componentes envolvidos. - Definir testes e critérios
de aceite. - Explicar impacto e plano de rollback.

**Fase D --- Implementação autorizada** - Fazer uma alteração pequena
por vez. - Criar ou atualizar testes. - Não usar dados reais quando
dados sintéticos forem suficientes. - Registrar alterações. - Validar
que as funcionalidades existentes continuam funcionando.

**Fase E --- Evidência** - Documentar problema, hipótese, ação,
resultado e limitações. - Registrar screenshots anonimizados, logs
sintéticos e testes. - Atualizar documentação do projeto.

## 8.2. Exemplos de melhorias defensivas a avaliar

Somente após inspeção e aprovação: - Logs estruturados com timestamp,
nível, serviço e correlation ID. - Auditoria de ações sensíveis. -
Controle de acesso por função. - Proteção de segredos por variáveis de
ambiente ou secret manager adequado. - Validação de entrada e tratamento
seguro de erros. - Rate limiting onde fizer sentido. - Política de
sessão e autenticação. - Backup e teste de restauração. - Monitoramento
de falhas e eventos relevantes. - Dependências atualizadas e análise de
vulnerabilidades. - Alertas para comportamentos anormais.

Não aplicar todas as melhorias indiscriminadamente. A solução precisa
ser compatível com a arquitetura, o risco e a finalidade do projeto.

# 9. Rotina semanal sugerida

  Dia       Atividade                               Tempo
  --------- -------------------------------- ------------
  Segunda   Teoria e anotações                       1h30
  Terça     Curso e exercícios                       1h30
  Quarta    Ferramentas e comandos                   1h30
  Quinta    Laboratório prático                        2h
  Sexta     Python, SQL ou análise de logs             1h
  Sábado    Projeto e documentação                     2h
  Domingo   Revisão opcional                   30--60 min

A rotina pode ser ajustada conforme trabalho, faculdade e
disponibilidade. Consistência é mais importante que cumprir horários
rígidos.

# 10. Recursos de estudo

Priorizar documentação oficial e laboratórios educacionais:

-   TryHackMe --- Cyber Security 101:
    https://tryhackme.com/path/outline/cybersecurity101
-   TryHackMe --- SOC Level 1:
    https://tryhackme.com/path/outline/soclevel1
-   Cisco Networking Academy: https://www.netacad.com/
-   LetsDefend: https://letsdefend.io/
-   Wireshark User Guide: https://www.wireshark.org/docs/wsug_html/
-   Nmap Reference Guide: https://nmap.org/book/man.html
-   Wazuh Documentation: https://documentation.wazuh.com/
-   MITRE ATT&CK: https://attack.mitre.org/
-   Microsoft Learn: https://learn.microsoft.com/

Verificar disponibilidade, conteúdo, requisitos e eventuais custos
diretamente nas plataformas.

# 11. Avaliação de progresso

Ao final de cada semana, preencher:

``` markdown
# Revisão da Semana [N]

## Conteúdos estudados
- 

## Laboratórios realizados
- 

## Evidências produzidas
- 

## O que consegui explicar sem ajuda
- 

## Dificuldades
- 

## Erros encontrados e como resolvi
- 

## Aplicação em projeto existente
- Projeto:
- Oportunidade identificada:
- Foi implementada? (Sim/Não)
- Autorização recebida? (Sim/Não)
- Testes:

## Autoavaliação
- [ ] Consigo explicar os conceitos.
- [ ] Consigo repetir o laboratório.
- [ ] Consigo interpretar os resultados.
- [ ] Documentei evidências.
- [ ] Entendo limitações e riscos.

## Próxima semana
- 
```

Avaliar cada competência: - **0 --- Não estudado** - **1 --- Reconheço o
conceito** - **2 --- Consigo explicar** - **3 --- Consigo executar com
orientação** - **4 --- Consigo executar e interpretar sozinho** - **5
--- Consigo documentar e aplicar em um projeto**

Não avançar automaticamente por calendário. Reforçar os tópicos com
pontuação 0--2 antes de depender deles em atividades mais complexas.

# 12. Primeira instrução para iniciar no Claude Code

Ao abrir este arquivo no Claude Code, usar a seguinte instrução:

> Leia integralmente o arquivo `PLANO_FORMACAO_BLUETEAM.md` e assuma o
> papel de meu mentor técnico de Blue Team conforme as regras descritas
> nele.
>
> Primeiro, confirme que entendeu meu perfil, o objetivo da formação, as
> regras de segurança e a trilha de 24 semanas.
>
> Não comece instalando ferramentas nem modificando projetos
> automaticamente.
>
> Inicie pela Semana 01, Fase 1: preparação do ambiente Windows 11. Faça
> uma verificação não destrutiva do ambiente, explique cada comando
> antes de executá-lo e aguarde minha confirmação entre etapas.
>
> Depois, quando eu autorizar, analise os projetos existentes
> individualmente e identifique oportunidades de aplicar os conceitos
> estudados. Não modifique arquivos, bancos, serviços ou configurações
> sem autorização explícita.
>
> Mantenha um registro do progresso, das evidências, das dificuldades e
> das entregas. Ao final de cada semana, conduza a revisão e só
> recomende avançar quando os critérios de aprendizagem forem atendidos.

------------------------------------------------------------------------

# 13. Princípio central da formação

**Aprender, observar, validar, documentar e só então implementar.**

O objetivo é desenvolver raciocínio de defesa e capacidade de
investigação. Ferramentas são meios; a competência principal é
compreender o comportamento dos sistemas, reconhecer evidências, avaliar
riscos e tomar decisões justificadas.
