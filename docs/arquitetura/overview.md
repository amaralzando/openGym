# Arquitetura

## Hoje
React/Vite + Node HTTP + Capacitor; persistência JSON e sincronização por revisão; MCP e coach existentes. Guias oficiais: [ARCHITECTURE.md](../ARCHITECTURE.md).

## Proposta
Separar bancos e serviços; integrar via APIs versionadas e tokens por usuário; compartilhar gateway de IA sem expor credenciais no frontend; consentimento e autorização explícitos. PostgreSQL opcional atrás de adapter, compatível com o armazenamento legado. Login único via OIDC somente após avaliação de viabilidade. Não compartilhar cookies, identidade ou bancos diretamente. Nenhuma proposta implementada neste registro.
