# AWS-Cloud-Foundations-CLOUDFORMATION
# Implementando minha Primeira Stack com AWS CloudFormation

📌 Descrição

Repositório desenvolvido como parte do desafio da DIO sobre AWS CloudFormation.

O objetivo deste laboratório foi compreender os conceitos fundamentais do AWS CloudFormation, entender o funcionamento das Stacks e conhecer o processo de criação de recursos na AWS utilizando Infrastructure as Code (IaC).

> **Observação:** Este repositório contém a documentação dos estudos e um template de exemplo. A execução prática da Stack não foi realizada por indisponibilidade de acesso a uma conta AWS.


Objetivos

- Entender o conceito de Infrastructure as Code (IaC).
- Conhecer o AWS CloudFormation.
- Aprender o que é uma Stack.
- Compreender a estrutura de um template em YAML.
- Conhecer a criação de Stacks para infraestrutura e Firewall.


Conteúdo estudado

O que é AWS CloudFormation

O AWS CloudFormation é um serviço da AWS que permite criar e gerenciar recursos da nuvem através de arquivos de configuração (templates), eliminando a necessidade de criar cada recurso manualmente.

Com ele é possível automatizar toda a infraestrutura utilizando código.


Criando Stacks

Uma Stack representa um conjunto de recursos AWS criados e gerenciados pelo CloudFormation.

Durante as aulas foi apresentado o fluxo de criação de uma Stack utilizando um template escrito em YAML.

O processo consiste em:

1. Criar o template.
2. Enviar o template ao CloudFormation.
3. Criar a Stack.
4. Acompanhar os eventos de criação.
5. Atualizar ou excluir a Stack quando necessário.


Criando Stacks de Firewall

Também foi apresentado o conceito de criação de infraestrutura relacionada à segurança utilizando CloudFormation, demonstrando como recursos podem ser provisionados automaticamente através de templates.

Esse processo permite padronizar configurações e reduzir erros durante implantações.


Estrutura do repositório

```
.
├── README.md
└── template.yaml
```


Template de exemplo

O arquivo `template.yaml` demonstra uma estrutura básica de uma Stack utilizando CloudFormation.

---

Aprendizados

Durante este laboratório aprendi:

- O conceito de Infrastructure as Code.
- Como funciona o AWS CloudFormation.
- O que é uma Stack.
- A estrutura básica de um template YAML.
- Como o CloudFormation automatiza a criação de infraestrutura.
- A importância da automação para padronização e escalabilidade.


Tecnologias

- AWS CloudFormation
- YAML
- Git
- GitHub


Referências

- https://docs.aws.amazon.com/cloudformation/
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
- https://github.com/
