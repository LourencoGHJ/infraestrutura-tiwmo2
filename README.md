# Infraestrutura Integrada de Serviços em Contentores (TIWMO2.COM)

Este repositório contém os ficheiros de configuração, mapeamento de rede e documentação técnica de uma infraestrutura empresarial distribuída por **10 contentores Alpine Linux** (`10.42.21.0/24`), focada em **identidade centralizada**, **autenticação única (Single Sign-On)** e **integração de serviços**.

---

## Topologia da Rede e Contentores

| Host | Pasta no Repo | Serviço(s) | Endereço IP | Função na Arquitetura |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `host-1/` | **OpenLDAP** | `10.42.21.1` | Diretório central de utilizadores, grupos e contas de serviço (`o=maze`) |
| **2** | `host-2/` | **Samba** | `10.42.21.2` | Servidor de partilha de ficheiros (SMB) integrado com Kerberos e NSS/LDAP |
| **3** | `host-3/` | **Jellyfin** | `10.42.21.3` | Servidor de streaming multimédia |
| **4** | `host-4/` | **Kerberos (Heimdal)** | `10.42.21.4` | Centro de Distribuição de Chaves (KDC) para o reino `TIWMO2.COM` |
| **5** | `host-5/` | **Redmine** | `10.42.21.5` | Plataforma de gestão de projetos integrada com LDAP |
| **6** | `host-6/` | **Nginx** | `10.42.21.6` | Reverse Proxy HTTP/FastCGI para exposição externa dos serviços web |
| **7** | `host-7/` | **BookStack, Zabbix, Snipe-IT, phpMyAdmin** | `10.42.21.7` | Aplicações web internas e monitorização da infraestrutura |
| **8** | `host-8/` | **Subversion (SVN) & SASL** | `10.42.21.8` | Controlo de versões com autenticação delegada ao LDAP via SASL |
| **9** | `host-9/` | **FreeRADIUS** | `10.42.21.9` | Autenticação de rede AAA com backend OpenLDAP |
| **10** | `host-10/` | **MariaDB** | `10.42.21.10` | Base de dados relacional central com autenticação PAM/LDAP |

---

## Núcleo de Autenticação e Armazenamento (LDAP + Kerberos + Samba)

### 1. Decisão Arquitetural: Dispensa de Certificados CA Internos
Como toda a comunicação entre os serviços decorre numa **rede privada isolada de contentores (`10.42.21.0/24`)**, não foi necessário implementar uma Autoridade Certificadora (CA) interna para LDAPS:
* **Kerberos (`10.42.21.4`):** A autenticação baseia-se em chaves simétricas (`keytabs`) e *tickets* temporários (GSSAPI), dispensando certificados X.509.
* **OpenLDAP (`10.42.21.1`):** As consultas de atributos POSIX utilizam `ldap://` simples dentro da rede privada, reduzindo a complexidade e latência entre contentores.

### 2. Fluxo de Funcionamento
1. **Gestão de Identidades (`host-1`):** O OpenLDAP armazena os utilizadores em `ou=Users,o=maze`, os grupos em `ou=Groups,o=maze` e uma conta dedicada apenas para leitura pelo sistema (`uid=nslcd-reader,ou=Security,o=maze`).
2. **Resolução POSIX no Alpine Linux (`host-2`):** O serviço `nslcd` em conjunto com o `musl-nscd` consulta o OpenLDAP e expõe os utilizadores e grupos ao sistema operativo Linux (validado via `getent passwd`).
3. **Single Sign-On SMB (`host-4` → `host-2`):**
   * O utilizador solicita um *ticket* ao KDC (`kinit <utilizador>`).
   * O Samba valida o *ticket* através do `/etc/krb5.keytab` (`cifs/https://tiwmo2.com@TIWMO2.COM`) e concede acesso às partilhas (`geral`, `privado` e `seguranca-admin`) sem solicitar palavra-passe na rede.
   * Após terminar a sessão (`kdestroy`), qualquer nova tentativa de acesso é imediatamente bloqueada (`NT_STATUS_LOGON_FAILURE`).

---

## Estrutura do Repositório

Cada diretório `host-X/` contém os ficheiros extraídos diretamente do respetivo contentor:
* `etc/`: Ficheiros de configuração dos serviços (`smb.conf`, `krb5.conf`, `nslcd.conf`, `slapd.d/`, `nginx/`, `raddb/`, etc.).
* `estado.txt`: Estado dos daemons ativos (`rc-status`) e histórico de comandos executados na configuração.
