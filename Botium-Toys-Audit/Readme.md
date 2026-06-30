# Auditoria de Segurança e Conformidade: Botium Toys

## 📋 Resumo Executivo
Este projeto consiste em uma auditoria de segurança interna e avaliação de riscos para a Botium Toys, uma empresa em expansão no comércio eletrônico. O objetivo foi analisar a infraestrutura atual, identificar vulnerabilidades frente aos frameworks **NIST CSF**, **PCI DSS** e **GDPR**, e propor mitigações técnicas.

## 🎯 Escopo da Auditoria
A avaliação cobriu os seguintes ativos críticos:
* Infraestrutura de rede interna e controles de firewall.
* Banco de dados local armazenando informações de cartões de crédito.
* Políticas de controle de acesso (IAM) e gerenciamento de senhas.
* Planos de Continuidade de Negócios e Recuperação de Desastres (BCDR).

## 🚨 Principais Riscos Identificados (Gap Analysis)
* **Controle de Acesso e IAM:** Ausência de Princípio do Privilégio Mínimo (Least Privilege) e Segregação de Funções. Acesso irrestrito a dados PII/SPII.
* **Criptografia:** Dados de transações armazenados no banco de dados interno em texto claro (Data at Rest), violando normas do PCI DSS.
* **Resiliência e Disponibilidade:** Inexistência de rotinas de backup ou planos de recuperação de desastres.

## 🛠️ Recomendações Técnicas Implementadas
1. **Role-Based Access Control (RBAC):** Arquitetura de políticas restritivas para garantir que apenas sistemas e usuários autorizados tenham acesso a instâncias de banco de dados e dados PII.
2. **Criptografia AES-256:** Recomendação de implementação de protocolos criptográficos robustos para proteger dados em repouso e em trânsito.
3. **Plano de Disaster Recovery:** Estruturação de rotinas de backup automatizadas e isoladas para garantir a disponibilidade (Tríade CIA).

## 📄 Artefatos do Projeto
* [Checklist de Controles e Conformidade - Preenchido (PDF/XLSX)](./artifacts/Controls%20and%20compliance%20checklist.pdf)
* [Relatório de Avaliação de Riscos Base (PDF)](./artifacts/Control%20categories.pdf)