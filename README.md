# Simulação de Ataque de Força Bruta com Medusa e Kali Linux

> **Aviso Ético:** Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente controlado e isolado (máquinas virtuais locais). Nunca execute testes de invasão ou ataques de força bruta em sistemas sem autorização prévia e formal.

Projeto prático desenvolvido para o desafio da **DIO (Digital Innovation One)** com o objetivo de configurar um laboratório controlado, simular ataques de força bruta e *password spraying* utilizando **Kali Linux** e **Medusa**, validar os acessos obtidos e documentar estratégias eficazes de mitigação e defesa.

---

## Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta e *password spraying* em diferentes protocolos e serviços (FTP, Web e SMB).
- Utilizar o **Kali Linux** e a ferramenta **Medusa** para auditoria de credenciais em ambiente controlado.
- Realizar reconhecimento e enumeração prévia de serviços e usuários.
- Identificar comportamentos de falsos positivos em automação web e realizar validação manual (PoC).
- Documentar procedimentos técnicos, evidências e recomendações de mitigação de forma clara e estruturada no GitHub.

---

## Arquitetura do Laboratório

O ambiente foi estruturado no **Oracle VirtualBox** utilizando duas máquinas virtuais conectadas na mesma sub-rede local para execução isolada dos testes:

| Componente | Sistema / Ferramenta | Função no Laboratório | IP no Laboratório |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Reconhecimento, enumeração e execução do Medusa | `192.168.0.9` |
| **Alvo** | Metasploitable 2 (inclui DVWA) | Hospedagem dos serviços vulneráveis (FTP, SSH, HTTP/DVWA, SMB) | `192.168.0.8` |

> **Nota:** Caso o DHCP atribua outros IPs ao reiniciar as VMs, confirme os endereços com `ifconfig` ou `ip a`.

---

## Etapa 1: Reconhecimento e Enumeração Inicial

Antes de iniciar os testes com o Medusa, mapeamos as portas e versões de serviços ativos no alvo (`192.168.0.8`) utilizando o **Nmap**:

```bash
nmap -sV -p 21,22,80,445,139 192.168.0.8
```

**Serviços identificados:**
- `21/tcp` — `ftp` (`vsftpd 2.3.4`)
- `22/tcp` — `ssh` (`OpenSSH 4.7p1 Debian 8ubuntu1`)
- `80/tcp` — `http` (`Apache httpd 2.2.8`)
- `139/tcp` e `445/tcp` — `netbios-ssn` (`Samba smbd 3.X - 4.X`, workgroup `WORKGROUP`)

![Reconhecimento com Nmap](./images/01-nmap-scan.png)

---

## Etapa 2: Preparação das Wordlists

Para agilizar a simulação em laboratório e evitar ruído excessivo, foram criadas *wordlists* enxutas na pasta [`wordlists/`](./wordlists):

- [`wordlists/users.txt`](./wordlists/users.txt): `user`, `msfadmin`, `admin`, `root`
- [`wordlists/pass.txt`](./wordlists/pass.txt): `password`, `msfadmin`, `123456`, `qwerty`
- [`wordlists/smb_users.txt`](./wordlists/smb_users.txt): `msfadmin`, `user`, `service`
- [`wordlists/senhas_spray.txt`](./wordlists/senhas_spray.txt): `Welcome123`, `password`, `123456`, `msfadmin`

---

## Etapa 3: Cenários de Ataque Simulados

### Cenário 1: Força Bruta no Serviço FTP (Porta 21)

O protocolo **FTP** transmite credenciais em texto claro e, no Metasploitable 2 (`vsftpd 2.3.4`), não possui bloqueio por tentativas inválidas.

**Execução do ataque com Medusa:**

```bash
medusa -h 192.168.0.8 -U wordlists/users.txt -P wordlists/pass.txt -M ftp -t 6
```

**Principais parâmetros:**
- `-h 192.168.0.8`: IP do alvo.
- `-U wordlists/users.txt`: lista de usuários.
- `-P wordlists/pass.txt`: lista de senhas.
- `-M ftp`: módulo do Medusa para o protocolo FTP.
- `-t 6`: número de threads simultâneas.

**Resultado encontrado:**
- `ACCOUNT FOUND: [ftp] Host: 192.168.0.8 User: msfadmin Password: msfadmin [SUCCESS]`

**Validação do acesso obtido:**

```bash
ftp 192.168.0.8
# Login com msfadmin / msfadmin -> 230 Login successful.
```

![Ataque FTP com Medusa e validação](./images/02-medusa-ftp.png)

---

### Cenário 2: Automação de Tentativas em Formulário Web (DVWA)

O **DVWA (Damn Vulnerable Web Application)** permite simular ataques contra formulários de autenticação HTTP sem proteção contra força bruta.

**Execução contra `/dvwa/login.php`:**

O teste automatizado foi direcionado ao endpoint `/dvwa/login.php` enviando os parâmetros do formulário (`username`, `password` e `Login=Login`) com `-m 'FAIL=Login failed' -t 6`.

**Observação técnica (Falsos Positivos e Validação):**
Durante o teste em `/dvwa/login.php`, o servidor responde com um redirecionamento **HTTP `302 Found`** antes de exibir a mensagem `"Login failed"` na página seguinte. Como o Medusa (`[http]`) não encontra a string de falha diretamente na primeira resposta do `POST`, ele sinaliza múltiplas combinações como `[SUCCESS]`.

Para evitar falsos positivos na automação:
- Deve-se validar manualmente no navegador (ou ajustar o módulo para analisar o cabeçalho `Location` / atacar diretamente `/dvwa/vulnerabilities/brute/` com o cookie `PHPSESSID`, onde a resposta `200 OK` contém `"Username and/or password incorrect."`).

**Validação manual no navegador (PoC):**
Acesso confirmado em `http://192.168.0.8/dvwa/index.php` autenticando com `admin` / `password` (`You have logged in as 'admin'`).

![Ataque Web DVWA e validação no navegador](./images/03-medusa-dvwa.png)

---

### Cenário 3: Password Spraying e Enumeração em SMB (Portas 139/445)

Diferente da força bruta exaustiva, o **Password Spraying** testa um conjunto reduzido de senhas comuns (`senhas_spray.txt`) contra múltiplos usuários (`smb_users.txt`), diminuindo a chance de bloqueio de contas (*account lockout*).

**Execução do Password Spraying com Medusa (`smbnt`):**

```bash
medusa -h 192.168.0.8 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 50
```

*(Nota: na execução registrada em laboratório foi utilizado `-t 2 -t 50`, prevalecendo `-t 50` para paralelismo).*

**Resultado encontrado:**
- `ACCOUNT FOUND: [smbnt] Host: 192.168.0.8 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`

**Validação de acesso e listagem de compartilhamentos com `smbclient`:**

```bash
smbclient -L //192.168.0.8 -U msfadmin
```

Compartilhamentos enumerados no grupo `WORKGROUP` (`METASPLOITABLE`): `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`.

![Password Spraying SMB e validação com smbclient](./images/04-medusa-smb.png)

---

## Etapa 4: Medidas de Mitigação e Defesa

Para proteger ambientes reais contra os vetores testados neste laboratório, recomendam-se as seguintes contramedidas:

| Superfície | Vulnerabilidade Explorada | Medidas de Mitigação Recomendadas |
| :--- | :--- | :--- |
| **Geral (Credenciais)** | Senhas fracas, padrão (`msfadmin`, `password`) ou previsíveis | Política de senhas fortes (comprimento mínimo, complexidade), remoção de credenciais padrão e uso de **MFA (Autenticação Multifator)**. |
| **FTP / Acesso Remoto** | Protocolo em texto claro e tentativas ilimitadas | Substituir FTP por **SFTP/SCP** (sobre SSH), desabilitar login por senha no SSH (`PasswordAuthentication no` com chaves assimétricas) e configurar **Fail2Ban**. |
| **Aplicações Web (DVWA)** | Ausência de *rate limiting* e proteção anti-automação | Implementar **Rate Limiting** / WAF, bloqueio progressivo (*exponential backoff*), tokens **anti-CSRF** válidos por requisição e **CAPTCHA** após falhas consecutivas. |
| **SMB (Rede Interna)** | Enumeração de compartilhamentos e senhas fracas/reutilizadas | Desabilitar SMBv1 e sessões nulas (`restrict anonymous`), exigir **SMB Signing**, aplicar política de *Account Lockout* com alertas em SIEM e segmentar acesso via firewall. |

---

## Estrutura do Repositório

```text
.
├── README.md                     # Documentação completa do desafio
├── wordlists/
│   ├── users.txt                 # Usuários usados no FTP e DVWA
│   ├── pass.txt                  # Senhas usadas no FTP e DVWA
│   ├── smb_users.txt             # Usuários usados no SMB
│   └── senhas_spray.txt          # Senhas usadas no Password Spraying SMB
└── images/
    ├── 01-nmap-scan.png          # Print do reconhecimento com Nmap
    ├── 02-medusa-ftp.png         # Print do ataque FTP e login validado
    ├── 03-medusa-dvwa.png        # Print do DVWA (navegador + Medusa)
    ├── 04-medusa-smb.png         # Print do SMB spraying e smbclient
    └── README.md
```

---

## Aprendizados

- A enumeração prévia (`nmap`) garante a seleção correta de portas, versões e módulos do Medusa.
- Nem toda saída `[SUCCESS]` em testes automatizados web é real: analisar respostas HTTP (como redirecionamentos `302`) e validar manualmente (PoC) evita falsos positivos no relatório.
- O *password spraying* comprova o risco de senhas padrão/previsíveis mesmo com listas pequenas.
- A defesa efetiva exige camadas combinadas: credenciais fortes + MFA + limitação de taxa (*rate limiting*) + monitoramento de logs.
