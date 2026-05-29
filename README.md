# Gerenciamento de Instâncias Amazon EC2 com Foco em Segurança

Este repositório contém a documentação prática do desafio de laboratório da DIO, abordando a criação, configuração e o gerenciamento seguro de instâncias Amazon EC2 na AWS.

## 🛠️ Arquitetura do Laboratório

Abaixo estão os detalhes da infraestrutura provisionada para este laboratório:

* **Região:** us-east-1 (N. Virginia)
* **AMI:**Ubuntu Server 24.04 LTS)
* **Tipo de Instância:** t2.micro (Free Tier)
* **Rede:** VPC Padrão (Default) com IP Público ativo para acesso inicial.

---

## 🔒 Práticas de Hardening e Segurança Aplicadas

Como estudante de Segurança Cibernética, o provisionamento da instância seguiu o princípio do privilégio mínimo:

### 1. Security Groups (Firewall Stateful)
Em vez de liberar todo o tráfego (`0.0.0.0/0`), as regras de entrada foram restritas:
* **Porta 22 (SSH):** Restrita apenas ao meu IP público atual para administração.
* **Porta 80/443 (HTTP/HTTPS):** Liberada para a internet (apenas se houver servidor web ativo).

### 2. Gerenciamento de Chaves
* Criação de um par de chaves RSA (`.pem`) para acesso via terminal SSH.
* Aplicação de permissões restritas localmente no Linux antes da conexão:
    ```bash
    chmod 400 sua-chave.pem
    ```

---

## 🚀 Passo a Passo da Implementação

### Passo 1: Launch da Instância
1. Acessei o console da AWS e naveguei até o serviço **EC2**.
2. Cliquei em **Launch Instance** e batizei a instância como `EC2-Prod-Web-01`.
3. Selecionei a AMI e o tipo de instância `t2.micro`.
4. Configurei o par de chaves e o Security Group conforme os critérios de segurança acima.

### Passo 2: Conexão e Atualização do Sistema
Conexão via terminal Linux (Debain) utilizando o comando:
```bash
ssh -i "sua-chave.pem" ec2-user@IP_PUBLICO_DA_EC2
