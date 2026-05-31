# Prompt Manager

Aplicação desenvolvida para gerenciar prompts de IA, permitindo **criar, editar, listar e deletar prompts** de forma eficiente.

O projeto foi construído com foco em **boas práticas de engenharia de software**, **qualidade de código** e uma **experiência de usuário fluida**, indo além da implementação funcional para explorar conceitos importantes de arquitetura, testes e organização de software.

## Sobre o projeto

Este projeto foi desenvolvido como parte da jornada [Testes e Arquitetura no Frontend](https://app.rocketseat.com.br/jornada/testes-e-arquitetura-no-frontend/visao-geral), aplicando na prática princípios e padrões que contribuem para a construção de aplicações escaláveis, testáveis e de fácil manutenção.

## Funcionalidades

- Criar prompts de IA
- Editar prompts existentes
- Listar prompts cadastrados
- Remover prompts
- Organizar a aplicação com foco em escalabilidade e testabilidade

## Conceitos aplicados

### Arquitetura de Software

A aplicação adota uma abordagem inspirada em **Clean Architecture**, organizando o código em camadas para promover separação de responsabilidades, baixo acoplamento e maior facilidade de manutenção.

Estrutura conceitual:

- **Core**: componentes e fundamentos compartilhados
- **Domain**: regras de negócio e entidades
- **Application**: casos de uso da aplicação
- **Infra**: implementação de serviços externos e persistência

### Design Patterns

Foi utilizado o padrão **Repository** para abstrair a persistência de dados, facilitando a inversão de dependências e tornando a aplicação mais flexível para testes e evolução.

### SOLID

O projeto aplica princípios **SOLID** para garantir componentes mais:

- coesos
- desacoplados
- reutilizáveis
- fáceis de manter
- fáceis de testar

### Testes Automatizados

A estratégia de testes segue a **Pirâmide de Testes**, garantindo cobertura em diferentes níveis da aplicação:

- **Testes unitários**: validam regras de negócio e comportamentos isolados
- **Testes de integração**: verificam a comunicação entre camadas e módulos
- **Testes E2E**: garantem os fluxos principais pela perspectiva do usuário

### Test Doubles

Durante os testes, são utilizados diferentes tipos de dublês de teste para isolar comportamentos e cenários específicos:

- **Mocks**
- **Stubs**
- **Fakes**

## Objetivos do projeto

Mais do que entregar funcionalidades, este projeto tem como objetivo praticar:

- organização de código
- separação de responsabilidades
- arquitetura orientada à manutenção
- confiabilidade por meio de testes
- evolução sustentável da aplicação
