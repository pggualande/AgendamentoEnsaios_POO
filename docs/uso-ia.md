# Declaracao e rastreabilidade do uso de IA

## Alternativa B - Utilizacao

Para cada interacao relevante e permitida, copie e preencha a ficha abaixo. Reproduza literalmente o prompt; sintetize a resposta e documente sua verificacao. A declaracao nao autoriza solicitar a IA a solucao especifica da avaliacao.

### Interacao 01

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Esclarecer conceito generico de POO e UML sobre visibilidade de atributos (publico vs. privado) e encapsulamento. |
| Prompt enviado (literal) | "GG, tudo bem? Estou realizando uma atividade de POO, e estou consertando um diagrama seguindo as regras SOLID, em um diagrama de classes UML, todos os atributos podem ser publicos ou o recomendado e utilizar atributos privados? Como decidir?" |
| Contribuiçao recebida | Explicacao teorica de que atributos devem ser privados (-) por padrao para garantir o encapsulamento e proteger a integridade dos dados, restringindo o acesso publico (+) a constantes ou DTOs, e utilizando metodos de acesso/comportamento para expor informacoes necessarias. |
| Utilizacao no trabalho | Adaptado |
| Verificacao tecnica realizada | Consulta a literatura de Programacao Orientada a Objetos e boas praticas de encapsulamento / design de classes. |
| Arquivos, classes, testes ou elementos UML afetados | Visibilidade dos atributos nas classes do diagrama UML. |

### Interacao 02

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Consultar a notacao padrao da UML para representar atributos imutaveis apos a instanciacao do objeto. |
| Prompt enviado (literal) | "Entendi GG, agora, como eu represento atributos que nao podem ser modificados depois que um objeto e criado?" |
| Contribuicao recebida | Indicacao do modificador de propriedade {readOnly} na sintaxe de atributos da UML 2.5 (ex.: -atributo: tipo {readOnly}) e sua equivalencia com o modificador readonly em TypeScript. |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Verificacao na documentacao oficial da especificacao OMG UML 2.5.1 (secao de propriedades/atributos). |
| Arquivos, classes, testes ou elementos UML afetados | Atributos imutaveis das classes no diagrama UML. |

### Interacao 03

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Compreender criterios teoricos de POO e SOLID para decidir quando extrair atributos em novas classes e quando eliminar classes redundantes ou desnecessarias. |
| Prompt enviado (literal) | "Tenho mais duvidas GG, como eu identifico quando uma informacao deve virar uma classe propria, em vez de ser apenas um atributo? e tambem como eu sei que algumas classes sao desnecessarias?" |
| Contribuicao recebida | Explicacao dos criterios baseados em coesao e code smells (como Primitive Obsession, Data Clumps e Lazy Class), destacando que atributos viram classes quando possuem validacoes, comportamentos proprios ou agrupamento logico, enquanto classes sem comportamento ou especializacao real sao desnecessarias. |
| Utilizacao no trabalho | Adaptado |
| Verificacao tecnica realizada | Revisao de conceitos de refatoracao e principios SOLID (SRP e LSP). |
| Arquivos, classes, testes ou elementos UML afetados | Estrutura geral de classes, atributos e relacionamentos do diagrama UML. |

### Interacao 04

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Compreender o motivo conceitual de interfaces na UML e em POO nao possuirem compartimento de atributos. |
| Prompt enviado (literal) | "GG, fique perdida agora, a classe interface ela nao tem a parte de atributos ne? Me explique porq" |
| Contribuicao recebida | Esclarecimento de que interfaces definem contratos estritamente comportamentais (assinaturas de metodos), deixando a definicao e o encapsulamento de estado (atributos) a cargo exclusivo das classes concretas que as implementam, garantindo baixo acoplamento. |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Consulta a especificacao UML 2.5 (definicao de Interfaces) e principios SOLID (ISP e DIP). |
| Arquivos, classes, testes ou elementos UML afetados | Elementos marcados com estereotipo <<interface>> no diagrama UML. |

### Interacao 05

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Revisar a semantica e os criterios de escolha entre os diferentes tipos de relacionamentos e setas em diagramas de classes UML 2.5. |
| Prompt enviado (literal) | "Quando usar cada tipo de seta no diagrama" |
| Contribuicao recebida | Tabela comparativa e criterios praticos distinguindo Associacao, Agregacao, Composicao, Dependencia, Heranca (Generalizacao) e Realizacao (Implementacao), com foco na diferenca entre linhas continuas/tracejadas e tipos de pontas. |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Consulta a especificacao OMG UML 2.5.1 (secao de Classifiers, Associations e Dependencies). |
| Arquivos, classes, testes ou elementos UML afetados | Conectores e relacionamentos entre classes e interfaces no diagrama UML. |

### Interacao 06

| Campo | Registro |
|---|---|
| Data | 23/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Validar se o acumulo de metodos na classe gerenciadora (orquestradora) e na entidade central viola o Principio da Responsabilidade Unica (SRP). |
| Prompt enviado (literal) | "GG, me salva, e normal a classe principal de gerenciamento e a classe da entidade central terem bem mais metodos que as outras, ou isso fere o principio de responsabilidade unica (SRP)? Os meus ficaram gigantes, acho que coloquei muita coisa" |
| Contribuicao recebida | Esclarecimento de que a quantidade de metodos por si so nao viola o SRP, desde que haja alta coesao: a classe gerenciadora deve apenas coordenar fluxos e delegar tarefas, enquanto a entidade central concentra os comportamentos e invariantes do seu proprio ciclo de vida. |
| Utilizacao no trabalho | Adaptado |
| Verificacao tecnica realizada | Revisao da definicao do Principio da Responsabilidade Unica (SRP) e analise de coesao entre os metodos e atributos das classes do modelo. |
| Arquivos, classes, testes ou elementos UML afetados | Estrutura de operacoes e responsabilidades da classe orquestradora e da entidade central no diagrama UML. |

### Interacao 07

| Campo | Registro |
|---|---|
| Data | 24/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Decidir a organizacao estrutural dos arquivos de teste no fluxo de TDD ao modularizar um codigo legado segundo os principios SOLID. |
| Prompt enviado (literal) | "Eu estou fazendo uma atividade de POO e decidi quebrar o codigo que recebi, que era um so com todas as classes e funcoes e varios arquivos individuais, para poder esta usando a um dos conceitos do solid, porem foi pedido para que usasse TDD, eu crio um arquivo de teste so, tipo um geral.test.ts ou crio para cada um dos modulos do sistema, tipo intervalo.test.ts?" |
| Contribuicao recebida | Orientacao para criar arquivos de teste individuais espelhando cada modulo do dominio (ex.: intervalo.test.ts, equipamento.test.ts), mantendo testes de unidade isolados e rapidos, alem de um arquivo separado para testar a integracao da classe orquestradora. |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Execucao da suite de testes modulada via Vitest e verificacao da organizacao de diretorios src/ e tests/. |
| Arquivos, classes, testes ou elementos UML afetados | Estrutura de diretorios e nomenclatura dos arquivos de teste em tests/. |

### Interacao 08

| Campo | Registro |
|---|---|
| Data | 25/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Validar se as falhas iniciais apontadas pelo executor de testes correspondem ao comportamento esperado na fase Red do ciclo TDD. |
| Prompt enviado (literal) | "esse erro esta dentro do normal para um teste no estilo TDD? [saida completa do terminal com 35 falhas no vitest run: TypeError e AssertionError em estado.test.ts, intervalo.test.ts e modalidade.test.ts]" |
| Contribuicao recebida | Confirmacao de que erros como TypeError: isEstado is not a function, janela.inicio is not a function e AssertionError sao esperados na fase Red do TDD quando os testes das novas regras e assinaturas sao escritos antes da implementacao completa das classes. |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Implementacao gradual das classes e metodos em src/ ate que todos os testes da suite passassem (fase Green). |
| Arquivos, classes, testes ou elementos UML afetados | Implementacao dos metodos e validacoes de Intervalo, Estado e Modalidade em src/ e tests/. |

### Interacao 09

| Campo | Registro |
|---|---|
| Data | 25/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Verificar boas praticas de padronizacao de mensagens de commit no Git durante um projeto guiado por TDD e SOLID. |
| Prompt enviado (literal) | "Para usar o git com solid e TDD eu posso usar o meu padrao de feat, fix, chore, add, e tals? pq eu ja comecei assim, so fui pensar dps, se nao puder, qual a boa pratica para mudar?" |
| Contribuicao recebida | Confirmacao de que o padrao Conventional Commits (feat, fix, test, refactor, chore) e adequado para projetos com TDD e SOLID, recomendando apenas usar test: para a criacao de testes na fase Red, feat: ou refactor: para a implementacao e evitar alterar commits ja publicados. |
| Utilizacao no trabalho | Adaptado |
| Verificacao tecnica realizada | Consulta a especificacao Conventional Commits e inspecao do historico via git log. |
| Arquivos, classes, testes ou elementos UML afetados | Historico de versionamento e mensagens de commit do repositorio Git. |

### Interacao 10

| Campo | Registro |
|---|---|
| Data | 25/11/2026 |
| Ferramenta e versao, se conhecida | Gemini (Google) |
| Finalidade | Diagnosticar uma falha de igualdade em teste unitario causada pelo acesso a um metodo sem invocacao ([Function inicio]). |
| Prompt enviado (literal) | "Boa noite GG, estou com um problema. teoricamente ja fiz as correcoes necessarias, porem um teste meu ainda nao esta passando, me ajuda a achar o erro? nao posso te passar o codigo inteiro, mas vou te enviar o erro e se precisar me pede alguma linha especifica: [log de falha AssertionError: expected [Function inicio] to be 120 em tests/Agenda.test.ts:35]" |
| Contribuicao recebida | Identificacao de que inicio e fim foram definidos como metodos na classe Intervalo, mas acessados como propriedades no teste (a.intervalo.inicio), explicando a correcao com a chamada explicita dos parenteses (inicio() e fim()). |
| Utilizacao no trabalho | Aproveitado |
| Verificacao tecnica realizada | Atualizacao da chamada nos testes (consultarJanela('A-3').inicio()) e reexecucao do Vitest confirmando a passagem do caso de teste. |
| Arquivos, classes, testes ou elementos UML afetados | Chamadas de consulta de janela nos arquivos de teste (tests/). |