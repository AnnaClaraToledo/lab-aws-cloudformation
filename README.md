# lab-aws-cloudformation

# ☁️ Resumo de Estudos: AWS CloudFormation

Este repositório contém anotações e práticas laboratoriais sobre **AWS CloudFormation**, focadas no conceito de Infraestrutura como Código (IaC). O objetivo é demonstrar a capacidade de provisionar e gerenciar recursos na AWS de forma automatizada e replicável.

## 📋 Objetivos da Prática
* Compreender o conceito e os benefícios da Infraestrutura como Código.
* Entender a diferença entre Templates e Stacks.
* Criar e implantar uma Stack básica no CloudFormation.
* Provisionar regras de Firewall (Security Groups) via código.

## 🧠 Principais Conceitos

### O que é o AWS CloudFormation?
O AWS CloudFormation é um serviço que permite modelar, provisionar e gerenciar a infraestrutura da AWS utilizando o conceito de Infraestrutura como Código (IaC). Em vez de configurar serviços manualmente clicando no painel, toda a infraestrutura é descrita em arquivos de texto (YAML ou JSON). Isso garante que o ambiente seja automatizado, à prova de falhas humanas na configuração, replicável e fácil de versionar (como um software tradicional).

### Templates vs. Stacks
* **Template:** É o arquivo de código (geralmente YAML ou JSON) que atua como a "planta arquitetônica". Ele descreve de forma declarativa todos os recursos da AWS e as suas respectivas propriedades que precisam ser criados.
* **Stack (Pilha):** É a materialização desse template. Quando o CloudFormation executa o template, ele gera uma "Stack", que é o agrupamento lógico dos recursos reais provisionados e em funcionamento na nuvem. Se a Stack for apagada, todos os recursos atrelados a ela também serão.

## 🛠️ Prática Realizada

Durante o laboratório, pratiquei a criação das seguintes Stacks:

1. **Primeira Stack:**
Provisionamento de uma infraestrutura inicial utilizando um template declarativo. A prática consistiu em fazer o upload do arquivo de configuração e acompanhar o motor do CloudFormation validando e criando os recursos até atingir o status de `CREATE_COMPLETE`.

2. **Stack de Firewall:**
Criação automatizada de políticas de segurança na nuvem. A prática envolveu o provisionamento de um *Security Group* via código, definindo regras estritas de Inbound (tráfego de entrada) e Outbound (tráfego de saída) para demonstrar como a segurança pode ser embutida diretamente na construção da infraestrutura.
