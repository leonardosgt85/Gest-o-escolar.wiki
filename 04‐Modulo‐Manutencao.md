# Módulo Manutenção — Análise SAE × CSM

Nov 7, 2026 · Bruno

## Visão geral

Manutenção reúne os **cadastros-base** que os outros módulos usam (curso/turma, matriz, calendário, horário, eventos, descontos). No SAE são 33 telas, 29 acessíveis com o perfil usado. No CSM, das 33 conferidas uma a uma, **31 mostram "Fluxo ainda não implementado"**; só Cadastro de Disciplinas (CRUD demo com Código e Disciplina) e Grupo de Fornecedor têm tela — e esta última lista fornecedores, não grupos.

| Grupo | Item | Rota SAE | Acesso | CSM |
| --- | --- | --- | --- | --- |
| Pedagógico › Cursos e Estruturas | Cursos / Turmas | /CursoRegular | Sim | Não implementado |
|  | Estrutura curricular | /EstruturaDeCursoRegular | Sim | Não implementado |
|  | Área de Conhecimento | /AreaDeConhecimento | Sim | Não implementado |
|  | Calendário Escolar | /Calendario | Sim | Não implementado |
|  | Cadastro de Disciplinas | /Disciplinas | Sim | CRUD demo (Código, Disciplina) |
|  | Grupos Formativos | /GrupoFormativo | Sim | Não implementado |
|  | Horário de Aulas | /HorarioDeAulas | Sim | Não implementado |
|  | Níveis de Ensino; Séries | /NiveisDeEnsino, /Series | Sim (só consulta) | Não implementado |
| Pedagógico › Cadastros Diversos | Deficiências e Transtornos; Documentos; Escolas; Feriados; Grupo de Alunos; Ocorrências Disciplinares; Origem de Alunos; Salas | várias | Sim | Não implementado |
|  | Grupo de Fornecedor | /GrupoDeFornecedor | Sim | Tela errada: lista fornecedores |
| Financeiro | Cartões; Centro de Custo; Eventos; Grupo de Rateio; Grupos de Desconto; Motivo de Exclusão; Ocorrências de Cobrança; Setores | várias | Sim | Não implementado |
|  | Cargo/Função; Padrão de Pagamento; Plano de Contas; Tipos de Documento | várias | **Não** | Não implementado |
| Base de Pesquisas | Enquete; Avaliações/Simulados; Avaliação Institucional | várias | Sim (módulos não habilitados para a escola) | Não implementado |

Padrão de usabilidade dos cadastros simples: grade com filtro rápido Pesquisar (muitas com "Somente ativos"), botões Novo / Editar / Excluir / Imprimir e formulário em modal com Gravar e Fechar. Registros são inativados (Situação Ativo/Inativo) em vez de apagados na maioria das tabelas.

## Cadastros acadêmicos

No SAE o **curso é a turma do ano** (ex.: "706 – 1ª Série E. Médio, Matutino, turma A, 2026"). Ele nasce de uma **estrutura curricular** (modelo por segmento) e carrega a matriz de componentes, o calendário, o horário e o financeiro. É o cadastro do qual matrícula, lançamentos e financeiro dependem.

### Cursos / Turmas

Página com 4 abas e o curso selecionado no canto ("706 – 1ª SÉRIE E. MÉDIO"):

- **Cursos**: filtro Ano; grade Seq, Código Localização, Descrição, Turno, Turma, Ano Início, Info; botões Novo Curso, Editar Curso, Excluir Curso, **Novo Curso pela Estrutura**, Imprimir Grade, Horário de Aulas.
- **Componente Curricular** (matriz da turma): grade Componente, Professor, C.H., Curricular, Tipo, Ordem, Notas, Lança como, Mostrar como, Esquema vinculado; botões Inserir, Editar, Excluir, Eletivas; etiquetas "Possui frente" / "Frente".
- **Aulas Previstas**: Nova Aula, Excluir por Período, **Gerar Datas**, Gerar Sequência Aula, Imprimir (gera as aulas que alimentam Faltas e Conteúdos).
- **EAD – Plano de Aulas**: Disciplina, Tipo de aula, Relacionar Frente, Excluir Relacionamento.

Modal **Editar Curso** (6 abas):

| Aba | Campos |
| --- | --- |
| Cadastro do Curso | Código; Código Localização; Descrição; Ano; Situação {Andamento, Concluído}; Turno {Matutino, Vespertino, Noturno, Integral, Online, Diurno}; Turma; Média; Vagas; Idade mínima; Data inicial e final; Nome das fases {Bimestre, Etapa, Fase, Período, Semestre, Trimestre, Módulo}; Nº de fases (1–12); Módulo atual; Bimestre de lançamento de notas {Nenhum, 1º–4º, 5º Recup.}; Unidade/Empresa; Forma de estudo EAD; Usa Chat; Estrutura do Curso (lookup) |
| Configurações | Nível de Ensino; Série; Coordenador; Calendário; Horário de Aulas; Sala; Fórmula Padrão; Bimestre para consulta na área do aluno; Minutos por hora-aula |
| Data das Fases | Início e Término de cada fase (até 5) |
| Dados para Certificado | Titulação; Autorização 1 e 2; Qualificação Profissional; Perfil de Conclusão; Texto do certificado |
| Dados financeiros | Centro de Custo; Gerar parcelas por {Padrão de pagamento do curso, Curso gratuito}; Usar sempre o contrato; grade de **Padrões de pagamento** do curso (Código, Descrição, Anuidade, Parcelas, Situação, Ano, Exibe na Rematrícula) com Novo/Excluir/Marcar Padrão |
| Matrículas Web | Imprime boleto {Sim, Não, Paga com MhundPay}; Convênio; Permite matrículas novas e rematrícula (quantidade e período); bloqueios de rematrícula; valores |

Modal **Editar Disciplina da Grade**: Disciplina; Tipo {Curricular, Extra Curricular, Frente}; Possui frente; Cálculo da frente {média das frentes, soma das frentes}; Esquema de avaliação; Ordem; C.H. total e por bimestre (1–4 + Rec.); Professor; Lançar como {Nota, Conceitos}; Boletim como; opções para replicar esquema e formato a todas as disciplinas.

### Estrutura curricular

Modelo reutilizável por segmento (hoje: Ensino Médio, Fund I, Fund II), com abas Cursos, Componente Curricular, Eletivas e EAD – Plano de Aulas. Editar: Código, Código Localização, Descrição, Vagas, Média, Situação, Nível de Ensino, Série, Nome e nº de fases, Fórmula Padrão, dados de certificado e Turnos (Matutino, Vespertino, Noturno, Integral). "Novo Curso pela Estrutura" cria a turma copiando essa configuração.

### Calendário, horário e tabelas pedagógicas

| Cadastro | Lista | Formulário / ações |
| --- | --- | --- |
| Calendário Escolar | Ano, Somente ativos; Código, Ano, Descrição, Data Inicial, Data Final, Situação | Descrição, Ano, Datas, Situação. **Datas do Calendário**: Data, Legenda, Tipo (Letivo / Não letivo), Dia da semana; Gerar Calendário, Nova/Editar/Excluir Data. **Legendas**: Abreviação, Descrição |
| Horário de Aulas | Código, Descrição, Turno, Tolerância (5 horários cadastrados) | Descrição, Turno, Tolerância; botão **Aulas**: Aula, Hora inicial, Hora final, Intervalo |
| Cadastro de Disciplinas | Código, Descrição, Abreviação, Situação (11 hoje) | Descrição, Abreviação, Situação |
| Área de Conhecimento | Ordem, Código, Descrição, Situação | Novo/Editar e vínculo de disciplinas (Nova/Editar/Excluir Disciplina) |
| Grupos Formativos | Código, Ordem, Descrição, Situação | Novo |
| Níveis de Ensino; Séries | Código, Descrição, Situação | Somente consulta (tabelas fixas) |
| Deficiências e Transtornos | Código, CID, Cód. Interno, Descrição, PcD, Situação | Código Interno, Situação, Tipo PcD {Deficiência, Transtorno}, CID, Descrição, Descrição completa |
| Documentos | Código, Descrição, Exigido na matrícula, Situação | Descrição, Exigido na matrícula {Não, Sim}, Situação |
| Escolas | Código, Descrição, Cidade, UF | Descrição, Cidade, UF, Tipo {Federal, Estadual, Municipal, Privada} |
| Feriados | Código, Data, Descrição | Data, Descrição; **Importar** de um ano para outro |
| Salas | Código, Descrição, Abreviação, Situação | Descrição, Abreviação, Situação |
| Grupo de Alunos; Origem de Alunos; Ocorrências Disciplinares | Código, Descrição (+ Situação) | Novo/Editar/Excluir (formulário não aberto) |

## Cadastros financeiros

São as tabelas que o Financeiro usa ao gerar e cobrar parcelas. Os dois mais importantes — **Padrão de Pagamento** e **Plano de Contas** — estão bloqueados para o perfil usado; o vínculo do padrão com o curso aparece na aba Dados financeiros do curso.

| Cadastro | Lista | Formulário / observações |
| --- | --- | --- |
| Eventos | Código, Descrição, Conta do Plano, Envia NF, Abreviação, Situação. Hoje: 1 Mensalidade (00.01.01), 2 Parcelamento (00.01.02), 3 Uniforme (00.01.03), 4 Apostilas (00.01.04), 5 Diferença (00.01.06) | Descrição, Abreviação, Envia NF {Não, Sim}, Situação, Conta do Plano (lookup). Evento = tipo de cobrança usado nas parcelas |
| Grupos de Desconto | Código, Descrição, Desconto, Prazo, Tipo. Hoje: PONTUALIDADE 30% (prazo 10), PONTUALIDADE ATÉ DIA 20 20% (prazo 20) | Descrição, Desconto, Prazo, Tipo {R$, %}, faixas "Pagando até dia X, desconto de Y" com cálculo em {R$, %} — alimenta a aba Descontos de Pontualidade da parcela |
| Cartões | Código, Descrição, Dias e Taxa de crédito, Dias e Taxa de débito | Descrição, Dias de crédito, Taxa crédito + tipo {Percentual, Valor}, Dias de débito, Taxa débito + tipo |
| Centro de Custo | Código, Descrição, Situação | Usado em Contas a Pagar e no curso |
| Grupo de Rateio | Código, Descrição; botão Detalhes | Descrição (distribuição fica em Detalhes, não aberto) |
| Motivo de Exclusão | Código, Descrição, Situação | Motivo exigido ao excluir parcela (aparece em Ver Itens Excluídos) |
| Ocorrências de Cobrança | Código, Descrição | Tipos usados nos contatos de cobrança |
| Setores | Código, Descrição, Situação, Mostra em Protocolo | Descrição, Situação, Mostra em Protocolo (usado no cadastro de usuário) |
| Grupo de Fornecedor | — | Novo/Editar/Excluir |
| Cargo/Função; Padrão de Pagamento; Plano de Contas; Tipos de Documento | sem acesso | — |

### O que se sabe do Padrão de Pagamento por outras telas

- Vincula-se ao curso (Dados financeiros): Código, Descrição, Anuidade, Nº de Parcelas, Situação, Ano, "Exibe na Rematrícula"; um padrão marcado como principal.
- É escolhido na matrícula (ex.: "ED. INFANTIL 26") e gera as parcelas do aluno.
- Na permissão do grupo, matrícula nova pode "fazer nova simulação", "só trocar dia de vencimento" ou "só trocar grupo de desconto e vencimento" — ou seja, o padrão define valor, parcelas, vencimento e grupo de desconto.

## Base de Pesquisas e demais itens

Os três itens de Base de Pesquisas existem no menu, mas os módulos **não estão habilitados** para a escola (Habilitações: Avaliações/Simulados, Enquetes e Avaliação Institucional = Não). Registro só da estrutura:

| Item | Lista | Ações |
| --- | --- | --- |
| Enquete | Código, Título, Situação | Novo, Editar, Excluir |
| Avaliações / Simulados | Código, Título, Nº de perguntas, Estrutura do Curso, Disciplinas, Situação | Novo, Editar, Excluir, Importar |
| Avaliação Institucional | (não detalhado) | Novo, Editar, Excluir |

Recomendação: deixar fora do escopo inicial do CSM, como os demais módulos não habilitados.

## Backlog de implementação no CSM

Estes cadastros vêm **antes** da matrícula (Acadêmico) e das parcelas (Financeiro). Ordem sugerida: tabelas fixas → estrutura → curso/turma → calendário e horário → tabelas financeiras.

| # | Item | Status hoje | Prioridade | Depende de |
| --- | --- | --- | --- | --- |
| M1 | Tabelas fixas: Níveis de Ensino, Séries (seed, só consulta) | Não implementado | Alta | — |
| M2 | Disciplinas (Descrição, Abreviação, Situação) e Área de Conhecimento | Demo parcial | Alta | — |
| M3 | Estrutura curricular (modelo com matriz, fases, fórmula, turnos) | Não implementado | Alta | M1, M2 |
| M4 | Curso/Turma: modal de 6 abas, "Novo curso pela estrutura", matriz da turma (tipo, frente, C.H. por bimestre, professor, nota/conceito, esquema) | Não implementado | Alta | M3, M6, M7 |
| M5 | Esquema de notas, fórmulas e conceitos (ficam em Gerencial › Configurações de Notas) | Não analisado | Alta | ver NM-04 |
| M6 | Calendário Escolar com datas letivas, legendas, gerar calendário; Feriados com importação | Não implementado | Média | — |
| M7 | Horário de Aulas (aulas com hora inicial/final/intervalo, tolerância) e geração de Aulas Previstas | Não implementado | Média | M4 |
| M8 | Eventos financeiros (com conta do plano) e Grupos de Desconto (faixas de pontualidade) | Não implementado | Alta | M10 |
| M9 | Padrão de Pagamento (anuidade, parcelas, vencimento, grupo de desconto) | Não implementado | Alta | M8; ver NM-01 |
| M10 | Plano de Contas, Centro de Custo, Tipos de Documento, Grupo de Rateio | Não implementado | Média | ver NM-01 |
| M11 | Tabelas de apoio simples (Documentos, Deficiências com CID, Escolas, Salas, Origem, Grupo de Alunos, Ocorrências, Motivo de Exclusão, Ocorrências de Cobrança, Cartões, Setores, Grupos Formativos) com um componente CRUD genérico | Não implementado | Média | — |
| M12 | Corrigir Grupo de Fornecedor (hoje lista fornecedores) | Tela errada | Baixa | — |
| M13 | Base de Pesquisas | Não implementado | Fora do escopo inicial | habilitação |

## Não conformidades da análise

Nada foi gravado no SAE: os formulários foram abertos (Novo/Editar) e fechados sem salvar.

| # | Item | O que ficou sem registro | Motivo | Como resolver | Status |
| --- | --- | --- | --- | --- | --- |
| NM-01 | Padrão de Pagamento, Plano de Contas, Tipos de Documento, Cargo/Função | Telas e campos | Perfil sem permissão | Liberar perfil; o Padrão de Pagamento é crítico para matrícula e parcelas | Aberto |
| NM-02 | Gerar Datas / Gerar Sequência de Aulas, Gerar Calendário, Novo Curso pela Estrutura, Importar Feriados | Resultado e regras de geração | Executar criaria dados em produção | Homologação ou acompanhamento da secretaria | Aberto |
| NM-03 | Abas Aulas Previstas e EAD – Plano de Aulas do curso; Eletivas; Datas das fases e Matrículas Web em detalhe | Grades com dados e formulários | Não abertas em profundidade (escola sem aulas geradas; EAD/matrícula web pouco usados) | Próxima passada, só consulta | Aberto |
| NM-04 | Esquema de notas, fórmulas, conceitos, arredondamento | Como a média e o resultado são calculados | Ficam em Gerencial › Configurações de Notas, fora do escopo pedido para o Gerencial | Analisar à parte; é base dos lançamentos de notas | Aberto |
| NM-05 | Grupo de Rateio › Detalhes; Área de Conhecimento › disciplinas | Distribuição do rateio e vínculo de disciplinas | Não abertos | Próxima passada, só consulta | Aberto |
| NM-06 | Formulários de Grupo de Alunos, Origem, Ocorrências Disciplinares, Centro de Custo, Motivo de Exclusão, Ocorrências de Cobrança, Grupos Formativos, Grupo de Fornecedor | Campos do formulário (documentadas só as colunas da lista) | Não abertos um a um | Abrir em consulta | Aberto |
| NM-07 | Excluir em todos os cadastros | Bloqueio quando o registro está em uso (ex.: disciplina com notas, curso com matrículas) | Não executado | Levantar com o fornecedor ou homologação | Aberto |
