# Módulo Acadêmico — Análise SAE × CSM

Nov 7, 2026 · Bruno

## Visão geral

O menu Acadêmico do SAE (Mhund) tem 8 entradas e 70+ telas; o CSM já replica o menu, mas a tela **Alunos** ainda cobre só o básico (cadastro de 9 campos, sem ficha do aluno nem painéis laterais). Esta análise começa por Alunos, a tela central do módulo, e segue item a item.

Mapa do menu no SAE (rota entre parênteses; rota CSM equivalente quando já existe):

| Item | Rota SAE | Rota CSM | Subitens |
| --- | --- | --- | --- |
| Alunos | /Alunos | /sistema/mh-001 | — |
| Consulta de Responsáveis | /ConsultaResponsavel | /sistema/mh-020 | — |
| Ensalamento de Alunos | /AlunoEnsalamentoRegular | /sistema/mh-029 | — |
| Lançamentos | — | submenu | Conteúdos Lecionados; Faltas; Faltas por Data; Notas › Curso Regular › Ano Letivo (Notas Parciais/Mensais, Histórico de Outras Escolas, Parecer Descritivo, Parecer Descritivo (Notas), Progressão Parcial, Exame/Rec. Final) e Anos Anteriores (Histórico Escolar); Ocorrências Disciplinares; Mensagens do Boletim |
| Relatórios | — | submenu | Arquivos (Atas de Resultados Finais, Histórico/Guia de Transferência); Cadastro de Alunos (16 relatórios); Cursos (Canhoto, Diário de Classe, Conteúdos, Ocorrências); Estatísticas; Notas e Avaliações (Notas Fechadas: 13 boletins/mapas; Notas Parciais: 3); Outros (Aulas Previstas, Livro Ponto, Contato de Alunos) |
| Gráficos | — | submenu | Curso Regular |
| CRM – Gestão de Matrículas | /CRMGestaoDeMatriculas | /sistema/mh-025 | — |
| Mensagens por WhatsApp | /MensagemWpp | /sistema/mh-047 | — |

Convenções do documento:

- **SAE** = sistema de referência (www.mhund.com.br). **CSM** = clone em desenvolvimento (104.248.1.170:8081).
- A análise foi feita só navegando e abrindo telas; nada foi gravado ou excluído no SAE.
- Nomes de alunos e responsáveis vistos durante a análise não são reproduzidos aqui.
- Status de cada funcionalidade no CSM: **Implantado**, **Parcial** ou **Ausente**.

## Alunos — pesquisa e tela principal

No SAE a tela Alunos é um **hub**: pesquisa o aluno, mostra a ficha completa na própria página e dá acesso a 9 painéis laterais. No CSM a pesquisa existe (Parcial), mas após selecionar o aluno nada é exibido além do nome no campo.

### Fluxo de uso no SAE

1. Usuário entra em Acadêmico › Alunos. A tela tem o campo **Aluno(a)** (somente leitura, com botão lupa) e os botões **Novo** (verde), **Editar** (laranja) e **Excluir** (vermelho).
2. Ao reabrir a rota, o modal **Pesquisa de Alunos** abre sozinho, já com o último resultado/aluno destacado.
3. Usuário filtra e clica **Pesquisar**. A grade lista 5 registros por página, com paginação numérica e caixa **Pesquisar** (filtro rápido no resultado).
4. Pode abrir **Detalhes** (lupa azul na linha) sem sair da pesquisa — modal "Informações do Aluno".
5. Seleciona a linha e clica **Selecionar** (ou duplo clique). O campo passa a mostrar `CÓDIGO - NOME` e a página renderiza a **ficha do aluno** (cabeçalho azul com foto, código, sexo, idade; dados em somente leitura; cards de Pai, Mãe, Resp. Pedagógico e Resp. Financeiro; rodapé "Cadastrado em … por … / Alterado em … por …").
6. A partir da ficha: Editar abre o Cadastro de Alunos com os dados; os botões laterais abrem os painéis (seção seguinte).

### Filtros do modal Pesquisa de Alunos

| Filtro | Tipo no SAE | CSM | Observação |
| --- | --- | --- | --- |
| Curso | lookup (pesquisa de curso) + limpar | Parcial | CSM rotula "Curso que estou habilitado" e usa select |
| Responsável Financeiro | lookup + limpar | Implantado | — |
| Código, CPF, Nome do Aluno, Matrícula | texto | Implantado | Nome busca por "contém" |
| Incluir Alunos Interessados | switch | Ausente | Inclui pré-cadastros vindos do CRM |
| Ano do Curso | select (Todos, 2014–2029) | Parcial | CSM usa campo texto |
| Usuário que inseriu | lookup de usuário | Ausente | — |
| Data Cadastro Inicial / Final | datas | Ausente | — |
| Situação da última matrícula | rádio: Todos os Alunos (T), Apenas Cursando (L), Aguardando deferimento (ad), Matrícula Indeferida (IN) | Parcial | **Bug:** CSM abre com "Aguardando deferimento"; o padrão do SAE é "Todos os Alunos" |
| Limpar Filtro | link | Implantado | — |

### Colunas da grade

| Coluna | SAE | CSM |
| --- | --- | --- |
| Código, Matrícula, CPF, Nome, Nascimento, Telefone, E-mail | sim | Implantado |
| Dados da Última Matrícula: Curso (código - nome), Situação, Ano | sim (cabeçalho agrupado) | Ausente |
| Detalhes (botão lupa por linha) | sim | Ausente (CSM tem botão Detalhes na página) |
| Filtro rápido "Pesquisar" sobre o resultado | sim | Ausente |
| Paginação 5 por página, ordenação por coluna, primeira linha pré-selecionada | sim | Implantado |

### Modal Informações do Aluno (Detalhes)

Visão de consulta rápida, toda em somente leitura:

- Cabeçalho: foto, nome, CÓDIGO, SEXO, IDADE (calculada).
- Dados: CPF, RG, Cor/Raça, Data de Nascimento, Naturalidade, Nacionalidade, Necessidades Especiais, DDD + Celular (com atalho WhatsApp), Telefone, Sexo, Matrícula, RGA, Endereço, Bairro, Cidade/UF, Complemento, CEP (com botão de mapa), Último Curso Matriculado, Última Matrícula (data), Último acesso Professus, botão Observações cadastrais.
- Quatro cards recolhíveis ("toque/clique aqui para ver detalhes"): Pai, Mãe, Resp. Pedagógico, Resp. Financeiro. Cada um: Nome, DDD, Celular, Telefone, Telefone Comercial, E-mail, Endereço, Bairro, Cidade, CEP, Último acesso Professus; o Financeiro também CPF.
- Rodapé: Relacionamento (CRM), Ocorrências, Documentos, Ficha do Aluno, Fechar.

No CSM o modal "Detalhes do aluno" mostra Matrículas, Notas, Frequência e Controle de documentos com **IDs UUID crus** nas colunas (Aluno, Turma). Isso deve ser trocado pelo layout acima, sem expor IDs internos.

## Alunos — cadastro, ficha e painéis

O Cadastro de Alunos do SAE é uma **página inteira com 7 abas** (cerca de 110 campos); o CSM tem um **modal com 9 campos** (Código\*, Matrícula, Nome\*, CPF, Nascimento\*, Telefone, E-mail, Endereço, Observações). É o maior gap da tela.

### Cadastro de Alunos (Novo / Editar)

Página "Cadastro De Alunos", abas no topo, foto à direita (Inserir Fotos / Excluir Foto) e barra inferior fixa: **Voltar**, **Gravar**, link **Importar dados do Irmão**, e à direita **Cursos** e **Financeiro** (desabilitados até o aluno ser gravado).

| Aba | Campos (opções de lista entre chaves) |
| --- | --- |
| Dados do Aluno | Código (automático, 0 no novo); Nome Completo; Nome Social; CPF; Data de Nascimento (+ idade calculada ao lado); Matrícula; RGA; NIS; Sexo {Selecionar, Masculino, Feminino}; Estado Civil {Casado(a), Solteiro(a), Desquitado(a), Divorciado(a), Separado(a), Viúvo(a), Marital, União Estável, Falecido(a)}; Naturalidade + UF (lookup de cidade); Nacionalidade (padrão Brasileira); Id.Censo; E-mail (acesso ao portal do aluno, com ícone de ajuda); RG, Data Expedição, Órgão Emissor, UF RG; Cor/Raça {Amarela, Branca, Indígena, Parda, Preta, Não Declarada}; Docto apresentado {Auto Declaração, Declarado Responsável, Outros}; Outros Documentos; Necessidades Especiais {Mental, Visual, Auditiva, Física, Múltiplas Deficiências, Alta Habilidade, CID 10, Nenhuma, Não Informado, Outras}; Complemento de Necessidades Especiais |
| Endereço / Contatos | CEP (preenche endereço), Rua, Nº, Complemento, Bairro, Cidade, UF, Telefone, DDD, Celular |
| Responsáveis | Pai, Mãe, Resp. Pedagógico — cada um lookup de Pessoa com botão limpar; Tipo Resp. Pedag {Nenhum, Pai, Mãe, Avô, Avó, Tio, Tia, Irmão, Irmã, Primo, Prima, Amigo(a), Outros}; Tipo Resp. Financ {Pai, Mãe, Outros}; Último login do responsável (info) |
| Documentos | Cert. Nascimento: Livro, Folha, Matrícula Cert. Nascimento, Data Registro, Cartório |
| Informações Adicionais | Escola de Origem; Cert. Reservista; Como tomou conhecimento do curso (CRM) {Não Informado, Indicação de amigos ou familiares, Redes sociais, Propagandas, Internet, Aluno ou ex-aluno, Indicação de professor, Outras} + Outros; Título Eleitor, Zona, Seção; CNH, Categoria, RENACH; Sit. Ocupacional {Não Informado, Empregado, Desempregado, Autônomo, Prof. Liberal, Estudante}; Liberado para novas matrículas {Não, Sim}; Para novas matrículas/rematrícula: Gerar Financeiro com X% de desconto; Tipo sanguíneo (8 tipos + Não Informado); Profissão; Religião {Ateu, Budista, Candomblé, Católico, Espírita, Evangélico, Judeu, Outros, Umbanda} |
| Processo seletivo | Blocos Término Ens. Fundamental, Ens. Médio e Ens. Médio Técnico (Nome da Escola, Ano, Cidade, UF, Situação {Incompleto, Cursando, Concluído}, Data conclusão, Data Emissão, Nº Certificado, Folha, Livro, Data); Término Ens. Superior (Colação de Grau, Datas, Diploma de, Nº Registro, Livro, Folha, Local); Processo seletivo (Nome, Data, IES Origem/Entidade Certificadora, Classificação, Pontuação, Componentes da prova, Ano/Semestre, Tipo Ingresso {Vestibular tradicional, simplificado, online, Enem, Transferência, Portador de diploma}) |
| Observações | Área de texto livre |

### Responsáveis: vínculo com Pessoa

Responsáveis não são campos do aluno, são **Pessoas** reaproveitáveis (irmãos compartilham pais). O fluxo:

1. Clicar no campo Pai/Mãe/Resp. abre "Vincular / Consultar Pai do(a) Aluno(a)": filtros Código, Nome, CPF, E-mail; grade Código, CPF, Nome, Sexo, E-mail, Último login, Detalhes; botões **Novo**, **Selecionar**, **Fechar**.
2. **Novo** abre "Cadastro de Pessoa Física" com 4 abas: **Dados** (Pessoa {Física, Jurídica}; CPF, Nome, Nascimento, Sexo, Estado Civil, Profissão, RG, Órg. Emissor, Data Emissão, E-mail do portal, Naturalidade/UF, Nacionalidade, Telefone, DDD, Celular, foto; se Jurídica: Fundação, Nome fantasia, Porte {Micro, Pequeno, Médio, Grande}, Inscr. Municipal/Estadual, CNAE), **Endereço Residencial**, **Endereço Comercial** (Empresa, Cargo, Telefone, endereço), **Ref. Comerciais** (3 referências: nome, telefone, parentesco). Botões Filiação, Gravar, Fechar.
3. "Importar dados do Irmão" copia responsáveis e endereço de um aluno já cadastrado.

O **Resp. Financeiro** é definido por matrícula (ver Cursos do Aluno), não só no cadastro.

### Ficha do aluno na tela principal

Após Selecionar, a página mostra a ficha (somente leitura) com uma coluna de 9 botões à esquerda. Cada um abre um painel:

| Botão | O que abre | Conteúdo e ações | CSM |
| --- | --- | --- | --- |
| Relacionamento (CRM) | Modal de contatos | Topo: aluno e responsável com DDD/celular (botão WhatsApp) e e-mail; legenda Andamento/Concluído; grade Data Contato, Hora, Contato, Tipo, Descrição, Data Retorno, Hora, Situação, Cadastrado Por, Detalhes; Novo/Editar/Excluir. Formulário: Data e Hora (agora), Tipo {Externo, Interno}, Data/Hora Retorno, Situação {Andamento, Concluído}, Cadastrado Por (automático), Nome do contato, Descrição do Contato, Descrição de Retorno | Ausente |
| Ocorrências | Modal de ocorrências | Grade Código, Data, Descrição, Complemento; Novo/Editar/Excluir/Imprimir/Anexar Imagem. Formulário: Data, Enviar para área do aluno/app {Não, Sim}, Ocorrência (lookup do cadastro de tipos), Complemento | Ausente |
| Documentos | Modal de documentos | Grade Código, Documento, Situação (Pendente/Entregue), Data de Entrega, Exigido na Matrícula, Mostrar Anexo na Área do Aluno, Imagem Cadastrada, Origem; Novo/Editar/Excluir | Parcial (só "Controle de documentos" no Detalhes) |
| Ficha Médica | Modal | Contato de emergência (3 linhas: nome, telefone, parentesco {Pai, Mãe, Outros}); unidade de saúde para atendimento; plano de saúde; médico e dentista com telefone; perguntas Sim/Não + "Quais" (síndrome, PCD/TFE, alergias a remédios, curativos, alimentos, homeopatia); grade de laudos CID (Cód., CID, Descrição, Médico, Especialidade, Tipo PcD, Data do Diagnóstico); Documentos; Imprimir/Gravar | Ausente |
| Retirar Aluno | Modal "Pessoas autorizadas a retirar" | Grade Nome, Parentesco, Tipo de Guarda, Pode Retirar, Telefone (residencial e celular), Observações, Origem do Cadastro; Novo/Editar/Excluir | Ausente |
| Ficha | Impressão | Confirmação "Opções de impressão" com checkbox Mostrar Diretor(a) e Secretário(a); gera a ficha do aluno em PDF | Ausente |
| Cursos | Página Cursos do Aluno | Ver subseção abaixo | Ausente |
| Financeiro | Tela financeira do aluno (módulo Financeiro) | Fora do escopo deste módulo | Ausente |
| Cartão Ident. | Modal carteirinha | Grade Id, Código, Validade, Situação; Novo/Editar/Excluir; modelos de impressão 1 e 2 vias e bobina | Ausente |

### Cursos do Aluno (matrículas)

Página própria com Voltar e o aluno no topo. Botões: **Inserir Matrícula**, **Editar Matrícula**, **Excluir Matrícula**, **Financeiro** e menu **Opções** (Ficha do Aluno, Requerimento de Matrícula, Documentos Diversos, Arquivo Morto, Adaptação, PP, Remanejar Curso, Trocar Curso, Atividade Extra, Configurar Regime domiciliar, Histórico Escolar, Boletim de Avaliação, Enade). Checkbox "Mostrar anos anteriores (Histórico)".

Grade: Código Curso, Curso, Turma, Fase, Ano, Situação, Série, Nível, Ingresso/Matrícula, Data Resultado, Responsável Financeiro, Contrato, Tipo Matrícula, Ações (engrenagem › Exibir Informações). Legenda de cor Cursando / Não cursando.

Modal da matrícula ("Curso Regular – Matrícula"):

- Curso (lookup), Ano do Curso, Ingresso/Matrícula (data).
- Situação — 47 valores, entre eles Cursando, Aprovado(a), Reprovado(a), Transferido(a), Desistente, Evadido(a), Matr. Cancelada, Matr. Trancada, Aguardando Deferimento, Matr. Indeferida, Progressão Parcial, Remanejado(a), Concluído, Reservado Pela Web, Confirmado Web.
- Origem {Escola pública, Parceria}; Bolsista {Não, Sim}; Data Resultado; Obs Desconto.
- Vendedor/Responsável pelo Contrato (lookup de usuário).
- Parentesco Resp. Financeiro (13 opções) + Resp. Financeiro (lookup de Pessoa).
- Grupo Alunos {Parceria Prefeitura}; Grupo Formativo; Padrão de pagamentos (lookup + info).
- Observações sobre esta matrícula; Observações Gerais; aba Parcelas Geradas; rodapé de auditoria; Gravar/Fechar.

A matrícula é a ligação com o Financeiro: o Padrão de pagamentos gera as parcelas e o contrato.

## Consulta de Responsáveis

No SAE é uma tela de **consulta somente leitura**: escolhe-se um responsável e vê-se todos os alunos ligados a ele. O CSM implementou outra coisa — um CRUD de responsáveis (Novo/Editar/Excluir, grade Nome, CPF, E-mail, Telefone, Endereço). Status: **Divergente**.

### Fluxo no SAE

1. Tela com um único campo **Responsável** ("Clique/Toque para pesquisar", lupa e limpar). Sem botões Novo/Editar/Excluir.
2. A lupa abre o modal **Pessoa**: filtros Código, Nome, CPF, E-mail; grade Código, CPF, Nome, Sexo, E-mail, Último login, Detalhes (dois botões: pasta = documentos da pessoa; lupa = dados da pessoa); Selecionar/Fechar.
3. Ao selecionar, o campo mostra `CÓDIGO - NOME` e aparece a grade de vínculos com filtro rápido Pesquisar.
4. Cada vínculo é uma linha; o mesmo aluno aparece uma vez por tipo de relação (ex.: "Responsável financeiro" e "Pai/Mãe").
5. O botão **Dados do Aluno** abre o mesmo modal "Informações do Aluno" da tela Alunos (componente reaproveitado).

Colunas da grade: Código, Nome do Aluno, Matrícula, Tipo de Relação {Responsável financeiro, Pai/Mãe, Resp. Pedagógico}, Dados da Última Matrícula (Curso Atual, Fase/Módulo, Ano, Situação), Data de Requerimento, Data de Resultado, Dados do Aluno.

### O que fazer no CSM

- Trocar a grade atual pelo seletor de responsável + grade de vínculos acima.
- O CRUD de pessoas/responsáveis continua necessário, mas acessado pelo modal Pessoa (botão Novo) e pelo cadastro do aluno, como no SAE.
- Consulta de backend sugerida: união dos vínculos pai, mãe, resp. pedagógico (cadastro do aluno) e resp. financeiro (por matrícula), com a última matrícula de cada aluno.

## Ensalamento de Alunos

No SAE, ensalar é **numerar a chamada** dos alunos de um curso/turma (o curso já é a turma, ex.: "745 - 8º ANO I"). O CSM implementou um CRUD aluno × turma (Novo/Editar/Excluir; grade Aluno, Turma, Situação, Data da matrícula). Status: **Divergente**.

### Fluxo no SAE

1. Campo **Selecione um Curso** (lookup + limpar) abre "Pesquisa de Cursos": filtros Sequencial, Localização, Descrição do Curso, Situação {Todos, Andamento, Concluído} (padrão Andamento), Turno {Matutino, Vespertino, Noturno, Integral, Online, Diurno}, Turma, Ano Letivo (padrão = ano corrente), Nível de Ensino {Educação Infantil, Fundamental 1–9, 1–5, 6–9, Ensino Médio, Graduação/Pós/extensões}; rádio Graduação/Curso Regular/Todos; grade Sequencial, Código Localização, Descrição, Nível/Série, Turno, Turma, Ano Início, Fase, Descrição da Fase.
2. Ao selecionar o curso, carrega a grade dos alunos matriculados: Código, Nome, Situação, Data de Matrícula, **Nº de Chamada**, Tipo.
3. O campo Nº de Chamada vem **bloqueado**; o tooltip explica: liberar com Sequência Manual ou gerar automaticamente.
4. **Gerar Sequência** numera automaticamente (1..n); **Sequência Manual** libera a digitação.
5. **Gravar** salva os números; **Imprimir** gera a lista da turma.

Legenda de cores das linhas: vermelho = sem Nº de chamada; roxo = número duplicado; laranja = situação diferente de "Cursando".

### Regras a confirmar antes de implementar

- [ ] Critério do Gerar Sequência (ordem alfabética ou data de matrícula; alunos não cursando entram no fim?).
- [ ] Se a geração grava direto ou só após Gravar.
- [ ] Valores possíveis da coluna Tipo (vazia na turma consultada).
- [ ] Onde o Nº de chamada é usado (diário de classe, lançamento de notas/faltas, boletins).

## Lançamentos

No SAE os lançamentos são **grades por turma**: escolhe-se Curso → Disciplina → período e edita-se a turma inteira numa tela, gravando em lote. No CSM, 7 dos 12 itens mostram "Fluxo ainda não implementado" e os outros 5 são CRUDs de um registro por vez — nenhum segue o modelo de grade.

### Padrão comum das telas de lançamento (SAE)

1. **Curso** (lookup "Pesquisa de Cursos Regulares": Sequencial, Localização, Descrição, Turno, Turma, Ano Letivo, Nível de Ensino; filtro rápido; duplo clique seleciona). Em várias telas o modal já abre sozinho ao entrar.
2. **Disciplina** (lookup "Pesquisa Disciplinas – Curso: X": Código, Descrição, Abreviação, Situação) — lista só as disciplinas da matriz do curso; ao escolher o curso, o modal de disciplina abre em sequência.
3. **Período** (Bimestre, Nota ou intervalo de datas) e opção "Somente alunos cursando".
4. **Pesquisar/Visualizar** carrega a grade: Nº (de chamada, vindo do Ensalamento), Código, Nome, Situação e colunas editáveis.
5. Usuário edita células; célula alterada fica verde ("pendente de ser salva").
6. **Gravar** salva o lote; **Imprimir** gera a ficha da turma (fontes 8/10/12 px para 1 e 2 vias, 10/12 px para bobina).

Legendas recorrentes: verde = alterado e não salvo; laranja = situação diferente de Cursando; roxo = média do bimestre já lançada como histórico (bloqueia edição); vermelho = "quando a nota for 0 (zero), lançar -1" (vazio = não lançado; -1 grava zero).

### Item a item

| Item | Como funciona no SAE | CSM |
| --- | --- | --- |
| Conteúdos Lecionados | Curso, Disciplina, Data Inicial/Final (padrão: últimos 7 dias), "Mostrar a primeira aula", Visualizar. Depende das **aulas geradas a partir do horário do curso**; sem horário, alerta "Não foram geradas aulas para este período no horário de aulas do curso" | Não implementado |
| Faltas | Curso, Disciplina, Data Inicial/Final, "Somente alunos cursando", Visualizar Datas → grade aluno × aulas do período; Gravar. Opções internas "Não filtrar o curso" e "Manter a mesma série". Mesma dependência do horário | Não implementado |
| Faltas por Data | Curso, Data Falta, "Salvar falta apenas na primeira aula", Visualizar Datas → marca falta do dia em todas as disciplinas | Não implementado |
| Notas Parciais/Mensais | Curso, Disciplina, Bimestre {1º a 4º}, Lançar {Notas, Recuperação}, Buscar somente cursando → grade com **uma coluna por avaliação configurada** (ex.: P.M., P.B., Sim.; tooltip "Valor mínimo: -1. Valor máximo: 10"). Botões Gravar Notas, Dispensar Alunos, Imprimir. Grade com rolagem própria | CRUD de nota avulsa (Matrícula, Disciplina, Período, Nota, Ausente) — divergente |
| Histórico de Outras Escolas | Por **aluno** (abre Pesquisa de Alunos). Abas Cursos e Notas. Cursos lista as matrículas (Cód., Curso, Fase, Ano, Situação, Série, Nível, Datas, Resp. Financeiro, Contrato, Tipo Matrícula, Tipo Financeiro); Notas exige curso selecionado e grava média fechada por disciplina | Reaproveita a mesma lista de notas parciais — incorreto |
| Parecer Descritivo | Por série/curso: grade Código, Nome, Situação, Data Matrícula, Nº Chamada, Parecer (lupa). A lupa abre "Parecer do Aluno" com lista (Bimestre, Data, Aula, Disciplina), Novo/Editar/Excluir e prévia. Formulário: Disciplina (lookup), Bimestre (só os abertos), Data, Aula (opcional), editor rich-text (negrito, listas, fonte, cor, link, imagem, tabela) com limite de 512 KB | Não implementado |
| Parecer Descritivo (Notas) | Por aluno e Bimestre; abas Cursos e Notas. Notas lista **componentes curriculares** (etiqueta "Possui frente" quando há subcomponentes) para lançar conceito; Gravar Notas | Não implementado |
| Progressão Parcial | Sem acesso com o perfil usado ("Você não tem acesso a esta funcionalidade") — indica permissão por funcionalidade | Não implementado |
| Exame/Rec. Final | Curso, Disciplina, Nota {Nota 1, Nota 2, Conselho de Classe}, Pesquisar → grade Nº, Código, Nome, Situação, **Falta**, **Nota** (tooltip "Recuperação Final"); Gravar Notas | Mesmo CRUD de nota avulsa — divergente |
| Histórico Escolar (anos anteriores) | Por aluno; abas Cursos e Notas. Cursos: Novo/Editar/Excluir Curso, Imprimir; grade Ano, Resultado, Série, Nível, Escola, Carga Horária. Formulário: Ano (1990–2027), Resultado (46 situações), Result. Específico, Frequência %, Ingresso, Data Resultado, Série (lookup), Descrição específica, Carga Horária, Escola (lookup), Obs. Fundamental, Obs. Médio, Obs. Geral (rich-text). Notas: grade Código, Disciplina, Nota Final, Carga Horária, Origem; modal Disciplina + Nota + Carga horária | Não implementado |
| Ocorrências Disciplinares | Lançamento **em lote**: Curso, Disciplina (opcional), Ocorrência (lista cadastrada: Briga em Sala de Aula, Encaminhado à Coordenação, Não fez Tarefa, Não utilizar Uniforme), Data, Enviar para área do aluno {Sim, Não}, Enviar app {Sim, Não}, Informações Complementares, "Preencher Curso e Disciplina no complemento"; à direita, alunos do curso com checkbox (Código, Nº Chamada, Nome, Sexo, Detalhes); Gravar | Não implementado |
| Mensagens do Boletim | Curso, Disciplina, Bimestre {1º–4º, Média Anual, Média Final}, "Pesquisar somente alunos cursando" → grade Nº, Código, Nome, Situação, **Mensagem** (texto livre por aluno); alerta "Mensagens carregadas com sucesso"; Gravar mensagens | Caixa de mensagens genérica (Destinatário, Assunto) — divergente |

### Cadastros de que os lançamentos dependem

Para reproduzir estas telas o CSM precisa antes de: matriz curricular (disciplinas por curso), configuração de avaliações por curso/disciplina/bimestre (siglas, peso, mínimo/máximo), calendário de bimestres abertos/fechados, horário de aulas com geração de aulas (para faltas e conteúdos), cadastro de tipos de ocorrência e Nº de chamada (Ensalamento). Esses cadastros ficam em outros menus (provável Manutenção) e devem ser analisados junto.

## Relatórios e Gráficos (visão resumida)

Análise superficial, por decisão de escopo: relatórios têm menor impacto e podem ser refeitos depois. São **44 relatórios + 1 gráfico**; 23 não abriram com o perfil usado ("Você não tem acesso" ou volta à Home). No CSM o menu está replicado e cada relatório abre uma tela genérica simplificada (Ano do Curso, Curso/Turma, Aluno, Imprimir/Visualizar), com aviso de que o relatório original não foi inspecionado.

### Padrão de tela no SAE

Todo relatório é uma página de filtros + botão **Imprimir** (gera PDF), com opções de modelo "1 e 2 vias" (fonte 8/10/12 px) e "bobina" (10/12 px). Filtros recorrentes: Curso (lookup), Ano, Nível de Ensino, Série, Turno, Situação, Grupo de Alunos, Origem da Matrícula, "Somente alunos cursando", Título do relatório.

### Inventário

| Grupo | Relatório | Filtros principais no SAE |
| --- | --- | --- |
| Arquivos | Ata de Resultados Finais | sem acesso |
| Arquivos | Ata de Resultados Finais – Progressão Parcial | Tipo {Adaptação, Progressão Parcial, Exame Adicional}, Ano, Nível, Série, Disciplina, Data Encerramento, Turno, termo da ata personalizável, legendas, observações |
| Arquivos | Histórico / Guia de Transferência | sem acesso |
| Cadastro de Alunos | Alunos com Adaptação ou Progressão Parcial | sem acesso |
| Cadastro de Alunos | Alunos com Deficiências e Transtornos | período, Curso, Estrutura, Ano, Nível, Série, Situação, Turno, Grupo, Origem, Tipo da Data, Bolsistas, Usuário, Deficiências |
| Cadastro de Alunos | Alunos por Curso – Resumo | Início dos módulos, Ano, Nível, Situação, Tipo de Sistema, Ordenar por, cursos sem matrícula, coluna deficiência, detalhar alunos, totalização por série |
| Cadastro de Alunos | Alunos Faltosos | período, Curso, Disciplina, Aluno, Grupo, Modelo, Somente cursando, Turno, Mostrar presença |
| Cadastro de Alunos | Aniversariantes | Tipo {Aluno, Pai, Mãe, Resp. Pedagógico, Resp. Financeiro, Funcionários}, Mês inicial/final, Ano do Curso, Idade, Curso |
| Cadastro de Alunos | Carteirinhas | Curso, Aluno, Sexo, Ordem, QR Code / Código de Barras / Nenhum, Somente com foto, Modelos 1–4 |
| Cadastro de Alunos | Conteúdos Lecionados por Aluno | sem acesso |
| Cadastro de Alunos | Documentos Pendentes | Mostrar, Entregue de, Documento, Grupo, Curso, Aluno |
| Cadastro de Alunos | Etiquetas | período e tipo da data, Curso, Turno, Ano, Situação, Grupo, Origem, Sexo, Aluno, excluir remanejados |
| Cadastro de Alunos | Relação de Alunos; Não Rematriculados | sem acesso |
| Cadastro de Alunos | Relação de Irmãos | Ano, Agrupar por, Situação, Quantidade mínima de irmãos |
| Cadastro de Alunos | Rematriculados e Novos; Rematriculados pela Web | Ano, Ingresso, datas, Nível, Situação, Tipo, detalhar, filtro por contrato assinado/não assinado |
| Cadastro de Alunos | Alunos com Horário Flexível | Data, Aluno, Professor |
| Cadastro de Alunos | Relação de Tempo de Estudo | sem acesso |
| Cursos | Colecionador de Canhoto; Conteúdos Lecionados; Diário de Classe (+ Progressão); Ocorrências Disciplinares | sem acesso |
| Cursos | Colec. de Canhoto – Progressão | Tipo, Ano, Série, Disciplina, Turno, Professor, aulas dadas/previstas, períodos (bimestres e recuperações) |
| Estatísticas | Estatísticas | sem acesso |
| Notas Fechadas | Alunos abaixo da Média | Curso, Disciplina, Bimestre, Título, opções de impressão, substituir nota de recuperação, linha de assinatura |
| Notas Fechadas | Boletim com Gráfico; Boletim Rec. Bimestral; Boletim Rec. Semestral | Curso, Bimestre, Matriculados até, Aluno, Somente cursando, mostrar gráfico/frentes/mães/extracurriculares/média anual, modelo paisagem |
| Notas Fechadas | Ficha Individual | Título, Bimestre, Matriculados até, Curso, Aluno, assinatura do Diretor/Secretário |
| Notas Fechadas | Boletim de Avaliação; Mapas (por Bimestre, por Disciplina, Médias Fechadas); Mapão Geral (Bimestre, Semestre); Parecer Descritivo | sem acesso |
| Notas Parciais | Boletim de Avaliação; Mapa de Notas; Relação de Notas | sem acesso |
| Outros | Aulas Previstas | Curso, Disciplina, datas, Modelos {Listagem para Conteúdos, Relação Completa} |
| Outros | Livro Ponto | sem acesso |
| Outros | Contato de Alunos | Datas, Aluno, Situação {Todos, Andamento, Concluído}, Data Contato/Retorno, Tipo {Interno, Externo} (usa os registros do Relacionamento CRM) |
| Gráficos | Curso Regular | sem acesso |

### Recomendação para o CSM

- Criar um **componente único de tela de relatório** (filtros declarados por configuração + Imprimir em PDF + opções de modelo/fonte) e implementar os relatórios depois dos cadastros e lançamentos.
- Prioridade sugerida: Boletins e Ficha Individual, Aniversariantes, Documentos Pendentes, Carteirinhas e Etiquetas.
- Para os 23 sem acesso, pedir liberação temporária do perfil ou exemplos em PDF gerados pela secretaria.

## CRM – Gestão de Matrículas e Mensagens por WhatsApp

O CRM do SAE é um **módulo à parte** (layout próprio, menu lateral) para captar interessados antes da matrícula; no CSM mostra "Fluxo ainda não implementado". O WhatsApp **não está habilitado** para a escola no SAE, então não há o que replicar agora.

### CRM – estrutura no SAE

Ao abrir, o menu Acadêmico é trocado por um menu lateral: Home (volta ao SAE), **Interessados** (Cadastro de Interessados, Meus Contatos) e **Relatórios** (Relação de Interessados, Efetivação de matrículas, Contatos de interessados, Não Rematriculados – Curso Regular, Rematriculados e Novos, Rematriculados pela Web, Estatísticas, Comparativo de Resultados – Consolidado, Alunos por Comparativo, Alunos por Curso – Resumo).

### Cadastro de Interessados – fluxo

1. Ao entrar abre "Pesquisa de Alunos Interessados": filtros Estrutura do Curso, Série, Responsável (lookups), Código, Nome; Mais Opções: Usuário que inseriu, Data Cadastro inicial/final, Turno. Grade: Código, Aluno, Responsável, Cadastro, Curso de Interesse, Série, Turno, Qtd. Contatos, Últ. Contato, Detalhes. (Escola sem interessados cadastrados hoje.)
2. Tela principal: campo Aluno(a) com lupa, botão **Imprimir** e 3 abas:
   - **Dados do Aluno** — Novo/Editar/Excluir Aluno e cartão resumo (foto com "Alterar Imagem", curso, turno e ano de interesse, CPF, sexo, nascimento, idade, necessidades especiais, endereço, celular, escola atual, observações).
   - **Cursos de Interesse** — Novo/Editar/Excluir Curso, Documentos Diversos; grade Código Estrutura, Código Fase, Curso/Estrutura, Série de interesse, Ano de interesse, Turno, Anotações, Inclusão, Info.
   - **Contatos e Relacionamento** — Novo/Editar/Excluir Contato, Meus Contatos; grade Data Contato, Hora, Data Retorno, Anotações, Situação {Andamento, Concluído}, Cadastrado Por, Info.
3. **Novo Aluno** abre "Novo Cadastro de Interesse" (formulário enxuto, não o cadastro completo): aba Dados do Aluno com bloco Aluno (Nome, Nascimento, Sexo, CPF, Necessidades Especiais, DDD/Celular, E-mail, Observação) e bloco Responsável (CPF, Nome, Sexo, E-mail, DDD/Celular, Tipo Responsável com 13 parentescos); aba Outras Informações (endereço com CEP); botões Cursos de Interesse, Gravar, Fechar.
4. Ligação com Alunos: a Pesquisa de Alunos tem o switch "Incluir Alunos Interessados" e o campo "Como tomou conhecimento do curso" do cadastro completo alimenta o CRM; a efetivação converte o interessado em aluno matriculado (regra a confirmar).

### Mensagens por WhatsApp

- SAE: "Sua instituição não está habilitada para executar esse módulo ou procedimento". O módulo é contratado à parte; os atalhos de WhatsApp que existem são os botões ao lado de celulares (aluno/responsável), que abrem conversa.
- CSM: tela que só registra uma "solicitação local" pendente, sem integração.
- Recomendação: manter fora do escopo do clone; implementar apenas o link wa.me nos celulares, como o SAE faz.

## Backlog de implementação no CSM

Ordem sugerida: primeiro a base de dados (Pessoa, matrícula), depois a ficha e os painéis, que dependem dela. Itens das seções já analisadas:

| # | Item | Tela | Status hoje | Prioridade | Depende de |
| --- | --- | --- | --- | --- | --- |
| 1 | Entidade **Pessoa** (PF/PJ) com 4 abas e modal "Vincular/Consultar" reaproveitável | Alunos, Consulta Resp. | Ausente | Alta | — |
| 2 | Cadastro de Alunos em página com 7 abas, foto e auditoria | Alunos | Parcial (9 campos) | Alta | 1 |
| 3 | Matrícula completa: situações (47), resp. financeiro, padrão de pagamento, vendedor, grupo | Cursos do Aluno | Ausente | Alta | 1, cadastro de cursos |
| 4 | Corrigir padrão do filtro Situação para "Todos os Alunos" | Pesquisa de Alunos | Bug | Alta | — |
| 5 | Filtros faltantes (Interessados, Ano select, Usuário que inseriu, datas) e colunas da última matrícula + Detalhes por linha | Pesquisa de Alunos | Parcial | Média | 3 |
| 6 | Ficha do aluno na tela após Selecionar (somente leitura + cards dos responsáveis) | Alunos | Ausente | Alta | 1, 2 |
| 7 | Modal "Informações do Aluno" como componente comum (sem UUIDs) | Alunos, Consulta Resp. | Parcial | Média | 2 |
| 8 | Painéis: Relacionamento (CRM), Ocorrências, Documentos, Ficha Médica, Retirar Aluno, Cartão Ident. | Alunos | Ausente | Média | 6 |
| 9 | Página Cursos do Aluno + menu Opções (13 ações) | Alunos | Ausente | Média | 3 |
| 10 | Impressão da Ficha do Aluno (opção Diretor/Secretário) | Alunos | Ausente | Baixa | 2 |
| 11 | Importar dados do Irmão | Cadastro de Alunos | Ausente | Baixa | 1, 2 |
| 12 | Refazer Consulta de Responsáveis como consulta de vínculos | Consulta Resp. | Divergente | Média | 1, 3 |
| 13 | Refazer Ensalamento como numeração de chamada (gerar, manual, legenda, imprimir) | Ensalamento | Divergente | Média | 3 |

Itens de Lançamentos:

| # | Item | Tela | Status hoje | Prioridade | Depende de |
| --- | --- | --- | --- | --- | --- |
| 14 | Componente de grade de lançamento por turma (seleção Curso → Disciplina → período, edição em célula, marcação de alterado, Gravar em lote, legendas, -1 = zero) | Todas de Lançamentos | Ausente | Alta | 13, matriz curricular |
| 15 | Notas Parciais/Mensais com colunas por avaliação configurada, Recuperação, Dispensar Alunos, Imprimir | Notas | Divergente | Alta | 14, config. de avaliações |
| 16 | Exame/Rec. Final (Nota 1, Nota 2, Conselho de Classe) com Falta + Nota | Notas | Divergente | Média | 14 |
| 17 | Horário de aulas + geração de aulas; depois Faltas, Faltas por Data e Conteúdos Lecionados | Faltas/Conteúdos | Ausente | Média | horário (outro menu) |
| 18 | Parecer Descritivo com editor rich-text (512 KB) e Parecer Descritivo (Notas) por componente/frente | Ed. Infantil | Ausente | Média | 14 |
| 19 | Histórico Escolar e Histórico de Outras Escolas por aluno (cursos + notas finais) | Histórico | Ausente / incorreto | Média | 3, escolas |
| 20 | Ocorrências em lote com envio para área do aluno/app | Ocorrências | Ausente | Média | tipos de ocorrência |
| 21 | Mensagens do Boletim por aluno × disciplina × bimestre | Mensagens | Divergente | Baixa | 14 |
| 22 | Controle de permissão por funcionalidade (ex.: Progressão Parcial bloqueada para o perfil) | Geral | A verificar | Média | perfis |

Itens de Relatórios, CRM e WhatsApp:

| # | Item | Tela | Status hoje | Prioridade | Depende de |
| --- | --- | --- | --- | --- | --- |
| 23 | Componente único de tela de relatório (filtros configuráveis + PDF + modelo/fonte) | Relatórios | Parcial (tela genérica) | Baixa | cadastros e lançamentos |
| 24 | Módulo CRM: interessados (cadastro enxuto), cursos de interesse, contatos com retorno e situação, Meus Contatos | CRM | Ausente | Média | 1, cursos |
| 25 | Efetivação: converter interessado em aluno + switch "Incluir Alunos Interessados" na pesquisa | CRM / Alunos | Ausente | Média | 2, 24 |
| 26 | Link WhatsApp (wa.me) nos celulares de aluno e responsável | Geral | Ausente | Baixa | — |

Análise do menu Acadêmico concluída. Pendências que dependem de acesso: relatórios e Progressão Parcial bloqueados para o perfil usado, telas de faltas/conteúdos sem horário de aulas gerado e o critério do Gerar Sequência do Ensalamento.

## Não conformidades da análise

Itens do menu Acadêmico que **não puderam ser documentados por completo** no SAE. As causas são três: falta de permissão do perfil usado, falta de dados no ambiente e a regra de não gravar nada em produção.

| # | Item | Menu / tela | O que ficou sem registro | Motivo | Como resolver | Status |
| --- | --- | --- | --- | --- | --- | --- |
| NC-01 | 23 relatórios | Relatórios | Filtros e layout de: Ata de Resultados Finais; Histórico/Guia de Transferência; Alunos com Adaptação ou PP; Conteúdos Lecionados por Aluno; Relação de Alunos; Não Rematriculados; Tempo de Estudo; Colecionador de Canhoto; Conteúdos Lecionados; Diário de Classe (+ Progressão); Ocorrências Disciplinares; Estatísticas; Boletim de Avaliação (fechadas e parciais); Mapas por Bimestre, por Disciplina, de Médias Fechadas, de Notas; Mapão Geral (Bimestre e Semestre); Parecer Descritivo; Relação de Notas; Livro Ponto | Perfil sem permissão ("Você não tem acesso" ou volta à Home) | Liberar o perfil temporariamente ou obter PDFs de exemplo com a secretaria | Aberto |
| NC-02 | Gráficos › Curso Regular | Gráficos | Tela inteira | Perfil sem permissão | Liberar perfil ou captura de tela do usuário que acessa | Aberto |
| NC-03 | Progressão Parcial | Lançamentos › Notas | Fluxo de lançamento de adaptação/PP | Perfil sem permissão | Liberar perfil | Aberto |
| NC-04 | Faltas, Faltas por Data, Conteúdos Lecionados | Lançamentos | Grade com dados (colunas por aula, marcação de falta, campos do conteúdo) | Escola sem aulas geradas pelo horário do curso ("Não foram geradas aulas para este período") | Confirmar se a escola usa esse recurso; se sim, analisar o horário de aulas (outro menu) e uma turma que tenha aulas geradas | Aberto |
| NC-05 | Gerar Sequência / Sequência Manual | Ensalamento | Critério da numeração, se grava direto, valores da coluna Tipo, onde o Nº de chamada é usado | Testar exigiria gravar em produção | Perguntar à secretaria ou testar em ambiente de homologação do SAE, se houver | Aberto |
| NC-06 | Configuração das avaliações | Lançamentos › Notas Parciais | Origem das colunas (P.M., P.B., Sim.), pesos, cálculo de média e recuperação | Configurada em outro menu, fora do Acadêmico | Analisar no menu Manutenção | Aberto |
| NC-07 | Dispensar Alunos | Lançamentos › Notas Parciais | Conteúdo e efeito da dispensa | Não aberto para evitar alteração em produção | Perguntar à secretaria ou abrir com acompanhamento | Aberto |
| NC-08 | Aba Notas | Histórico de Outras Escolas | Grade de notas e formulário | Aluno consultado sem curso de outra escola | Consultar um aluno transferido que tenha histórico de outra escola | Aberto |
| NC-09 | Componentes e frentes | Parecer Descritivo (Notas) | Campos de conceito por componente curricular | Componentes sem conteúdo na turma consultada | Consultar outra turma de Educação Infantil com lançamentos | Aberto |
| NC-10 | CRM com dados | CRM – Gestão de Matrículas | Grades preenchidas, Meus Contatos, fluxo de efetivação (interessado → aluno), relatórios do CRM | Nenhum interessado cadastrado; testar efetivação exigiria gravar. (Meus Contatos foi visto depois: abre em nova aba "Gestão de relacionamentos – CRM" com período, Tipo {Cadastro, Retorno}, Situação {Todos, Andamento, Concluído}, Tipo {Todos, Externo, Interno}, Curso/Estrutura, "Somente meus contatos", total de contatos; grade Aluno, Contato (Data, Tipo, Anotações), Situação, Retorno (Data), Usuário) | Confirmar com a escola se o CRM é usado; se sim, observar com um interessado real | Aberto |
| NC-11 | Mensagens por WhatsApp | Acadêmico | Tela inteira | Módulo não habilitado para a instituição | Decidir se entra no escopo; se sim, documentação do fornecedor | Aberto |
| NC-12 | Validações ao gravar | Cadastro de Alunos, Matrícula, Pessoa | Campos obrigatórios, CPF duplicado, mensagens de erro, regras ao gravar | Exigiria gravar em produção | Testar em homologação ou levantar com usuários | Aberto |
| NC-13 | Excluir | Alunos, Matrícula, Responsáveis, painéis | Confirmação, bloqueios (ex.: aluno com financeiro), exclusão lógica ou física | Não executado para não apagar dados | Levantar com o fornecedor ou usuários | Aberto |
| NC-14 | Impressões | Ficha do Aluno, Imprimir das grades, Carteirinha | Layout dos PDFs gerados | Impressões não geradas | Gerar com acompanhamento ou obter PDFs de exemplo | Aberto |
