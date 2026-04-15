### user-story.md [coder:save]
# História de Usuário: Agent Finder

## Título
Como um supervisor de atendimento, quero encontrar agentes disponíveis com habilidades específicas para atribuir casos urgentes

## Descrição
Como supervisor de uma central de atendimento, preciso rapidamente localizar agentes que estejam disponíveis e possuam habilidades específicas para atender casos prioritários. Preciso visualizar informações relevantes sobre cada agente, como status atual, carga de trabalho e competências, para tomar decisões informadas sobre alocação de tarefas.

## Critérios de Aceitação

1. Devo poder pesquisar agentes pelo nome
2. Devo poder filtrar agentes por status (disponível, ocupado, offline)
3. Devo poder filtrar agentes por habilidades específicas
4. Devo poder filtrar agentes por equipes
5. Devo poder aplicar múltiplos filtros simultaneamente
6. Devo poder limpar todos os filtros com um único clique
7. Devo visualizar informações detalhadas sobre cada agente:
   - Nome e foto
   - Status de disponibilidade
   - Carga de trabalho atual
   - Habilidades/competências
   - Equipe(s)
   - Métricas de desempenho
8. A interface deve ser responsiva e funcionar em dispositivos desktop e tablets
9. Devo receber feedback visual quando não houver resultados para minha busca
10. A interface deve atualizar automaticamente os dados dos agentes a cada minuto

## Definição de Pronto

- Todos os critérios de aceitação foram atendidos
- Testes manuais foram executados e aprovados
- Testes automatizados foram implementados para os fluxos críticos
- A interface é acessível e funciona em diferentes navegadores
- O código foi revisado e aprovado
[coder:end]

### test-planning-prompt.md [coder:save]
# Prompt para Planejamento de Testes do Agent Finder

## Objetivo
Desenvolver um plano de testes abrangente para o componente Agent Finder, incluindo cenários de teste em formato Gherkin (PT-BR) que possam ser usados tanto para testes manuais quanto para automação.

## Instruções
Com base na história de usuário do Agent Finder, crie cenários de teste em formato Gherkin (Dado/Quando/Então) que cubram as principais funcionalidades e fluxos do usuário. Foque nos seguintes aspectos:

1. Busca e filtragem de agentes
2. Visualização de informações dos agentes
3. Comportamento da interface em diferentes estados
4. Fluxos completos de uso da aplicação

## Cenários de Teste em Gherkin (PT-BR)

### Cenário 1: Busca por nome de agente
```gherkin
Dado que estou na página do Agent Finder
Quando eu digito "Carlos" no campo de busca
Então apenas os agentes com "Carlos" no nome são exibidos na lista
```

### Cenário 2: Filtro por disponibilidade
```gherkin
Dado que estou na página do Agent Finder
Quando eu seleciono o filtro de status "Disponível"
Então apenas os agentes com status "Disponível" são exibidos na lista
```

### Cenário 3: Filtro por habilidades
```gherkin
Dado que estou na página do Agent Finder
Quando eu seleciono a habilidade "Suporte Técnico" no filtro de habilidades
Então apenas os agentes com a habilidade "Suporte Técnico" são exibidos na lista
```

### Cenário 4: Filtro por equipe
```gherkin
Dado que estou na página do Agent Finder
Quando eu seleciono a equipe "Vendas" no filtro de equipes
Então apenas os agentes da equipe "Vendas" são exibidos na lista
```

### Cenário 5: Combinação de múltiplos filtros
```gherkin
Dado que estou na página do Agent Finder
Quando eu seleciono o status "Disponível"
E seleciono a habilidade "Atendimento ao Cliente"
E seleciono a equipe "Suporte"
Então apenas os agentes disponíveis com habilidade "Atendimento ao Cliente" da equipe "Suporte" são exibidos
```

### Cenário 6: Limpar filtros
```gherkin
Dado que estou na página do Agent Finder com filtros aplicados
Quando eu clico no botão "Limpar filtros"
Então todos os agentes são exibidos na lista
E nenhum filtro permanece selecionado
```

### Cenário 7: Verificação de informações no card do agente
```gherkin
Dado que estou na página do Agent Finder
Quando eu visualizo o card de um agente
Então devo ver o nome do agente
E devo ver o status de disponibilidade
E devo ver a carga de trabalho atual
E devo ver as habilidades do agente
E devo ver a equipe do agente
```

### Cenário 8: Indicador de status correto
```gherkin
Dado que estou na página do Agent Finder
Quando eu visualizo um agente com status "Disponível"
Então o indicador de status deve estar verde
E deve exibir o texto "Disponível"
```

### Cenário 9: Barra de carga de trabalho
```gherkin
Dado que estou na página do Agent Finder
Quando eu visualizo um agente com carga de trabalho de 75%
Então a barra de carga de trabalho deve estar preenchida em 75%
E deve ter a cor amarela indicando carga moderada
```

### Cenário 10: Estado vazio (sem resultados)
```gherkin
Dado que estou na página do Agent Finder
Quando eu busco por um nome que não existe
Então devo ver uma mensagem indicando que não foram encontrados resultados
E devo ter a opção de limpar os filtros
```

### Cenário 11: Fluxo completo E2E (candidato para automação)
```gherkin
Dado que estou na página do Agent Finder
Quando eu seleciono o status "Disponível"
E digito "Ana" no campo de busca
E seleciono a habilidade "Vendas"
Então vejo apenas agentes disponíveis chamados "Ana" com habilidade em "Vendas"
Quando eu clico no botão "Limpar filtros"
Então todos os agentes são exibidos novamente
Quando eu seleciono a equipe "Suporte Técnico"
E seleciono a plataforma "Salesforce"
Então vejo apenas agentes da equipe "Suporte Técnico" na plataforma "Salesforce"
```

## Sugestões para Automação

Para automação front-end, recomendo priorizar os seguintes cenários:

1. **Cenário 11: Fluxo completo E2E** - Este cenário cobre múltiplas funcionalidades em um único fluxo
2. **Cenário 5: Combinação de múltiplos filtros** - Testa a lógica de filtragem combinada
3. **Cenário 6: Limpar filtros** - Verifica a funcionalidade de reset
4. **Cenário 10: Estado vazio** - Testa o comportamento da UI quando não há resultados

Estes cenários cobrem os fluxos mais críticos e podem ser implementados usando ferramentas como Cypress, Playwright ou Selenium.
[coder:end]