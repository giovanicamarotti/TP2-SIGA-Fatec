# Técnicas de Programação II — SIGA

Este repositório reúne as atividades desenvolvidas na disciplina **Técnicas de Programação II (TP2)**, do curso de **Desenvolvimento de Software Multiplataforma** da **Fatec de Porto Ferreira**. Ao longo do semestre, o sistema acadêmico simplificado SIGA foi usado para praticar orientação a objetos, princípios SOLID, modelagem UML e padrões de projeto.

As atividades eram propostas semanalmente. Abaixo estão as entregas realizadas, com uma descrição do problema trabalhado e das decisões aplicadas em cada solução.

## Aula 1 — Encapsulamento e herança

O projeto inicial apresentava atributos públicos em `Aluno`, aceitava estado inválido e repetia em `Professor` dados que deveriam ser compartilhados. A atividade propôs encapsular os atributos, validar a média no intervalo de 0 a 10, introduzir `Pessoa` como superclasse de `Aluno` e `Professor`, modelar `Turma` contendo alunos e representar o domínio em UML.

[Consultar o repositório AULA_19_08](https://github.com/giovanicamarotti/AULA_19_08)

## Aula 3 — Refatoração com princípios SOLID

A classe `RelatorioAluno` acumulava formatação, gravação e envio por e-mail, reunindo responsabilidades com motivos diferentes para mudar (SRP). Em `Matricula`, condicionais escolhiam o desconto e a própria classe instanciava `GravadorMySQL`, dificultando adicionar regras ou trocar a persistência (OCP e DIP).

A solução separa a formatação, o armazenamento e o envio de e-mail em componentes próprios. Para os descontos, define o contrato `Desconto` e implementações por modalidade, permitindo calcular a mensalidade por polimorfismo. Para persistência, introduz uma abstração recebida por `Matricula`, deixando a implementação MySQL substituível. O README do projeto também registra os code smells identificados no código original.

[Consultar o repositório SIGA-refatoracao-SOLID](https://github.com/giovanicamarotti/SIGA-refatoracao-SOLID)

## Aula 4 — Modelagem UML

O diagrama representa entidades do domínio, atributos e visibilidade, a generalização de `Pessoa` para `Aluno` e `Professor`, relações e multiplicidades entre turma, aluno e matrícula, além da interface `Desconto` e suas implementações. A atividade também prevê um diagrama de sequência para mostrar as chamadas envolvidas no cálculo da mensalidade.

[Consultar o repositório Diagrama_UML](https://github.com/giovanicamarotti/Diagrama_UML)

## Aula 5 — Simple Factory e Factory Method

O ponto de partida cria painéis de aluno, professor e coordenador com condicionais e `new` dentro de `GerenciadorLogin`. Isso acopla o gerenciador às classes concretas e exige alterar o método quando surge outro perfil.

A atividade trabalha duas etapas: centralizar a criação com uma Simple Factory e, em seguida, usar um criador abstrato com criadores específicos por perfil, aplicando Factory Method. O exercício propõe adicionar um painel para secretaria criando novas classes e concluir com um diagrama de classes.

[Consultar o repositório AULA_5](https://github.com/giovanicamarotti/AULA_5)

## Aula 6 — Abstract Factory, Builder e Singleton

A atividade parte de três problemas em `AcessoDados`: conexão e comando podiam ser criados separadamente e pertencer a fornecedores diferentes; a consulta era montada com muitos parâmetros opcionais; e não havia um ponto único de acesso ao subsistema.

A solução proposta usa Abstract Factory para produzir famílias compatíveis de objetos MySQL ou PostgreSQL, Builder para montar consultas com etapas nomeadas e encadeáveis, e Singleton para controlar a instância de `AcessoDados`. O diagrama solicitado evidencia as fábricas, os produtos, o builder e o acesso ao banco.

[Consultar o repositório Aula06](https://github.com/giovanicamarotti/Aula06)

## Outras atividades do semestre

Além das entregas acima, o conteúdo da disciplina incluiu atividades sobre persistência com DAO e CRUD (Aulas 7 e 8), integração com sistemas legados por Adapter e simplificação do fluxo de matrícula com Facade (Aula 10), composição de relatórios com Decorator e estrutura curricular com Composite (Aula 11), políticas de desconto com Strategy e comunicação de eventos com Observer (Aula 12), e emissão de documentos com Template Method e ciclo de vida de matrícula com State (Aula 13).

## Aprendizados

As atividades mostram a evolução do SIGA desde a organização das entidades até a separação de responsabilidades e a aplicação de padrões de projeto. Os exercícios exploram como reduzir acoplamento, encapsular decisões que variam e tornar o sistema mais fácil de estender e testar.
