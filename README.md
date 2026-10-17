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

Ferramentas de apoio: GitHub (versionamento), Draw.io (UML), Figma (protótipos) e ClickUp (gestão).

## Estrutura do repositório

```
.
├── docs/          # Documentação do projeto (requisitos, modelagem, decisões)
├── src/           # Código-fonte da aplicação
├── tests/         # Testes automatizados
├── .env.example   # Modelo das variáveis de ambiente (sem credenciais reais)
└── .gitignore
```

## Equipe

- Leonardo Wollstein Stribel (Coordenador)
- Raniel Haendchen da Silva (Escriba)
