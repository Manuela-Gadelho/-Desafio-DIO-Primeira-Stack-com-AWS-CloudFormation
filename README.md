🚀 Desafio DIO: Primeira Stack com AWS CloudFormation
📚 Entendendo o Desafio

Este repositório foi criado como parte do laboratório da Digital Innovation One (DIO) com o objetivo de aplicar, na prática, os conceitos aprendidos sobre infraestrutura como código (IaC) utilizando o AWS CloudFormation.
O foco é demonstrar a criação e gerenciamento de uma Stack AWS, além de documentar o processo para servir como material de apoio e estudo contínuo.

🎯 Objetivos de Aprendizagem

Ao concluir este desafio, eu fui capaz de:

✅ Aplicar conceitos de CloudFormation na prática, criando e gerenciando uma stack AWS.

✅ Documentar processos técnicos de forma clara e estruturada.

✅ Utilizar o GitHub como ferramenta de documentação e compartilhamento técnico.

✅ Consolidar o entendimento sobre Infraestrutura como Código (IaC) e automação em nuvem.

☁️ O que é o AWS CloudFormation?

O AWS CloudFormation é um serviço que permite provisionar e gerenciar recursos da AWS (como EC2, S3, RDS, etc.) de forma automatizada por meio de templates declarativos em YAML ou JSON.
Isso garante reprodutibilidade, escalabilidade e controle de versão da infraestrutura em nuvem.

🛠️ Etapas Realizadas

Configuração do Ambiente

Acesso ao console da AWS.

Verificação das permissões de IAM necessárias para criação de recursos.

Criação do Template CloudFormation

Definição dos recursos (exemplo: S3 Bucket, EC2 Instance, Security Group).

Estruturação do arquivo em YAML com os blocos principais:

AWSTemplateFormatVersion

Description

Resources

Implantação da Stack

Upload do template no console do CloudFormation.

Execução da criação da Stack e acompanhamento dos logs de eventos.

Validação

Acesso aos recursos criados (por exemplo, bucket S3 ou instância EC2).

Verificação de parâmetros, outputs e status da stack.

Encerramento e Limpeza

Exclusão da Stack para evitar custos.

Revisão do template e anotações sobre possíveis melhorias.

💡 Insights e Aprendizados

Durante o desenvolvimento deste desafio, aprendi que:

A automação com CloudFormation é essencial para ambientes consistentes e escaláveis.

O uso de templates versionados no GitHub facilita a colaboração e o reuso de infraestrutura.

Entender os blocos de um template (Resources, Parameters, Outputs) é fundamental para criar stacks eficientes.

Pequenos erros de sintaxe em YAML podem causar falhas — é importante validar o template antes de implantar.

🧠 Próximos Passos

Criar templates mais complexos com múltiplos recursos e dependências.

Automatizar o deploy via CLI (aws cloudformation deploy).

Integrar CloudFormation com CI/CD pipelines.

✍️ Autora

Manuela Moreira
