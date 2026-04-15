# Context

All files complete source code.

## Project Structure

/
├── exercicios /
│   ├── exercicio_1_gera_doc.md
│   ├── exercicio_2_gera_testes.md
│   └── exercicio_3_nova_feature.md
├── exercicios_qa/
│   ├── exercicio_1_gera_doc_qa.md
│   ├── exercicio_2_gera_cenarios.md
│   ├── exercicio_3_prompt_analise_projeto
│   └── exercicio_4_implementa_testes.md
├── public/
│   └── index.html
├── src/
│   ├── __tests__/
│   │   └── components/
│   │       └── AgentFinder/
│   │           └── AgentCard.test.tsx
│   ├── components/
│   │   └── AgentFinder/
│   │       ├── filters/
│   │       │   ├── AvailabilityFilter.tsx
│   │       │   ├── SkillsFilter.tsx
│   │       │   └── TeamsFilter.tsx
│   │       ├── AgentCard.tsx
│   │       ├── AgentFinder.tsx
│   │       ├── AgentGrid.tsx
│   │       ├── EmptyState.tsx
│   │       ├── ErrorState.tsx
│   │       ├── FilterPanel.tsx
│   │       ├── LoadingState.tsx
│   │       ├── SearchBar.tsx
│   │       ├── SkillTag.tsx
│   │       ├── StatusIndicator.tsx
│   │       └── WorkloadBar.tsx
│   ├── styles/
│   │   ├── AgentFinder.css
│   │   ├── darkMode.css
│   │   └── variables.css
│   ├── types/
│   │   ├── agent.ts
│   │   └── filters.ts
│   ├── utils/
│   │   ├── api.ts
│   │   ├── filterUtils.ts
│   │   └── searchUtils.ts
│   ├── App.tsx
│   ├── README.md
│   ├── index.tsx
│   ├── react-app-env.d.ts
│   └── setupTests.ts
├── jest.config.js
├── package.json
└── tsconfig.json

## File Contents

### exercicios /exercicio_1_gera_doc.md
```
# Exercício 1

## Objetivo
Primeiro contato com o coder framework.

A proposta é gerar uma documentação técnica detalhada sobre uma funcionalidade do projeto "Agent Finder". O objetivo é exercitar a configuração do arquivo `.coderignore` e observar o funcionamento do coder-framework no contexto do projeto.

## Comentários sobre o prompt
Note que o prompt está configurado para documentar a funcionalidade "Agent Finder". Caso seja necessário documentar outra funcionalidade, basta substituir "Agent Finder" no prompt por outra funcionalidade desejada.  
Ao criar documentações técnicas, é importante definir o público-alvo e o conteúdo esperado, garantindo clareza e padronização.  
Quando obtiver um resultado satisfatório, você pode incrementar o prompt com exemplos, como demonstrado aqui.

## Arquivos

### .coderignore
Adicione o seguinte conteúdo ao `.coderignore`:

*
!src/

**Comentário**:  
As linhas incluídas no `.coderignore` configuram o contexto para incluir apenas os arquivos relacionados à funcionalidade "Agent Finder".  
- A primeira linha (`*`) define que todos os arquivos devem ser ignorados.  
- A segunda linha (`!*Agent*`) especifica que os arquivos com "Agent" no caminho não devem ser ignorados.  

Após configurar o `.coderignore`, verifique se o contexto criado está de acordo com a configuração.

### Configurando o prompt

Utilize o prompt abaixo para gerar a documentação técnica:

#### Prompt
Você é um engenheiro de software especializado em documentação técnica.

Sua tarefa é criar uma documentação detalhada das funcionalidades implementadas no projeto "Agent Finder".  
Público-alvo: Esta documentação deve ser destinada ao time técnico, fornecendo uma visão clara da arquitetura, componentes e fluxos de dados, sem omitir detalhes técnicos relevantes.

### Instruções
Por favor, siga as instruções abaixo:

1. **Introdução**: Descreva brevemente o objetivo do projeto "Agent Finder" e sua importância.
2. **Arquitetura do Projeto**: Explique a estrutura do projeto, incluindo a organização dos componentes principais e como eles interagem.
3. **Componentes Principais**: Detalhe os componentes principais (`AgentCard`, `AgentFinder`, `FilterPanel`, etc.), incluindo suas props, estados internos e funções principais.
4. **Fluxo de Dados**: Descreva como os dados são gerenciados, incluindo chamadas de API, manipulação de estado e aplicação de filtros.
5. **Funcionalidades de Filtro e Pesquisa**: Explique como os filtros e a pesquisa são implementados, destacando o uso de debounce e a aplicação de critérios de busca.
6. **Acessibilidade e Responsividade**: Destaque as práticas de acessibilidade e design responsivo adotadas no projeto.

### Exemplo de uma boa documentação

# Documentação Técnica do Projeto "Agent Finder"

## Introdução

O "Agent Finder" é uma aplicação React desenvolvida para gerenciar e localizar agentes com base em critérios como disponibilidade, habilidades e equipes. Ele permite que os usuários filtrem e pesquisem agentes de forma eficiente, otimizando o gerenciamento de equipes.

## Arquitetura do Projeto

O projeto é estruturado em componentes reutilizáveis organizados em pastas. Ele utiliza React com TypeScript, gerenciamento de estado local e integração com APIs para buscar dados de agentes. A aplicação é responsiva e acessível, garantindo uma boa experiência para todos os usuários.

## Componentes Principais

### 1. `AgentCard`
- **Descrição**: Renderiza informações sobre um agente, como nome, status, habilidades e equipes.
- **Props**:
  - `agent`: Objeto contendo os dados do agente.
- **Funções Internas**:
  - `formatLastActive`: Formata o timestamp da última atividade do agente.
  - `getPlatformIcon`: Retorna o ícone correspondente à plataforma do agente.

### 2. `AgentFinder`
- **Descrição**: Componente principal que gerencia o estado global, busca dados de agentes e aplica filtros e pesquisa.
- **Estados**:
  - `agents`: Lista de agentes carregados.
  - `filteredAgents`: Lista de agentes após aplicação de filtros e pesquisa.
  - `filters`: Estado dos filtros aplicados.
- **Funções Internas**:
  - `loadAgents`: Busca os dados dos agentes via API.
  - `handleSearch`: Aplica debounce na pesquisa.
  - `handleFilterChange`: Atualiza os filtros aplicados.

### 3. `FilterPanel`
- **Descrição**: Gerencia os filtros de disponibilidade, habilidades, equipes e plataformas.
- **Props**:
  - `filters`: Estado atual dos filtros.
  - `onFilterChange`: Função para atualizar os filtros.

## Fluxo de Dados

1. **Carregamento de Dados**:
   - Os dados dos agentes são buscados da API `fetchAgents` e armazenados no estado global.
2. **Aplicação de Filtros**:
   - Os filtros são aplicados usando a função `filterAgents`, que filtra os agentes com base nos critérios selecionados.
3. **Pesquisa**:
   - A pesquisa é implementada com debounce para evitar chamadas excessivas durante a digitação.

## Funcionalidades de Filtro e Pesquisa

- **Filtros**:
  - Disponibilidade: Filtra agentes por status (`available`, `busy`, `offline`).
  - Habilidades: Filtra agentes por habilidades específicas.
  - Equipes: Filtra agentes por equipes associadas.
  - Plataformas: Filtra agentes por plataformas como Salesforce e Zendesk.
- **Pesquisa**:
  - Permite buscar agentes por nome ou habilidades.
  - Implementada com debounce para otimizar a experiência do usuário.

## Acessibilidade e Responsividade

- **Acessibilidade**:
  - Uso de atributos `aria` para melhorar a navegação por leitores de tela.
  - Atalhos de teclado para facilitar a interação (ex.: `Alt+A` para alternar o filtro de disponibilidade).
- **Responsividade**:
  - Layout adaptado para diferentes tamanhos de tela, com comportamento específico para dispositivos móveis e desktops.

Utilize o exemplo acima como referência para criar uma documentação técnica completa e detalhada que atenda às necessidades do time técnico.
```

### exercicios /exercicio_2_gera_testes.md
```
# Exercício 2

## Objetivo
Familiarizar-se com a criação de testes unitários em uma aplicação React utilizando TypeScript. O exercício visa garantir que você compreenda como configurar o ambiente de testes e desenvolver testes eficazes para componentes do projeto "Agent Finder".

## Comentários sobre o prompt
O prompt foi elaborado para guiar a criação de testes unitários, focando nas melhores práticas de desenvolvimento. Ele pode ser adaptado para diferentes componentes ou funcionalidades, bastando ajustar os casos de teste conforme necessário. A definição clara do escopo dos testes e a utilização de boas práticas são essenciais para a manutenção de um código de qualidade.

## Arquivos

### .coderignore
Adicione o seguinte conteúdo ao `.coderignore`:

*
!*test*

**Comentário**:  
As linhas incluídas no `.coderignore` configuram o contexto para incluir apenas os arquivos relacionados a testes.  
- A primeira linha (`*`) define que todos os arquivos devem ser ignorados.  
- A segunda linha (`!*test*`) especifica que os arquivos com "test" no caminho não devem ser ignorados.  

Após configurar o `.coderignore`, verifique se o contexto criado está de acordo com a configuração.

### Configurando o prompt

Utilize o prompt abaixo para guiar a criação dos testes unitários:

## Prompt Otimizado

Você é um engenheiro de software sênior especializado em testes unitários utilizando Jest. Sua missão é revisar um projeto de software e identificar todos os componentes que ainda não possuem cobertura de testes unitários. O projeto possui uma pasta chamada `__tests__`, onde há exemplos de testes que seguem as melhores práticas de desenvolvimento. Utilize esses exemplos como referência para garantir a qualidade dos novos testes. Forneça uma lista detalhada dos componentes sem cobertura, priorizando aqueles que são críticos para o funcionamento do sistema.

### Contexto Específico
- Linguagem de programação: JavaScript
- Framework de testes: Jest
- Estrutura do projeto: Segue o padrão MVC
- Objetivo: Maximizar a cobertura de testes unitários

### Exemplos para o Contexto
- Componentes críticos: Autenticação, Processamento de pagamento
- Boas práticas: Testes isolados, uso de mocks e stubs, cobertura de casos de borda
```

### exercicios /exercicio_3_nova_feature.md
```
# Exercício 3

## Objetivo
Implementar a nova feature "Profile" no projeto "Agent Finder". O objetivo deste exercício é criar um modal que exibe as informações detalhadas do perfil de um agente quando o botão "View profile" é clicado. O exercício também visa reforçar boas práticas de desenvolvimento, acessibilidade e integração de novas funcionalidades em projetos existentes.

## Comentários sobre o prompt
O prompt foi elaborado para guiar a implementação da feature "Profile". Ele descreve os requisitos funcionais e não funcionais da nova funcionalidade, além de destacar boas práticas de desenvolvimento. Essa abordagem pode ser reutilizada para criar outras features no projeto, bastando ajustar os detalhes conforme necessário.

## Arquivos

### .coderignore
Adicione o seguinte conteúdo ao `.coderignore`:

*
!*profile*

**Comentário**:  
As linhas incluídas no `.coderignore` configuram o contexto para incluir apenas os arquivos relacionados à feature "Profile".  
- A primeira linha (`*`) define que todos os arquivos devem ser ignorados.  
- A segunda linha (`!*profile*`) especifica que os arquivos com "profile" no caminho não devem ser ignorados.  

Após configurar o `.coderignore`, verifique se o contexto criado está de acordo com a configuração.

### Configurando o prompt

Utilize o prompt abaixo para guiar a implementação da feature:

#### Prompt
Você é um engenheiro de software especializado em desenvolvimento de aplicações React utilizando TypeScript. Sua tarefa é implementar uma nova feature chamada "Profile" no projeto "Agent Finder". Essa feature consiste em um modal que exibe as informações detalhadas do perfil de um agente quando o botão "View profile" é clicado.

### Instruções
Por favor, siga as instruções abaixo:

1. **Descrição da Feature**: 
   - A feature "Profile" deve ser um modal que exibe as informações detalhadas do agente selecionado.
   - O modal deve ser acionado ao clicar no botão:
     ```html
     <button className="agent-card__action-button agent-card__action-button--secondary">
       View profile
     </button>
     ```
   - O modal deve ser reutilizável e seguir as práticas de acessibilidade (ex.: foco no modal ao abrir, fechar com `ESC`, etc.).

2. **Estrutura do Modal**:
   - O modal deve conter:
     - Nome do agente.
     - Status atual (ex.: "Available", "Busy", "Offline").
     - Plataforma (ex.: "Salesforce", "Zendesk", "Internal").
     - Lista de habilidades.
     - Equipes associadas.
     - Métricas (ex.: tempo médio de resposta, satisfação, etc.).
     - Informações de contato (ex.: e-mail, telefone, localização, etc.).
   - Deve incluir um botão para fechar o modal.

3. **Comportamento do Modal**:
   - O modal deve ser exibido ao clicar no botão "View profile".
   - Deve ser possível fechar o modal clicando no botão de fechar ou pressionando a tecla `ESC`.
   - O modal deve ser centralizado na tela e ter um fundo semitransparente para destacar o conteúdo.

4. **Boas Práticas de Implementação**:
   - Utilize componentes reutilizáveis para o modal e seus elementos internos.
   - Garanta que o modal seja acessível, utilizando atributos ARIA e foco gerenciado.
   - Separe a lógica de estado (ex.: abrir/fechar o modal) do componente de apresentação.
   - Utilize TypeScript para tipar as props e os dados do agente.
   - Adicione testes unitários para garantir que o modal funcione corretamente, incluindo:
     - Renderização com os dados corretos.
     - Abertura e fechamento do modal.
     - Interações do usuário, como clique no botão de fechar e tecla `ESC`.

5. **Estilo e Responsividade**:
   - O modal deve ser estilizado para se integrar ao design existente do "Agent Finder".
   - Deve ser responsivo, ajustando-se para diferentes tamanhos de tela.

6. **Integração com o Projeto**:
   - Certifique-se de que o modal seja integrado ao componente `AgentCard` e receba os dados do agente selecionado.
   - Garanta que a feature não quebre funcionalidades existentes.

### Exemplo de uma boa implementação

# Feature "Profile"

## Descrição

A feature "Profile" consiste em um modal que exibe as informações detalhadas do perfil de um agente. Ele é acionado ao clicar no botão "View profile" no componente `AgentCard`. O modal deve ser reutilizável, acessível e responsivo, garantindo uma boa experiência para o usuário.

## Requisitos

### Estrutura do Modal
- Nome do agente.
- Status atual.
- Plataforma.
- Lista de habilidades.
- Equipes associadas.
- Métricas do agente.
- Informações de contato.

### Comportamento
- Abrir ao clicar no botão "View profile".
- Fechar ao clicar no botão de fechar ou pressionar `ESC`.
- Centralizado na tela com fundo semitransparente.

### Boas Práticas
- Componentes reutilizáveis.
- Acessibilidade com atributos ARIA.
- Testes unitários para garantir a funcionalidade.

Utilize o exemplo acima como referência para implementar a feature "Profile" de forma completa e funcional no projeto "Agent Finder".
```

### exercicios_qa/exercicio_1_gera_doc_qa.md
```
# Prompt para Documentação de QA

Você é um engenheiro de qualidade (QA) especialista em documentação de testes.

Sua tarefa é criar uma documentação detalhada para novos QAs entenderem o projeto AgentFinder, incluindo fluxos de trabalho, casos de teste e critérios de validação.

### Instruções
Por favor, siga as instruções abaixo:

1. **Visão Geral do Projeto**: Descreva o propósito e funcionalidade principal do AgentFinder.

2. **Arquitetura e Componentes**: Explique a estrutura do projeto e como os componentes se relacionam.

3. **Fluxos Principais**: Detalhe os fluxos de usuário mais importantes que precisam ser testados:
   - Busca de agentes
   - Filtragem de resultados
   - Visualização de detalhes dos agentes

4. **Casos de Teste Prioritários**: Liste os casos de teste essenciais, incluindo:
   - Testes de funcionalidade
   - Testes de interface

5. **Cenários de Erro**: Documente os principais cenários de erro e como o sistema deve se comportar.

6. **Critérios de Aceitação**: Defina os critérios que determinam se uma funcionalidade está pronta para produção.

Forneça exemplos específicos sempre que possível e organize a documentação de forma clara e estruturada para facilitar a consulta rápida por novos membros da equipe de QA.
```

### exercicios_qa/exercicio_2_gera_cenarios.md
```
## Objetivo
Desenvolver um plano de testes abrangente para o componente Agent Finder, incluindo cenários de teste em formato Gherkin (PT-BR) que possam ser usados tanto para testes manuais quanto para automação. Uma observação para o de automação, se;cione poucos cenários que sejam relevantes!

## Instruções
Com base na história de usuário do Agent Finder, crie cenários de teste em formato Gherkin (Dado/Quando/Então) que cubram as principais funcionalidades e fluxos do usuário. Foque nos seguintes aspectos:

1. Busca e filtragem de agentes
2. Visualização de informações dos agentes
3. Comportamento da interface em diferentes estados
4. Fluxos completos de uso da aplicação

### História: 
**Contexto:**  
O AgentFinder é um sistema para gerenciar e localizar agentes de atendimento ao cliente, permitindo que supervisores e coordenadores encontrem rapidamente os agentes mais adequados para atender demandas específicas. O sistema precisa oferecer funcionalidades de busca, filtragem e visualização de informações detalhadas sobre cada agente.

**Descrição:**  
Como supervisor de atendimento, quero poder encontrar rapidamente agentes disponíveis com habilidades específicas para atender demandas de clientes, visualizando informações relevantes como status, carga de trabalho atual e equipe.

**Regras de Negócios:**  
- **Regra 1.1**: Os agentes devem ser classificados por status (disponível, ocupado, offline).
- **Regra 1.2**: Cada agente deve ter um conjunto de habilidades associadas (ex: suporte técnico, atendimento ao cliente, vendas).
- **Regra 1.3**: A carga de trabalho do agente deve ser representada em porcentagem (0-100%).
- **Regra 1.4**: Agentes devem estar associados a equipes específicas.

**Casos de Teste:**  

| Caso de Teste                        | Dados de Entrada                                              | Etapas                                                                                     | Resultado Esperado                                                                 | Pré-condições                                                                            |
|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Busca de Agente por Nome             | Nome: "Carlos Silva"                                         | - Acessar a página principal.  
  - Digitar o nome na barra de busca.                                    | O sistema exibe o card do agente "Carlos Silva".                                       | O agente deve estar cadastrado no sistema.                                        |
| Filtragem por Habilidade             | Habilidade: "Suporte Técnico"                                | - Acessar a página principal.  
  - Selecionar a habilidade "Suporte Técnico" no filtro.                | O sistema exibe apenas agentes com a habilidade "Suporte Técnico".                    | Devem existir agentes com a habilidade selecionada.                              |
| Filtragem por Disponibilidade        | Status: "Disponível"                                         | - Acessar a página principal.  
  - Selecionar o status "Disponível" no filtro.                          | O sistema exibe apenas agentes com status "Disponível".                               | Devem existir agentes com status "Disponível".                                   |
| Combinação de Filtros                | Equipe: "Vendas", Status: "Disponível"                       | - Acessar a página principal.  
  - Selecionar a equipe "Vendas" e o status "Disponível".                | O sistema exibe apenas agentes da equipe "Vendas" com status "Disponível".            | Devem existir agentes que atendam a ambos os critérios.                          |

**Critérios de Aceite:**  
- O sistema deve permitir busca textual por nome ou outras informações do agente.
- Deve ser possível filtrar agentes por habilidades, equipes e disponibilidade.
- Os filtros devem funcionar de forma combinada (AND lógico).
- Cada card de agente deve exibir: nome, foto, status, equipe, habilidades e carga de trabalho.
- O sistema deve exibir estados apropriados para carregamento, erro e resultados vazios.
- A interface deve ser responsiva e funcionar em dispositivos móveis e desktop.
```

### exercicios_qa/exercicio_3_prompt_analise_projeto
```
# Prompt para Análise de Projeto de Automação

## Objetivo
Analisar um projeto de automação de testes e uma história de usuário para identificar elementos necessários para implementação de testes automatizados.

## Instruções
Por favor, analise o código-fonte do projeto de automação e a história de usuário fornecida, e identifique os seguintes elementos:

1. **Seletores e Identificadores**:
   - XPaths relativos
   - Seletores CSS
   - IDs de elementos
   - Names de elementos
   - Classes de elementos

2. **Componentes da Interface**:
   - Botões
   - Campos de entrada
   - Dropdowns
   - Checkboxes
   - Tabelas
   - Modais
   - Outros elementos interativos

3. **URLs**:
   - URLs base
   - Endpoints
   - Rotas específicas mencionadas

4. **Fluxos de Navegação**:
   - Sequências de passos mencionados na história
   - Pontos de verificação (assertions)

5. **Dados de Teste**:
   - Valores de entrada mencionados
   - Resultados esperados
   - Condições prévias necessárias

## Formato de Saída
Por favor, organize sua análise no seguinte formato:

```
# Análise do Projeto para Automação

## Seletores e Identificadores
- XPath: //elemento[@atributo='valor']
- ID: id_elemento
- Name: nome_elemento
- Class: classe_elemento

## Componentes da Interface
- Botão de Login: id=login-button
- Campo de Email: name=email
- Dropdown de Categorias: class=category-select

## URLs
- URL Base: https://exemplo.com
- Endpoint de Login: /login
- Rota de Perfil: /profile/{id}

## Fluxos de Navegação
1. Acessar página inicial
2. Preencher formulário de login
3. Verificar redirecionamento para dashboard

## Dados de Teste
- Email: usuario@exemplo.com
- Senha: senha123
- Resultado esperado: "Login bem-sucedido"
```

## Considerações Adicionais
- Identifique padrões de nomenclatura no projeto
- Observe estruturas de Page Objects ou similares
- Verifique frameworks e bibliotecas utilizadas
- Note convenções de codificação específicas do projeto

Esta análise servirá como base para a criação de scripts de automação alinhados com a estrutura do projeto existente e os requisitos da história de usuário.
```

### exercicios_qa/exercicio_4_implementa_testes.md
```
# Prompt para Implementação de Automação de Testes

## Objetivo
Implementar scripts de automação de testes completos baseados na documentação de análise do projeto, história de usuário e cenários de teste selecionados.

## Entradas
1. Documentação de análise do projeto (gerada pelo prompt anterior)
2. História de usuário
3. Cenários de teste selecionados
4. Estrutura atual do projeto

## Instruções
Por favor, implemente scripts de automação de testes completos para os cenários fornecidos, seguindo a estrutura e padrões do projeto existente. A implementação deve incluir:

### 1. Page Objects
Crie ou atualize arquivos de Page Objects com:
- Variáveis para todos os seletores necessários
- Keywords para todas as interações com elementos
- Verificações (assertions) necessárias

### 2. Step Definitions
Implemente steps em formato Gherkin que:
- Mapeiem para as keywords dos Page Objects
- Sigam o padrão "Dado/Quando/Então" (Given/When/Then)
- Incluam parametrização quando necessário

### 3. Casos de Teste
Crie arquivos de teste que:
- Implementem os cenários fornecidos
- Usem as step definitions criadas
- Incluam tags apropriadas
- Configurem setup e teardown necessários

### 4. Recursos Comuns
Atualize ou crie recursos comuns que:
- Definam variáveis globais necessárias
- Implementem keywords reutilizáveis
- Configurem bibliotecas e dependências

## Requisitos Técnicos
- Siga o padrão de codificação existente no projeto
- Mantenha a estrutura de diretórios atual
- Reutilize código existente quando apropriado
- Implemente tratamento de erros adequado
- Adicione comentários explicativos quando necessário

## Formato de Saída
Para cada arquivo a ser criado ou modificado, forneça:

```
[coder:end]
### caminho/para/arquivo.robot [coder:save]
*** Settings ***
Documentation     Descrição do arquivo
...               Informações adicionais
Resource          ../caminho/para/recurso.robot
Library           SeleniumLibrary

*** Variables ***
${VARIAVEL}       valor

*** Keywords ***
Nome da Keyword
    [Arguments]    ${argumento}
    Ação    ${argumento}
[coder:end]
```

## Considerações Adicionais
- Garanta que todos os seletores sejam robustos e únicos
- Implemente esperas explícitas quando necessário
- Considere diferentes condições de teste (caminhos felizes e infelizes)
- Verifique se todas as dependências necessárias estão incluídas
- Mantenha os testes independentes entre si

Por favor, implemente a automação completa seguindo estas diretrizes e a estrutura do projeto existente.
```

### public/index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>React TypeScript CRUD</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

### src/__tests__/components/AgentFinder/AgentCard.test.tsx
```
import React from 'react';
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom';
import AgentCard from '../../../components/AgentFinder/AgentCard';
import { Agent } from '../../../types/agent';

const mockAgent: Agent = {
  id: '1',
  name: 'John Doe',
  avatarUrl: null,
  status: 'available',
  platform: 'salesforce',
  workload: 50,
  skills: ['JavaScript', 'React', 'Node.js'],
  teams: ['Development', 'Support'],
  metrics: {
    avgResponseTime: 5,
    satisfaction: 90,
  },
  lastActive: new Date().toISOString(),
};

describe('AgentCard Component', () => {
  it('renders agent name', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });

  it('renders platform name', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('Salesforce')).toBeInTheDocument();
  });

  it('renders status indicator', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('Available')).toBeInTheDocument();
  });

  it('renders workload percentage', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('50%')).toBeInTheDocument();
  });

  it('renders average response time', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('5m')).toBeInTheDocument();
  });

  it('renders satisfaction percentage', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('90%')).toBeInTheDocument();
  });

  it('renders last active time', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('Just now')).toBeInTheDocument();
  });

  it('renders skills', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('JavaScript')).toBeInTheDocument();
    expect(screen.getByText('React')).toBeInTheDocument();
    expect(screen.getByText('Node.js')).toBeInTheDocument();
  });

  it('renders teams', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByText('Development, Support')).toBeInTheDocument();
  });

  it('renders action buttons', () => {
    render(<AgentCard agent={mockAgent} />);
    expect(screen.getByRole('button', { name: /assign/i })).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /view profile/i })).toBeInTheDocument();
  });
});
```

### src/components/AgentFinder/filters/AvailabilityFilter.tsx
```
import React, { useEffect } from 'react';
import { AgentStatus } from '../../../types/agent';

interface AvailabilityFilterProps {
  selectedStatuses: AgentStatus[];
  onChange: (statuses: AgentStatus[]) => void;
}

const AvailabilityFilter: React.FC<AvailabilityFilterProps> = ({ 
  selectedStatuses, 
  onChange 
}) => {
  // Status options with their display properties
  const statusOptions: {
    value: AgentStatus;
    label: string;
    color: string;
  }[] = [
    { value: 'available', label: 'Available', color: '#10B981' },
    { value: 'busy', label: 'Busy', color: '#F59E0B' },
    { value: 'offline', label: 'Offline', color: '#6B7280' }
  ];

  // Handle status toggle
  const handleStatusToggle = (status: AgentStatus) => {
    if (selectedStatuses.includes(status)) {
      onChange(selectedStatuses.filter(s => s !== status));
    } else {
      onChange([...selectedStatuses, status]);
    }
  };

  // Keyboard shortcut for Available filter (Alt+A)
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.altKey && e.key === 'a') {
        e.preventDefault();
        handleStatusToggle('available');
      }
    };

    document.addEventListener('keydown', handleKeyDown);
    return () => {
      document.removeEventListener('keydown', handleKeyDown);
    };
  }, [selectedStatuses]);

  return (
    <div className="availability-filter">
      <div className="availability-filter__options">
        {statusOptions.map(({ value, label, color }) => (
          <button
            key={value}
            className={`availability-filter__option ${
              selectedStatuses.includes(value) ? 'availability-filter__option--selected' : ''
            }`}
            onClick={() => handleStatusToggle(value)}
            aria-pressed={selectedStatuses.includes(value)}
          >
            <span 
              className="availability-filter__status-dot" 
              style={{ backgroundColor: color }}
              aria-hidden="true"
            />
            <span className="availability-filter__label">{label}</span>
            {selectedStatuses.includes(value) && (
              <span className="availability-filter__checkmark" aria-hidden="true">
                <svg 
                  width="16" 
                  height="16" 
                  viewBox="0 0 16 16" 
                  fill="none" 
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <path 
                    d="M13.3334 4L6.00008 11.3333L2.66675 8" 
                    stroke="#3B82F6" 
                    strokeWidth="2" 
                    strokeLinecap="round" 
                    strokeLinejoin="round"
                  />
                </svg>
              </span>
            )}
          </button>
        ))}
      </div>
      
      <div className="availability-filter__shortcut" aria-hidden="true">
        <span className="availability-filter__shortcut-text">
          Press <kbd>Alt</kbd>+<kbd>A</kbd> to toggle Available
        </span>
      </div>
    </div>
  );
};

export default AvailabilityFilter;
```

### src/components/AgentFinder/filters/SkillsFilter.tsx
```
import React, { useState, useEffect, useRef } from 'react';

interface SkillsFilterProps {
  selectedSkills: string[];
  onChange: (skills: string[]) => void;
}

const SkillsFilter: React.FC<SkillsFilterProps> = ({ selectedSkills, onChange }) => {
  // Sample skills list - in a real app, this would come from an API
  const allSkills = [
    'Customer Support',
    'Technical Support',
    'Billing',
    'Account Management',
    'Sales',
    'Product Knowledge',
    'Troubleshooting',
    'Onboarding',
    'Returns',
    'Complaints',
    'Escalations',
    'VIP Support',
    'International',
    'Refunds',
    'API Support',
    'Mobile Support',
    'Desktop Support',
    'Enterprise',
    'SMB'
  ];

  const [searchQuery, setSearchQuery] = useState<string>('');
  const [visibleSkills, setVisibleSkills] = useState<string[]>(allSkills);
  const [showAll, setShowAll] = useState<boolean>(false);
  const searchInputRef = useRef<HTMLInputElement>(null);

  // Filter skills based on search query
  useEffect(() => {
    if (searchQuery.trim() === '') {
      setVisibleSkills(allSkills);
    } else {
      const filtered = allSkills.filter(skill => 
        skill.toLowerCase().includes(searchQuery.toLowerCase())
      );
      setVisibleSkills(filtered);
      // When searching, always show all results
      setShowAll(true);
    }
  }, [searchQuery]);

  // Handle skill toggle
  const handleSkillToggle = (skill: string) => {
    if (selectedSkills.includes(skill)) {
      onChange(selectedSkills.filter(s => s !== skill));
    } else {
      onChange([...selectedSkills, skill]);
    }
  };

  // Handle search input change
  const handleSearchChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setSearchQuery(e.target.value);
  };

  // Clear search
  const handleClearSearch = () => {
    setSearchQuery('');
    if (searchInputRef.current) {
      searchInputRef.current.focus();
    }
  };

  // Toggle show all/less
  const handleToggleShowAll = () => {
    setShowAll(!showAll);
  };

  // Determine which skills to display based on showAll state
  const displayedSkills = showAll ? visibleSkills : visibleSkills.slice(0, 5);
  const hasMoreToShow = !showAll && visibleSkills.length > 5;
  const hasResults = visibleSkills.length > 0;

  return (
    <div className="skills-filter">
      <div className="skills-filter__search">
        <div className="skills-filter__search-container">
          <div className="skills-filter__search-icon" aria-hidden="true">
            <svg 
              width="14" 
              height="14" 
              viewBox="0 0 14 14" 
              fill="none" 
              xmlns="http://www.w3.org/2000/svg"
            >
              <path 
                d="M13 13L9 9M10.5 5.5C10.5 8.26142 8.26142 10.5 5.5 10.5C2.73858 10.5 0.5 8.26142 0.5 5.5C0.5 2.73858 2.73858 0.5 5.5 0.5C8.26142 0.5 10.5 2.73858 10.5 5.5Z" 
                stroke="#6B7280" 
                strokeWidth="1.5" 
                strokeLinecap="round" 
                strokeLinejoin="round"
              />
            </svg>
          </div>
          
          <input
            ref={searchInputRef}
            type="text"
            className="skills-filter__search-input"
            placeholder="Search skills"
            value={searchQuery}
            onChange={handleSearchChange}
            aria-label="Search skills"
          />
          
          {searchQuery && (
            <button 
              className="skills-filter__search-clear" 
              onClick={handleClearSearch}
              aria-label="Clear search"
            >
              <svg 
                width="14" 
                height="14" 
                viewBox="0 0 14 14" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d="M10.5 3.5L3.5 10.5M3.5 3.5L10.5 10.5" 
                  stroke="#6B7280" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </button>
          )}
        </div>
      </div>
      
      <div className="skills-filter__options">
        {hasResults ? (
          <div className="skills-filter__options-list">
            {displayedSkills.map(skill => (
              <label key={skill} className="skills-filter__option">
                <input
                  type="checkbox"
                  className="skills-filter__checkbox"
                  checked={selectedSkills.includes(skill)}
                  onChange={() => handleSkillToggle(skill)}
                />
                <span className="skills-filter__checkbox-custom">
                  {selectedSkills.includes(skill) && (
                    <svg 
                      width="10" 
                      height="8" 
                      viewBox="0 0 10 8" 
                      fill="none" 
                      xmlns="http://www.w3.org/2000/svg"
                      aria-hidden="true"
                    >
                      <path 
                        d="M9 1L3.5 6.5L1 4" 
                        stroke="white" 
                        strokeWidth="2" 
                        strokeLinecap="round" 
                        strokeLinejoin="round"
                      />
                    </svg>
                  )}
                </span>
                <span className="skills-filter__label">{skill}</span>
              </label>
            ))}
          </div>
        ) : (
          <div className="skills-filter__no-results">
            No skills match your search
          </div>
        )}
        
        {hasMoreToShow && (
          <button 
            className="skills-filter__show-more"
            onClick={handleToggleShowAll}
          >
            Show more ({visibleSkills.length - 5} more)
          </button>
        )}
        
        {showAll && visibleSkills.length > 5 && (
          <button 
            className="skills-filter__show-less"
            onClick={handleToggleShowAll}
          >
            Show less
          </button>
        )}
      </div>
      
      {selectedSkills.length > 0 && (
        <div className="skills-filter__selected">
          <div className="skills-filter__selected-count">
            {selectedSkills.length} selected
          </div>
          <button 
            className="skills-filter__clear-all"
            onClick={() => onChange([])}
          >
            Clear all
          </button>
        </div>
      )}
    </div>
  );
};

export default SkillsFilter;
```

### src/components/AgentFinder/filters/TeamsFilter.tsx
```
import React, { useState, useEffect, useRef } from 'react';

interface TeamsFilterProps {
  selectedTeams: string[];
  onChange: (teams: string[]) => void;
}

const TeamsFilter: React.FC<TeamsFilterProps> = ({ selectedTeams, onChange }) => {
  // Sample teams list - in a real app, this would come from an API
  const allTeams = [
    'Customer Success',
    'Technical Support',
    'Sales',
    'Enterprise Support',
    'Onboarding',
    'Account Management',
    'Billing Support',
    'Product Specialists',
    'International Support',
    'VIP Support',
    'Escalations'
  ];

  const [searchQuery, setSearchQuery] = useState<string>('');
  const [visibleTeams, setVisibleTeams] = useState<string[]>(allTeams);
  const [showAll, setShowAll] = useState<boolean>(false);
  const searchInputRef = useRef<HTMLInputElement>(null);

  // Filter teams based on search query
  useEffect(() => {
    if (searchQuery.trim() === '') {
      setVisibleTeams(allTeams);
    } else {
      const filtered = allTeams.filter(team => 
        team.toLowerCase().includes(searchQuery.toLowerCase())
      );
      setVisibleTeams(filtered);
      // When searching, always show all results
      setShowAll(true);
    }
  }, [searchQuery]);

  // Handle team toggle
  const handleTeamToggle = (team: string) => {
    if (selectedTeams.includes(team)) {
      onChange(selectedTeams.filter(t => t !== team));
    } else {
      onChange([...selectedTeams, team]);
    }
  };

  // Handle search input change
  const handleSearchChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setSearchQuery(e.target.value);
  };

  // Clear search
  const handleClearSearch = () => {
    setSearchQuery('');
    if (searchInputRef.current) {
      searchInputRef.current.focus();
    }
  };

  // Toggle show all/less
  const handleToggleShowAll = () => {
    setShowAll(!showAll);
  };

  // Determine which teams to display based on showAll state
  const displayedTeams = showAll ? visibleTeams : visibleTeams.slice(0, 5);
  const hasMoreToShow = !showAll && visibleTeams.length > 5;
  const hasResults = visibleTeams.length > 0;

  return (
    <div className="teams-filter">
      <div className="teams-filter__search">
        <div className="teams-filter__search-container">
          <div className="teams-filter__search-icon" aria-hidden="true">
            <svg 
              width="14" 
              height="14" 
              viewBox="0 0 14 14" 
              fill="none" 
              xmlns="http://www.w3.org/2000/svg"
            >
              <path 
                d="M13 13L9 9M10.5 5.5C10.5 8.26142 8.26142 10.5 5.5 10.5C2.73858 10.5 0.5 8.26142 0.5 5.5C0.5 2.73858 2.73858 0.5 5.5 0.5C8.26142 0.5 10.5 2.73858 10.5 5.5Z" 
                stroke="#6B7280" 
                strokeWidth="1.5" 
                strokeLinecap="round" 
                strokeLinejoin="round"
              />
            </svg>
          </div>
          
          <input
            ref={searchInputRef}
            type="text"
            className="teams-filter__search-input"
            placeholder="Search teams"
            value={searchQuery}
            onChange={handleSearchChange}
            aria-label="Search teams"
          />
          
          {searchQuery && (
            <button 
              className="teams-filter__search-clear" 
              onClick={handleClearSearch}
              aria-label="Clear search"
            >
              <svg 
                width="14" 
                height="14" 
                viewBox="0 0 14 14" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d="M10.5 3.5L3.5 10.5M3.5 3.5L10.5 10.5" 
                  stroke="#6B7280" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </button>
          )}
        </div>
      </div>
      
      <div className="teams-filter__options">
        {hasResults ? (
          <div className="teams-filter__options-list">
            {displayedTeams.map(team => (
              <label key={team} className="teams-filter__option">
                <input
                  type="checkbox"
                  className="teams-filter__checkbox"
                  checked={selectedTeams.includes(team)}
                  onChange={() => handleTeamToggle(team)}
                />
                <span className="teams-filter__checkbox-custom">
                  {selectedTeams.includes(team) && (
                    <svg 
                      width="10" 
                      height="8" 
                      viewBox="0 0 10 8" 
                      fill="none" 
                      xmlns="http://www.w3.org/2000/svg"
                      aria-hidden="true"
                    >
                      <path 
                        d="M9 1L3.5 6.5L1 4" 
                        stroke="white" 
                        strokeWidth="2" 
                        strokeLinecap="round" 
                        strokeLinejoin="round"
                      />
                    </svg>
                  )}
                </span>
                <span className="teams-filter__label">{team}</span>
              </label>
            ))}
          </div>
        ) : (
          <div className="teams-filter__no-results">
            No teams match your search
          </div>
        )}
        
        {hasMoreToShow && (
          <button 
            className="teams-filter__show-more"
            onClick={handleToggleShowAll}
          >
            Show more ({visibleTeams.length - 5} more)
          </button>
        )}
        
        {showAll && visibleTeams.length > 5 && (
          <button 
            className="teams-filter__show-less"
            onClick={handleToggleShowAll}
          >
            Show less
          </button>
        )}
      </div>
      
      {selectedTeams.length > 0 && (
        <div className="teams-filter__selected">
          <div className="teams-filter__selected-count">
            {selectedTeams.length} selected
          </div>
          <button 
            className="teams-filter__clear-all"
            onClick={() => onChange([])}
          >
            Clear all
          </button>
        </div>
      )}
    </div>
  );
};

export default TeamsFilter;
```

### src/components/AgentFinder/AgentCard.tsx
```
import React from "react";
import StatusIndicator from "./StatusIndicator";
import WorkloadBar from "./WorkloadBar";
import SkillTag from "./SkillTag";
import { Agent, Platform } from "../../types/agent";

interface AgentCardProps {
  agent: Agent;
}

const AgentCard: React.FC<AgentCardProps> = ({ agent }) => {
  // Format last active time
  const formatLastActive = (timestamp: string | null): string => {
    if (!timestamp) return "Never active";

    const lastActive = new Date(timestamp);
    const now = new Date();
    const diffMinutes = Math.floor(
      (now.getTime() - lastActive.getTime()) / (1000 * 60)
    );

    if (diffMinutes < 1) return "Just now";
    if (diffMinutes < 60) return `${diffMinutes}m ago`;

    const diffHours = Math.floor(diffMinutes / 60);
    if (diffHours < 24) return `${diffHours}h ago`;

    const diffDays = Math.floor(diffHours / 24);
    return `${diffDays}d ago`;
  };

  // Get platform icon
  const getPlatformIcon = (platform: Platform): JSX.Element => {
    switch (platform) {
      case "salesforce":
        return (
          <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <path
              d="M8.52 2.59c.8-.85 1.94-1.38 3.2-1.38 2.4 0 4.36 1.92 4.36 4.3 0 .95-.32 1.83-.85 2.53.16.5.25 1.03.25 1.58 0 2.86-2.36 5.17-5.28 5.17-.7 0-1.36-.13-1.97-.38-.6.25-1.27.38-1.97.38-2.92 0-5.28-2.31-5.28-5.17 0-1.7.83-3.22 2.12-4.17-.08-.34-.12-.7-.12-1.06 0-2.38 1.95-4.3 4.36-4.3.85 0 1.65.24 2.32.66-.38.57-.65 1.23-.77 1.94-.48-.3-1.05-.47-1.66-.47-1.74 0-3.15 1.4-3.15 3.11 0 .52.13 1 .36 1.43l.4.6-.7.25c-1.12.8-1.85 2.13-1.85 3.63 0 2.45 2.02 4.44 4.5 4.44.6 0 1.18-.12 1.7-.33l.66-.27.66.27c.53.21 1.1.33 1.7.33 2.5 0 4.5-1.99 4.5-4.44 0-.55-.1-1.08-.3-1.58l-.25-.65.48-.5c.47-.5.75-1.15.75-1.87 0-1.53-1.26-2.77-2.8-2.77-.75 0-1.44.3-1.95.78l-.57.55-.15-.78c-.2-1.04-.9-1.92-1.84-2.38z"
              fill="#00A1E0"
            />
          </svg>
        );
      case "zendesk":
        return (
          <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <path
              d="M13.8 7.8H9.1c0 2.3 1.9 4.2 4.2 4.2V7.8h.5zm-7.6 0H1.5v4.2c2.3 0 4.2-1.9 4.2-4.2h.5zM13.8 3.6c-2.3 0-4.2 1.9-4.2 4.2h4.7V3.6h-.5zm-7.6 0v4.2h4.7c0-2.3-1.9-4.2-4.2-4.2h-.5z"
              fill="#03363D"
            />
          </svg>
        );
      case "internal":
        return (
          <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <path
              d="M8 2C4.7 2 2 4.7 2 8s2.7 6 6 6 6-2.7 6-6-2.7-6-6-6zm0 11c-2.8 0-5-2.2-5-5s2.2-5 5-5 5 2.2 5 5-2.2 5-5 5z"
              fill="#6B7280"
            />
            <path
              d="M8 6c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2z"
              fill="#6B7280"
            />
          </svg>
        );
      default:
        return <></>;
    }
  };

  return (
    <div className="agent-card">
      <div className="agent-card__header">
        <div className="agent-card__avatar">
          {agent.avatarUrl ? (
            <img
              src={agent.avatarUrl}
              alt={`${agent.name}'s avatar`}
              className="agent-card__avatar-img"
            />
          ) : (
            <div className="agent-card__avatar-placeholder">
              {agent.name.charAt(0).toUpperCase()}
            </div>
          )}
        </div>

        <div className="agent-card__info">
          <h3 className="agent-card__name">{agent.name}</h3>
          <div className="agent-card__platform">
            <span className="agent-card__platform-icon">
              {getPlatformIcon(agent.platform)}
            </span>
            <span className="agent-card__platform-name">
              {agent.platform.charAt(0).toUpperCase() + agent.platform.slice(1)}
            </span>
          </div>
        </div>

        <div className="agent-card__status">
          <StatusIndicator status={agent.status} />
        </div>
      </div>

      <div className="agent-card__details">
        <div className="agent-card__workload">
          <div className="agent-card__workload-header">
            <span className="agent-card__workload-label">Current workload</span>
            <span className="agent-card__workload-value">
              {agent.workload}%
            </span>
          </div>
          <WorkloadBar workload={agent.workload} />
        </div>

        <div className="agent-card__metrics">
          <div className="agent-card__metric">
            <span className="agent-card__metric-label">Avg. response</span>
            <span className="agent-card__metric-value">
              {agent.metrics.avgResponseTime}m
            </span>
          </div>
          <div className="agent-card__metric">
            <span className="agent-card__metric-label">Satisfaction</span>
            <span className="agent-card__metric-value">
              {agent.metrics.satisfaction}%
            </span>
          </div>
          <div className="agent-card__metric">
            <span className="agent-card__metric-label">Last active</span>
            <span className="agent-card__metric-value">
              {formatLastActive(agent.lastActive)}
            </span>
          </div>
        </div>

        {agent.skills.length > 0 && (
          <div className="agent-card__skills">
            <h4 className="agent-card__skills-title">Skills</h4>
            <div className="agent-card__skills-list">
              {agent.skills.slice(0, 3).map((skill) => (
                <SkillTag key={skill} skill={skill} />
              ))}
              {agent.skills.length > 3 && (
                <span className="agent-card__skills-more">
                  +{agent.skills.length - 3} more
                </span>
              )}
            </div>
          </div>
        )}

        {agent.teams.length > 0 && (
          <div className="agent-card__teams">
            <h4 className="agent-card__teams-title">Teams</h4>
            <div className="agent-card__teams-list">
              {agent.teams.join(", ")}
            </div>
          </div>
        )}
      </div>

      <div className="agent-card__footer">
        <button className="agent-card__action-button agent-card__action-button--primary">
          Assign
        </button>
        <button className="agent-card__action-button agent-card__action-button--secondary">
          View profile
        </button>
      </div>
    </div>
  );
};

export default AgentCard;
```

### src/components/AgentFinder/AgentFinder.tsx
```
import React, { useState, useEffect, useCallback } from 'react';
import SearchBar from './SearchBar';
import FilterPanel from './FilterPanel';
import AgentGrid from './AgentGrid';
import EmptyState from './EmptyState';
import ErrorState from './ErrorState';
import LoadingState from './LoadingState';
import { Agent, AgentStatus, Platform } from '../../types/agent';
import { FilterState } from '../../types/filters';
import { fetchAgents } from '../../utils/api';
import { debounce } from '../../utils/searchUtils';
import { filterAgents } from '../../utils/filterUtils';

import '../../styles/AgentFinder.css';

const AgentFinder: React.FC = () => {
  // State management
  const [agents, setAgents] = useState<Agent[]>([]);
  const [filteredAgents, setFilteredAgents] = useState<Agent[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);
  const [lastUpdated, setLastUpdated] = useState<Date | null>(null);
  const [searchQuery, setSearchQuery] = useState<string>('');
  const [filters, setFilters] = useState<FilterState>({
    status: [],
    skills: [],
    teams: [],
    platforms: []
  });
  const [isFilterPanelOpen, setIsFilterPanelOpen] = useState<boolean>(window.innerWidth >= 1024);

  // Load agents data
  const loadAgents = useCallback(async () => {
    try {
      setIsLoading(true);
      const data = await fetchAgents();
      setAgents(data);
      setLastUpdated(new Date());
      setError(null);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to load agents');
    } finally {
      setIsLoading(false);
    }
  }, []);

  // Initial data load
  useEffect(() => {
    loadAgents();
    
    // Auto-refresh every 60 seconds
    const refreshInterval = setInterval(() => {
      loadAgents();
    }, 60000);
    
    return () => clearInterval(refreshInterval);
  }, [loadAgents]);

  // Apply filters and search
  useEffect(() => {
    const applyFiltersAndSearch = () => {
      let result = [...agents];
      
      // Apply filters
      if (filters.status.length || filters.skills.length || filters.teams.length || filters.platforms.length) {
        result = filterAgents(result, filters);
      }
      
      // Apply search
      if (searchQuery.trim()) {
        const query = searchQuery.toLowerCase();
        result = result.filter(agent => 
          agent.name.toLowerCase().includes(query) || 
          agent.skills.some(skill => skill.toLowerCase().includes(query))
        );
      }
      
      // Sort: Available first, then by lowest workload
      result.sort((a, b) => {
        if (a.status === 'available' && b.status !== 'available') return -1;
        if (a.status !== 'available' && b.status === 'available') return 1;
        return a.workload - b.workload;
      });
      
      setFilteredAgents(result);
    };
    
    applyFiltersAndSearch();
  }, [agents, filters, searchQuery]);

  // Handle search input with debounce
  const handleSearch = debounce((query: string) => {
    setSearchQuery(query);
  }, 300);

  // Handle filter changes
  const handleFilterChange = (newFilters: FilterState) => {
    setFilters(newFilters);
  };

  // Reset all filters
  const handleResetFilters = () => {
    setFilters({
      status: [],
      skills: [],
      teams: [],
      platforms: []
    });
    setSearchQuery('');
  };

  // Toggle filter panel visibility
  const toggleFilterPanel = () => {
    setIsFilterPanelOpen(!isFilterPanelOpen);
  };

  // Handle manual refresh
  const handleRefresh = () => {
    loadAgents();
  };

  // Responsive behavior for filter panel
  useEffect(() => {
    const handleResize = () => {
      if (window.innerWidth >= 1024) {
        // On desktop, respect user's last choice
      } else {
        // On mobile, always collapse
        setIsFilterPanelOpen(false);
      }
    };

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  // Render appropriate content based on state
  const renderContent = () => {
    if (isLoading && agents.length === 0) {
      return <LoadingState />;
    }
    
    if (error) {
      return (
        <ErrorState 
          message={error} 
          onRetry={loadAgents} 
          lastUpdated={lastUpdated}
        />
      );
    }
    
    if (filteredAgents.length === 0) {
      return (
        <EmptyState 
          hasFilters={
            filters.status.length > 0 || 
            filters.skills.length > 0 || 
            filters.teams.length > 0 || 
            filters.platforms.length > 0 || 
            searchQuery.trim() !== ''
          }
          onClearFilters={handleResetFilters}
        />
      );
    }
    
    return (
      <AgentGrid 
        agents={filteredAgents} 
        isLoading={isLoading}
      />
    );
  };

  return (
    <div className="agent-finder">
      <div className="agent-finder__header">
        <h1 className="agent-finder__title">Agent Finder</h1>
        <div className="agent-finder__search-container">
          <SearchBar 
            onSearch={handleSearch} 
            initialValue={searchQuery}
          />
          <button 
            className="agent-finder__filter-toggle"
            onClick={toggleFilterPanel}
            aria-expanded={isFilterPanelOpen}
            aria-label={isFilterPanelOpen ? "Hide filters" : "Show filters"}
          >
            <span className="agent-finder__filter-toggle-icon">
              {isFilterPanelOpen ? "Hide Filters" : "Show Filters"}
            </span>
          </button>
        </div>
      </div>
      
      <div className="agent-finder__content">
        {isFilterPanelOpen && (
          <div className="agent-finder__filter-panel">
            <FilterPanel 
              filters={filters} 
              onFilterChange={handleFilterChange}
              onResetFilters={handleResetFilters}
            />
          </div>
        )}
        
        <div className="agent-finder__results">
          <div className="agent-finder__results-header">
            <div className="agent-finder__results-count">
              {filteredAgents.length} {filteredAgents.length === 1 ? 'agent' : 'agents'} found
            </div>
            <div className="agent-finder__refresh">
              <button 
                className="agent-finder__refresh-button"
                onClick={handleRefresh}
                aria-label="Refresh agent data"
              >
                Refresh
              </button>
              {lastUpdated && (
                <span className="agent-finder__last-updated">
                  Last updated: {lastUpdated.toLocaleTimeString()}
                </span>
              )}
            </div>
          </div>
          
          {renderContent()}
        </div>
      </div>
    </div>
  );
};

export default AgentFinder;
```

### src/components/AgentFinder/AgentGrid.tsx
```
import React from 'react';
import AgentCard from './AgentCard';
import { Agent } from '../../types/agent';
import { CSSTransition, TransitionGroup } from 'react-transition-group';

interface AgentGridProps {
  agents: Agent[];
  isLoading: boolean;
}

const AgentGrid: React.FC<AgentGridProps> = ({ agents, isLoading }) => {
  // Get user's motion preference
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  return (
    <div className="agent-grid">
      {agents.map(agent => (
        <div key={agent.id} className="agent-grid__item">
          <AgentCard agent={agent} />
        </div>
      ))}

      {/* Show loading placeholders when refreshing data */}
      {isLoading && agents.length > 0 && (
        <div className="agent-grid__loading-overlay" aria-live="polite" aria-atomic="true">
          <span className="agent-grid__loading-text">Refreshing agent data...</span>
        </div>
      )}
    </div>
  );
};

export default AgentGrid;
```

### src/components/AgentFinder/EmptyState.tsx
```
import React from 'react';

interface EmptyStateProps {
  hasFilters: boolean;
  onClearFilters: () => void;
}

const EmptyState: React.FC<EmptyStateProps> = ({ hasFilters, onClearFilters }) => {
  return (
    <div className="empty-state">
      <div className="empty-state__container">
        <div className="empty-state__icon">
          <svg 
            width="64" 
            height="64" 
            viewBox="0 0 64 64" 
            fill="none" 
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <rect x="8" y="8" width="48" height="48" rx="24" fill="#F3F4F6" />
            <path 
              d="M32 26V32M32 38H32.01M44 32C44 38.6274 38.6274 44 32 44C25.3726 44 20 38.6274 20 32C20 25.3726 25.3726 20 32 20C38.6274 20 44 25.3726 44 32Z" 
              stroke="#6B7280" 
              strokeWidth="2" 
              strokeLinecap="round" 
              strokeLinejoin="round"
            />
          </svg>
        </div>
        
        <h2 className="empty-state__title">No agents found</h2>
        
        {hasFilters ? (
          <div className="empty-state__message">
            <p>
              No agents match your current search criteria. Try adjusting your filters or search query.
            </p>
            <button 
              className="empty-state__action-button"
              onClick={onClearFilters}
            >
              Clear all filters
            </button>
          </div>
        ) : (
          <div className="empty-state__message">
            <p>
              There are no agents available in the system at this time.
            </p>
            <p className="empty-state__sub-message">
              Please check back later or contact your administrator.
            </p>
          </div>
        )}
      </div>
    </div>
  );
};

export default EmptyState;
```

### src/components/AgentFinder/ErrorState.tsx
```
import React from 'react';

interface ErrorStateProps {
  message: string;
  onRetry: () => void;
  lastUpdated: Date | null;
}

const ErrorState: React.FC<ErrorStateProps> = ({ message, onRetry, lastUpdated }) => {
  return (
    <div className="error-state" role="alert">
      <div className="error-state__container">
        <div className="error-state__icon">
          <svg 
            width="64" 
            height="64" 
            viewBox="0 0 64 64" 
            fill="none" 
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <rect x="8" y="8" width="48" height="48" rx="24" fill="#FEE2E2" />
            <path 
              d="M32 26V32M32 38H32.01M44 32C44 38.6274 38.6274 44 32 44C25.3726 44 20 38.6274 20 32C20 25.3726 25.3726 20 32 20C38.6274 20 44 25.3726 44 32Z" 
              stroke="#EF4444" 
              strokeWidth="2" 
              strokeLinecap="round" 
              strokeLinejoin="round"
            />
          </svg>
        </div>
        
        <h2 className="error-state__title">Unable to load agents</h2>
        
        <div className="error-state__message">
          <p>
            {message || "We encountered an error while loading agent data. Please try again."}
          </p>
          
          <button 
            className="error-state__retry-button"
            onClick={onRetry}
          >
            Retry
          </button>
        </div>
        
        {lastUpdated && (
          <div className="error-state__last-updated">
            <p>
              Last successful data load: {lastUpdated.toLocaleString()}
            </p>
          </div>
        )}
      </div>
    </div>
  );
};

export default ErrorState;
```

### src/components/AgentFinder/FilterPanel.tsx
```
import React, { useState } from 'react';
import AvailabilityFilter from './filters/AvailabilityFilter';
import SkillsFilter from './filters/SkillsFilter';
import TeamsFilter from './filters/TeamsFilter';
import { FilterState } from '../../types/filters';
import { AgentStatus, Platform } from '../../types/agent';

interface FilterPanelProps {
  filters: FilterState;
  onFilterChange: (filters: FilterState) => void;
  onResetFilters: () => void;
}

const FilterPanel: React.FC<FilterPanelProps> = ({ 
  filters, 
  onFilterChange, 
  onResetFilters 
}) => {
  // Track which sections are expanded (for mobile accordion)
  const [expandedSections, setExpandedSections] = useState({
    availability: true,
    skills: true,
    teams: true,
    platforms: true
  });

  // Toggle section expansion
  const toggleSection = (section: keyof typeof expandedSections) => {
    setExpandedSections({
      ...expandedSections,
      [section]: !expandedSections[section]
    });
  };

  // Handle status filter changes
  const handleStatusChange = (status: AgentStatus[]) => {
    onFilterChange({
      ...filters,
      status
    });
  };

  // Handle skills filter changes
  const handleSkillsChange = (skills: string[]) => {
    onFilterChange({
      ...filters,
      skills
    });
  };

  // Handle teams filter changes
  const handleTeamsChange = (teams: string[]) => {
    onFilterChange({
      ...filters,
      teams
    });
  };

  // Handle platform filter changes
  const handlePlatformChange = (platforms: Platform[]) => {
    onFilterChange({
      ...filters,
      platforms
    });
  };

  // Check if any filters are active
  const hasActiveFilters = 
    filters.status.length > 0 || 
    filters.skills.length > 0 || 
    filters.teams.length > 0 || 
    filters.platforms.length > 0;

  return (
    <div className="filter-panel">
      <div className="filter-panel__header">
        <h2 className="filter-panel__title">Filters</h2>
        {hasActiveFilters && (
          <button 
            className="filter-panel__reset-button"
            onClick={onResetFilters}
            aria-label="Reset all filters"
          >
            Reset filters
          </button>
        )}
      </div>

      <div className="filter-panel__sections">
        {/* Availability Filter Section */}
        <div className="filter-panel__section">
          <button 
            className="filter-panel__section-header"
            onClick={() => toggleSection('availability')}
            aria-expanded={expandedSections.availability}
          >
            <h3 className="filter-panel__section-title">Availability</h3>
            <span className={`filter-panel__section-icon ${expandedSections.availability ? 'expanded' : ''}`}>
              <svg 
                width="16" 
                height="16" 
                viewBox="0 0 16 16" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d={expandedSections.availability ? "M4 10L8 6L12 10" : "M4 6L8 10L12 6"} 
                  stroke="currentColor" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </span>
          </button>
          
          {expandedSections.availability && (
            <div className="filter-panel__section-content">
              <AvailabilityFilter 
                selectedStatuses={filters.status}
                onChange={handleStatusChange}
              />
            </div>
          )}
        </div>

        {/* Skills Filter Section */}
        <div className="filter-panel__section">
          <button 
            className="filter-panel__section-header"
            onClick={() => toggleSection('skills')}
            aria-expanded={expandedSections.skills}
          >
            <h3 className="filter-panel__section-title">Skills</h3>
            <span className={`filter-panel__section-icon ${expandedSections.skills ? 'expanded' : ''}`}>
              <svg 
                width="16" 
                height="16" 
                viewBox="0 0 16 16" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d={expandedSections.skills ? "M4 10L8 6L12 10" : "M4 6L8 10L12 6"} 
                  stroke="currentColor" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </span>
          </button>
          
          {expandedSections.skills && (
            <div className="filter-panel__section-content">
              <SkillsFilter 
                selectedSkills={filters.skills}
                onChange={handleSkillsChange}
              />
            </div>
          )}
        </div>

        {/* Teams Filter Section */}
        <div className="filter-panel__section">
          <button 
            className="filter-panel__section-header"
            onClick={() => toggleSection('teams')}
            aria-expanded={expandedSections.teams}
          >
            <h3 className="filter-panel__section-title">Teams</h3>
            <span className={`filter-panel__section-icon ${expandedSections.teams ? 'expanded' : ''}`}>
              <svg 
                width="16" 
                height="16" 
                viewBox="0 0 16 16" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d={expandedSections.teams ? "M4 10L8 6L12 10" : "M4 6L8 10L12 6"} 
                  stroke="currentColor" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </span>
          </button>
          
          {expandedSections.teams && (
            <div className="filter-panel__section-content">
              <TeamsFilter 
                selectedTeams={filters.teams}
                onChange={handleTeamsChange}
              />
            </div>
          )}
        </div>

        {/* Platforms Filter Section */}
        <div className="filter-panel__section">
          <button 
            className="filter-panel__section-header"
            onClick={() => toggleSection('platforms')}
            aria-expanded={expandedSections.platforms}
          >
            <h3 className="filter-panel__section-title">Platforms</h3>
            <span className={`filter-panel__section-icon ${expandedSections.platforms ? 'expanded' : ''}`}>
              <svg 
                width="16" 
                height="16" 
                viewBox="0 0 16 16" 
                fill="none" 
                xmlns="http://www.w3.org/2000/svg"
                aria-hidden="true"
              >
                <path 
                  d={expandedSections.platforms ? "M4 10L8 6L12 10" : "M4 6L8 10L12 6"} 
                  stroke="currentColor" 
                  strokeWidth="1.5" 
                  strokeLinecap="round" 
                  strokeLinejoin="round"
                />
              </svg>
            </span>
          </button>
          
          {expandedSections.platforms && (
            <div className="filter-panel__section-content">
              <div className="filter-panel__platform-options">
                {['salesforce', 'zendesk', 'internal'].map((platform) => (
                  <label key={platform} className="filter-panel__checkbox-label">
                    <input
                      type="checkbox"
                      className="filter-panel__checkbox"
                      checked={filters.platforms.includes(platform as Platform)}
                      onChange={(e) => {
                        const newPlatforms = e.target.checked
                          ? [...filters.platforms, platform as Platform]
                          : filters.platforms.filter(p => p !== platform);
                        handlePlatformChange(newPlatforms);
                      }}
                    />
                    <span className="filter-panel__checkbox-text">
                      {platform.charAt(0).toUpperCase() + platform.slice(1)}
                    </span>
                  </label>
                ))}
              </div>
            </div>
          )}
        </div>
      </div>

      <div className="filter-panel__footer">
        <p className="filter-panel__tip">
          <span className="filter-panel__tip-icon">💡</span>
          <span className="filter-panel__tip-text">
            Tip: Use Alt+A to quickly toggle Available filter
          </span>
        </p>
      </div>
    </div>
  );
};

export default FilterPanel;
```

### src/components/AgentFinder/LoadingState.tsx
```
import React from 'react';

const LoadingState: React.FC = () => {
  // Create an array of skeleton cards based on viewport size
  const getSkeletonCount = (): number => {
    if (window.innerWidth >= 1024) {
      return 6; // Desktop: 2 rows of 3
    } else if (window.innerWidth >= 768) {
      return 4; // Tablet: 2 rows of 2
    } else {
      return 2; // Mobile: 2 rows of 1
    }
  };

  const skeletonCards = Array.from({ length: getSkeletonCount() }, (_, i) => i);

  return (
    <div className="loading-state" aria-live="polite" aria-busy="true">
      <div className="loading-state__message" aria-hidden="true">
        Loading agents...
      </div>
      
      <div className="agent-grid">
        {skeletonCards.map((index) => (
          <div key={index} className="agent-grid__item">
            <div className="agent-card agent-card--skeleton">
              <div className="agent-card__header">
                <div className="agent-card__avatar agent-card__avatar--skeleton" />
                
                <div className="agent-card__info">
                  <div className="agent-card__name--skeleton" />
                  <div className="agent-card__platform--skeleton" />
                </div>
                
                <div className="agent-card__status--skeleton" />
              </div>
              
              <div className="agent-card__details">
                <div className="agent-card__workload">
                  <div className="agent-card__workload-header">
                    <div className="agent-card__workload-label--skeleton" />
                    <div className="agent-card__workload-value--skeleton" />
                  </div>
                  <div className="agent-card__workload-bar--skeleton" />
                </div>
                
                <div className="agent-card__metrics">
                  <div className="agent-card__metric--skeleton" />
                  <div className="agent-card__metric--skeleton" />
                  <div className="agent-card__metric--skeleton" />
                </div>
                
                <div className="agent-card__skills">
                  <div className="agent-card__skills-title--skeleton" />
                  <div className="agent-card__skills-list">
                    <div className="agent-card__skill--skeleton" />
                    <div className="agent-card__skill--skeleton" />
                    <div className="agent-card__skill--skeleton" />
                  </div>
                </div>
              </div>
              
              <div className="agent-card__footer">
                <div className="agent-card__button--skeleton" />
                <div className="agent-card__button--skeleton" />
              </div>
            </div>
          </div>
        ))}
      </div>
      
      {/* Screen reader text */}
      <div className="sr-only">
        Loading agent data. Please wait.
      </div>
    </div>
  );
};

export default LoadingState;
```

### src/components/AgentFinder/SearchBar.tsx
```
import React, { useState, useEffect, useRef } from 'react';

interface SearchBarProps {
  onSearch: (query: string) => void;
  initialValue?: string;
}

const SearchBar: React.FC<SearchBarProps> = ({ onSearch, initialValue = '' }) => {
  const [searchQuery, setSearchQuery] = useState<string>(initialValue);
  const searchInputRef = useRef<HTMLInputElement>(null);

  // Handle input change
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    setSearchQuery(value);
    onSearch(value);
  };

  // Handle clear search
  const handleClear = () => {
    setSearchQuery('');
    onSearch('');
    if (searchInputRef.current) {
      searchInputRef.current.focus();
    }
  };

  // Handle keyboard shortcuts
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      // Ctrl+/ or Cmd+/ to focus search
      if ((e.ctrlKey || e.metaKey) && e.key === '/') {
        e.preventDefault();
        if (searchInputRef.current) {
          searchInputRef.current.focus();
        }
      }
      
      // ESC to clear search when focused
      if (e.key === 'Escape' && document.activeElement === searchInputRef.current) {
        e.preventDefault();
        handleClear();
      }
    };

    document.addEventListener('keydown', handleKeyDown);
    return () => {
      document.removeEventListener('keydown', handleKeyDown);
    };
  }, []);

  return (
    <div className="search-bar">
      <div className="search-bar__container" role="search">
        <div className="search-bar__icon">
          <svg 
            width="16" 
            height="16" 
            viewBox="0 0 16 16" 
            fill="none" 
            xmlns="http://www.w3.org/2000/svg"
            aria-hidden="true"
          >
            <path 
              d="M14.5 14.5L10.5 10.5M12 6.5C12 9.26142 9.76142 11.5 7 11.5C4.23858 11.5 2 9.26142 2 6.5C2 3.73858 4.23858 1.5 7 1.5C9.76142 1.5 12 3.73858 12 6.5Z" 
              stroke="#6B7280" 
              strokeWidth="1.5" 
              strokeLinecap="round" 
              strokeLinejoin="round"
            />
          </svg>
        </div>
        
        <input
          ref={searchInputRef}
          type="text"
          className="search-bar__input"
          placeholder="Search agents"
          value={searchQuery}
          onChange={handleChange}
          aria-label="Search agents"
        />
        
        {searchQuery && (
          <button 
            className="search-bar__clear" 
            onClick={handleClear}
            aria-label="Clear search"
          >
            <svg 
              width="16" 
              height="16" 
              viewBox="0 0 16 16" 
              fill="none" 
              xmlns="http://www.w3.org/2000/svg"
              aria-hidden="true"
            >
              <path 
                d="M12 4L4 12M4 4L12 12" 
                stroke="#6B7280" 
                strokeWidth="1.5" 
                strokeLinecap="round" 
                strokeLinejoin="round"
              />
            </svg>
          </button>
        )}
        
        <div className="search-bar__shortcut" aria-hidden="true">
          <kbd className="search-bar__kbd">Ctrl</kbd>
          <span className="search-bar__kbd-plus">+</span>
          <kbd className="search-bar__kbd">/</kbd>
        </div>
      </div>
    </div>
  );
};

export default SearchBar;
```

### src/components/AgentFinder/SkillTag.tsx
```
import React from 'react';

interface SkillTagProps {
  skill: string;
}

const SkillTag: React.FC<SkillTagProps> = ({ skill }) => {
  return (
    <span 
      className="skill-tag" 
      title={skill} // Show full skill name on hover
    >
      <span className="skill-tag__text">
        {skill}
      </span>
    </span>
  );
};

export default SkillTag;
```

### src/components/AgentFinder/StatusIndicator.tsx
```
import React from 'react';
import { AgentStatus } from '../../types/agent';

interface StatusIndicatorProps {
  status: AgentStatus;
}

const StatusIndicator: React.FC<StatusIndicatorProps> = ({ status }) => {
  // Status configuration
  const statusConfig: Record<AgentStatus, { color: string; label: string }> = {
    available: {
      color: '#10B981', // Green 500
      label: 'Available'
    },
    busy: {
      color: '#F59E0B', // Amber 500
      label: 'Busy'
    },
    offline: {
      color: '#6B7280', // Gray 500
      label: 'Offline'
    }
  };

  const { color, label } = statusConfig[status];

  return (
    <div className="status-indicator" role="status">
      <span 
        className="status-indicator__dot" 
        style={{ backgroundColor: color }}
        aria-hidden="true"
      />
      <span 
        className="status-indicator__label"
        style={{ color }}
      >
        {label}
      </span>
    </div>
  );
};

export default StatusIndicator;
```

### src/components/AgentFinder/WorkloadBar.tsx
```
import React from 'react';

interface WorkloadBarProps {
  workload: number;
}

const WorkloadBar: React.FC<WorkloadBarProps> = ({ workload }) => {
  // Ensure workload is within valid range
  const normalizedWorkload = Math.max(0, Math.min(100, workload));
  
  // Determine color based on workload percentage
  const getWorkloadColor = (value: number): string => {
    if (value <= 60) return '#10B981'; // Green 500 for 0-60%
    if (value <= 80) return '#F59E0B'; // Amber 500 for 61-80%
    return '#EF4444'; // Red 500 for 81-100%
  };

  const barColor = getWorkloadColor(normalizedWorkload);
  
  // Determine label for screen readers
  const getWorkloadLabel = (value: number): string => {
    if (value <= 60) return 'Low workload';
    if (value <= 80) return 'Moderate workload';
    return 'High workload';
  };

  const ariaLabel = `${getWorkloadLabel(normalizedWorkload)}, ${normalizedWorkload}%`;

  return (
    <div 
      className="workload-bar"
      role="progressbar"
      aria-valuenow={normalizedWorkload}
      aria-valuemin={0}
      aria-valuemax={100}
      aria-label={ariaLabel}
    >
      <div 
        className="workload-bar__track"
        aria-hidden="true"
      >
        <div 
          className="workload-bar__fill"
          style={{ 
            width: `${normalizedWorkload}%`,
            backgroundColor: barColor
          }}
        />
      </div>
    </div>
  );
};

export default WorkloadBar;
```

### src/styles/AgentFinder.css
```
/* Agent Finder Main Styles */
/* Based on design specifications */

/* Import variables */
@import "./variables.css";

/* Base Styles */
.agent-finder {
  max-width: 1280px;
  margin: 0 auto;
  font-family: Inter, system-ui, sans-serif;
  color: var(--color-gray-900);
  padding: 16px;
}

@media (min-width: 1024px) {
  .agent-finder {
    padding: 24px;
  }
}

/* Typography */
.agent-finder h1 {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 16px;
}

.agent-finder h2 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 12px;
}

.agent-finder h3 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
}

.agent-finder h4 {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 4px;
}

/* Header Section */
.agent-finder__header {
  margin-bottom: 24px;
}

.agent-finder__title {
  margin-bottom: 16px;
}

.agent-finder__search-container {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

/* Content Layout */
.agent-finder__content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 1024px) {
  .agent-finder__content {
    flex-direction: row;
    align-items: flex-start;
  }
}

/* Filter Panel */
.agent-finder__filter-panel {
  width: 100%;
  margin-bottom: 16px;
}

@media (min-width: 1024px) {
  .agent-finder__filter-panel {
    width: 240px;
    flex-shrink: 0;
    position: sticky;
    top: 24px;
    margin-bottom: 0;
  }
}

.agent-finder__filter-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 8px 16px;
  background-color: white;
  border: 1px solid var(--color-gray-300);
  border-radius: 4px;
  font-weight: 500;
  color: var(--color-gray-700);
  cursor: pointer;
  transition: background-color 0.2s;
}

.agent-finder__filter-toggle:hover {
  background-color: var(--color-gray-50);
}

.agent-finder__filter-toggle-icon {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* Results Section */
.agent-finder__results {
  flex: 1;
}

.agent-finder__results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.agent-finder__results-count {
  font-size: 14px;
  color: var(--color-gray-700);
}

.agent-finder__refresh {
  display: flex;
  align-items: center;
  gap: 8px;
}

.agent-finder__refresh-button {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 6px 12px;
  background-color: white;
  border: 1px solid var(--color-gray-300);
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  color: var(--color-gray-700);
  cursor: pointer;
  transition: background-color 0.2s;
}

.agent-finder__refresh-button:hover {
  background-color: var(--color-gray-50);
}

.agent-finder__last-updated {
  font-size: 12px;
  color: var(--color-gray-500);
}

/* Search Bar Component */
.search-bar {
  flex: 1;
}

.search-bar__container {
  position: relative;
  display: flex;
  align-items: center;
  height: 48px;
  border: 1px solid var(--color-gray-200);
  border-radius: 6px;
  background-color: white;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-bar__container:focus-within {
  border: 2px solid var(--color-blue-500);
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
}

.search-bar__icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  color: var(--color-gray-500);
}

.search-bar__input {
  flex: 1;
  height: 100%;
  border: none;
  background: transparent;
  font-size: 14px;
  color: var(--color-gray-900);
  outline: none;
  padding: 0;
}

.search-bar__input::placeholder {
  color: var(--color-gray-500);
}

.search-bar__clear {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  cursor: pointer;
  color: var(--color-gray-500);
  border-radius: 50%;
  transition: background-color 0.2s;
}

.search-bar__clear:hover {
  background-color: var(--color-gray-100);
}

.search-bar__shortcut {
  display: none;
  align-items: center;
  padding: 0 12px;
  font-size: 12px;
  color: var(--color-gray-500);
}

@media (min-width: 768px) {
  .search-bar__shortcut {
    display: flex;
  }
}

.search-bar__kbd {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  height: 20px;
  padding: 0 4px;
  border-radius: 4px;
  background-color: var(--color-gray-100);
  border: 1px solid var(--color-gray-300);
  font-size: 12px;
  font-family: monospace;
  color: var(--color-gray-700);
}

.search-bar__kbd-plus {
  margin: 0 4px;
}

/* Filter Panel Component */
.filter-panel {
  background-color: white;
  border: 1px solid var(--color-gray-200);
  border-radius: 6px;
  padding: 16px;
}

.filter-panel__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.filter-panel__title {
  margin: 0;
}

.filter-panel__reset-button {
  font-size: 14px;
  color: var(--color-blue-500);
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
  font-weight: 500;
}

.filter-panel__reset-button:hover {
  color: var(--color-blue-600);
  text-decoration: underline;
}

.filter-panel__sections {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.filter-panel__section {
  border-bottom: 1px solid var(--color-gray-200);
  padding-bottom: 16px;
}

.filter-panel__section:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.filter-panel__section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  background: none;
  border: none;
  padding: 0;
  margin-bottom: 12px;
  cursor: pointer;
  text-align: left;
}

.filter-panel__section-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
}

.filter-panel__section-icon {
  color: var(--color-gray-500);
  transition: transform 0.2s;
}

.filter-panel__section-icon.expanded {
  transform: rotate(180deg);
}

.filter-panel__section-content {
  margin-top: 12px;
}

.filter-panel__footer {
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid var(--color-gray-200);
}

.filter-panel__tip {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: var(--color-gray-600);
  margin: 0;
}

.filter-panel__platform-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.filter-panel__checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.filter-panel__checkbox {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  accent-color: var(--color-blue-500);
}

.filter-panel__checkbox-text {
  font-size: 14px;
  color: var(--color-gray-700);
}

/* Availability Filter Component */
.availability-filter__options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.availability-filter__option {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px;
  border-radius: 4px;
  background-color: white;
  border: none;
  cursor: pointer;
  text-align: left;
  transition: background-color 0.2s;
}

.availability-filter__option:hover {
  background-color: var(--color-gray-50);
}

.availability-filter__option--selected {
  background-color: var(--color-blue-50);
}

.availability-filter__status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.availability-filter__label {
  flex: 1;
  font-size: 14px;
  color: var(--color-gray-700);
}

.availability-filter__checkmark {
  color: var(--color-blue-500);
}

.availability-filter__shortcut {
  margin-top: 8px;
  font-size: 12px;
  color: var(--color-gray-500);
}

/* Skills & Teams Filter Components */
.skills-filter__search,
.teams-filter__search {
  margin-bottom: 12px;
}

.skills-filter__search-container,
.teams-filter__search-container {
  display: flex;
  align-items: center;
  height: 32px;
  border: 1px solid var(--color-gray-200);
  border-radius: 4px;
  background-color: white;
  padding: 0 8px;
  transition: border-color 0.2s;
}

.skills-filter__search-container:focus-within,
.teams-filter__search-container:focus-within {
  border-color: var(--color-blue-500);
}

.skills-filter__search-icon,
.teams-filter__search-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-gray-500);
  margin-right: 8px;
}

.skills-filter__search-input,
.teams-filter__search-input {
  flex: 1;
  height: 100%;
  border: none;
  background: transparent;
  font-size: 14px;
  color: var(--color-gray-900);
  outline: none;
  padding: 0;
}

.skills-filter__search-clear,
.teams-filter__search-clear {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  border: none;
  background: transparent;
  cursor: pointer;
  color: var(--color-gray-500);
}

.skills-filter__options,
.teams-filter__options {
  max-height: 200px;
  overflow-y: auto;
}

.skills-filter__options-list,
.teams-filter__options-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.skills-filter__option,
.teams-filter__option {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.skills-filter__checkbox,
.teams-filter__checkbox {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.skills-filter__checkbox-custom,
.teams-filter__checkbox-custom {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  border: 1px solid var(--color-gray-300);
  border-radius: 4px;
  background-color: white;
  transition: background-color 0.2s, border-color 0.2s;
}

.skills-filter__checkbox:checked + .skills-filter__checkbox-custom,
.teams-filter__checkbox:checked + .teams-filter__checkbox-custom {
  background-color: var(--color-blue-500);
  border-color: var(--color-blue-500);
}

.skills-filter__checkbox:focus + .skills-filter__checkbox-custom,
.teams-filter__checkbox:focus + .teams-filter__checkbox-custom {
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.3);
}

.skills-filter__label,
.teams-filter__label {
  font-size: 14px;
  color: var(--color-gray-700);
}

.skills-filter__no-results,
.teams-filter__no-results {
  padding: 12px 0;
  font-size: 14px;
  color: var(--color-gray-500);
  text-align: center;
}

.skills-filter__show-more,
.skills-filter__show-less,
.teams-filter__show-more,
.teams-filter__show-less {
  width: 100%;
  padding: 8px 0;
  margin-top: 8px;
  background: none;
  border: none;
  font-size: 14px;
  color: var(--color-blue-500);
  cursor: pointer;
  text-align: center;
}

.skills-filter__show-more:hover,
.skills-filter__show-less:hover,
.teams-filter__show-more:hover,
.teams-filter__show-less:hover {
  color: var(--color-blue-600);
  text-decoration: underline;
}

.skills-filter__selected,
.teams-filter__selected {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid var(--color-gray-200);
}

.skills-filter__selected-count,
.teams-filter__selected-count {
  font-size: 12px;
  color: var(--color-gray-600);
}

.skills-filter__clear-all,
.teams-filter__clear-all {
  font-size: 12px;
  color: var(--color-blue-500);
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
}

.skills-filter__clear-all:hover,
.teams-filter__clear-all:hover {
  color: var(--color-blue-600);
  text-decoration: underline;
}

/* Agent Grid Component */
.agent-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 48px;
  position: relative;
  width: 100%;
}

@media (min-width: 768px) {
  .agent-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .agent-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.agent-grid__item {
  width: 100%;
  min-width: 0; /* Prevent overflow */
}

.agent-grid__loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(255, 255, 255, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.agent-grid__loading-text {
  background-color: white;
  padding: 8px 16px;
  border-radius: 4px;
  box-shadow: var(--shadow-md);
  font-size: 14px;
  font-weight: 500;
}

/* Agent Card Component */
.agent-card {
  background-color: white;
  border: 1px solid var(--color-gray-200);
  border-radius: 6px;
  box-shadow: var(--shadow-sm);
  padding: 16px;
  height: 100%;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s;
  width: 100%;
  overflow: hidden; /* Prevent content from overflowing */
}

.agent-card:hover {
  box-shadow: var(--shadow-md);
}

.agent-card__header {
  display: flex;
  align-items: center;
  margin-bottom: 16px;
}

.agent-card__avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 12px;
  flex-shrink: 0;
}

.agent-card__avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.agent-card__avatar-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-gray-200);
  color: var(--color-gray-600);
  font-weight: 600;
  font-size: 16px;
}

.agent-card__info {
  flex: 1;
  min-width: 0;
}

.agent-card__name {
  font-size: 16px;
  font-weight: 600;
  margin: 0 0 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.agent-card__platform {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: var(--color-gray-600);
}

.agent-card__platform-icon {
  display: flex;
  align-items: center;
}

.agent-card__status {
  margin-left: auto;
  padding-left: 12px;
}

.agent-card__details {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.agent-card__workload {
  margin-bottom: 4px;
}

.agent-card__workload-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.agent-card__workload-label {
  font-size: 12px;
  color: var(--color-gray-600);
}

.agent-card__workload-value {
  font-size: 12px;
  font-weight: 500;
}

.agent-card__metrics {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.agent-card__metric {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.agent-card__metric-label {
  font-size: 12px;
  color: var(--color-gray-600);
  margin-bottom: 2px;
}

.agent-card__metric-value {
  font-size: 14px;
  font-weight: 500;
}

.agent-card__skills {
  margin-top: auto;
}

.agent-card__skills-title,
.agent-card__teams-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--color-gray-700);
  margin: 0 0 8px;
}

.agent-card__skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}

.agent-card__skills-more {
  font-size: 12px;
  color: var(--color-gray-500);
  padding: 4px 8px;
}

.agent-card__teams-list {
  font-size: 12px;
  color: var(--color-gray-700);
}

.agent-card__footer {
  display: flex;
  gap: 8px;
  margin-top: 16px;
}

.agent-card__action-button {
  flex: 1;
  padding: 8px 16px;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s, border-color 0.2s;
}

.agent-card__action-button--primary {
  background-color: var(--color-blue-500);
  color: white;
  border: none;
}

.agent-card__action-button--primary:hover {
  background-color: var(--color-blue-600);
}

.agent-card__action-button--secondary {
  background-color: white;
  color: var(--color-gray-700);
  border: 1px solid var(--color-gray-300);
}

.agent-card__action-button--secondary:hover {
  background-color: var(--color-gray-50);
}

/* Status Indicator Component */
.status-indicator {
  display: flex;
  align-items: center;
  gap: 4px;
}

.status-indicator__dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.status-indicator__label {
  font-size: 14px;
  font-weight: 500;
}

/* Workload Bar Component */
.workload-bar {
  width: 100%;
}

.workload-bar__track {
  width: 100%;
  height: 6px;
  background-color: var(--color-gray-200);
  border-radius: 3px;
  overflow: hidden;
}

.workload-bar__fill {
  height: 100%;
  border-radius: 3px;
  transition: width 0.3s ease-out;
}

/* Skill Tag Component */
.skill-tag {
  display: inline-flex;
  align-items: center;
  padding: 4px 8px;
  background-color: var(--color-gray-100);
  border-radius: 4px;
  max-width: 120px;
}

.skill-tag__text {
  font-size: 12px;
  color: var(--color-gray-600);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Empty State Component */
.empty-state {
  padding: 48px 0;
  text-align: center;
}

.empty-state__container {
  max-width: 400px;
  margin: 0 auto;
}

.empty-state__icon {
  margin-bottom: 16px;
}

.empty-state__title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
}

.empty-state__message {
  font-size: 14px;
  color: var(--color-gray-600);
  margin-bottom: 16px;
}

.empty-state__sub-message {
  font-size: 14px;
  color: var(--color-gray-500);
}

.empty-state__action-button {
  padding: 8px 16px;
  background-color: var(--color-blue-500);
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.empty-state__action-button:hover {
  background-color: var(--color-blue-600);
}

/* Error State Component */
.error-state {
  padding: 48px 0;
  text-align: center;
}

.error-state__container {
  max-width: 400px;
  margin: 0 auto;
}

.error-state__icon {
  margin-bottom: 16px;
}

.error-state__title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
  color: var(--color-red-500);
}

.error-state__message {
  font-size: 14px;
  color: var(--color-gray-600);
  margin-bottom: 16px;
}

.error-state__retry-button {
  padding: 8px 16px;
  background-color: var(--color-blue-500);
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.error-state__retry-button:hover {
  background-color: var(--color-blue-600);
}

.error-state__last-updated {
  margin-top: 24px;
  font-size: 12px;
  color: var(--color-gray-500);
}

/* Loading State Component */
.loading-state {
  width: 100%;
}

.loading-state__message {
  text-align: center;
  margin-bottom: 24px;
  font-size: 14px;
  color: var(--color-gray-600);
}

/* Skeleton UI */
.agent-card--skeleton {
  pointer-events: none;
}

.agent-card__avatar--skeleton {
  background-color: var(--color-gray-200);
  animation: pulse 1.5s infinite;
}

.agent-card__name--skeleton {
  height: 16px;
  width: 120px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  margin-bottom: 8px;
  animation: pulse 1.5s infinite;
}

.agent-card__platform--skeleton {
  height: 12px;
  width: 80px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__status--skeleton {
  height: 16px;
  width: 80px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__workload-label--skeleton {
  height: 12px;
  width: 80px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__workload-value--skeleton {
  height: 12px;
  width: 30px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__workload-bar--skeleton {
  height: 6px;
  width: 100%;
  background-color: var(--color-gray-200);
  border-radius: 3px;
  animation: pulse 1.5s infinite;
}

.agent-card__metric--skeleton {
  height: 40px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__skills-title--skeleton {
  height: 12px;
  width: 40px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  margin-bottom: 8px;
  animation: pulse 1.5s infinite;
}

.agent-card__skill--skeleton {
  height: 24px;
  width: 80px;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

.agent-card__button--skeleton {
  height: 36px;
  flex: 1;
  background-color: var(--color-gray-200);
  border-radius: 4px;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% {
    opacity: 0.6;
  }
  50% {
    opacity: 0.8;
  }
  100% {
    opacity: 0.6;
  }
}

/* Accessibility */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* RTL Support */
[dir="rtl"] .agent-card__avatar {
  margin-right: 0;
  margin-left: 12px;
}

[dir="rtl"] .agent-card__status {
  margin-left: 0;
  margin-right: auto;
  padding-left: 0;
  padding-right: 12px;
}

/* Dark Mode Support */
@media (prefers-color-scheme: dark) {
  .agent-finder {
    color: var(--color-gray-100);
  }

  .agent-card,
  .filter-panel,
  .search-bar__container,
  .skills-filter__search-container,
  .teams-filter__search-container {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
  }

  .agent-card:hover {
    box-shadow: var(--shadow-md-dark);
  }

  .agent-finder__filter-toggle,
  .agent-finder__refresh-button {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
    color: var(--color-gray-300);
  }

  .agent-finder__filter-toggle:hover,
  .agent-finder__refresh-button:hover {
    background-color: var(--color-gray-700);
  }

  .search-bar__input,
  .skills-filter__search-input,
  .teams-filter__search-input {
    color: var(--color-gray-100);
  }

  .search-bar__input::placeholder,
  .skills-filter__search-input::placeholder,
  .teams-filter__search-input::placeholder {
    color: var(--color-gray-500);
  }

  .search-bar__kbd {
    background-color: var(--color-gray-700);
    border-color: var(--color-gray-600);
    color: var(--color-gray-300);
  }

  .agent-card__name {
    color: var(--color-gray-100);
  }

  .agent-card__platform-name,
  .agent-card__workload-label,
  .agent-card__metric-label,
  .agent-card__teams-list {
    color: var(--color-gray-400);
  }

  .agent-card__action-button--secondary {
    background-color: var(--color-gray-800);
    color: var(--color-gray-300);
    border-color: var(--color-gray-600);
  }

  .agent-card__action-button--secondary:hover {
    background-color: var(--color-gray-700);
  }

  .skill-tag {
    background-color: var(--color-gray-700);
  }

  .skill-tag__text {
    color: var(--color-gray-300);
  }

  .workload-bar__track {
    background-color: var(--color-gray-700);
  }

  .availability-filter__option:hover {
    background-color: var(--color-gray-700);
  }

  .availability-filter__option--selected {
    background-color: var(--color-blue-900);
  }

  .availability-filter__label {
    color: var(--color-gray-300);
  }

  .skills-filter__checkbox-custom,
  .teams-filter__checkbox-custom {
    border-color: var(--color-gray-600);
    background-color: var(--color-gray-800);
  }

  .skills-filter__label,
  .teams-filter__label {
    color: var(--color-gray-300);
  }

  .agent-grid__loading-overlay {
    background-color: rgba(0, 0, 0, 0.7);
  }

  .agent-grid__loading-text {
    background-color: var(--color-gray-800);
    color: var(--color-gray-100);
  }
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  .agent-grid__item,
  .agent-grid__item-enter,
  .agent-grid__item-enter-active,
  .agent-grid__item-exit,
  .agent-grid__item-exit-active,
  .workload-bar__fill {
    transition: none;
  }

  @keyframes pulse {
    0%,
    50%,
    100% {
      opacity: 0.7;
    }
  }
}
```

### src/styles/darkMode.css
```
/* Dark Mode Styles */
/* These styles will be applied when the user's system is set to dark mode */

@media (prefers-color-scheme: dark) {
  /* Base Styles */
  body {
    background-color: var(--color-gray-900);
    color: var(--color-gray-100);
  }
  
  /* Agent Finder Component */
  .agent-finder {
    background-color: var(--color-gray-900);
    color: var(--color-gray-100);
  }
  
  /* Search Bar */
  .search-bar__container {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
  }
  
  .search-bar__container:focus-within {
    border-color: var(--color-blue-500);
    box-shadow: 0 0 0 2px rgba(75, 147, 255, 0.3);
  }
  
  .search-bar__input {
    color: var(--color-gray-100);
  }
  
  .search-bar__input::placeholder {
    color: var(--color-gray-500);
  }
  
  .search-bar__icon svg path {
    stroke: var(--color-gray-500);
  }
  
  .search-bar__clear:hover {
    background-color: var(--color-gray-700);
  }
  
  .search-bar__kbd {
    background-color: var(--color-gray-700);
    border-color: var(--color-gray-600);
    color: var(--color-gray-300);
  }
  
  /* Filter Panel */
  .filter-panel {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
  }
  
  .filter-panel__section {
    border-color: var(--color-gray-700);
  }
  
  .filter-panel__section-title {
    color: var(--color-gray-100);
  }
  
  .filter-panel__section-icon {
    color: var(--color-gray-400);
  }
  
  .filter-panel__footer {
    border-color: var(--color-gray-700);
  }
  
  .filter-panel__tip {
    color: var(--color-gray-400);
  }
  
  .filter-panel__checkbox-text {
    color: var(--color-gray-300);
  }
  
  /* Filter Toggle Button */
  .agent-finder__filter-toggle {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
    color: var(--color-gray-300);
  }
  
  .agent-finder__filter-toggle:hover {
    background-color: var(--color-gray-700);
  }
  
  /* Availability Filter */
  .availability-filter__option {
    background-color: var(--color-gray-800);
  }
  
  .availability-filter__option:hover {
    background-color: var(--color-gray-700);
  }
  
  .availability-filter__option--selected {
    background-color: rgba(59, 130, 246, 0.2);
  }
  
  .availability-filter__label {
    color: var(--color-gray-300);
  }
  
  .availability-filter__shortcut {
    color: var(--color-gray-500);
  }
  
  /* Skills & Teams Filters */
  .skills-filter__search-container,
  .teams-filter__search-container {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
  }
  
  .skills-filter__search-container:focus-within,
  .teams-filter__search-container:focus-within {
    border-color: var(--color-blue-500);
  }
  
  .skills-filter__search-input,
  .teams-filter__search-input {
    color: var(--color-gray-100);
  }
  
  .skills-filter__search-input::placeholder,
  .teams-filter__search-input::placeholder {
    color: var(--color-gray-500);
  }
  
  .skills-filter__checkbox-custom,
  .teams-filter__checkbox-custom {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-600);
  }
  
  .skills-filter__label,
  .teams-filter__label {
    color: var(--color-gray-300);
  }
  
  .skills-filter__no-results,
  .teams-filter__no-results {
    color: var(--color-gray-400);
  }
  
  .skills-filter__selected,
  .teams-filter__selected {
    border-color: var(--color-gray-700);
  }
  
  .skills-filter__selected-count,
  .teams-filter__selected-count {
    color: var(--color-gray-400);
  }
  
  /* Agent Card */
  .agent-card {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
    box-shadow: var(--shadow-sm-dark);
  }
  
  .agent-card:hover {
    box-shadow: var(--shadow-md-dark);
  }
  
  .agent-card__avatar-placeholder {
    background-color: var(--color-gray-700);
    color: var(--color-gray-300);
  }
  
  .agent-card__name {
    color: var(--color-gray-100);
  }
  
  .agent-card__platform {
    color: var(--color-gray-400);
  }
  
  .agent-card__workload-label {
    color: var(--color-gray-400);
  }
  
  .agent-card__metric-label {
    color: var(--color-gray-400);
  }
  
  .agent-card__skills-title,
  .agent-card__teams-title {
    color: var(--color-gray-300);
  }
  
  .agent-card__teams-list {
    color: var(--color-gray-300);
  }
  
  .agent-card__action-button--secondary {
    background-color: var(--color-gray-800);
    color: var(--color-gray-300);
    border-color: var(--color-gray-600);
  }
  
  .agent-card__action-button--secondary:hover {
    background-color: var(--color-gray-700);
  }
  
  /* Skill Tag */
  .skill-tag {
    background-color: var(--color-gray-700);
  }
  
  .skill-tag__text {
    color: var(--color-gray-300);
  }
  
  /* Workload Bar */
  .workload-bar__track {
    background-color: var(--color-gray-700);
  }
  
  /* Empty State */
  .empty-state__title {
    color: var(--color-gray-100);
  }
  
  .empty-state__message {
    color: var(--color-gray-300);
  }
  
  .empty-state__sub-message {
    color: var(--color-gray-400);
  }
  
  /* Error State */
  .error-state__message {
    color: var(--color-gray-300);
  }
  
  .error-state__last-updated {
    color: var(--color-gray-400);
  }
  
  /* Loading State */
  .loading-state__message {
    color: var(--color-gray-300);
  }
  
  /* Skeleton UI */
  .agent-card__avatar--skeleton,
  .agent-card__name--skeleton,
  .agent-card__platform--skeleton,
  .agent-card__status--skeleton,
  .agent-card__workload-label--skeleton,
  .agent-card__workload-value--skeleton,
  .agent-card__workload-bar--skeleton,
  .agent-card__metric--skeleton,
  .agent-card__skills-title--skeleton,
  .agent-card__skill--skeleton,
  .agent-card__button--skeleton {
    background-color: var(--color-gray-700);
  }
  
  @keyframes pulse-dark {
    0% {
      opacity: 0.4;
    }
    50% {
      opacity: 0.6;
    }
    100% {
      opacity: 0.4;
    }
  }
  
  .agent-card__avatar--skeleton,
  .agent-card__name--skeleton,
  .agent-card__platform--skeleton,
  .agent-card__status--skeleton,
  .agent-card__workload-label--skeleton,
  .agent-card__workload-value--skeleton,
  .agent-card__workload-bar--skeleton,
  .agent-card__metric--skeleton,
  .agent-card__skills-title--skeleton,
  .agent-card__skill--skeleton,
  .agent-card__button--skeleton {
    animation: pulse-dark 1.5s infinite;
  }
  
  /* Results Section */
  .agent-finder__results-count {
    color: var(--color-gray-300);
  }
  
  .agent-finder__refresh-button {
    background-color: var(--color-gray-800);
    border-color: var(--color-gray-700);
    color: var(--color-gray-300);
  }
  
  .agent-finder__refresh-button:hover {
    background-color: var(--color-gray-700);
  }
  
  .agent-finder__last-updated {
    color: var(--color-gray-500);
  }
  
  /* Loading Overlay */
  .agent-grid__loading-overlay {
    background-color: rgba(0, 0, 0, 0.7);
  }
  
  .agent-grid__loading-text {
    background-color: var(--color-gray-800);
    color: var(--color-gray-100);
    box-shadow: var(--shadow-md-dark);
  }
}
```

### src/styles/variables.css
```
/* Design System Variables */

:root {
  /* Color System */
  /* Primary Blue */
  --color-blue-50: #EBF5FF;
  --color-blue-100: #DBEAFE;
  --color-blue-200: #BFDBFE;
  --color-blue-300: #93C5FD;
  --color-blue-400: #60A5FA;
  --color-blue-500: #3B82F6; /* Primary Color */
  --color-blue-600: #2563EB;
  --color-blue-700: #1D4ED8;
  --color-blue-800: #1E40AF;
  --color-blue-900: #1E3A8A;
  
  /* Secondary Green */
  --color-green-50: #ECFDF5;
  --color-green-100: #D1FAE5;
  --color-green-200: #A7F3D0;
  --color-green-300: #6EE7B7;
  --color-green-400: #34D399;
  --color-green-500: #10B981; /* Secondary Color */
  --color-green-600: #059669;
  --color-green-700: #047857;
  --color-green-800: #065F46;
  --color-green-900: #064E3B;
  
  /* Error Red */
  --color-red-50: #FEF2F2;
  --color-red-100: #FEE2E2;
  --color-red-200: #FECACA;
  --color-red-300: #FCA5A5;
  --color-red-400: #F87171;
  --color-red-500: #EF4444; /* Error Color */
  --color-red-600: #DC2626;
  --color-red-700: #B91C1C;
  --color-red-800: #991B1B;
  --color-red-900: #7F1D1D;
  
  /* Warning Amber */
  --color-amber-50: #FFFBEB;
  --color-amber-100: #FEF3C7;
  --color-amber-200: #FDE68A;
  --color-amber-300: #FCD34D;
  --color-amber-400: #FBBF24;
  --color-amber-500: #F59E0B; /* Warning Color */
  --color-amber-600: #D97706;
  --color-amber-700: #B45309;
  --color-amber-800: #92400E;
  --color-amber-900: #78350F;
  
  /* Neutral Gray */
  --color-gray-50: #F9FAFB;
  --color-gray-100: #F3F4F6;
  --color-gray-200: #E5E7EB;
  --color-gray-300: #D1D5DB;
  --color-gray-400: #9CA3AF;
  --color-gray-500: #6B7280;
  --color-gray-600: #4B5563;
  --color-gray-700: #374151;
  --color-gray-800: #1F2937;
  --color-gray-900: #111827;
  
  /* Typography */
  --font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  
  /* Font Sizes */
  --font-size-xs: 12px;
  --font-size-sm: 14px;
  --font-size-md: 16px;
  --font-size-lg: 18px;
  --font-size-xl: 24px;
  
  /* Font Weights */
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  
  /* Line Heights */
  --line-height-tight: 1.25;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.75;
  
  /* Border Radius */
  --border-radius-sm: 4px;
  --border-radius-md: 6px;
  --border-radius-lg: 8px;
  --border-radius-full: 9999px;
  
  /* Spacing System */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  
  /* Shadows */
  --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  
  /* Dark Mode Shadows */
  --shadow-sm-dark: 0 1px 3px rgba(0, 0, 0, 0.3);
  --shadow-md-dark: 0 4px 6px -1px rgba(0, 0, 0, 0.3), 0 2px 4px -1px rgba(0, 0, 0, 0.18);
  --shadow-lg-dark: 0 10px 15px -3px rgba(0, 0, 0, 0.3), 0 4px 6px -2px rgba(0, 0, 0, 0.15);
  
  /* Transitions */
  --transition-fast: 150ms;
  --transition-normal: 250ms;
  --transition-slow: 350ms;
  
  /* Z-index */
  --z-index-dropdown: 1000;
  --z-index-sticky: 1020;
  --z-index-fixed: 1030;
  --z-index-modal-backdrop: 1040;
  --z-index-modal: 1050;
  --z-index-popover: 1060;
  --z-index-tooltip: 1070;
  
  /* Breakpoints (for reference, applied in media queries) */
  /* --breakpoint-mobile: 0px; */
  /* --breakpoint-tablet: 768px; */
  /* --breakpoint-desktop: 1024px; */
  /* --breakpoint-wide: 1280px; */
  
  /* Container Max Width */
  --container-max-width: 1280px;
}

/* Dark Mode Variables */
@media (prefers-color-scheme: dark) {
  :root {
    /* Dark Mode Background and Text Colors */
    --color-bg-primary: var(--color-gray-900);
    --color-bg-secondary: var(--color-gray-800);
    --color-bg-tertiary: var(--color-gray-700);
    
    --color-text-primary: var(--color-gray-100);
    --color-text-secondary: var(--color-gray-300);
    --color-text-tertiary: var(--color-gray-400);
    
    /* Adjusted Blue for Dark Mode */
    --color-blue-500: #4B93FF;
    --color-blue-600: #3B82F6;
    
    /* Adjusted Green for Dark Mode */
    --color-green-500: #34D399;
    --color-green-600: #10B981;
  }
}

/* RTL Support */
[dir="rtl"] {
  /* Any RTL-specific variables can go here */
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  :root {
    --transition-fast: 0ms;
    --transition-normal: 0ms;
    --transition-slow: 0ms;
  }
}
```

### src/types/agent.ts
```
/**
 * Agent data interfaces for the Agent Finder component
 */

// Agent status types
export type AgentStatus = 'available' | 'busy' | 'offline';

// Platform types
export type Platform = 'salesforce' | 'zendesk' | 'internal';

// Agent metrics interface
export interface AgentMetrics {
  avgResponseTime: number; // in minutes
  satisfaction: number; // percentage (0-100)
  resolvedTickets?: number;
  firstContactResolution?: number; // percentage (0-100)
  handlingTime?: number; // in minutes
}

// Agent interface
export interface Agent {
  id: string;
  name: string;
  avatarUrl: string | null;
  status: AgentStatus;
  platform: Platform;
  workload: number; // percentage (0-100)
  skills: string[];
  teams: string[];
  metrics: AgentMetrics;
  lastActive: string | null; // ISO date string
  languages?: string[];
  timezone?: string;
  location?: string;
  email?: string;
  phone?: string;
}

// Agent response from API
export interface AgentResponse {
  agents: Agent[];
  totalCount: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}

// Agent filter parameters for API
export interface AgentFilterParams {
  status?: AgentStatus[];
  skills?: string[];
  teams?: string[];
  platforms?: Platform[];
  search?: string;
  page?: number;
  pageSize?: number;
  sortBy?: 'status' | 'workload' | 'name' | 'lastActive';
  sortDirection?: 'asc' | 'desc';
}
```

### src/types/filters.ts
```
/**
 * Filter state interfaces for the Agent Finder component
 */

import { AgentStatus, Platform } from './agent';

// Main filter state interface
export interface FilterState {
  status: AgentStatus[];
  skills: string[];
  teams: string[];
  platforms: Platform[];
}

// Filter change event interface
export interface FilterChangeEvent {
  filterType: keyof FilterState;
  value: AgentStatus[] | string[] | Platform[];
}

// Available filter options interface
export interface FilterOptions {
  skills: string[];
  teams: string[];
}

// Filter panel props interface
export interface FilterPanelProps {
  filters: FilterState;
  availableOptions?: FilterOptions;
  onFilterChange: (filters: FilterState) => void;
  onResetFilters: () => void;
  isLoading?: boolean;
}

// Filter section state interface
export interface FilterSectionState {
  availability: boolean;
  skills: boolean;
  teams: boolean;
  platforms: boolean;
}

// Search state interface
export interface SearchState {
  query: string;
  isSearching: boolean;
  results: number;
}
```

### src/utils/api.ts
```
/**
 * API integration functions for the Agent Finder component
 */

import { Agent, AgentResponse, AgentFilterParams } from '../types/agent';

// Base API URL - in a real app, this would come from environment variables
const API_BASE_URL = '/api';

// Fetch agents with optional filter parameters
export async function fetchAgents(params?: AgentFilterParams): Promise<Agent[]> {
  try {
    // In a real implementation, we would use these params to build the query
    const queryParams = new URLSearchParams();
    
    if (params?.status?.length) {
      params.status.forEach(status => queryParams.append('status', status));
    }
    
    if (params?.skills?.length) {
      params.skills.forEach(skill => queryParams.append('skill', skill));
    }
    
    if (params?.teams?.length) {
      params.teams.forEach(team => queryParams.append('team', team));
    }
    
    if (params?.platforms?.length) {
      params.platforms.forEach(platform => queryParams.append('platform', platform));
    }
    
    if (params?.search) {
      queryParams.append('search', params.search);
    }
    
    if (params?.page) {
      queryParams.append('page', params.page.toString());
    }
    
    if (params?.pageSize) {
      queryParams.append('pageSize', params.pageSize.toString());
    }
    
    if (params?.sortBy) {
      queryParams.append('sortBy', params.sortBy);
      queryParams.append('sortDirection', params.sortDirection || 'asc');
    }
    
    const queryString = queryParams.toString() ? `?${queryParams.toString()}` : '';
    
    // For demo purposes, we'll use mock data instead of making a real API call
    // In a real app, this would be:
    // const response = await fetch(`${API_BASE_URL}/agents${queryString}`);
    // if (!response.ok) throw new Error(`API error: ${response.status}`);
    // const data: AgentResponse = await response.json();
    // return data.agents;
    
    return getMockAgents(params);
  } catch (error) {
    console.error('Error fetching agents:', error);
    throw new Error('Failed to fetch agents. Please try again later.');
  }
}

// Fetch available filter options (skills, teams)
export async function fetchFilterOptions(): Promise<{ skills: string[], teams: string[] }> {
  try {
    // In a real app, this would be:
    // const response = await fetch(`${API_BASE_URL}/filter-options`);
    // if (!response.ok) throw new Error(`API error: ${response.status}`);
    // return await response.json();
    
    // Mock data for demo
    return {
      skills: [
        'Customer Support',
        'Technical Support',
        'Billing',
        'Account Management',
        'Sales',
        'Product Knowledge',
        'Troubleshooting',
        'Onboarding',
        'Returns',
        'Complaints',
        'Escalations',
        'VIP Support',
        'International',
        'Refunds',
        'API Support',
        'Mobile Support',
        'Desktop Support',
        'Enterprise',
        'SMB'
      ],
      teams: [
        'Customer Success',
        'Technical Support',
        'Sales',
        'Enterprise Support',
        'Onboarding',
        'Account Management',
        'Billing Support',
        'Product Specialists',
        'International Support',
        'VIP Support',
        'Escalations'
      ]
    };
  } catch (error) {
    console.error('Error fetching filter options:', error);
    throw new Error('Failed to fetch filter options. Please try again later.');
  }
}

// Mock data generator for demo purposes
function getMockAgents(params?: AgentFilterParams): Agent[] {
  const mockAgents: Agent[] = [
    {
      id: '1',
      name: 'Alex Johnson',
      avatarUrl: null,
      status: 'available',
      platform: 'salesforce',
      workload: 35,
      skills: ['Customer Support', 'Billing', 'Refunds'],
      teams: ['Customer Success'],
      metrics: {
        avgResponseTime: 3,
        satisfaction: 95
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '2',
      name: 'Jamie Smith',
      avatarUrl: null,
      status: 'busy',
      platform: 'zendesk',
      workload: 75,
      skills: ['Technical Support', 'API Support', 'Troubleshooting'],
      teams: ['Technical Support'],
      metrics: {
        avgResponseTime: 5,
        satisfaction: 88
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '3',
      name: 'Taylor Wilson',
      avatarUrl: null,
      status: 'offline',
      platform: 'internal',
      workload: 0,
      skills: ['Sales', 'Enterprise', 'Account Management'],
      teams: ['Sales', 'Enterprise Support'],
      metrics: {
        avgResponseTime: 8,
        satisfaction: 92
      },
      lastActive: new Date(Date.now() - 3600000).toISOString() // 1 hour ago
    },
    {
      id: '4',
      name: 'Morgan Lee',
      avatarUrl: null,
      status: 'available',
      platform: 'salesforce',
      workload: 50,
      skills: ['Customer Support', 'Onboarding', 'Product Knowledge'],
      teams: ['Onboarding', 'Customer Success'],
      metrics: {
        avgResponseTime: 2,
        satisfaction: 97
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '5',
      name: 'Casey Brown',
      avatarUrl: null,
      status: 'busy',
      platform: 'zendesk',
      workload: 90,
      skills: ['Technical Support', 'Mobile Support', 'Desktop Support'],
      teams: ['Technical Support'],
      metrics: {
        avgResponseTime: 7,
        satisfaction: 85
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '6',
      name: 'Jordan Miller',
      avatarUrl: null,
      status: 'available',
      platform: 'internal',
      workload: 20,
      skills: ['Billing', 'Refunds', 'Complaints'],
      teams: ['Billing Support'],
      metrics: {
        avgResponseTime: 4,
        satisfaction: 90
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '7',
      name: 'Riley Davis',
      avatarUrl: null,
      status: 'offline',
      platform: 'salesforce',
      workload: 0,
      skills: ['VIP Support', 'Escalations', 'Enterprise'],
      teams: ['VIP Support', 'Escalations'],
      metrics: {
        avgResponseTime: 1,
        satisfaction: 99
      },
      lastActive: new Date(Date.now() - 86400000).toISOString() // 1 day ago
    },
    {
      id: '8',
      name: 'Quinn Martinez',
      avatarUrl: null,
      status: 'busy',
      platform: 'zendesk',
      workload: 65,
      skills: ['International', 'Customer Support', 'Returns'],
      teams: ['International Support'],
      metrics: {
        avgResponseTime: 6,
        satisfaction: 91
      },
      lastActive: new Date().toISOString()
    },
    {
      id: '9',
      name: 'Avery Rodriguez',
      avatarUrl: null,
      status: 'available',
      platform: 'internal',
      workload: 45,
      skills: ['SMB', 'Sales', 'Account Management'],
      teams: ['Sales', 'SMB Support'],
      metrics: {
        avgResponseTime: 3,
        satisfaction: 93
      },
      lastActive: new Date().toISOString()
    }
  ];

  // Apply filters if provided
  let filteredAgents = [...mockAgents];
  
  if (params) {
    // Filter by status
    if (params.status && params.status.length > 0) {
      filteredAgents = filteredAgents.filter(agent => 
        params.status!.includes(agent.status)
      );
    }
    
    // Filter by skills
    if (params.skills && params.skills.length > 0) {
      filteredAgents = filteredAgents.filter(agent => 
        params.skills!.some(skill => agent.skills.includes(skill))
      );
    }
    
    // Filter by teams
    if (params.teams && params.teams.length > 0) {
      filteredAgents = filteredAgents.filter(agent => 
        params.teams!.some(team => agent.teams.includes(team))
      );
    }
    
    // Filter by platforms
    if (params.platforms && params.platforms.length > 0) {
      filteredAgents = filteredAgents.filter(agent => 
        params.platforms!.includes(agent.platform)
      );
    }
    
    // Filter by search query
    if (params.search) {
      const searchLower = params.search.toLowerCase();
      filteredAgents = filteredAgents.filter(agent => 
        agent.name.toLowerCase().includes(searchLower) || 
        agent.skills.some(skill => skill.toLowerCase().includes(searchLower))
      );
    }
    
    // Apply sorting
    if (params.sortBy) {
      filteredAgents.sort((a, b) => {
        const direction = params.sortDirection === 'desc' ? -1 : 1;
        
        switch (params.sortBy) {
          case 'status':
            // Sort by status priority: available, busy, offline
            const statusPriority = { 'available': 0, 'busy': 1, 'offline': 2 };
            return direction * (statusPriority[a.status] - statusPriority[b.status]);
            
          case 'workload':
            return direction * (a.workload - b.workload);
            
          case 'name':
            return direction * a.name.localeCompare(b.name);
            
          case 'lastActive':
            const aTime = a.lastActive ? new Date(a.lastActive).getTime() : 0;
            const bTime = b.lastActive ? new Date(b.lastActive).getTime() : 0;
            return direction * (bTime - aTime); // Most recent first by default
            
          default:
            return 0;
        }
      });
    }
    
    // Apply pagination
    if (params.page !== undefined && params.pageSize) {
      const start = (params.page - 1) * params.pageSize;
      const end = start + params.pageSize;
      filteredAgents = filteredAgents.slice(start, end);
    }
  }
  
  return filteredAgents;
}
```

### src/utils/filterUtils.ts
```
/**
 * Filter utility functions for the Agent Finder component
 */

import { Agent, AgentStatus, Platform } from '../types/agent';
import { FilterState } from '../types/filters';

/**
 * Filter agents based on the current filter state
 * @param agents - List of agents to filter
 * @param filters - Current filter state
 * @returns Filtered list of agents
 */
export function filterAgents(agents: Agent[], filters: FilterState): Agent[] {
  return agents.filter(agent => {
    // Status filter
    if (filters.status.length > 0 && !filters.status.includes(agent.status)) {
      return false;
    }
    
    // Skills filter (agent must have at least one of the selected skills)
    if (filters.skills.length > 0 && !filters.skills.some(skill => agent.skills.includes(skill))) {
      return false;
    }
    
    // Teams filter (agent must be in at least one of the selected teams)
    if (filters.teams.length > 0 && !filters.teams.some(team => agent.teams.includes(team))) {
      return false;
    }
    
    // Platform filter
    if (filters.platforms.length > 0 && !filters.platforms.includes(agent.platform)) {
      return false;
    }
    
    return true;
  });
}

/**
 * Sort agents based on specified criteria
 * @param agents - List of agents to sort
 * @param sortBy - Sort field
 * @param sortDirection - Sort direction (asc or desc)
 * @returns Sorted list of agents
 */
export function sortAgents(
  agents: Agent[], 
  sortBy: 'status' | 'workload' | 'name' | 'lastActive' = 'status',
  sortDirection: 'asc' | 'desc' = 'asc'
): Agent[] {
  const sortedAgents = [...agents];
  const direction = sortDirection === 'desc' ? -1 : 1;
  
  sortedAgents.sort((a, b) => {
    switch (sortBy) {
      case 'status':
        // Sort by status priority: available, busy, offline
        const statusPriority: Record<AgentStatus, number> = { 
          'available': 0, 
          'busy': 1, 
          'offline': 2 
        };
        return direction * (statusPriority[a.status] - statusPriority[b.status]);
        
      case 'workload':
        return direction * (a.workload - b.workload);
        
      case 'name':
        return direction * a.name.localeCompare(b.name);
        
      case 'lastActive':
        const aTime = a.lastActive ? new Date(a.lastActive).getTime() : 0;
        const bTime = b.lastActive ? new Date(b.lastActive).getTime() : 0;
        return direction * (bTime - aTime); // Most recent first for ascending
        
      default:
        return 0;
    }
  });
  
  return sortedAgents;
}

/**
 * Get unique skills from all agents
 * @param agents - List of agents
 * @returns Array of unique skills
 */
export function extractUniqueSkills(agents: Agent[]): string[] {
  const skillsSet = new Set<string>();
  
  agents.forEach(agent => {
    agent.skills.forEach(skill => {
      skillsSet.add(skill);
    });
  });
  
  return Array.from(skillsSet).sort();
}

/**
 * Get unique teams from all agents
 * @param agents - List of agents
 * @returns Array of unique teams
 */
export function extractUniqueTeams(agents: Agent[]): string[] {
  const teamsSet = new Set<string>();
  
  agents.forEach(agent => {
    agent.teams.forEach(team => {
      teamsSet.add(team);
    });
  });
  
  return Array.from(teamsSet).sort();
}

/**
 * Check if any filters are active
 * @param filters - Current filter state
 * @returns Boolean indicating if any filters are active
 */
export function hasActiveFilters(filters: FilterState): boolean {
  return (
    filters.status.length > 0 ||
    filters.skills.length > 0 ||
    filters.teams.length > 0 ||
    filters.platforms.length > 0
  );
}

/**
 * Create an empty filter state
 * @returns Empty filter state
 */
export function createEmptyFilterState(): FilterState {
  return {
    status: [],
    skills: [],
    teams: [],
    platforms: []
  };
}

/**
 * Toggle a filter value in an array
 * @param array - Current array of values
 * @param value - Value to toggle
 * @returns New array with value toggled
 */
export function toggleFilterValue<T>(array: T[], value: T): T[] {
  if (array.includes(value)) {
    return array.filter(item => item !== value);
  } else {
    return [...array, value];
  }
}
```

### src/utils/searchUtils.ts
```
/**
 * Search utility functions for the Agent Finder component
 */

import { Agent } from '../types/agent';

/**
 * Debounce function to limit how often a function can be called
 * @param func - Function to debounce
 * @param wait - Wait time in milliseconds
 * @returns Debounced function
 */
export function debounce<T extends (...args: any[]) => any>(
  func: T,
  wait: number
): (...args: Parameters<T>) => void {
  let timeout: ReturnType<typeof setTimeout> | null = null;
  
  return function(...args: Parameters<T>): void {
    const later = () => {
      timeout = null;
      func(...args);
    };
    
    if (timeout !== null) {
      clearTimeout(timeout);
    }
    
    timeout = setTimeout(later, wait);
  };
}

/**
 * Search agents by query string
 * @param agents - List of agents to search
 * @param query - Search query
 * @returns Filtered list of agents matching the query
 */
export function searchAgents(agents: Agent[], query: string): Agent[] {
  if (!query.trim()) {
    return agents;
  }
  
  const normalizedQuery = query.toLowerCase().trim();
  
  return agents.filter(agent => {
    // Search in name
    if (agent.name.toLowerCase().includes(normalizedQuery)) {
      return true;
    }
    
    // Search in skills
    if (agent.skills.some(skill => skill.toLowerCase().includes(normalizedQuery))) {
      return true;
    }
    
    // Search in teams
    if (agent.teams.some(team => team.toLowerCase().includes(normalizedQuery))) {
      return true;
    }
    
    // Search in platform
    if (agent.platform.toLowerCase().includes(normalizedQuery)) {
      return true;
    }
    
    return false;
  });
}

/**
 * Highlight matching text in a string
 * @param text - Original text
 * @param query - Search query to highlight
 * @returns Object with parts array containing highlighted segments
 */
export function highlightMatch(text: string, query: string): { parts: { text: string; highlight: boolean }[] } {
  if (!query.trim()) {
    return { parts: [{ text, highlight: false }] };
  }
  
  const normalizedQuery = query.toLowerCase().trim();
  const normalizedText = text.toLowerCase();
  const parts: { text: string; highlight: boolean }[] = [];
  
  let lastIndex = 0;
  let index = normalizedText.indexOf(normalizedQuery);
  
  while (index !== -1) {
    // Add non-matching part
    if (index > lastIndex) {
      parts.push({
        text: text.substring(lastIndex, index),
        highlight: false
      });
    }
    
    // Add matching part
    parts.push({
      text: text.substring(index, index + normalizedQuery.length),
      highlight: true
    });
    
    lastIndex = index + normalizedQuery.length;
    index = normalizedText.indexOf(normalizedQuery, lastIndex);
  }
  
  // Add remaining text
  if (lastIndex < text.length) {
    parts.push({
      text: text.substring(lastIndex),
      highlight: false
    });
  }
  
  return { parts };
}

/**
 * Get search suggestions based on available data
 * @param agents - List of all agents
 * @param query - Current search query
 * @param maxSuggestions - Maximum number of suggestions to return
 * @returns Array of search suggestions
 */
export function getSearchSuggestions(
  agents: Agent[],
  query: string,
  maxSuggestions: number = 5
): string[] {
  if (!query.trim()) {
    return [];
  }
  
  const normalizedQuery = query.toLowerCase().trim();
  const suggestions = new Set<string>();
  
  // Add name suggestions
  agents.forEach(agent => {
    if (agent.name.toLowerCase().includes(normalizedQuery)) {
      suggestions.add(agent.name);
    }
  });
  
  // Add skill suggestions
  const allSkills = new Set<string>();
  agents.forEach(agent => {
    agent.skills.forEach(skill => {
      if (skill.toLowerCase().includes(normalizedQuery)) {
        suggestions.add(skill);
      }
      allSkills.add(skill);
    });
  });
  
  // Add team suggestions
  agents.forEach(agent => {
    agent.teams.forEach(team => {
      if (team.toLowerCase().includes(normalizedQuery)) {
        suggestions.add(team);
      }
    });
  });
  
  // Convert to array and limit
  return Array.from(suggestions).slice(0, maxSuggestions);
}

/**
 * Check if the search query is valid
 * @param query - Search query to validate
 * @returns Boolean indicating if the query is valid
 */
export function isValidSearchQuery(query: string): boolean {
  // Minimum 2 characters for search
  return query.trim().length >= 2;
}

/**
 * Format search results count text
 * @param count - Number of results
 * @returns Formatted text
 */
export function formatSearchResultsCount(count: number): string {
  if (count === 0) {
    return 'No agents found';
  } else if (count === 1) {
    return '1 agent found';
  } else {
    return `${count} agents found`;
  }
}
```

### src/App.tsx
```
import React from 'react';
import AgentFinder from './components/AgentFinder/AgentFinder';

const App: React.FC = () => {
  return (
    <div className="app">
      <AgentFinder />
    </div>
  );
};

export default App;
```

### src/README.md
```
# Agent Finder - Testes Unitários

Este repositório contém os testes unitários para o projeto "Agent Finder", uma aplicação React para gerenciar e encontrar agentes com base em filtros como disponibilidade, habilidades e equipes.

## Configuração do Ambiente de Testes

O projeto utiliza as seguintes ferramentas para testes:

- **Jest**: Framework de testes
- **React Testing Library**: Biblioteca para testar componentes React
- **User Event**: Biblioteca para simular interações do usuário

### Arquivos de Configuração

- `jest.config.js`: Configuração do Jest
- `__tests__/setup.ts`: Configuração global para os testes

## Estrutura dos Testes

Os testes estão organizados seguindo a mesma estrutura do código-fonte:

```
__tests__/
├── components/
│   └── AgentFinder/
│       ├── AgentCard.test.tsx
│       ├── AgentFinder.test.tsx
│       ├── AgentGrid.test.tsx
│       ├── EmptyState.test.tsx
│       ├── ErrorState.test.tsx
│       ├── FilterPanel.test.tsx
│       ├── LoadingState.test.tsx
│       ├── SearchBar.test.tsx
│       ├── SkillTag.test.tsx
│       ├── StatusIndicator.test.tsx
│       └── WorkloadBar.test.tsx
└── utils/
    ├── api.test.ts
    ├── filterUtils.test.ts
    └── searchUtils.test.ts
```

## Executando os Testes

Para executar os testes, use o seguinte comando:

```bash
npm test
```

Para executar os testes com cobertura:

```bash
npm test -- --coverage
```

## Boas Práticas Implementadas

1. **Isolamento de Componentes**: Uso de mocks para isolar componentes em teste
2. **Testes Focados**: Cada teste verifica uma única funcionalidade
3. **Nomenclatura Clara**: Nomes descritivos para os testes
4. **Verificações de Acessibilidade**: Testes para atributos ARIA e roles
5. **Simulação de Interações**: Uso de userEvent para simular interações reais do usuário
6. **Testes de Edge Cases**: Verificação de comportamento em casos extremos

## Cobertura de Testes

Os testes cobrem:

- Renderização de componentes
- Interações do usuário
- Manipulação de estado
- Chamadas de API
- Filtros e pesquisa
- Estados de carregamento, erro e vazio
```

### src/index.tsx
```
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root') as HTMLElement);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### src/react-app-env.d.ts
```
/// <reference types="react-scripts" />
```

### src/setupTests.ts
```
import '@testing-library/jest-dom';
```

### jest.config.js
```
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom', // Alterado para 'jsdom' para suportar testes de componentes React
  transform: {
    '^.+\\.tsx?$': 'ts-jest',
  },
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json', 'node'],
  testMatch: ['**/__tests__/**/*.test.(ts|tsx)'],
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts'], // Adicionado para configurar o ambiente de testes
  moduleNameMapper: {
    '\\.(css|scss)$': 'identity-obj-proxy', // Para lidar com imports de estilos
  },
};
```

### package.json
```
{
  "name": "react-typescript-crud",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "jest",
    "eject": "react-scripts eject",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "dependencies": {
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-scripts": "5.0.1",
    "react-transition-group": "^4.4.5",
    "typescript": "^4.0.0"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "^6.6.3",
    "@testing-library/react": "^16.3.0",
    "@testing-library/user-event": "^14.6.1",
    "@types/jest": "^27.5.2",
    "@types/node": "^18.0.0",
    "@types/react-transition-group": "^4.4.12",
    "jest": "^27.5.1",
    "jest-environment-jsdom": "^27.5.1",
    "ts-jest": "^27.1.4"
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

### tsconfig.json
```
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src", "jest.config.js"]
}
```

# Instructions

No need to analyze anything right now. 
Just wait for questions.
