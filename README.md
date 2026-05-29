# Gerenciamento de Instâncias Amazon EC2 com Foco em Segurança

Este repositório contém a documentação prática do desafio de laboratório da DIO, abordando a criação, configuração e o gerenciamento seguro de instâncias Amazon EC2 na AWS.

## 🛠️ Arquitetura do Laboratório

Abaixo estão os detalhes da infraestrutura provisionada para este laboratório:

* **Região:** us-east-1 (N. Virginia)
* **AMI:** Ubuntu Server 24.04 LTS
* **Tipo de Instância:** t2.micro (Free Tier)
* **Rede:** VPC Padrão (Default) com IP Público ativo para acesso inicial.

---

## 🔒 Práticas de Hardening e Segurança Aplicadas

Como estudante de Segurança Cibernética, o provisionamento da instância seguiu o princípio do privilégio mínimo:

### 1. Security Groups (Firewall Stateful)
Em vez de liberar todo o tráfego (0.0.0.0/0), as regras de entrada foram restritas:
* **Porta 22 (SSH):** Restrita apenas ao meu IP público atual para administração.
* **Porta 80/443 (HTTP/HTTPS):** Liberada para a internet (apenas se houver servidor web ativo).

### 2. Gerenciamento de Chaves
* Criação de um par de chaves RSA (.pem) para acesso via terminal SSH.
* Aplicação de permissões restritas localmente no Linux antes da conexão:
  chmod 400 sua-chave.pem

---

## 🚀 Passo a Passo da Implementação

### Passo 1: Launch da Instância
1. Acessei o console da AWS e naveguei até o serviço **EC2**.
2. Cliquei em **Launch Instance** e batizei a instância como `EC2-Prod-Web-01`.
3. Selecionei a AMI e o tipo de instância `t2.micro`.
4. Configurei o par de chaves e o Security Group conforme os critérios de segurança acima.

### Passo 2: Conexão com a Instância
Conexão efetuada via terminal Linux utilizando o comando SSH:
  ssh -i "sua-chave.pem" ubuntu@IP_PUBLICO_DA_EC2

### Passo 3: Atualização e Verificação do Sistema
Após conectar com sucesso, a primeira ação de segurança foi atualizar todas as dependências e o kernel do sistema operacional:
  sudo apt update && sudo apt upgrade -y

Para auditoria interna e validação da integridade das configurações do sistema, executei o comando abaixo:
  uname -a

---

## 💡 Lições Aprendidas

* **Segurança por Design:** A configuração restritiva inicial do Security Group é a primeira linha de defesa contra varreduras automatizadas e ataques de força bruta na nuvem.
* **Gerenciamento de Custos:** Instâncias `t2.micro` são cobertas pelo AWS Free Tier, porém o monitoramento e o encerramento planejado dos recursos pós-laboratório são essenciais para evitar surpresas no faturamento.
