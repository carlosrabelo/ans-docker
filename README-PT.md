# my-dc

Orquestração Ansible para serviços Docker on-premise, gerenciando o ciclo de vida completo dos contêineres atrás de um proxy reverso NGINX com SSL.

## Destaques

- Orquestra serviços Docker on-premise por meio de um único playbook Ansible (`services.yml`)
- Roteia aplicações web atrás de um proxy reverso NGINX central com terminação SSL/TLS
- Gerencia o ciclo de vida completo dos serviços (deploy, parada, reinício) com alvos `make` concisos
- Permite direcionar serviços individuais ou grupos de hosts (`d051`, `V001`, `novosga`) em múltiplos servidores
- Mantém segredos e caminhos específicos de host isolados em `group_vars/`, `host_vars/` e arquivos `ansible-vault` ignorados pelo Git
- Faz deploy de aplicações próprias orientadas a descritor (`service.yml`) via role reutilizável `roles/project`
- Inicializa novos ambientes a partir de templates versionados em `examples/`

## Visão Geral

Em `services.yml`, o `nginx` sempre sobe primeiro como base de infraestrutura e todos os demais serviços dependem dele. Os serviços web se comunicam pela rede Docker externa `{{ ansible_hostname }}-net`, criada e gerenciada pelo Ansible.

### Serviços Web (d051)

Aplicações web expostas atrás do proxy reverso NGINX em `*.ccbv.local`.

| Serviço | Container | Domínio | Descrição |
| :--- | :--- | :--- | :--- |
| **NGINX** | `nginx-proxy` | `*.ccbv.local` | Gateway central e terminação SSL/TLS |
| **BookStack** | `bookstack-app` | `wiki.ccbv.local` | Wiki e base de conhecimento |
| **Grafana** | `grafana-server` | `grafana.ccbv.local` | Dashboards e visualização de métricas |
| **Site1** | `site1-app` | `www.ccbv.local`, `ccbv.local` | Página web principal |
| **Site2** | `site2-app` | `painel.ccbv.local` | Painel administrativo |
| **Novo SGA** | `novosga-novosga` | `novosga.ccbv.local`, `novosgap.ccbv.local` | Sistema de gerenciamento de atendimento (triagem + painel) |
| **Tatuscan** | `tatuscan-api`, `tatuscan-web` | `tatuscan.ccbv.local` | Monitoramento de rede |
| **Zabbix** | `zabbix` | `zabbix.ccbv.local` | Monitoramento de infraestrutura |

### Gerenciamento e Integração

Ferramentas operacionais e serviços de integração de terceiros.

| Serviço | Container | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| **Portainer** | `portainer` | Portas 9000, 9443, 8000 | Interface web para gerenciamento de contêineres Docker |
| **Dockhand** | `dockhand` | Porta 3000 | Interface moderna de gerenciamento Docker com integração Git |
| **WAHA** | `waha-app` | `waha.ccbv.local` | Gateway HTTP para WhatsApp |
| **Mosquitto** | `mosquitto-server` | Portas 1883, 8083 (WebSocket) | Broker MQTT |
| **MiniDLNA** | `minidlna-server` | Porta 8200 | Servidor de streaming de mídia DLNA |

### Infraestrutura de Mineração (V001)

Serviços de processamento em segundo plano.

| Serviço | Container | Porta | Descrição |
| :--- | :--- | :--- | :--- |
| **XMRig Proxy** | `xmrig-proxy` | 3333 | Proxy para agregação de mineração |
| **XMRig** | `xmrig` | — | Worker de mineração |
| **Minefarm** | `minefarm` | 3544 | Gerenciamento de farm |

### Projetos Orientados a Descritor

Projetos próprios que mantêm seu próprio `docker-compose.yml` e `nginx/<name>.conf` expõem um descritor `service.yml` (por exemplo, `~/Sources/tatuscan/deploy/prod/service.yml`). A role genérica `roles/project` sincroniza o pacote para `/opt/<host>/<project>`, gera o `.env` específico do host (`HOST_NET`, `DATA_DIR`, segredos/variáveis), instala o vhost do NGINX e gerencia o ciclo de vida via Compose.

## Pré-requisitos

- **Ansible 2.16+** — nó de controle com a coleção `community.docker` (`ansible-galaxy collection install community.docker`)
- **Docker Engine & Docker Compose V2** — instalados em cada host de destino
- **Acesso SSH com privilégios sudo** — necessário para hosts remotos (não necessário para `localhost`)

## Instalação

Clone o repositório e inicialize o inventário local, os arquivos de variáveis e os overrides de host a partir de `examples/`:

```bash
git clone git@github.com:carlosrabelo/ans-docker.git
cd ans-docker

mkdir -p inventory group_vars/all host_vars
cp examples/inventory/hosts.example inventory/hosts
for f in examples/group_vars/all/*.example.yml; do
  cp "$f" "group_vars/all/$(basename "$f" .example.yml).yml"
done
cp examples/host_vars/d051.example.yml host_vars/d051.yml
```

Preencha os valores sensíveis em `group_vars/all/vault.yml` e, opcionalmente, criptografe o arquivo com Ansible Vault:

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

## Uso

### Iniciar, Parar e Reiniciar Serviços

```bash
# Iniciar todos os serviços
make start

# Iniciar um serviço específico
make start tags=nginx
make start tags=novosga

# Parar um serviço específico
make stop tags=zabbix

# Reiniciar um serviço (parar e iniciar)
make restart tags=novosga
```

### Grupos de Serviços e Hosts Remotos

```bash
# Iniciar grupos de serviços predefinidos
make start tags=d051
make start tags=V001

# Direcionar um host remoto definido em inventory/hosts
make start host=v031 tags=grafana
```

### Tags Disponíveis

| Tag | Roles Incluídas |
| :--- | :--- |
| `d051` | `nginx`, `grafana`, `portainer`, `dockhand`, `zabbix`, `tatuscan`, `bookstack`, `site1`, `site2`, `mosquitto` |
| `novosga` | `novosga` (sob demanda; fora do `d051`) |
| `V001` | `minefarm`, `xmrig`, `xmrig-proxy`, `waha`, `minidlna` |

## Configuração

Os arquivos de configuração reais são excluídos do Git pelo `.gitignore`, enquanto os templates documentados permanecem versionados em `examples/`:

- **`inventory/hosts`** — define os hosts de destino (`localhost`, `taranis`, `d051`, `v031`, `v032`)
- **`group_vars/all/00-global.yml`** — padrões globais como fuso horário, caminhos de certificados SSL, `host_data_root` e retenção de logs
- **`group_vars/all/vault.yml`** — credenciais sensíveis (criptografe com `ansible-vault encrypt group_vars/all/vault.yml`)
- **`group_vars/all/<service>.yml`** — variáveis de configuração por serviço seguindo o padrão de nomenclatura `<service>_<property>`
- **`host_vars/<hostname>.yml`** — overrides por host

Em `group_vars/all/00-global.yml`, o padrão de `host_data_root` é `/opt/data`. No `d051`, os dados de produção ficam em `/opt/d051/<service>` e devem ser sobrescritos em `host_vars/d051.yml` — fazer deploy com `/opt/data` no `d051` monta volumes vazios.

## Estrutura do Projeto

```text
.
├── services.yml          # Playbook principal do Ansible
├── Makefile              # Interface de comandos do ciclo de vida
├── ansible.cfg           # Configuração do Ansible (aponta para inventory/hosts)
├── inventory/
│   └── hosts             # Hosts de destino (ignorado pelo Git)
├── group_vars/
│   └── all/              # Variáveis globais, vault e por serviço (ignorado pelo Git)
├── host_vars/
│   └── <hostname>.yml    # Overrides por host, como caminhos de dados do d051 (ignorado pelo Git)
├── examples/             # Templates versionados para inventory, group_vars e host_vars
└── roles/                # Roles de serviços e compartilhadas
    ├── base/             # Tarefas compartilhadas de diretórios, rede e ciclo de vida Compose
    ├── project/          # Role genérica orientada a descritor (service.yml)
    ├── nginx/            # Proxy reverso central e terminação SSL
    └── <service>/        # Roles por serviço (grafana, zabbix, tatuscan, ...)
```

## Desenvolvimento

```bash
make help                                     # Listar alvos disponíveis
make start tags=<service>                     # Implantar ou iniciar um serviço para testar alterações
make stop tags=<service>                      # Parar e remover um serviço
make restart tags=<service>                   # Parar e iniciar um serviço
ansible-playbook services.yml --syntax-check  # Validar sintaxe do playbook
```

Sempre teste um serviço individual com `make start tags=<service>` antes de executar um deploy completo. Edite os templates Jinja2 (`.j2`) em vez de modificar diretamente os arquivos `docker-compose.yml` gerados.

## Licença

Este projeto é licenciado sob a licença MIT — veja [LICENSE](LICENSE) para detalhes.
