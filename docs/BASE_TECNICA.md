# Desenvolvimento do MVP

Estas são as ideias iniciais para a segunda etapa. O grupo ainda precisa confirmar os detalhes antes de começar a programação.

## O que aproveitar

As telas de login, painel do aluno, notas, faltas, horários e avisos já existem. A ideia é manter o que funciona e adaptar essas telas para receber os dados do backend.

## O que desenvolver

- Banco de dados para guardar as informações acadêmicas.
- Login e controle de acesso pelo servidor.
- Tela do professor para consultar turmas e lançar notas e faltas.
- Tela da secretaria para consultar cadastros e histórico de alterações.
- Registro de leitura dos avisos.
- Melhorias nas telas para uso pelo celular.

A publicação de avisos pela secretaria ainda depende da definição do escopo. Funções adicionais ficam para depois do MVP.

## Como as partes se comunicam

A proposta é continuar usando HTML, CSS e JavaScript. O frontend fará requisições para uma API em Node.js e Express, que consultará o banco SQLite.

Antes de separar as tarefas, será necessário combinar os campos do banco, as rotas da API, as permissões de cada perfil e as regras de cálculo das notas e faltas. As regras da versão anterior precisam ser conferidas antes de serem reaproveitadas.

## Segurança

O servidor deve conferir quem está logado e quais dados essa pessoa pode acessar. O aluno só poderá consultar suas próprias informações, e o professor só poderá alterar notas e faltas das turmas pelas quais é responsável.

As senhas deverão ser armazenadas como hashes, e a sessão deverá ser validada pelo servidor, com cookies HttpOnly e SameSite (Secure quando houver HTTPS). As consultas ao banco devem ser parametrizadas e os dados recebidos precisam ser validados. Não disponibilizar o banco ou o arquivo de dados da PoC como arquivos públicos do MVP. Registrar alterações importantes sem guardar senhas ou tokens nos registros.

Usar somente dados fictícios nos testes.

## GitHub

Cada parte será desenvolvida em uma branch própria a partir de `develop`. As alterações serão reunidas nessa branch por pull requests. Depois dos testes, a versão final poderá ser integrada à `main`. A branch de arquivo da PoC deve permanecer intacta.
