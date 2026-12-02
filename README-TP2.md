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

## Atividade 3 — Diagrama UML

Por uma confusão minha, o diagrama UML acabou retratando a atividade 3. O material modela as entidades e relações do domínio, com atributos, visibilidade, herança, multiplicidades e interfaces, além de um diagrama de sequência para o cálculo da mensalidade.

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

As atividades abaixo também fizeram parte do conteúdo da disciplina, mas não foram entregues por compromissos de trabalho e de vida pessoal.

### Aula 7 — Persistência com DAO

A proposta era retirar os comandos SQL de `ServicoMatricula` e separar a regra de negócio do acesso à persistência. Para isso, seria criada a interface `AlunoDAO` com operações de cadastro, busca, listagem, atualização e remoção, além de uma implementação em memória baseada em `Map`. O serviço receberia o DAO pelo construtor, e o `Main` demonstraria a troca de implementação e o teste da regra de negócio sem depender de banco.

### Aula 8 — CRUD e validações

A atividade consolidava o cadastro, a consulta, a listagem, a alteração e a exclusão de alunos por meio do DAO e do serviço. Também previa tratar matrículas duplicadas e registros ausentes, validar nome, matrícula e média entre 0 e 10, proteger a coleção retornada pela listagem e apresentar mensagens adequadas na aplicação.

### Aula 10 — Adapter e Facade

O exercício tratava de dois acoplamentos: a conversão duplicada de dados de um serviço legado e a coordenação de muitas etapas de matrícula pela tela. O Adapter seria responsável por converter os dados externos em uma fonte comum de alunos; a Facade reuniria validação, busca, desconto, gravação, reserva de vaga e notificação em uma operação de matrícula mais simples para a interface.

### Aula 11 — Decorator e Composite

Decorator seria usado para combinar características opcionais de relatórios — como cabeçalho, numeração e marca-d’água — sem criar uma subclasse para cada combinação. Composite organizaria disciplinas e módulos em uma estrutura curricular hierárquica, permitindo apresentar disciplinas isoladas ou grades compostas por semestres e módulos através de um contrato comum.

### Aula 12 — Strategy e Observer

A atividade propunha centralizar as regras de desconto em políticas intercambiáveis para que matrícula e boleto calculassem o mesmo valor. Com Observer, a confirmação de matrícula notificaria ouvintes independentes, como coordenação, auditoria e estatísticas; a falha de uma notificação não deveria impedir as demais.

### Aula 13 — Template Method e State

Template Method definiria uma sequência comum para emitir documentos acadêmicos — validar, montar cabeçalho, corpo e rodapé, e registrar a emissão — deixando cada documento fornecer suas particularidades. State representaria as etapas do ciclo de vida da matrícula e suas transições, substituindo condicionais concentradas por comportamentos associados a cada estado.

## Aprendizados

As atividades mostram a evolução do SIGA desde a organização das entidades até a separação de responsabilidades e a aplicação de padrões de projeto. Os exercícios exploram como reduzir acoplamento, encapsular decisões que variam e tornar o sistema mais fácil de estender e testar.
