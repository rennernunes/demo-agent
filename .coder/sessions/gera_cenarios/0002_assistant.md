# Plano de Testes para o Agent Finder

## Cenários de Teste em Formato Gherkin (PT-BR)

Baseado na análise do código fonte do projeto, desenvolvi os seguintes cenários de teste utilizando os dados reais do sistema.

### Cenários para Testes Manuais

#### 1. Busca e Filtragem de Agentes

**Cenário 1.1: Busca de agente por nome**
```gherkin
Funcionalidade: Busca de agentes
  Como supervisor de atendimento
  Quero poder buscar agentes pelo nome
  Para encontrar rapidamente um agente específico

  Cenário: Busca de agente por nome existente
    Dado que estou na página principal do Agent Finder
    Quando eu digito "Alex Johnson" na barra de busca
    Então o sistema deve exibir apenas o card do agente "Alex Johnson"
    E o card deve mostrar que ele pertence à equipe "Customer Success"
    E o card deve mostrar que ele possui as habilidades "Customer Support", "Billing" e "Refunds"
```

**Cenário 1.2: Filtragem por status de disponibilidade**
```gherkin
Funcionalidade: Filtragem de agentes por disponibilidade
  Como supervisor de atendimento
  Quero filtrar agentes por status de disponibilidade
  Para encontrar agentes com o status desejado

  Cenário: Filtragem por status "available"
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono o status "available" no filtro de disponibilidade
    Então o sistema deve exibir apenas os agentes com status "available"
    E os agentes "Alex Johnson", "Morgan Lee", "Jordan Miller" e "Avery Rodriguez" devem ser exibidos
    E os agentes "Jamie Smith", "Taylor Wilson", "Casey Brown", "Riley Davis" e "Quinn Martinez" não devem ser exibidos
```

**Cenário 1.3: Filtragem por habilidade**
```gherkin
Funcionalidade: Filtragem de agentes por habilidade
  Como supervisor de atendimento
  Quero filtrar agentes por habilidade
  Para encontrar agentes com as competências necessárias

  Cenário: Filtragem por habilidade "Technical Support"
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono a habilidade "Technical Support" no filtro de habilidades
    Então o sistema deve exibir apenas os agentes com a habilidade "Technical Support"
    E os agentes "Jamie Smith" e "Casey Brown" devem ser exibidos
    E os outros agentes não devem ser exibidos
```

**Cenário 1.4: Filtragem por equipe**
```gherkin
Funcionalidade: Filtragem de agentes por equipe
  Como supervisor de atendimento
  Quero filtrar agentes por equipe
  Para encontrar agentes de uma equipe específica

  Cenário: Filtragem por equipe "Sales"
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono a equipe "Sales" no filtro de equipes
    Então o sistema deve exibir apenas os agentes que pertencem à equipe "Sales"
    E os agentes "Taylor Wilson" e "Avery Rodriguez" devem ser exibidos
    E os outros agentes não devem ser exibidos
```

**Cenário 1.5: Filtragem por plataforma**
```gherkin
Funcionalidade: Filtragem de agentes por plataforma
  Como supervisor de atendimento
  Quero filtrar agentes por plataforma
  Para encontrar agentes que trabalham em uma plataforma específica

  Cenário: Filtragem por plataforma "salesforce"
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono a plataforma "Salesforce" no filtro de plataformas
    Então o sistema deve exibir apenas os agentes que usam a plataforma "salesforce"
    E os agentes "Alex Johnson", "Morgan Lee" e "Riley Davis" devem ser exibidos
    E os outros agentes não devem ser exibidos
```

**Cenário 1.6: Combinação de filtros**
```gherkin
Funcionalidade: Combinação de filtros
  Como supervisor de atendimento
  Quero combinar diferentes filtros
  Para refinar minha busca por agentes

  Cenário: Combinação de filtros - status "available" e equipe "Customer Success"
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono o status "available" no filtro de disponibilidade
    E eu seleciono a equipe "Customer Success" no filtro de equipes
    Então o sistema deve exibir apenas os agentes com status "available" e da equipe "Customer Success"
    E o agente "Alex Johnson" e "Morgan Lee" devem ser exibidos
    E os outros agentes não devem ser exibidos
```

**Cenário 1.7: Busca por habilidade parcial**
```gherkin
Funcionalidade: Busca por texto parcial
  Como supervisor de atendimento
  Quero buscar agentes usando texto parcial
  Para encontrar agentes mesmo sem saber o nome completo

  Cenário: Busca por parte da habilidade
    Dado que estou na página principal do Agent Finder
    Quando eu digito "Support" na barra de busca
    Então o sistema deve exibir todos os agentes que possuem habilidades contendo "Support"
    E os agentes "Alex Johnson", "Jamie Smith", "Casey Brown" e "Quinn Martinez" devem ser exibidos
```

#### 2. Visualização de Informações dos Agentes

**Cenário 2.1: Verificação de informações no card do agente**
```gherkin
Funcionalidade: Visualização de informações do agente
  Como supervisor de atendimento
  Quero visualizar informações detalhadas de cada agente
  Para avaliar sua adequação para atender uma demanda

  Cenário: Verificação de informações completas no card do agente
    Dado que estou na página principal do Agent Finder
    Quando eu visualizo o card do agente "Morgan Lee"
    Então devo ver o nome "Morgan Lee"
    E devo ver o status "available"
    E devo ver a plataforma "Salesforce"
    E devo ver a carga de trabalho "50%"
    E devo ver o tempo médio de resposta "2m"
    E devo ver a satisfação "97%"
    E devo ver as habilidades "Customer Support", "Onboarding" e "Product Knowledge"
    E devo ver as equipes "Onboarding, Customer Success"
```

**Cenário 2.2: Verificação da barra de carga de trabalho**
```gherkin
Funcionalidade: Visualização da carga de trabalho
  Como supervisor de atendimento
  Quero visualizar a carga de trabalho atual de cada agente
  Para distribuir as demandas de forma equilibrada

  Cenário: Verificação da barra de carga de trabalho alta
    Dado que estou na página principal do Agent Finder
    Quando eu visualizo o card do agente "Casey Brown"
    Então devo ver a carga de trabalho "90%"
    E a barra de carga de trabalho deve estar quase completamente preenchida
    E a barra deve ter uma cor indicativa de alta carga
```

**Cenário 2.3: Verificação do indicador de status**
```gherkin
Funcionalidade: Visualização do status do agente
  Como supervisor de atendimento
  Quero visualizar claramente o status de cada agente
  Para identificar rapidamente quem está disponível

  Cenário: Verificação do indicador de status offline
    Dado que estou na página principal do Agent Finder
    Quando eu visualizo o card do agente "Taylor Wilson"
    Então devo ver o indicador de status "offline"
    E o indicador deve ter a aparência visual correspondente ao status offline
```

#### 3. Comportamento da Interface em Diferentes Estados

**Cenário 3.1: Estado de carregamento**
```gherkin
Funcionalidade: Estado de carregamento
  Como supervisor de atendimento
  Quero receber feedback visual durante o carregamento dos dados
  Para saber que o sistema está processando minha solicitação

  Cenário: Exibição do estado de carregamento inicial
    Dado que estou acessando a página principal do Agent Finder
    Quando a página está carregando os dados dos agentes
    Então devo ver um indicador de carregamento
    E após o carregamento, devo ver a lista de agentes
```

**Cenário 3.2: Estado vazio após aplicação de filtros**
```gherkin
Funcionalidade: Estado vazio após filtros
  Como supervisor de atendimento
  Quero receber feedback quando meus filtros não retornam resultados
  Para ajustar meus critérios de busca

  Cenário: Exibição do estado vazio após filtros sem correspondência
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono o status "available"
    E eu seleciono a equipe "VIP Support"
    Então devo ver uma mensagem indicando que nenhum agente foi encontrado
    E devo ver uma opção para limpar os filtros
```

**Cenário 3.3: Atualização automática dos dados**
```gherkin
Funcionalidade: Atualização automática dos dados
  Como supervisor de atendimento
  Quero que os dados dos agentes sejam atualizados automaticamente
  Para ter informações sempre atualizadas

  Cenário: Verificação da atualização automática
    Dado que estou na página principal do Agent Finder
    Quando eu aguardo por 60 segundos
    Então os dados dos agentes devem ser atualizados automaticamente
    E devo ver a hora da última atualização atualizada
```

#### 4. Fluxos Completos de Uso da Aplicação

**Cenário 4.1: Fluxo completo de busca e atribuição**
```gherkin
Funcionalidade: Fluxo completo de busca e atribuição
  Como supervisor de atendimento
  Quero encontrar e atribuir um agente adequado para uma demanda
  Para garantir o atendimento eficiente ao cliente

  Cenário: Busca, filtragem e atribuição de agente
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono o status "available" no filtro de disponibilidade
    E eu seleciono a habilidade "Billing" no filtro de habilidades
    E eu visualizo os agentes resultantes
    E eu clico no botão "Assign" do agente "Jordan Miller"
    Então o sistema deve iniciar o processo de atribuição para o agente "Jordan Miller"
```

**Cenário 4.2: Fluxo de visualização de perfil completo**
```gherkin
Funcionalidade: Visualização de perfil completo
  Como supervisor de atendimento
  Quero visualizar o perfil completo de um agente
  Para conhecer todos os detalhes relevantes

  Cenário: Acesso ao perfil completo do agente
    Dado que estou na página principal do Agent Finder
    Quando eu visualizo o card do agente "Alex Johnson"
    E eu clico no botão "View profile"
    Então o sistema deve exibir o perfil completo do agente "Alex Johnson"
    E devo ver todas as informações detalhadas do agente
```

**Cenário 4.3: Fluxo de reset de filtros**
```gherkin
Funcionalidade: Reset de filtros
  Como supervisor de atendimento
  Quero poder limpar todos os filtros aplicados
  Para iniciar uma nova busca

  Cenário: Aplicação e reset de múltiplos filtros
    Dado que estou na página principal do Agent Finder
    Quando eu seleciono o status "busy" no filtro de disponibilidade
    E eu seleciono a habilidade "Technical Support" no filtro de habilidades
    E eu seleciono a plataforma "Zendesk" no filtro de plataformas
    E eu clico no botão "Reset filters"
    Então todos os filtros devem ser limpos
    E devo ver todos os agentes disponíveis no sistema
```

**Cenário 4.4: Fluxo de uso de atalhos de teclado**
```gherkin
Funcionalidade: Uso de atalhos de teclado
  Como supervisor de atendimento
  Quero usar atalhos de teclado
  Para agilizar minha interação com o sistema

  Cenário: Uso do atalho para focar na busca
    Dado que estou na página principal do Agent Finder
    Quando eu pressiono a combinação de teclas "Ctrl+/"
    Então o foco deve ser movido para a barra de busca
```

### Cenários Selecionados para Automação

Dos cenários acima, selecionei os seguintes como mais relevantes para automação:

1. **Busca de agente por nome existente**
   - Verifica a funcionalidade básica de busca textual

2. **Filtragem por status "available"**
   - Verifica o filtro de disponibilidade, que é crítico para o negócio

3. **Filtragem por habilidade "Technical Support"**
   - Verifica o filtro de habilidades, essencial para encontrar agentes qualificados

4. **Combinação de filtros - status "available" e equipe "Customer Success"**
   - Verifica a lógica de combinação de filtros (AND lógico)

5. **Verificação de informações completas no card do agente**
   - Verifica se todas as informações necessárias estão sendo exibidas corretamente

6. **Estado vazio após filtros sem correspondência**
   - Verifica o comportamento do sistema quando não há resultados

7. **Aplicação e reset de múltiplos filtros**
   - Verifica a funcionalidade de reset de filtros

8. **Uso do atalho para focar na busca**
   - Verifica a acessibilidade e funcionalidade de atalhos de teclado

Estes cenários cobrem as principais funcionalidades do sistema e os fluxos mais críticos para o negócio, garantindo que as funcionalidades essenciais sejam testadas de forma automatizada.