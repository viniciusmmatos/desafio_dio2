# Análise Técnica de Ameaças: Keylogger e Ransomware em Python

> **Aviso Legal e Escopo de Uso**
> Este repositório tem finalidade **estritamente educacional e analítica**, desenvolvido como parte de um desafio acadêmico de Cibersegurança. Os scripts aqui documentados representam provas de conceito (PoCs) simplificadas, destinadas exclusivamente ao estudo de comportamento de malwares em ambiente controlado ou à análise estática de código. **Nenhuma técnica aqui descrita deve ser executada em sistemas de terceiros ou ambientes de produção sem autorização explícita.**

---

## 🎯 Objetivo do Projeto

O propósito deste projeto não é a exploração ofensiva, mas sim a **análise técnica do funcionamento interno de duas classes comuns de malware** — *Keyloggers* (captura de credenciais/dados) e *Ransomware* (sequestro de dados via criptografia) — compreendendo:

1. Quais APIs e bibliotecas padrão ou de terceiros são exploradas em Python.
2. Como ocorrem a persistência temporária, a exfiltração de dados e a manipulação de arquivos em disco.
3. Quais rastros (IoCs — *Indicators of Compromise*) essas ações deixam e como medidas defensivas (Blue Team) podem detectá-las e mitigá-las.

---

## 🔍 Análise Técnica dos Scripts

### 1. Keylogger Local (`keylogger.pyw`)

Este script demonstra a captura passiva de eventos de teclado com armazenamento em disco local.

* **Biblioteca principal:** `pynput.keyboard`.
* **Execução discreta (`.pyw`):** No Windows, a extensão `.pyw` faz com que o script seja interpretado pelo `pythonw.exe`, executando em segundo plano sem abrir uma janela de console.
* **Mecanismo de captura:** Instancia um `keyboard.Listener` acoplado à função de callback `on_press`. No sistema operacional, a biblioteca utiliza *hooks* de eventos de entrada para interceptar teclas pressionadas globalmente, mesmo sem foco na janela.
* **Tratamento de eventos:**
  * Teclas alfanuméricas e símbolos são lidos via atributo `key.char`.
  * Teclas especiais (como `space`, `enter`, `tab`, `backspace` e `esc`) não possuem `key.char`, disparando uma exceção `AttributeError` que é tratada para formatar a saída.
  * Teclas modificadoras (`shift`, `ctrl`, `alt`, `caps_lock`, `cmd`) são filtradas por meio de um conjunto (`set`) chamado `IGNORAR`, reduzindo ruído no arquivo final.
* **Armazenamento:** Realiza abertura e escrita contínua em modo *append* (`"a"`, codificação `utf-8`) no arquivo `log.txt`.
* **Ponto fraco / Rastro técnico:** O alto volume de operações de I/O em disco (abrindo e fechando o arquivo a cada tecla pressionada) gera um padrão anômalo facilmente rastreável por ferramentas de monitoramento de processos (como *Process Monitor* ou EDRs), além de deixar o arquivo em texto claro no diretório local.

---

### 2. Keylogger com Exfiltração via SMTP (`keylogger_email.py`)

Evolução do primeiro script, eliminando a gravação em disco e adicionando exfiltração periódica de dados pela rede.

* **Bibliotecas principais:** `pynput.keyboard`, `smtplib`, `email.mime.text.MIMEText` e `threading.Timer`.
* **Buffer em memória:** Em vez de gravar em um arquivo local, os caracteres capturados são concatenados em uma variável global em memória (`log`), reduzindo o rastro em disco.
* **Exfiltração assíncrona:** Utiliza `threading.Timer(60, enviar_email)` para agendar execuções recursivas a cada 60 segundos sem bloquear a thread principal de escuta do teclado.
* **Protocolo de rede:** Estabelece conexão com o servidor `smtp.gmail.com` na porta `587`, negociando criptografia em trânsito via `STARTTLS`, autentica-se com credenciais embutidas no código e envia o conteúdo acumulado via `MIMEText`, limpando o buffer logo em seguida.
* **Pontos fracos / Rastros técnicos:**
  * **Credenciais hardcoded:** Embutir usuário e senha de aplicativo diretamente no código-fonte expõe a infraestrutura do atacante caso o artefato seja capturado e analisado (engenharia reversa).
  * **Padrão de beaconing:** Conexões SMTP de saída recorrentes em intervalos fixos (60s) originadas por um processo Python são um indicador clássico de exfiltração detectável por firewalls, proxies e soluções NDR (*Network Detection and Response*).

---

### 3. Simulação de Ransomware (`ransoware.py`)

Demonstração simplificada do ciclo de criptografia de arquivos em massa e geração de nota de resgate, restrita a um diretório de testes (`test_files`).

* **Bibliotecas principais:** `cryptography.fernet` e `os`.
* **Modelo criptográfico:** Utiliza `Fernet`, uma implementação de **criptografia simétrica autenticada** (baseada em AES-128 no modo CBC com PKCS7 padding e autenticação HMAC-SHA256).
* **Fluxo de execução:**
  1. **Geração da chave (`gerar_chave`):** Gera uma chave simétrica aleatória e a persiste localmente em `chave.key`.
  2. **Enumeração de alvos (`encontrar_arquivos`):** Percorre recursivamente a árvore de diretórios de `test_files` com `os.walk()`, ignorando o próprio script (`ransoware.py`) e arquivos `.key` para não corromper a execução nem a chave.
  3. **Criptografia in-place (`criptografar_arquivo`):** Lê o conteúdo binário (`"rb"`), cifra os bytes em memória com `Fernet(chave).encrypt()` e sobrescreve o arquivo original (`"wb"`).
  4. **Nota de resgate (`criar_mensagem_resgate`):** Cria o arquivo `LEIA ISSO.txt` simulando a cobrança de resgate.
* **Diferença para ameaças reais:** Em um ransomware real, a chave simétrica não fica salva em disco — ela é cifrada com uma chave pública (criptografia assimétrica, como RSA) controlada pelo atacante ou exfiltrada para um servidor C2 (*Command & Control*).

---

### 4. Script de Descriptografia (`descriptografar.py`)

Complementa a simulação de ransomware, demonstrando o processo inverso de recuperação dos dados a partir da chave simétrica salva localmente.

* **Bibliotecas principais:** `cryptography.fernet` e `os`.
* **Fluxo de execução:**
  1. **Carregamento da chave (`carregar_chave`):** Lê os bytes da chave previamente gerada em `chave.key`.
  2. **Enumeração de arquivos (`encontrar_arquivos`):** Percorre recursivamente o diretório `test_files` com `os.walk()`, ignorando `ransoware.py` e arquivos `.key`.
  3. **Restauração in-place (`descriptografar_arquivo`):** Lê o conteúdo cifrado em modo binário (`"rb"`), executa `Fernet(chave).decrypt(dados)` e sobrescreve o arquivo original com os dados restaurados (`"wb"`).
* **Detalhes técnicos e limitações:**
  * **Validação de integridade:** O método `decrypt()` da biblioteca `Fernet` verifica automaticamente a assinatura HMAC-SHA256 antes de retornar os dados. Se a chave estiver incorreta, se o arquivo tiver sido corrompido ou se houver algum arquivo em texto claro dentro de `test_files`, é lançada uma exceção `cryptography.fernet.InvalidToken`.
  * **Ausência de tratamento de erros:** Por não possuir blocos `try/except`, qualquer falha em um único arquivo interrompe imediatamente a restauração dos demais.

---

## 🛡️ Perspectiva Defensiva: Detecção e Mitigação

Compreender a mecânica desses scripts evidencia por que a defesa em profundidade (*Defense in Depth*) é essencial:

| Vetor / Comportamento | Como é Detectado | Medidas de Mitigação |
| :--- | :--- | :--- |
| **Hook de teclado (`pynput`)** | Monitoramento de APIs do SO (ex.: `SetWindowsHookEx` no Windows) por antivírus e EDRs. | Princípio do menor privilégio, restrição de execução de scripts não assinados (*AppLocker* / *WDAC*) e uso de MFA (autenticação multifator) para reduzir o impacto de senhas capturadas. |
| **Exfiltração via SMTP (porta 587)** | Inspeção de tráfego de saída, análise de logs de firewall e detecção de *beaconing* periódico. | Bloqueio de portas SMTP de saída para estações de trabalho comuns (*egress filtering*) e DLP (*Data Loss Prevention*). |
| **Criptografia em massa (`os.walk` + I/O intenso)** | Heurística comportamental de EDRs (leitura/sobrescrita rápida de múltiplos arquivos + aumento súbito de entropia dos arquivos). | **Backups imutáveis e offline (regra 3-2-1)**, segmentação de rede, controle rigoroso de permissões NTFS/ACL e proteção contra adulteração (*Controlled Folder Access*). |

---

## 💭 Reflexão

A análise estática desses códigos mostra que a barreira técnica para construir a lógica básica de um malware é relativamente baixa — poucas dezenas de linhas em Python e bibliotecas legítimas de automação e criptografia já são suficientes para simular danos severos.

Isso reforça dois pontos fundamentais em Cibersegurança:
1. **Ferramentas são neutras; o contexto define o risco:** As mesmas bibliotecas usadas aqui (`pynput`, `smtplib`, `cryptography`) são amplamente empregadas em automações legítimas, testes de interface e proteção de dados.
2. **Segurança não depende apenas de bloqueio por assinatura:** Como o código pode ser facilmente alterado, a resiliência real vem da combinação de boas práticas — gestão de acessos, monitoramento comportamental, segmentação de rede, backups testados e conscientização dos usuários.

---
