# Catálogo de Mídia: Planejamento

Segue as definições planejadas de como a aplicação será desenvolvida.

## Escopo

### Tipo do catálogo

- A aplicação terá a categorização de filmes, séries e livros.
- A aplicação não considerará a categorização de episódios de séries: embora seja comum em catálogos da internet, exigirá uma apliação das estruturas nos bancos de dados, bem como exibição nas páginas web de uma forma mais cuidadosa.

### Entidade principal

A entidade principal será nomeada como `item_midia`, seus atributos serão:

- id: chave primária sendo uma string aleatória (considerando a possibilidade de ser um uuid).
- título: nome do item de mídia do banco.
- slug: identificador baseado na limpeza do título, com objetivo de remover caracteres especiais para facilitar no compartilhamento das informações do item de mídia, a estratégia para a construção do slug será descrita futuramente e deve considerar que o slug não deve se repetir no banco de dados.
- sinopse: uma breve descrição sobre do que se trata o item do livro.
- autor: o nome do autor do item de mídia.
- genero: a classificação de categoria do item de mídia.
- ano_lancamento: o ano que o item de mídia foi lançado ao público.
- tipo_midia: se o item de mídia é um livro, série ou filme.
- url_imagem: imagem representativa do item de mídia

### Funcionalidades

A aplicação deve ser capaz de:

- Criar novos itens de mídia
- Listar e filtrar itens de mídia cadastrados
- Exibir detalhes dos itens de mídia
- Editar itens de mídia
- Excluir itens de mídia

## Levantamento de requisitos

### Requisitos funcionais

- Exibir de forma paginada os items contidos no banco de dados, cada página terá por padrão 20 itens.
- Filtrar através das propriedades:
  - título: similaridade de texto limpo
  - sinopse: similaridade de texto limpo
  - tipo da mídia: igualdade, busca através de um seletor múltiplo em tela
  - genero: igualdade, busca através de um seletor múltiplo em tela
  - ao de lançamento: igualdade ou intervalo entre datas considerando os limites, representação matemática: [ano_início, ano_fim]
- Exibição detalhada de algum item de mídia
- Criação de itens de mídia:
  - Imagem deve ser enviada sendo o link para uma imagem disponível na internet
- Edição de algum item de mídia
- Exclusão de algum item de mídia

### Requisitos não funcionais

- Interface simples e intuitiva
- Persistência em banco de dados
- Boa usabilidade
- Desempenho adequado

## Cronograma de Desenvolvimento

### Sprint 1: Planejamento

- Planejamento do projeto.
- Diagrama de Casos de Uso
- Diagrama de Classes
- Modelo banco de dados

### Sprint 2: Configuração do projeto

- Configurar o projeto Java
- Configurar JSP
- Configurar Servlets
- Configurar JDBC
- Configurar o banco de dados

### Sprint 3: Implementação

- Implementação de cadastro de item de mídia
- Implementação de listagem de item de mídia

### Sprint 4: Implementação

- Implementação de busca de item de mídia
- Implementação de visualização de item de mídia detalhada

### Sprint 5: Implementação

- Implementação de edição de item de mídia detalhada
- Implementação de exclusão de item de mídia

### Sprint 6: Testes

- Implementação de testes automatizados
  - Testes unitários com JUnit
  - Testes de integração com docker/cypress
- Verificar persistência dos dados

### Sprint 7: Documentação

- Elaborar o relatório técnico
- Construir o manual de instalação
- Construir o manual de configuração
- Documentar o processo de implantação da aplicação
- Construir o manual de utilização
- Capturar as telas da aplicação
- Revisar a documentação e preparar a entrega final
