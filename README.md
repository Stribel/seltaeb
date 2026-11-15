# SELTAEB

Plataforma web para centralizar a gestão de atendimentos, solicitações e informações de clientes.

Projeto PBL da UC **Arquitetura e Modelagem de Sistemas**, curso de Análise e Desenvolvimento de Sistemas, UNISENAI.

## Problema

Hoje a empresa cliente tem informações, atendimentos e protocolos desorganizados, espalhados entre planilhas soltas e sistemas legados. Isso causa perda de rastreabilidade, risco legal (LGPD), ineficiência operacional e uma dívida técnica cada vez maior.

## Objetivo do sistema

- Reunir em um banco de dados relacional os dados de atendimento, os contatos, as anotações e o conhecimento da empresa.
- Importar os dados das planilhas e dos sistemas legados (prioridade inicial).
- Oferecer canais de comunicação com o cliente dentro da própria plataforma.

## Requisitos do escopo inicial

| ID    | Requisito                                  | Caso de uso | Prioridade |
|-------|--------------------------------------------|-------------|------------|
| RF01  | Cadastrar usuário                          | UC001       | Alta       |
| RF02  | Solicitar serviço                          | UC002       | Alta       |
| RF03  | Consultar andamento de uma solicitação     | UC003       | Alta       |
| RF04  | Atualizar status de solicitações           | UC004       | Média      |
| RF05  | Emitir relatórios (PDF / Excel)            | UC005       | Média      |
| RF06  | Controlar permissões por perfil de acesso  | -           | Alta       |
| RNF01 | Conformidade com a LGPD                    | -           | Alta       |
| RNF02 | Respostas em até 5 segundos                | -           | Média      |
| RNF03 | Interface acessível, intuitiva e responsiva | -          | Baixa      |

**Atores:** Cliente, Administrador e Gerente.

## Stack (Technology Radar)

| Tecnologia           | Uso                                         | Situação no radar |
|----------------------|---------------------------------------------|-------------------|
| Java                 | Back-end                                    | Adotar            |
| Docker               | Ambiente de desenvolvimento e deploy        | Adotar            |
| PostgreSQL (AWS RDS) | Banco de dados relacional principal         | Avaliar           |
| Redis                | Cache do histórico de solicitações (RF03)   | Experimentar      |

Tecnologias previstas para a implementação (decididas na AV3):

| Tecnologia                      | Uso                                                        |
|---------------------------------|------------------------------------------------------------|
| Java 21 + Spring Boot 3         | API REST, regras de negócio e segurança (Spring Security)  |
| Maven                           | Build e gerenciamento de dependências                      |
| Spring Data JPA + Flyway        | Acesso ao PostgreSQL e versionamento do esquema do banco   |
| HTML, CSS e JavaScript          | Telas web responsivas, consumindo a API REST               |
| JUnit 5, Mockito, Testcontainers| Testes unitários e de integração                           |
| GitHub Actions                  | Integração contínua (build e testes a cada pull request)   |

Ferramentas de apoio: GitHub (versionamento), Draw.io (UML), Figma (protótipos) e ClickUp (gestão).

## Estrutura do repositório

```
.
├── config/            # Configurações (.env.example: modelo das variáveis de ambiente, sem credenciais reais)
├── docs/              # Documentação do projeto (requisitos, modelagem, decisões)
├── src/               # Código-fonte da aplicação (back-end Java)
├── tests/             # Testes automatizados
├── .gitignore
└── README.md
```

## Convenções

**Branches:** `main` guarda a versão estável e só recebe código por pull request revisado. O trabalho é feito em `feature/<id>-<descricao>` (ex.: `feature/rf02-abrir-solicitacao`), `fix/<descricao>` ou `docs/<descricao>`, com nomes em minúsculas, sem acento e separados por hífen.

**Commits:** padrão Conventional Commits, no formato `tipo(escopo): descrição`. Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Ex.: `feat(solicitacao): permite abrir solicitação com prioridade`. Quando o commit atende a um requisito, o ID vai no corpo (`Refs: RF02`).

**Versões:** versionamento semântico (`MAJOR.MINOR.PATCH`) com tags na `main` (ex.: `v0.1.0`), mantendo `0.x.y` até a entrada em produção.

**Nomes de arquivos:**
- documentos em minúsculas com hífen (ex.: `casos-de-uso.md`);
- entregas das avaliações nomeadas com a sigla da avaliação e o nome do projeto (ex.: `AV3_SELTAEB.pdf`);
- pacotes Java no formato `br.com.seltaeb.<modulo>.<camada>`;
- classes Java em PascalCase com o sufixo da camada (ex.: `SolicitacaoService`);
- testes com o sufixo `Test`;
- migrações do banco no padrão Flyway (ex.: `V1__cria_tabela_usuario.sql`).

**Segurança:** nunca versionar `.env`, senhas, tokens ou dados reais de clientes (LGPD).

## Como começar

Pré-requisitos: Git, JDK 21, Maven e Docker.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Stribel/seltaeb.git
   cd seltaeb
   ```

2. Crie o arquivo de variáveis de ambiente a partir do modelo e ajuste os valores locais:

   ```bash
   cp config/.env.example .env
   ```

3. Siga as [convenções](#convenções) ao criar branches e commits.

> As funcionalidades ainda não foram implementadas. Nesta fase o repositório contém a estrutura inicial e a documentação.

## Equipe

- Leonardo Wollstein Stribel (Coordenador)
- Raniel Haendchen da Silva (Escriba)
