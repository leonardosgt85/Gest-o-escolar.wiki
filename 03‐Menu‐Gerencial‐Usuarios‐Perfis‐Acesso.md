# Menu Gerencial — Usuários, Perfis e Acesso (SAE × CSM)

Nov 7, 2026 · Bruno

## Visão geral

No SAE o controle de acesso tem **três camadas**: Habilitações (módulos contratados pela escola), Grupo de Permissão (cerca de 150 permissões por funcionalidade, com horário de acesso) e Usuário (nível, grupo e permissões individuais extras). No CSM, Usuários, Grupo de Permissão, Habilitações e Mensagens de Login mostram "Fluxo ainda não implementado"; existe só o login de demonstração ("Admin de demonstração – Administrador").

Escopo combinado: só o que importa para o sistema (usuários, grupos, perfis e acesso). Os demais itens do Gerencial foram apenas listados.

| Item do Gerencial | Rota SAE | Nesta análise |
| --- | --- | --- |
| Usuários | /Usuarios | Sim |
| Grupo de Permissão | /GrupoPermissao | Sim |
| Configurações › Habilitações | /Habilitacoes | Sim (decide quais módulos e menus existem) |
| Cadastro de Mensagens de Login | /CadastroDeMensagensDeLogin | Sim, superficial |
| Mantenedoras e Unidades/Empresas | /Mantenedoras | Citado (escopo multiunidade do usuário) |
| Relatórios › Monitoramento | /Monitoramento | Sem acesso |
| Configurações › Gerais e Upload; Configurações de Notas; Calendário de Eventos; Integração com Catracas; Contratos e Modelos; Fornecedores; Upload de Arquivos; demais Relatórios (financeiro/contábil); SMS Fast; Grupo de Conversa | várias | Fora do escopo (só listados) |

## Usuários

Lista simples com edição em modal; não há botão Excluir (usuário é inativado). O login é o e-mail.

### Tela de lista

- Botões **Novo** e **Editar**; checkbox **Somente ativos** (marcado); filtro rápido Pesquisar.
- Grade: Código, Nome Completo, E-mail (para entrar no Mhund), Cargo, Nível, Situação, **Grupo de Permissão** (com ícone "i" que abre as permissões do grupo em modo consulta), Último Acesso (data e hora).
- Hoje: 7 usuários ativos, níveis Administrador, Adm. Financeiro, Adm. Pedagógico e Usuário; grupos Direção, Coordenação e secretaria.

### Modal Editar/Novo Usuário (4 abas)

| Aba | Campos (opções entre chaves) |
| --- | --- |
| Dados cadastrais | Nome Completo; **Nível** {Administrador, Adm. Financeiro, Adm. Pedagógico, Usuário}; **E-mail / Login**; Senha; **Situação** {Ativo, Inativo}; **Grupo de Permissão** (lookup + limpar); Cargo; **Data limite para utilização** (acesso expira); % Comissão s/ vendas de cursos; Setor; foto (Inserir Fotos) |
| Outras Informações | Permissões individuais {Não, Sim}: Professus – Configurações e Gerenciador; Acessa Cobrança; Faz distribuição de Carteira; Acessa Cantinne; Acessa NFS-e; Exporta Relatórios para Excel; Acessa Presença On-line; **Acessa apenas IPs válidos**; Acessa chat de usuários. Botões Login Desktop e Editar Login |
| Cantinne | Cadastra novos clientes; Insere limite no cartão {Não, Apenas para alunos, Para todos}; Cadastra novas carteirinhas; Acessa Cantinne Totem |
| Protocolo | Acessa Solicitação de Protocolo; Cadastra Solicitação; Serviços Visualização; Serviços Manutenção |

Rodapé: Gravar, Fechar. Algumas opções aparecem só como "Não" quando o módulo não está habilitado para a escola (ex.: Cantinne, NFS-e, Presença On-line).

### Regras de acesso observadas

- **Acesso efetivo = Habilitação da escola ∩ Grupo de Permissão ∩ extras do usuário.** Algumas permissões do grupo têm a opção "Respeitar as habilitações que estão no cadastro do usuário".
- Funcionalidade negada mostra o alerta "Você não tem acesso a esta funcionalidade" (ou volta à Home); módulo não contratado mostra "Sua instituição não está habilitada para executar esse módulo". O menu continua exibindo os itens bloqueados.
- Cabeçalho mostra código e nome do usuário, Nível, ano letivo e um contador de **tempo de sessão** (40 min, reinicia a cada ação).

## Grupos de permissão, perfis e habilitações

O Grupo de Permissão é o **perfil** do SAE: cada usuário tem um grupo, e o grupo define cerca de 150 permissões organizadas em abas por módulo, mais janelas de horário de acesso.

### Tela de lista

Botões Novo, Editar, Excluir, **Duplicar Permissão** (cria um grupo a partir de outro) e Imprimir. Grade: Código, Nome, Ações {Exibir Informações (permissões em modo consulta), Ver usuários (modal com Código, Nome, E-mail, Nível, Situação, Último Acesso)}. Grupos atuais: Tesouraria, Professores, Coordenação, Secretaria, Direção, Consultor e "secretaria" (duplicado em minúsculas).

### Cadastro do grupo (página própria)

Cabeçalho: **Nome Grupo** e "Permitir vincular este grupo ao perfil de usuários" {Todos, Apenas usuários nível avançado}. Abaixo, abas; cada permissão é um select. Valores que negam aparecem **em vermelho**, os que liberam em azul — dá para ler o perfil de relance. Rodapé Voltar e Gravar.

Tipos de valor usados:

| Tipo | Valores |
| --- | --- |
| Binário (maioria) | Não, Sim |
| Nível de acesso a tela | Manutenção, Apenas Consulta, Não Acessa |
| Inclusão | Adiciona e Altera, Apenas Adiciona, Não adiciona |
| Específicos | Matrícula nova {nova simulação / só trocar vencimento / só trocar grupo de desconto e vencimento}; Abertura de caixas {todos os tipos de movimentação / só diária / Não}; Boletos {Todos / Por aluno e curso / Por aluno / Não}; Protocolo {Não acessa / Respeitar habilitações do usuário} |

### Inventário de permissões por aba

| Aba (sub-aba) | Qtde | Permissões |
| --- | --- | --- |
| Acadêmico (Cadastros, Tabelas/Referências, Relatórios) | 55 | Cadastro de professores; Cadastro de Cursos (nível); Cursos pela estrutura (inclusão); Cadastro de Interessados; Lança ocorrências; Altera situação acadêmica; Exclui matrícula; Visualiza professores de outra unidade; Tela de Alunos (nível); Cadastra / Altera / Exclui alunos; Lança documentos (nível); Ficha médica (nível); Lançamento de Notas; Lança Conteúdos; Ensalamento; Parecer descritivo/Ocorrências; Controle de Faltas; Escolas; Calendário Escolar (nível); Grupo de Alunos; Série e Níveis; Componentes Curriculares; Cadastra Ocorrências (nível); Origens; Conceitos; Horário de Aula (nível); Documentos (nível); Transferência entre unidades (nível); Notas de histórico (nível); Área de Conhecimento (nível); Contratos e Modelos (nível); um item por relatório (Relação de Notas, Boletins, Atas, Histórico/Guia, Mapas, Parecer, Canhoto, Diário, Conteúdos, Ocorrências, Estatísticas, Gráficos, Livro Ponto, Relação de Alunos, Relatórios Personalizados); Adaptação/PP; Alunos não matriculados; Rematriculados e novos; Edita histórico antes de imprimir |
| Financeiro (Cadastros, Tabelas/Referência, Relatórios) | 54 | Pagamentos; Baixa de Pagamentos; Compromisso; Cadastra eventos; Baixa Automática; Remessa; Boletos/terceirizada; Calcula juros e multa; Consulta Cheque; Altera Vencimento; Altera Valor; Baixa em contas a pagar; Plano de Contas; Convênio; Gera Boletos; Parcelamento de Cobrança; Matrículas novas (simulação); Cargos e salários; Padrão de pagamentos; Inserir / Excluir eventos do aluno; Tipo de Documentos; Movimentação Financeira; Automação financeira; Desvincular Agência; Exclui / Altera Baixas; Altera Descontos; Altera Juros/Multas; Abertura de Caixas (tipo); Caixas fechados precisam de vistoria; Fecha Caixas; Vê / fecha / rateia caixa de outros usuários; Vistoria; Altera data de abertura de caixa; Observação financeira; Extratos; Inadimplentes (geral e mês); Recebimentos por data; Previsão; Mensalidades; Recibo; Demais relatórios; Boletos (escopo); Relatórios gerenciais; Auditoria de caixas; Relatórios personalizados; Análises e resultados; Fluxo de caixa; Contas restritas em DRE |
| Horários de Acesso | — | Janelas "entre X e Y" para Segunda a Sexta, Sábado, Domingo e Feriado (horário de Brasília; em branco = liberado) |
| Professus | 4 | Menu Professus; Calendário de Eventos; Habilitar Professores; Altera data limite para lançamentos |
| Estoque / Outros | 5 | Cadastro de Estoque; Entrada; Saída; Fatura Vendas; Cadastro de Patrimônio |
| Diversos | 14 | Upload de arquivos; Inicia conversas WhatsApp; Configurações gerais; Mantenedoras e Unidades; **Cadastro de Usuários**; **Grupo de Permissão**; Serviço de protocolo; ProfessusMais; Protocolo; Orçamento; Gerar senha do dia; Comunicação Interna (acessa / insere); Avisos gerais por WhatsApp |
| Professus APP | 6 | Eventos Kids; Agenda Kids; Menu Professus App; Envia e-mail com senha; Configurações do chat; Mensagens |
| Dashboard | 2 | Dashboard Financeiro; Dashboard Pedagógico |

### Habilitações (módulos da escola)

Tela de consulta (sem botão Gravar; controlada pelo fornecedor), 53 chaves em 3 abas. Ativas hoje: Pedagógico — Cursos Regulares, Professus, EAD, Fórum EAD, Chat de usuários; Financeiro — Usa Financeiro, Cobritt; Outros — Cobra valores de serviço, Patrimônio. Inativas, entre outras: Matrícula/Rematrícula Web, Integração de Boletos, Automação Financeira, NFS-e, WhatsApp, Cantinne, Protocolo, Assinatura digital. Botão "Acessar / habilitar rede de escolas". **Isso explica várias telas bloqueadas do Financeiro e do Acadêmico.**

### Mensagens de Login e Unidades

- Cadastro de Mensagens de Login: lista com Novo, Editar, Excluir (avisos exibidos ao entrar; formulário não aberto).
- Mantenedoras e Unidades/Empresas: abas Mantenedoras e Unidades/Empresas; grade Código, Razão Social, Nome Fantasia, CNPJ, Telefone. Usuários e permissões consideram unidade (ex.: "Visualiza professores de outra unidade").

## Backlog de implementação no CSM

Este bloco é base para todos os módulos: as telas do Acadêmico e do Financeiro dependem dele para esconder ou bloquear ações.

| # | Item | Status hoje | Prioridade | Observação |
| --- | --- | --- | --- | --- |
| G1 | Modelo de permissão: catálogo de permissões por módulo com tipo de valor (binário, nível de tela, inclusão, específicos) | Ausente | Alta | Chaves estáveis por funcionalidade, não por rótulo |
| G2 | Grupo de Permissão: lista, cadastro em abas com cores (negado em vermelho), duplicar, ver usuários, exibir em consulta | Não implementado | Alta | G1 |
| G3 | Usuários: lista (Somente ativos, último acesso), modal com nível, login por e-mail, senha, situação, grupo, data limite, setor, foto; sem exclusão física | Não implementado | Alta | G2 |
| G4 | Permissões individuais do usuário (aba Outras Informações) somadas ao grupo | Ausente | Média | G3 |
| G5 | Habilitações por escola (feature flags) controlando menus e telas | Não implementado | Média | Pode ser configuração interna, sem tela para a escola |
| G6 | Checagem de acesso no backend e no frontend, com as mensagens padrão ("sem acesso" / "instituição não habilitada") | Ausente | Alta | G1, G5 |
| G7 | Horários de acesso por grupo, data limite, restrição por IP, tempo de sessão | Ausente (há contador de sessão no cabeçalho) | Média | G2, G3 |
| G8 | Mensagens de login | Não implementado | Baixa | — |
| G9 | Escopo por unidade (multiempresa) nas permissões | Ausente | Baixa | Só se houver mais de uma unidade |

## Não conformidades da análise

Nada foi gravado no SAE: os formulários de usuário e de grupo foram abertos e fechados sem salvar.

| # | Item | O que ficou sem registro | Motivo | Como resolver | Status |
| --- | --- | --- | --- | --- | --- |
| NG-01 | Novo usuário e Gravar | Regras de senha, validações (e-mail duplicado), envio de senha por e-mail, efeito de Login Desktop e Editar Login | Exigiria gravar em produção | Homologação ou levantar com o suporte do fornecedor | Aberto |
| NG-02 | Duplicar Permissão | Fluxo completo | Sem grupo selecionado deu "500 – erro interno"; com seleção pode criar grupo real, então não foi testado | Testar em homologação | Aberto |
| NG-03 | Excluir grupo / inativar usuário | Bloqueios (grupo com usuários) e efeito no login | Alteraria dados | Levantar com o fornecedor | Aberto |
| NG-04 | Monitoramento | Relatório de atividade/acessos | Perfil sem permissão | Liberar perfil | Aberto |
| NG-05 | Mensagens de Login | Formulário e como a mensagem aparece no login | Não aberto (escopo superficial) | Abrir em consulta numa próxima passada | Aberto |
| NG-06 | Restrição por IP e horário de acesso | Onde se cadastram os IPs válidos e o comportamento fora do horário | Não há tela de IPs no Gerencial; testar exigiria bloquear um usuário | Verificar em Configurações Gerais ou com o fornecedor | Aberto |
