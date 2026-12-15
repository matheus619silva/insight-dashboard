<img width="1153" height="888" alt="06-suppliers" src="https://github.com/user-attachments/assets/11e21bdb-c732-494f-b366-addc256803ae" />
<img width="1147" height="885" alt="05-whatsapp" src="https://github.com/user-attachments/assets/b7f6b742-9bb6-4ad4-a39b-137e195a708b" />
<img width="1146" height="887" alt="04-catalog" src="https://github.com/user-attachments/assets/60bebd8e-59a3-4cc1-a992-ecb3f9a4eb75" />
<img width="1151" height="838" alt="03-processes" src="https://github.com/user-attachments/assets/9162f398-695b-4d22-908f-a7a10cfce704" />
<img width="1153" height="776" alt="02-overview" src="https://github.com/user-attachments/assets/e0c91156-579b-42cd-8396-a1c84c96c54f" />
<img width="1152" height="884" alt="01-home" src="https://github.com/user-attachments/assets/6d5d29ac-b956-452f-a006-9cf4a3da652e" />
# Insight Dashboard 2.0

**Data Analytics · Business Intelligence · Front-end · UI/UX**


[![Demo](https://img.shields.io/badge/Demo-GitHub%20Pages-087E83)](https://matheus619silva.github.io/insight-dashboard/) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Dados](https://img.shields.io/badge/Dados-Fictícios-087E83)

Painel gerencial interativo para exploração de indicadores operacionais, desenvolvido como projeto de portfólio com apoio de inteligência artificial. A proposta é transformar informações dispersas em uma experiência de consulta centralizada, visual e intuitiva.

- **[Demonstração online](https://matheus619silva.github.io/insight-dashboard/)**
- **[Código-fonte](https://github.com/matheus619silva/insight-dashboard)**

> Projeto demonstrativo. Os dados e as unidades apresentados são fictícios e não representam resultados de organizações reais.

## Objetivos

- Centralizar indicadores de diferentes áreas em uma interface única.
- Demonstrar visualização de dados, desenvolvimento web e organização de informações.
- Facilitar a exploração de resultados por meio de gráficos, tabelas e filtros.
- Aplicar conceitos de design responsivo e experiência do usuário.

## Funcionalidades

- Navegação por nove capítulos numerados, com indicador de progresso da rolagem.
- Cartões de indicadores, gráficos de barras e tabelas de resultados.
- Ranking de catálogo com pesquisa, filtro de unidades ativas e classificação por materiais, serviços ou total.
- Visualização mensal e acumulada nas seções WhatsApp, Fornecedores e Sprints.
- Alternância entre temas claro e escuro.
- Modo apresentação em tela cheia, quando suportado pelo navegador.
- Impressão e opção de salvar em PDF pelo navegador.
- Transições visuais e respeito à preferência de movimento reduzido.
- Execução local sem instalação de dependências.

## Áreas do painel

| Capítulo | Área | Conteúdo |
| --- | --- | --- |
| 01 | Visão geral | Indicadores consolidados e canais de atendimento |
| 02 | Processos | Tramitação, documentos e comparativo entre equipes |
| 03 | Catálogo | Materiais, serviços, situações e ranking filtrável |
| 04 | WhatsApp | Atendimentos, mensagens, assuntos e evolução mensal |
| 05 | E-mail e Help desk | Volumes e assuntos dos chamados |
| 06 | Fornecedores | Cadastros, perfil e evolução mensal |
| 07 | Sprints | Entregas, confirmações e cronograma |
| 08 | Publicações | Registros, modalidades, situações e ranking |
| 09 | Planejamento | Planos em execução e ranking por unidade |

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura semântica da interface |
| CSS3 | Layout, temas, responsividade e animações |
| JavaScript (Vanilla) | Renderização, filtros, gráficos e interações |
| Git e GitHub | Versionamento e disponibilização do código |
| GitHub Pages | Hospedagem estática |

## Arquitetura e organização

A versão 2.0 utiliza uma arquitetura estática, sem servidor de aplicação, banco de dados ou API externa. HTML, CSS, JavaScript e dados demonstrativos estão reunidos em `index.html`.

```text
insight-dashboard/
├── index.html    # Interface, estilos, lógica e dados
└── README.md     # Documentação do projeto
```

Fluxo de funcionamento:

```mermaid
flowchart LR
    A[Dados fictícios em JavaScript] --> B[Renderização de componentes]
    B --> C[Indicadores, gráficos e tabelas]
    D[Interação do usuário] --> E[Filtros e navegação]
    E --> C
```

As funções `cards`, `bars` e `table` constroem os componentes de visualização. `ranking()` aplica os filtros do catálogo; `drawMonth()` alterna entre séries mensais e acumuladas; `show()` controla a navegação. `theme()` alterna o tema e `present()` aciona o modo de apresentação.

## Como executar localmente

```bash
git clone https://github.com/matheus619silva/insight-dashboard.git
cd insight-dashboard
```

Abra `index.html` em um navegador moderno. Não é necessário instalar Node.js, executar um build ou configurar um banco de dados. Também é possível baixar o repositório em ZIP, extrair os arquivos e abrir o HTML.

## Como utilizar

1. Clique em **Explorar resultados** para acessar os indicadores.
2. Navegue pelos capítulos usando o menu ou os botões de navegação.
3. Na seção Catálogo, utilize a pesquisa e os filtros para explorar o ranking.
4. Nas séries temporais disponíveis, alterne entre Mensal e Acumulado.
5. Use os controles superiores para alternar o tema, apresentar em tela cheia ou imprimir/salvar em PDF.

## Dados e privacidade

O cenário simula o período de janeiro a novembro de 2026. Os dados são incorporados ao JavaScript para fins educacionais e demonstrativos. Não há autenticação, integração com sistemas operacionais reais nem persistência em banco de dados. Os indicadores representam métricas de naturezas diferentes e não devem ser somados indiscriminadamente.

## Publicação

O projeto é hospedado pelo GitHub Pages, com publicação a partir da branch `main`, na pasta `/ (root)`. Para publicar uma cópia, configure essa origem em **Settings → Pages**.

## Evoluções planejadas

- Separar estilos, lógica e dados em arquivos independentes.
- Implementar validações automáticas de consistência dos indicadores.
- Adicionar testes automatizados de interface e acessibilidade.
- Permitir importação de bases demonstrativas em CSV ou JSON.
- Criar comparação entre períodos e edições anuais.

## Limitações da versão atual

Os dados são estáticos e não são atualizados em tempo real. O projeto não é uma plataforma de BI conectada a fontes externas. A disponibilidade de tela cheia e impressão depende do navegador. A validação automatizada dos dados e os testes completos em múltiplos navegadores ainda são melhorias planejadas.

## Autor

**Matheus Silva** — projeto de portfólio desenvolvido com apoio de inteligência artificial.

- [GitHub](https://github.com/matheus619silva)
- [LinkedIn](https://www.linkedin.com/in/matheus-silva-sec/)

## Licença

A licença de reutilização ainda não foi definida. A disponibilidade pública do repositório não implica autorização irrestrita de reutilização do código.
## Capturas de tela

### Tela inicial

![Tela inicial](01-home.png)

### Visão geral
![Visão geral](02-overview.png)

### Gestão de processos
![Processos](03-processes.png)

### Catálogo e rankings
![Catálogo](04-catalog.png)

### Indicadores de atendimento
![WhatsApp](05-whatsapp.png)

### Gestão de fornecedores
![Fornecedores](06-suppliers.png)

## Insight 3.0 — branch de desenvolvimento

- Exportação CSV das séries mensais, processada no navegador.
- Refinamentos visuais e rótulos acessíveis nos filtros.
- Validação de consistência: compara totais declarados com séries e agregações; divergências são sinalizadas, não corrigidas automaticamente.
- Política de segurança em `SECURITY.md`.

A demonstração pública continua na versão da branch main. Testes de navegador e revisão dos indicadores ainda são necessários.
