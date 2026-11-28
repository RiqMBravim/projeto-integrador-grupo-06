# Projeto Integrador — Grupo 06

Projeto do curso de Análise e Desenvolvimento de Sistemas do Centro Universitário Senac.

## Integrantes

- Henrique Meireles Bravim
- Bruno de Souza Scramignon Costa
- Davi Freitas de Moura Bina
- Sabrina Aparecida Alves

## Sobre o projeto

Na primeira etapa foi desenvolvida uma prova de conceito de um portal acadêmico. O aluno consegue consultar notas, faltas, horários, histórico escolar e avisos.

Nesta nova etapa, a proposta é continuar o mesmo projeto e desenvolver o MVP. A ideia é substituir o uso do arquivo JSON por um banco de dados, criar um backend e melhorar o login e as permissões de acesso. Também estão previstas telas para professores e secretaria.

As novas funcionalidades ainda não foram implementadas.

## Tecnologias

- HTML, CSS e JavaScript (já utilizados na primeira etapa)
- Node.js e Express (proposta para o backend)
- SQLite (proposta para o banco de dados)

## Organização dos arquivos

```text
HTML/       Telas do sistema
CSS/        Estilos das telas
JS/         Scripts do frontend
backend/    Backend a desenvolver
database/   Banco de dados a desenvolver
tests/      Testes
docs/       Notas técnicas
dados.json  Dados de teste da versão anterior
```

## Como executar a versão atual

Abra a pasta do projeto no VS Code e use a extensão Live Server no arquivo `HTML/index.html`.

Outra opção, se tiver Python instalado, é executar na raiz do projeto:

```bash
python -m http.server 5500
```

Depois acesse http://localhost:5500/HTML/index.html.

Os usuários de teste e as instruções da primeira etapa estão no [README da PoC](https://github.com/RiqMBravim/projeto-integrador-grupo-06/blob/archive/v1.0-poc/README.md). A autenticação atual é simulada e serve apenas para demonstração. Não utilize dados ou senhas reais.

## Nova etapa

A versão anterior foi guardada na branch `archive/v1.0-poc`. O desenvolvimento do MVP será integrado na branch `develop`.

As ideias iniciais para a implementação estão em [docs/BASE_TECNICA.md](docs/BASE_TECNICA.md).
