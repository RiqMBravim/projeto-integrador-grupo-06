# Base técnica — Portal Acadêmico Integrado v2.0

Status: proposta inicial a ser validada pelo grupo antes da programação.
Baseline da PoC: 9cd906e34373f686ca1a6247118c3f76ca296957.
Nenhuma funcionalidade nova foi implementada nesta abertura.

## Objetivo
Evoluir a consulta acadêmica simulada para um MVP integrado, com autenticação validada pelo servidor, persistência e acesso autorizado às informações acadêmicas. Preservar as interfaces e regras aproveitáveis da PoC, corrigindo suas limitações.

## Organização inicial
- HTML/, CSS/, JS/: frontend legado a evoluir, mantido intacto nesta abertura.
- dados.json: base demonstrativa legada; não será exposta ou utilizada como autenticação do MVP.
- backend/: API, autenticação, autorização e regras de negócio.
- database/: esquema, migrações e dados fictícios de teste.
- tests/: testes automatizados e de integração.
- docs/: referências técnicas compartilhadas.

## Arquitetura proposta
HTML/CSS/JavaScript responsivo -> API HTTP/JSON em Node.js + Express -> SQLite.
Servidor deverá expor apenas arquivos públicos do frontend, não a raiz inteira do repositório. Sessões validadas pelo servidor, cookies HttpOnly/SameSite (Secure em HTTPS), hashes de senha com algoritmo apropriado, consultas parametrizadas, validação de entradas e autorização por perfil e vínculo acadêmico. Não incluir senhas, tokens ou dados pessoais reais nos logs. A PoC permanece executável separadamente durante a migração.

## Escopo inicial proposto
- Aluno: consultar próprias notas, histórico, frequência, horários e avisos; registrar leitura de avisos.
- Professor: consultar turmas atribuídas e lançar notas/faltas dos alunos vinculados.
- Secretaria: consultar cadastros acadêmicos e registros de auditoria; publicação de avisos institucionais, se confirmada no escopo.
- Registrar alterações acadêmicas relevantes com autor, data, entidade e ação.
- Usar dados fictícios; não integrar com sistemas reais da instituição.
- Solicitações cadastrais, PWA, notificações externas e gestão completa de matrículas ficam fora da primeira versão mínima, salvo aprovação do grupo.

## Integração
Antes de desenvolver em paralelo, validar o esquema relacional, regras de cálculo acadêmico (não presumir que os limites da PoC sejam regras oficiais), perfis, fluxos e contrato HTTP: rotas, métodos, campos, respostas, erros e permissões. Usar mocks com dados fictícios enquanto a API estiver em desenvolvimento. O contrato aprovado deverá ser documentado nesta pasta.
O frontend não deve decidir permissões de acesso ou ter acesso ao arquivo de banco. O backend deve validar a autorização em toda operação protegida.

## Git
Trabalhar a partir de develop em branches de tarefa feature/v2-*. Integrar alterações por pull requests para develop; revisar e testar antes de incorporar. Não alterar a branch histórica. main recebe a versão final validada. Não fazer force-push nas branches compartilhadas.
