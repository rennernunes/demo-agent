Vou analisar o código React fornecido e identificar os seletores mais apropriados para os elementos mencionados nos cenários de teste Gherkin.

### locators.robot [coder:save]
```robot
*** Variables ***
# Página principal
${PAGE_HEADING}    xpath=//h1[contains(@class, 'agent-finder__title') and text()='Agent Finder']

# Barra de pesquisa
${SEARCH_BAR}    xpath=//input[@class='search-bar__input' and @placeholder='Search agents']
${SEARCH_CLEAR_BUTTON}    xpath=//button[@class='search-bar__clear' and @aria-label='Clear search']

# Filtros
${FILTER_TOGGLE_BUTTON}    xpath=//button[@class='agent-finder__filter-toggle']
${FILTER_PANEL}    xpath=//div[@class='filter-panel']
${FILTER_RESET_BUTTON}    xpath=//button[@class='filter-panel__reset-button' and text()='Reset filters']

# Seções de filtro
${AVAILABILITY_FILTER_SECTION}    xpath=//button[@class='filter-panel__section-header']/h3[text()='Availability']/parent::button
${SKILLS_FILTER_SECTION}    xpath=//button[@class='filter-panel__section-header']/h3[text()='Skills']/parent::button
${TEAMS_FILTER_SECTION}    xpath=//button[@class='filter-panel__section-header']/h3[text()='Teams']/parent::button

# Opções de filtro (dinâmicas)
${STATUS_FILTER_OPTION}    xpath=//div[contains(@class, 'filter-panel__section-content')]//input[@type='checkbox']/following-sibling::span[text()='${STATUS}']
${SKILL_FILTER_OPTION}    xpath=//div[contains(@class, 'filter-panel__section-content')]//input[@type='checkbox']/following-sibling::span[text()='${SKILL}']
${TEAM_FILTER_OPTION}    xpath=//div[contains(@class, 'filter-panel__section-content')]//input[@type='checkbox']/following-sibling::span[text()='${TEAM}']

# Resultados
${RESULTS_COUNT}    xpath=//div[@class='agent-finder__results-count']
${REFRESH_BUTTON}    xpath=//button[@class='agent-finder__refresh-button' and text()='Refresh']
${LAST_UPDATED}    xpath=//span[@class='agent-finder__last-updated']

# Cards de agentes
${AGENT_GRID}    xpath=//div[@class='agent-grid']
${AGENT_CARD}    xpath=//div[@class='agent-card']
${AGENT_CARD_BY_NAME}    xpath=//div[@class='agent-card']//h3[@class='agent-card__name' and text()='${AGENT_NAME}']
${AGENT_SKILL_TAG}    xpath=//span[@class='skill-tag']/span[@class='skill-tag__text' and text()='${SKILL}']
${AGENT_STATUS_INDICATOR}    xpath=//div[@class='status-indicator']/span[@class='status-indicator__label' and text()='${STATUS}']
${AGENT_TEAM}    xpath=//div[@class='agent-card__teams-list' and contains(text(), '${TEAM}')]

# Estados da interface
${LOADING_STATE}    xpath=//div[@class='loading-state']
${ERROR_STATE}    xpath=//div[@class='error-state']
${EMPTY_STATE}    xpath=//div[@class='empty-state']
${ERROR_RETRY_BUTTON}    xpath=//button[@class='error-state__retry-button' and text()='Retry']
${EMPTY_STATE_CLEAR_FILTERS}    xpath=//button[@class='empty-state__action-button' and text()='Clear all filters']

# Overlay de carregamento
${LOADING_OVERLAY}    xpath=//div[@class='agent-grid__loading-overlay']
```
[coder:end]