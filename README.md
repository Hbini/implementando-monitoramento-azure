# Implementando Monitoramento no Azure

Documentação completa sobre implementação de monitoramento de recursos no Microsoft Azure, incluindo resumos, anotações, dicas e exemplos práticos para a certificação AZ-104.

## 📚 Índice

- [Introdução](#introdução)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Ferramentas de Monitoramento](#ferramentas-de-monitoramento)
- [Passo a Passo Prático](#passo-a-passo-prático)
- [Dicas e Boas Práticas](#dicas-e-boas-práticas)
- [Recursos Úteis](#recursos-úteis)

## Introdução

O monitoramento de recursos no Microsoft Azure é fundamental para manter a visibilidade, o controle e a resposta proativa sobre eventos críticos no ambiente de nuvem. Este repositório concentra conhecimentos adquiridos durante o treinamento AZ-104, focando em máquinas virtuais (VMs) e recursos associados.

## Conceitos Fundamentais

### O que é Monitoramento?

Monitoramento no Azure envolve a coleta, análise e resposta a dados sobre o desempenho e a integridade dos recursos. Permite:

- **Visibilidade**: Acompanhar o estado de recursos em tempo real
- **Controle**: Gerenciar a utilização de recursos
- **Resposta Proativa**: Alertas para eventos críticos
- **Otimização**: Melhorar desempenho e reduzir custos

### Importância para VMs

Para Máquinas Virtuais, o monitoramento é essencial para:

- Detectar exclusões ou problemas de disponibilidade
- Monitorar CPU, memória e disco
- Registrar eventos do sistema operacional
- Gerar alertas automáticos

## Ferramentas de Monitoramento

### 1. Azure Monitor

Serviço centralizado para coleta de dados de telemetria:

- **Métricas**: Dados numéricos coletados em tempo real
- **Logs**: Dados estruturados sobre eventos
- **Alertas**: Notificações automáticas
- **Workbooks**: Visualização customizável de dados

### 2. Application Insights

Monitoramento específ ico para aplicações:

- Rastreamento de dependências
- Análise de desempenho
- Detecção de anomalias

### 3. Log Analytics

Armazena e analisa logs:

- Kusto Query Language (KQL)
- Criação de alertas
- Dashboards personalizados

### 4. Action Groups

Gerencia respostas a alertas:

- Notificações por email
- SMS
- Webhooks
- Funções do Azure

## Passo a Passo Prático

### Configurar Monitoramento de VM

#### Passo 1: Criar Recurso no Azure

Crie uma máquina virtual ou use uma existente.

#### Passo 2: Habilitar Monitoramento

1. Acesse a VM no Portal do Azure
2. Vá para a seção "Insights"
3. Clique em "Habilitar"
4. Selecione ou crie um espaço de trabalho do Log Analytics

#### Passo 3: Configurar Métricas

1. Na VM, selecione "Métricas"
2. Escolha métricas relevantes (CPU, Memória, Disco)
3. Configure gráficos

#### Passo 4: Criar Alertas

1. Vá para "Alertas"
2. Clique em "Nova Regra de Alerta"
3. Defina condições (ex: CPU > 80%)
4. Configure ações (grupo de ação)
5. Salve a regra

#### Passo 5: Monitorar Exclusões de VM

Usando o Azure Monitor para detectar exclusões:

```kusto
AzureActivity
| where OperationName == "Delete Virtual Machine"
| where ActivityStatus == "Succeeded"
| project TimeGenerated, Caller, OperationName, Resource
```

## Dicas e Boas Práticas

### 1. Planejamento de Monitoramento

- Defina quais recursos precisam ser monitorados
- Estabeleça KPIs (indicadores-chave de desempenho)
- Crie alertas apropriat os para seu ambiente

### 2. Configuração de Alertas

- Não crie muitos alertas (evita faça cansada)
- Use grupos de ação para respostas automáticas
- Configure escalonamento de severidade

### 3. Análise de Dados

- Use Log Analytics para análises profundas
- Crie Workbooks para visualizar dados
- Estabeleça tendências e padrões

### 4. Otimização de Custos

- Configure retenção apropriada de logs
- Use camadas de armazenamento
- Identifique recursos ociosos

## Recursos Úteis

### Documentações Oficiais

- [Documentação oficial do Azure Monitor](https://docs.microsoft.com/pt-br/azure/azure-monitor/)
- [Configurar monitoramento de máquinas virtuais](https://learn.microsoft.com/pt-br/training/modules/configure-monitoring-virtual-machines/)
- [Azure CLI - Azure Monitor](https://docs.microsoft.com/pt-br/cli/azure/monitor/)

### Conceitos Relacionados

- AZ-104 Certification Path
- Azure Security Best Practices
- Azure Cost Management

### Ferramentas Recomendadas

- Azure Portal
- Azure CLI
- Azure PowerShell
- Azure Resource Manager (ARM)

## Notas Importantes

- Sempre teste alertas em ambiente de teste primeiro
- Mantenha registros de ações importantes
- Revise regularmente configurações de monitoramento
- Documente processos e procedimentos

---

**Autor**: Desafio DIO - Implementando Monitoramento no Azure

**Data**: Novembro 2025

**Status**: Documentação em Progresso
