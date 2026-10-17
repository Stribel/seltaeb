# src/

Código-fonte da aplicação SELTAEB (back-end em Java).

A organização dos pacotes deve seguir os componentes definidos na modelagem UML, por exemplo:

- `usuario` – cadastro e credenciais (RF01, RNF01)
- `solicitacao` – abertura, consulta e atualização de status (RF02, RF03, RF04)
- `relatorio` – emissão e exportação em PDF/Excel (RF05)
- `permissao` – perfis de acesso (RF06)

Configurações sensíveis devem vir das variáveis de ambiente (ver `.env.example`), nunca escritas direto no código.
