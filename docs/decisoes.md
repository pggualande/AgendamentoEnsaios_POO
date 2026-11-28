#Diagnostico do Sistema Legado e Decisoes de Reprojeto

##1. Principais Problemas Encontrados e Violacoes SOLID

* **Falta de encapsulamento e responsabilidade unica (SRP):** No arquivo `src/legado.ts`, a classe `AgendaLaboratorio` mistura o controle dos agendamentos com a geracao de relatorios em texto (`gerarResumoCSV()`). Alem disso, todas as classes de dominio(`Equipamento`, `Tecnico`, `Intervalo`, `Agendamento` e `AgendaLaboratorio`) deixam seus atributos e listas como `public`. Isso permite que qualquer codio externo altere diretamente o estado de um ensaio (como marcar `CONCLUIDO` sem iniciar) ou modifique listas de rescursos sem validacao e sem registro no historico.


* **Regras de duracao fixas(Aberto/Fechado- OCP):** Dentro de `AgendaLaboratorio.confirmar()`, os limites de tempo minimo e maximo estao escritos com condicionais literais (`if(a.modalidade==='ELETRICO'...)` e `if(a.modalidade==='MECANICO'...)`). Para incluir uma nova modalidade no futuro, seria obrigatorio alterar o codigo interno da agenda. Alem disso, a duracao so era validade na confirmacao, permitindo registrar pedidos invalidos na solicitacao.


* **Quebra de contrato por herancao(Substituicao de Liskov - LSP):** A subclasse `AgendamentoCampo extends Agendamento` sobrescreve o metodo `remarcar(novo)` ignorando o horario final informado e forcando a duracao para 30 minutos(`novo.inicio + 30`). Essa alteracao quebra o comportamento esperado da classe base e viola a regra de preservar a janela exata na remarcacao.


* **Contrato inchado nos servicos externos (Segragacao de Interfaces - ISP):** A interface `ServicosLaboratorio` reune tres operacoes distintas (`verificarCalibracao`, `verificarAcesso` e `exportarRelatorio`). Por causa disso, a classe `ServicoCalibracaoPortatil` e obrigada a implementar metodos que nao utiliza, lancando excecoes em tempo de execucao (`throw new Error('Operacao indisponivel')`).


* **Acoplamento com implementacao concreta(Inversao de Dependencia- DIP):** A classe `AgendaLaboratorio` instancia diretamente o servico dentro de si(`private servico = new ServicoLocal()`). Isso prende a agenda a uma unica implementacao e impede testar o comportamento com servicos simulados sem modificar a classe.


* **Falhas de conflito, concorrencia e ciclo de vida:** No codigo legado, `confirmar()` verifica conflitos apenas entre agendamentos no estado `CONFIRMADO` (ignorando `EM_EXECUCAO` e `CONCLUIDO`) e verifica apenas o `equipamento`, esquecendo de checar se o mesmo `tecnico`ja esta ocupado no horario. A verificacao tambem ocorre apenas antes das concultas assincronas (`await`), permitindo que duas confirmacoes simultaneas reservem o mesmo recurso. Por fim, `Intervalo` nao valida numeros inteiros nem os limites da semana `[0, 10080]`, `remarcar()`nao verifica conflitos, `iniciar()` ignora `minutoAtual` e as etapas de inicio e conclusao nao gravam historio.


## 2. Decisoes de Reprojeto e Solucoes Aplicadas

* **Encapsulamento e Protecao de Invariantes:** Todos os atributos passaram a ser `private` e validados nos construtores com `RangeError` (impedindo codigos ou nomes vazios, intervalos fracionarios ou fora de `[0, 10080]` e incompatibilidade entre recurso e modalidade). Metodos de consulta retornam copias defensivas (`new Set(...)` e `[...this._historico]`), e `gerarResumoCSV()` foi removido do dominio.


* **Polimorfismo nas Politicas de Duracao:** Criada a interface `PoliticaDuracao` com as classes `PoliticaEletrica` (30 a 120 minutos) e `PoliticaMecanica` (45 a 180 minutos). A agenda recebe as politicas no construtor e valida a janela tanto em `solicitar()` quanto em `remarcar()`.


* **Remocao da Heranca Inadequada e Remarcacao Segura:** A subclasse `AgendamentoCampo` foi removida. Em `AgendaLaboratorio.remarcar()`, a nova janela passa pela politica de duracao e pela checagem de conflitos antes de atualizar o agendamento, mantendo o horario antigo intacto em caso de falha.


* **Segregacao e Injecao de Dependencias:** A interface antiga foi dividida em `VerificadorCalibracao` e `VerificadorAcesso`, recebidas por injecao no construtor de `AgendaLaboratorio`, facilitando a substituicao por dubles de teste (`vi.fn()`).


* **Integridade de Conflitos, Concorrencia e Estados:** O metodo privado `existeConflito()` bloqueia sobreposicoes de `equipamento` ou `tecnico` contra qualquer agendamento ativo ou historico (`CONFIRMADO`, `EM_EXECUCAO` ou `CONCLUIDO`), respeitando intervalos semiabertos `[inicio, fim)`. Em `confirmar()`, os conflitos sao revalidados apos as chamadas assincronas para evitar reservas simultaneas duplicadas, e `Agendamento` controla todas as transicoes de estado gravando cada etapa em `RegistroTransicao`.