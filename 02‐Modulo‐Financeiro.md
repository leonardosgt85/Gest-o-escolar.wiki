# Módulo Financeiro — Análise SAE × CSM

Nov 7, 2026 · Bruno

## Visão geral

O menu Financeiro do SAE tem 11 entradas e cerca de 40 telas; o CSM replica o menu, mas quase tudo mostra "Fluxo ainda não implementado" — as exceções são telas de demonstração (Abertura de Caixas e uma lista de cobranças usada em Gerar Boletos e Consultar Boletos), telas genéricas de relatório e "solicitações locais" (Retorno de API, WhatsApp). O perfil usado na análise **não tem acesso a 19 telas** do Financeiro, incluindo Movimentação Financeira e Abertura de Caixas.

| Item | Rota SAE | Subitens | Acesso com o perfil | CSM (conferido tela a tela) |
| --- | --- | --- | --- | --- |
| Baixa de Pagamentos | /BaixaPorAluno, /BaixaPorResponsavel | Por Alunos, Por Responsável | Sim (sem caixa aberto) | Não implementado (ambos) |
| Contas a Pagar | /CompromissosFinanceiros | — | Sim | Não implementado |
| Boletos / Convênio Bancário | várias | Baixa Automática; Cadastro de Convênio; Gerar Boletos por Aluno; Gerar Boletos por Responsável; Consultar Boletos; Gerar Remessa; Gerenciar Transferências; Consulta Retorno de API Banco | Parcial (sem acesso a Convênio e Gerar por Aluno; Gerar Remessa sem rota no menu) | Gerar por Aluno, Gerar por Responsável e Consultar abrem a mesma lista demo de cobranças; Retorno de API = "solicitação local"; Baixa Automática, Convênio, Remessa e Transferências não implementados |
| Movimentação Financeira | /MovimentacaoFinanceira | — | Não | Não implementado |
| Notas Fiscais de Serviços | várias | Configurações; Eventos/Serviços Prestados; Notas Fiscais ("em desenvolvimento" no próprio SAE) | Não | Não implementado |
| Abertura de Caixas | /CaixaManutencao | — | Não | CRUD demo (Descrição, Tipo, Saldo inicial) |
| Relatórios | várias | 19 relatórios + Outros + Integrações | Parcial | Tela genérica de relatório |
| Gráficos | /GrafAlunoCursoRegular | — | Não | Tela genérica de relatório |
| Ações de Cobrança | várias | Régua de Cobrança; Dashboard de Cobrança (sem rota no menu); Gestão Inadimplência Mensal e Anual; Enviar E-mail de Cobrança | Só Enviar E-mail | Régua e E-mail não implementados; Gestão de Inadimplência = tela genérica de relatório |
| Mensagens por WhatsApp | /MensagemWpp | — | Módulo não habilitado | Solicitação local |
| Outros | /ConsultaCheques, /GerenciamentoRecebimentoCartao | Consulta Cheque; Gerenciar Recebimentos Cartão | Não | Não implementado |

Conceitos centrais do domínio: **parcela/dívida** (gerada pela matrícula a partir do Padrão de Pagamentos), **evento** (Mensalidade, Apostilas, Diferença, Parcelamento, Uniforme), **caixa** (precisa estar aberto para baixar), **convênio bancário** (boleto, remessa, retorno e API) e **ocorrência de cobrança** da parcela.

## Baixa de Pagamentos (tela central)

É a tela de recebimento da secretaria/tesouraria: escolhe-se o caixa e o aluno (ou responsável) e vê-se todas as parcelas, com baixa, edição, recibo e extrato. **O botão Financeiro da ficha do aluno abre outra tela, Financeiro do Aluno (ver abaixo)**. No CSM: não implementado.

### Fluxo — Por Alunos

1. Ao entrar abre **Pesquisa Caixa – Selecione um caixa**: checkbox "Mostrar somente caixas abertos" (marcado), itens por página, filtro rápido; grade Código, Descrição, Abertura, Agência, Conta, Situação, Aberto por, Operador, Vistoriado por; legenda Aberto (azul), Fechado (laranja), Vistoriado (roxo). O perfil usado não tinha caixas.
2. Tela: campos **Selecione um caixa** (lookup + botão trocar) e **Aluno(a)** (Pesquisa de Alunos padrão). Botões: **Baixa de Pagamentos** (habilita só com caixa aberto), **Editar Parcela**, **Imprimir Recibo**, **Opções** (Extrato, Ocorrências de Cobrança, Baixa por responsável, Excluir Baixa).
3. Ao escolher o aluno, carrega a grade de parcelas com checkbox **Somente Parcelas em Aberto** (marcado).
4. Usuário seleciona parcela(s) e clica Baixa de Pagamentos (fluxo de baixa não observado — ver não conformidades).

Grade de parcelas: Vencimento, Curso, Fase, Evento, Parcela, Valor, Juros, Multa, Outros, Desconto, % Desconto, Prazo (do desconto, em dias), Total, Data de Pagamento, Último Boleto Impresso, Status Parcela, Ocorrência, Ações, Nº Contrato, NFS-e. Juros e multa são calculados até a data atual. Rodapé com **Total Vencido** e **Total a Vencer**. Legenda de cores: Pagos, Vencidos, A Vencer, Ag. de Cobrança, Dívida Prescrita, SPC/Serasa, Jurídico.

Ações por linha: botão **Gerar Boleto** e menu com **Gerar URL de Pagamento** e **Exibir Informações**. Cada linha tem checkbox para seleção múltipla. As colunas Info e NFS-e ficam ocultas na grade.

### Editar Parcela (modal)

- Aba **Informações da Parcela**: Evento {Apostilas, Diferença, Mensalidade, Parcelamento, Uniforme}, Vencimento Inicial, Parcela (número), Valor, Juros, Multa, Desconto, Tipo Desc. {R$, %}, Prazo de Desconto (dias antes do vencimento, com ajuda "i"), Observação. Juros/multa/vencimento ficam somente leitura.
- Aba **Ocorrências da Parcela**: Ocorrência {Normal, Ag. de cobrança, Jurídico, Não Imprimir Boleto, Não Sair Ag. de Cobrança, Pend. Regularização, Prescrito, SPC/Serasa}, Data da Ocorrência, Obs. da Ocorrência. A ocorrência define a cor da linha e se o boleto é impresso.

### Extrato (modal)

Data Inicial/Final, Curso, Evento, Ano do Curso, Tipo {Pagamentos no Período, Débitos no Período, Ficha Financeira}, modo {Extrato, Declaração de Crédito (Imposto de Renda)}, Exibir mensagem de total quitação, Unidade/Empresa, Exibir assinatura do tesoureiro; Imprimir (PDF).

### Por Responsável

Mesma tela, trocando Aluno por **Responsável Financeiro** (modal Pessoa: Código, Nome, CPF, E-mail). Conferido com um responsável de dois filhos: a grade junta as parcelas dos dois alunos, com a coluna **Aluno(a)** (código e nome) no início e checkbox por linha para baixar várias de uma vez. Não tem as colunas % Desconto, Status, Ocorrência nem o menu Opções. Rodapé com Total Vencido e Total a Vencer da família; legenda Pagos, Vencidos, A Vencer, Ag. Cobrança, SPC/Serasa, Jurídico.

### Financeiro do Aluno (botão Financeiro da ficha)

Tela própria (/FinanceiroAluno), voltada a **manter** as parcelas, não a receber: título "Financeiro do Aluno", aluno no topo e Voltar.

- Botões: **Inserir Eventos**, Editar Parcela, Excluir Parcela, **Opções** e Baixa de Pagamentos (leva à tela de baixa).
- Opções: Altera Vencimento, Contrato de Matrícula, Editar Ocorrência, Excluir Parcelamento, Extrato, Inserir Desconto, Itens Parcelados, Observação Financeira, Ocorrências de Cobrança, Parcelamento de Dívida, Ver Itens Excluídos, Baixa por responsável.
- Grade igual à da baixa (Somente Parcelas em Aberto, itens por página, filtro rápido, totais e legendas), com ações por linha Gerar Boleto, Gerar URL de Pagamento e Exibir Informações.
- Modal **Inserir Eventos** (evento avulso): Tipo (Evento Avulso), Curso, Evento {Apostilas, Diferença, Mensalidade, Parcelamento, Uniforme}, Vencimento Inicial, Tipo de Vencimento (ex.: todo dia N), Parcela Inicial e Final, Valor, Grupo de Desconto {Pontualidade, Pontualidade até dia 20}, Desconto, Tipo de Desconto {R$, %}, Prazo de Desconto; Inserir.
- Existe ainda uma janela "Pagamentos recorrentes" no código do SAE, não exposta nesta tela.

Opções do Financeiro do Aluno, uma a uma:

| Opção | O que abre | Campos e ações |
| --- | --- | --- |
| Altera Vencimento; Inserir Desconto; Parcelamento de Dívida | — | sem acesso com o perfil (NF-11) |
| Contrato de Matrícula; Excluir Parcelamento | — | não aberto para não gerar ou excluir nada (NF-12) |
| Editar Ocorrência | modal | Ocorrência {Normal, Ag. de cobrança, Jurídico, Não Imprimir Boleto, Não Sair Ag. de Cobrança, Pend. Regularização, Prescrito, SPC/Serasa}, Data, Observação; **Repetir para todas as parcelas em aberto** com escopo {Todos os eventos, Somente Mensalidades}; Gravar |
| Extrato | modal Extrato Débito/Crédito | mesmos campos do Extrato da tela de baixa |
| Itens Parcelados | nada visível na parcela comum testada (NF-13) | — |
| Observação Financeira | modal | texto livre do financeiro do aluno; Voltar |
| Ocorrências de Cobrança | modal com histórico | topo: Aluno, E-mail; Novo/Editar/Excluir, Contatos Cadastrais; grade Código, Data e Hora do Contato, Ocorrência, Nome Contato, Descrição, Data e Hora de Retorno, Usuário |
| Ver Itens Excluídos | modal "N itens excluídos" | grade Código, Aluno, Curso, Parcela, Data Exclusão, Vencimento, Evento, Valor Original, Usuário, **Motivo**, Complemento; Imprimir (auditoria de exclusão) |
| Baixa por responsável | tela Baixa por Responsável | — |

Novo contato de cobrança (Ocorrências de Cobrança › Novo): cabeçalho com telefones e e-mails do aluno, do responsável financeiro, do pai e da mãe; Data, Hora, Nome Contato, Ocorrência {Envio de E-mail, Envio de Carta de Cobrança, Contato de Cobrança, Envio de Boleto, Tentativa de contato}, Descrição (resumo), Retornar em + Hora, Descrição de Retorno, Detalhamento; Gravar.

**Exibir Informações** (ação da linha) abre "Informações da Parcela" com 5 abas, toda em consulta:

- Informações da Parcela: aluno, curso, vencimento, emissão, parcela, evento, usuário que inseriu, valor, juros, atualização monetária, multa, desconto, outros, total, ocorrência (data e observação), agência de cobrança.
- Descontos de Pontualidade: desconto especial, prazo em dias e até 5 faixas "pagamento até / desconto de".
- Informações sobre Boleto: último boleto, situação {Normal, Cancelado}, convênio, remessa {Não Registrada, Registrar, Registrado} e situação no banco {Não processado, Confirmado, Rejeitado, Baixado, Devolvido}, banco, gerado por/em, dados do responsável.
- Informações sobre a Baixa: código, origem, data do pagamento, tipo de pagamento, caixa, operador.
- NFS-e: data de envio, nº RPS, nº NFS-e, lote, descrição.

## Demais telas operacionais

### Contas a Pagar

Filtros: Fornecedor (lookup), Unidade/Empresa (lookup), Lcto., Vencimento Inicial/Final (padrão: hoje − 10 a hoje + 10 dias), Situação {Todos, Em Aberto, Pago}, Ordem {Vencimento, Emissão, Pagamento}, Paginar Tabela; Pesquisar.

Botões: **Inserir Parcelas**, Editar, Excluir, **Baixa**, Imprimir, Gráfico, Opções {Excluir Baixa, Rateio, Recibo}. Grade: Lcto., Fornecedor, Tipo, Nº Docto, Parcela, Emissão, Vcto., Pagamento, Valor, Juros, Multa, Desconto, Total, Info; legenda Pago / Vencido / A Vencer.

Modal **Gerar Parcelas** (Inserir): Fornecedor, Documento (lookup de tipo), Nº Documento, Vencimento Inicial, Parcela Inicial e Final, Modelo de Parcelamento {30 dias comerciais, Mesmo dia do vencimento inicial}, Conta do Plano (ex.: 01.01.13 – Despesas Diversas), Unidade/Empresa, Centro de Custo {Administrativo, Cursos Livres, Profissionalizantes, EJA Fundamental, EJA Médio, Ed. Infantil, Fund. 1–5, Fund. 6–9, Ensino Médio}, Título em {Carteira, Banco, Outros}, Emissão, Valor, Observações, Rateio; Gerar Parcelas.

Modal **Editar Conta a Pagar – Lcto. N**: Fornecedor, Tipo Documento (ex.: Boletos), Nº Docto, Parcela (ex.: 16/60), Título em, Data de Emissão, Data de Vencimento, Valor, Desconto, Total (calculado), Observações; Gravar.

Na grade, a coluna Info tem dois botões por linha (anexos e informações) e o rodapé mostra Vencido, Pago e A vencer. **Gráfico** abre em nova aba "Gráfico de Contas a Pagar": barras de valor por faixa de dias até o vencimento (Hoje, +7, 8–14, 15–21, 22–30, 31–60, 61–90, 91–120, 121–150).

Botões da coluna Info: **anexos** abre "Arquivos – Compromisso N" (Anexar Arquivo; grade Inserido em, Arquivo, Título, Extensão, Tamanho, Opções); **informações** abre "Informações do compromisso" (Fornecedor, Conta do Plano, Tipo e Nº do documento, Parcela, Título em, Emissão, Vencimento, Valor, Desconto, Juros, Multa, Total, Rateio).

### Boletos / Convênio Bancário

| Tela | Filtros e campos | Resultado (colunas) | Ações |
| --- | --- | --- | --- |
| Baixa Automática | Abas Arquivos de Retorno Bancário, Impressão de Crédito de Retorno (Convênio, Nº do Boleto, período, datas por {Pagamento, Crédito}, "Sair apenas registros não baixados", "Destacar diferença") e Baixa Automática (Convênio, período, datas por {Pagamento, Crédito}, botão Processar Baixas). Na primeira aba: Convênio Padrão, arquivo de retorno (upload), "Após a leitura do arquivo, realizar baixa automática", "Mostrar últimos 30 arquivos", Data Envio De/Até | Id, Nome Arquivo, Data Envio, Enviado Por, Data de Leitura, Lido Por, Convênio, Boletos Baixados, Observação, Ação; legenda gerou / não gerou crédito de retorno | Enviar Arquivo, Listar Arquivos lidos |
| Gerar Boletos agrupado por Responsável | Vencimento Inicial/Final (padrão: hoje a +30 dias), Convênio, Responsável, Evento, Somente parcelas sem boleto, Somente letivos | não exibido: ao pesquisar, "O convênio não está homologado, favor escolher outro convênio" | Pesquisar, Gerar Boletos |
| Consultar Boletos ("Pesquisa de Boletos Impressos") | Filtrar data por {Vencimento, Emissão}, período, Nº Boleto, Nível, Curso, Convênio, Unidade/Empresa, Aluno, Situação {Normal, Cancelado}, Não listar cancelados, Por responsável, Não listar pagos, Somente sem remessa ou não confirmadas; Ordem {Vencimento, Emissão, Boleto, Aluno, Curso} | checkbox, Nº Boleto, Emissão, Vencimento, Pagamento, Valor até vencimento, Valor após vencimento, Situação Boleto, Convênio, Banco, Curso, Aluno, Remessa (Situação, Data, Situação no Banco), Info; legenda Cancelado / Já pago. Nenhum boleto na última semana | Pesquisar, Imprimir Lista, Imprimir Boletos, Cancelar Boletos |
| Gerenciar Transferências | Data do movimento (obrigatória), Todos os convênios / Apenas o atual | Data Movimento, Total do dia, Código Convênio, Caixa Origem, Banco, Nome Convênio, Banco a transferir; legenda "Já transferido, não pode fazer nova transferência" | Pesquisar, Transferir para Caixa |
| Consulta Retorno de API Banco | Período (padrão: ontem a hoje), Banco {Banco do Brasil, Santander, Itaú, Sicredi, Sicoob, Asaas, Iugu, Isaac, EducBank}, Status, Escola | checkbox, Data Ação, Escola, Banco, Reprocessado, Data do Reprocessamento, Ações; legenda N, N2 (não encontrou parcela), N3 (já estava baixado), S (reprocessou e baixou) | Pesquisar, Reprocessar |
| Cadastro de Convênio; Gerar Boletos por Aluno | sem acesso | — | — |
| Gerar Remessa | item de menu sem rota | — | — |

**Achado importante:** o único convênio da escola ("1 – Convênio Escola") não está homologado e não há boletos recentes. Tudo indica que a escola **não emite boleto pelo SAE** hoje; a prioridade dos itens de boleto no CSM deve ser confirmada com a tesouraria.

Fluxo de cobrança bancária: matrícula gera parcelas → gerar boletos (por aluno ou família) → remessa ou API → retorno (arquivo ou webhook) baixa a parcela → transferência do convênio para o caixa.

### Ações de Cobrança

- **Enviar E-mail de Cobrança**: Vencimento inicial/final da parcela, Nível de Ensino, Curso, Aluno, Modelo {Aviso de Cobrança, Aviso de Vencimento}, Mostrar total, Agrupar mesmo nº de boleto; Listar Parcelas → marcar → Enviar e-mail para selecionados.
- Régua de Cobrança, Dashboard de Cobrança, Gestão de Inadimplência (mensal e anual): sem acesso.

### Sem acesso com o perfil usado

Movimentação Financeira, Abertura de Caixas, Notas Fiscais de Serviços (Configurações, Eventos/Serviços; a tela de notas está "em desenvolvimento" no próprio SAE), Consulta Cheque, Gerenciar Recebimentos Cartão, Gráficos e WhatsApp (módulo não habilitado).

## Relatórios do Financeiro (visão resumida)

19 relatórios; 7 sem acesso com o perfil usado. Mesmo padrão do Acadêmico: página de filtros + Imprimir em PDF, modelos 1 e 2 vias / bobina. No CSM, tela genérica.

| Relatório | Filtros principais no SAE |
| --- | --- |
| Alunos com Desconto | período, Curso, Grupo de Alunos, Nível, Série, Ocorrências, Evento, Sistema, Filtro de Pagamento, Unidade, Grupo de Desconto |
| Contatos de Cobrança | Datas, Ocorrência, Usuário, Aluno, Data Contato/Retorno, Modelo {Completo, Resumo, Por Aluno}, Situação {Todos, Aberto, Concluídos} |
| Inadimplentes | Data de/até, Aluno, Eventos, Cursos, Grupo, Alunos cursando em, Ocorrência, Nível de Ensino e de Curso, Unidade/Empresa |
| Mapa de Recebimento | Curso, Evento, Unidade, Curso Regular / Livres e Técnicos, Datas, Mostrar data de pagamento, Agrupar por curso |
| Mapa de Recebimento por Competência | Curso, Evento, tipo de curso, Unidade |
| Posição Financeira | Ano, Unidade, tipo de curso, cursos do ano / em andamento / com financeiro, Somente mensalidades, cálculos |
| Recebimentos por Cartão | período, Administradora, Bandeira, Tipo de operação, filtrar por data de crédito ou de venda |
| Recibos/Carnês para Recebimentos | Datas, Aluno, Eventos, Cursos, Grupo, Ocorrência, Mostrar mensagens, Ordenação |
| Relação de Caixas e Bancos | Abertura inicial/final, Totalizar saldo até, Operador, Situação {Todos, Aberto, Fechado} |
| Cheques Recebidos | período, Considerar data de {Emissão, Vencimento}, Tipos, Número, Operador, Curso, Aluno, Modelo |
| Relação de Exclusões | período, Aluno, Usuário que excluiu (auditoria de dívidas excluídas) |
| Carta de Cobrança | Datas, Curso, Modelo da carta, Aluno, Eventos, Contratos |
| Extrato Débito/Crédito; Previsão de Recebimentos (+ Fluxo); Recebimentos por Data; Movimentação para Conferência; Vendas por Usuário; PagSeguro UOL | sem acesso |

Prioridade sugerida no CSM: Inadimplentes, Mapa de Recebimento, Recibos/Carnês, Relação de Caixas e Alunos com Desconto.

## Backlog de implementação no CSM

Ordem sugerida: modelo de parcelas e caixa primeiro; boletos e cobrança depois. Depende do Acadêmico (matrícula com Padrão de Pagamentos e Resp. Financeiro).

| # | Item | Tela | Status hoje | Prioridade | Depende de |
| --- | --- | --- | --- | --- | --- |
| F1 | Modelo de dívida/parcela: evento, vencimento, valor, desconto (R$/% e prazo), juros e multa calculados, ocorrência, status, contrato | Base | Ausente | Alta | Matrícula (Acadêmico #3) |
| F2 | Cadastro de eventos financeiros e Padrão de Pagamentos (geração de parcelas na matrícula) | Base | Ausente | Alta | F1 |
| F3 | Caixas: abertura, fechamento, vistoria, operador; seleção de caixa aberto | Abertura de Caixas | Demo (CRUD simples) | Alta | — |
| F4 | Baixa de Pagamentos por aluno e por responsável (grade, totais, legendas, Somente em aberto) | Baixa | Ausente | Alta | F1, F3 |
| F5 | Editar Parcela (informações + ocorrências de cobrança) | Baixa | Ausente | Alta | F1 |
| F6 | Recibo e Extrato (inclui Declaração para IR) | Baixa | Ausente | Média | F4 |
| F7 | Contas a Pagar: fornecedores, gerar parcelas, baixa, rateio, plano de contas, centro de custo | Contas a Pagar | Ausente | Média | F3 |
| F8 | Boletos: convênio bancário, geração (aluno/família), consulta, cancelamento, impressão — confirmar uso, pois o convênio da escola não está homologado | Boletos | Demo | Média | F1, convênio |
| F9 | Retorno bancário (arquivo e API/webhook) com baixa automática e transferência para caixa | Boletos | Ausente | Média | F8 |
| F10 | E-mail de cobrança / aviso de vencimento | Ações de Cobrança | Ausente | Baixa | F1 |
| F11 | Relatórios financeiros pelo componente único de relatório | Relatórios | Tela genérica | Baixa | F1–F4 |
| F12 | Movimentação Financeira, NFS-e, cheques, cartão, régua de cobrança | várias | Ausente | A definir | análise pendente (sem acesso) |

## Não conformidades da análise

O Financeiro teve **mais lacunas que o Acadêmico**: o perfil usado não acessa 19 telas, não há caixa aberto para ele, e toda operação financeira (baixa, geração, cancelamento, envio) alteraria dados de produção.

| # | Item | Menu / tela | O que ficou sem registro | Motivo | Como resolver | Status |
| --- | --- | --- | --- | --- | --- | --- |
| NF-01 | Fluxo da baixa | Baixa de Pagamentos | Modal de baixa: formas de pagamento, troco, baixa parcial, desconto/juros na hora, recibo gerado | Nenhum caixa aberto para o perfil; executar baixaria parcela real | Acompanhar uma baixa feita pela tesouraria ou usar homologação | Aberto |
| NF-02 | Excluir Baixa e Imprimir Recibo (Ocorrências de Cobrança já documentada) | Baixa de Pagamentos | Telas e regras | Operações que alteram ou geram documentos | Levantar com a tesouraria | Aberto |
| NF-03 | Movimentação Financeira e Abertura de Caixas | Financeiro | Telas inteiras | Perfil sem permissão | Liberar perfil ou acompanhar usuário da tesouraria | Aberto |
| NF-04 | Cadastro de Convênio, Gerar Boletos por Aluno, Gerar Remessa | Boletos | Campos do convênio, geração individual, layout de remessa | Sem permissão; Gerar Remessa e Dashboard de Cobrança sem rota no menu | Liberar perfil; confirmar se a escola usa remessa ou API | Aberto |
| NF-05 | Geração e cancelamento de boletos; Transferir para caixa; Enviar arquivo de retorno | Boletos | Resultado das ações e grades com dados | Executar alteraria dados bancários reais; além disso o convênio da escola não está homologado e não há boletos recentes | Homologação ou acompanhamento | Aberto |
| NF-06 | Baixa, Rateio, Excluir Baixa e Recibo | Contas a Pagar | Modais e regras | Alterariam dados | Homologação ou acompanhamento | Aberto |
| NF-07 | Notas Fiscais de Serviços | Financeiro | Configuração, eventos/serviços e emissão | Sem permissão; tela de notas "em desenvolvimento" no próprio SAE | Decidir se entra no escopo | Aberto |
| NF-08 | Régua de Cobrança, Dashboard de Cobrança, Gestão de Inadimplência | Ações de Cobrança | Telas inteiras | Sem permissão | Liberar perfil | Aberto |
| NF-09 | Consulta Cheque, Recebimentos Cartão, Gráficos, WhatsApp | Outros | Telas inteiras | Sem permissão; WhatsApp não habilitado | Liberar perfil / decidir escopo | Aberto |
| NF-10 | 7 relatórios | Relatórios | Extrato Débito/Crédito, Previsão de Recebimentos (+ Fluxo), Recebimentos por Data, Movimentação para Conferência, Vendas por Usuário, PagSeguro | Sem permissão | Liberar perfil ou PDFs de exemplo | Aberto |
| NF-11 | Altera Vencimento, Inserir Desconto, Parcelamento de Dívida | Financeiro do Aluno › Opções | Telas e regras (como altera vencimento, regras de desconto, como renegocia a dívida) | Perfil sem permissão ("Você não tem acesso a esta funcionalidade") | Liberar perfil ou acompanhar a tesouraria | Aberto |
| NF-12 | Excluir Parcelamento, Contrato de Matrícula, Gerar URL de Pagamento | Financeiro do Aluno | Telas, confirmações e documento/link gerados | Não abertos: podem excluir dados, gerar contrato ou criar link de pagamento real | Homologação ou acompanhamento da tesouraria | Aberto |
| NF-13 | Itens Parcelados | Financeiro do Aluno › Opções | Conteúdo da tela | Não fez nada na parcela testada (mensalidade comum); só deve funcionar em parcela de parcelamento | Consultar um aluno com dívida parcelada | Aberto |
| NF-14 | Processar Baixas e Impressão de Crédito de Retorno | Boletos › Baixa Automática | Resultado do processamento e grade do relatório de crédito | Processar baixaria parcelas reais; convênio não homologado e sem arquivos | Confirmar se a escola usa retorno bancário | Aberto |
| NF-15 | Gravar ocorrência de cobrança, Editar Ocorrência em lote, Anexar arquivo | Financeiro do Aluno; Contas a Pagar | Validações e efeito ao gravar (ex.: aplicar ocorrência a todas as parcelas em aberto) | Alterariam dados de produção | Homologação ou levantar com a tesouraria | Aberto |
