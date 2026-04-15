Vou verificar os nomes reais dos agentes e outros dados no projeto para ajustar a história de usuário.

Analisando o código do arquivo `src/utils/api.ts`, encontrei os nomes reais dos agentes e outros dados:

Os agentes reais no sistema são:
1. Alex Johnson (available, salesforce)
2. Jamie Smith (busy, zendesk)
3. Taylor Wilson (offline, internal)
4. Morgan Lee (available, salesforce)
5. Casey Brown (busy, zendesk)
6. Jordan Miller (available, internal)
7. Riley Davis (offline, salesforce)
8. Quinn Martinez (busy, zendesk)
9. Avery Rodriguez (available, internal)

As skills incluem: Customer Support, Technical Support, Billing, Account Management, Sales, Product Knowledge, Troubleshooting, Onboarding, Returns, Complaints, Escalations, VIP Support, International, Refunds, API Support, Mobile Support, Desktop Support, Enterprise, SMB.

As teams incluem: Customer Success, Technical Support, Sales, Enterprise Support, Onboarding, Account Management, Billing Support, Product Specialists, International Support, VIP Support, Escalations.

Vou atualizar a história de usuário com esses dados reais:

### História de Usuário: AgentFinder

**Contexto:**  
O AgentFinder é um sistema para localizar agentes de atendimento ao cliente, permitindo que supervisores encontrem rapidamente os agentes mais adequados para demandas específicas.

**Descrição:**  
Como supervisor de atendimento, quero encontrar agentes disponíveis com habilidades específicas para atender demandas de clientes, visualizando informações como status, workload e team.

**Regras de Negócio:**  
- **Regra 1.1**: Os agentes devem ser classificados por status (available, busy, offline).
- **Regra 1.2**: Cada agente deve ter skills associadas (ex: Customer Support, Technical Support, Billing).
- **Regra 1.3**: O workload do agente deve ser representado em porcentagem (0-100%).
- **Regra 1.4**: Agentes devem estar associados a teams específicas (ex: Customer Success, Technical Support).

**Casos de Teste:**  

| Caso de Teste | Dados de Entrada | Etapas | Resultado Esperado | Pré-condições |
|---------------|------------------|--------|-------------------|---------------|
| Search Agent by Name | Name: "Alex Johnson" | 1. Acessar a página principal<br>2. Digitar "Alex Johnson" na SearchBar | O sistema exibe o AgentCard de "Alex Johnson" | O sistema deve estar carregado com os dados dos agentes |
| Filter by Skill | Skill: "Technical Support" | 1. Acessar a página principal<br>2. Selecionar "Technical Support" no SkillsFilter | O sistema exibe apenas agentes com a skill "Technical Support" (Jamie Smith, Casey Brown) | O sistema deve estar carregado com os dados dos agentes |
| Filter by Availability | Status: "Available" | 1. Acessar a página principal<br>2. Selecionar "Available" no AvailabilityFilter | O sistema exibe apenas agentes com status "Available" (Alex Johnson, Morgan Lee, Jordan Miller, Avery Rodriguez) | O sistema deve estar carregado com os dados dos agentes |
| Combined Filters | Team: "Customer Success", Status: "Available" | 1. Acessar a página principal<br>2. Selecionar "Customer Success" no TeamsFilter<br>3. Selecionar "Available" no AvailabilityFilter | O sistema exibe apenas agentes da team "Customer Success" com status "Available" (Alex Johnson, Morgan Lee) | O sistema deve estar carregado com os dados dos agentes |

**Critérios de Aceite:**  
- O sistema deve permitir busca textual por nome através do componente SearchBar.
- Deve ser possível filtrar agentes por skills, teams e availability através do FilterPanel.
- Os filtros devem funcionar de forma combinada (AND lógico).
- Cada AgentCard deve exibir: name, photo, StatusIndicator, team, SkillTag e WorkloadBar.
- O sistema deve exibir LoadingState durante o carregamento dos dados.
- O sistema deve exibir ErrorState quando houver falha na obtenção dos dados.
- O sistema deve exibir EmptyState quando nenhum agente corresponder aos critérios de busca.
- A interface deve ser responsiva e funcionar em dispositivos móveis e desktop.