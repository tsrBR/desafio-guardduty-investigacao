# Investigação de Achados do Amazon GuardDuty

## Sobre o Projeto

Este repositório apresenta a solução desenvolvida para o Desafio Criativo da Digital Innovation One (DIO), com foco na construção de um prompt especializado na investigação de achados (Findings) do Amazon GuardDuty.

O objetivo é utilizar engenharia de prompt para orientar uma inteligência artificial na análise de alertas de segurança em ambientes AWS, organizando hipóteses, evidências, possíveis impactos e recomendações de resposta a incidentes.

## Objetivos

- Desenvolver um prompt estruturado para investigação de alertas do Amazon GuardDuty.
- Identificar possíveis atividades suspeitas em recursos da infraestrutura AWS.
- Diferenciar evidências confirmadas de hipóteses.
- Orientar a coleta e a verificação de evidências em serviços AWS.
- Avaliar possíveis impactos operacionais de medidas de contenção.
- Evitar conclusões sem fundamentação técnica.

## Cenário de Investigação

O cenário utilizado como referência envolve o seguinte achado do Amazon GuardDuty:

**Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`

Descrição: identificação de tentativas repetidas de autenticação SSH na porta 22 de uma instância Amazon EC2, podendo indicar uma tentativa de acesso não autorizado.

O recurso analisado representa uma instância utilizada para hospedar uma API de homologação de um ambiente de e-commerce.

## Metodologia

O desenvolvimento do prompt foi dividido em três etapas:

### 1. Identificação do achado e público-alvo

Definição do tipo de alerta, recurso afetado, severidade, período da atividade e perfil técnico do responsável pela análise.

### 2. Contextualização do ambiente e definição de regras

Descrição do ambiente AWS, dos controles de segurança existentes e das informações ainda não verificadas.

Também foram estabelecidas regras para impedir que a inteligência artificial invente informações ou apresente hipóteses como fatos.

### 3. Consolidação e validação do prompt

Unificação das instruções em um único prompt e definição de cenários de teste para avaliar a qualidade das respostas produzidas.

## Estrutura da Investigação

O prompt orienta a inteligência artificial a apresentar a análise na seguinte sequência:

1. Interpretação do achado em linguagem simples.
2. Identificação de hipóteses possíveis.
3. Evidências necessárias para confirmar ou descartar cada hipótese.
4. Recomendações de contenção, considerando impactos operacionais.
5. Informações pendentes para conclusão da investigação.
6. Conclusão provisória fundamentada nas evidências disponíveis.

## Tecnologias e Serviços Relacionados

- **Amazon GuardDuty:** serviço de detecção de ameaças na AWS.
- **Amazon EC2:** serviço de computação em nuvem utilizado no cenário.
- **AWS CloudTrail:** registro de atividades e chamadas de API na AWS.
- **VPC Flow Logs:** monitoramento de metadados do tráfego de rede.
- **GitHub:** versionamento e publicação do material desenvolvido.
- **Engenharia de Prompt:** estruturação de instruções para orientar modelos de inteligência artificial.

## Arquivo Principal

O material desenvolvido neste desafio está disponível no seguinte arquivo:

[`prompt_investigacao_guardduty.md`](prompt_investigacao_guardduty.md)

O documento contém o prompt completo, as instruções de investigação, as regras de confiabilidade e os cenários de validação.

## Critérios de Validação

Foram definidos três cenários para testar o comportamento do prompt:

- **Teste 1:** investigação de tentativas de força bruta SSH em uma instância EC2.
- **Teste 2:** verificação da capacidade de reconhecer informações ausentes, sem inventar dados.
- **Teste 3:** análise de um cenário ambíguo envolvendo o achado `Policy:IAMUser/RootCredentialUsage` durante uma migração planejada.

Os testes buscam verificar a separação entre fatos e hipóteses, a indicação de fontes de evidência e a fundamentação das recomendações.

## Considerações de Segurança

O Amazon GuardDuty identifica atividades potencialmente suspeitas, mas um achado isolado não comprova necessariamente o comprometimento de um recurso.

A investigação deve considerar evidências complementares, contexto operacional e validação humana antes da adoção de medidas de contenção.

Este projeto possui finalidade educacional e não executa ações diretamente na infraestrutura AWS.

## Autor

**tsrBR**

Projeto desenvolvido como parte dos desafios práticos da trilha de aprendizagem da Digital Innovation One (DIO).

## Licença

Material desenvolvido para fins educacionais. A utilização e distribuição devem respeitar os termos e as condições dos serviços e tecnologias mencionados.
