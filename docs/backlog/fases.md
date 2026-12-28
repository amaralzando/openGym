# Roadmap detalhado — openGym

Plano de evolução não implementado. As duas aplicações devem continuar independentes e interoperar por API. Não alterar main; preservar dados e licenças. Etapas devem ser recortadas em issues antes de execução.

## Fase 01

**Localização brasileira — STEP-001**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: aprovação do escopo e baseline.
- Objetivo e escopo: Revisar cobertura pt-BR existente e DEFAULT_LANG; validar datas, unidades, textos e nomes localizados. Não reescrever traduções já funcionais.
- Aceite: Testes de locale e fallback passam; app abre em pt-BR quando configurado; preferências existentes preservadas.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 02

**Manifest e MCP — STEP-002**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 01.
- Objetivo e escopo: Reutilizar provider OpenAI-compatible e MCP existentes; adicionar bootstrap de configuração via ENV apenas onde faltar, sem sobrescrever escolha explícita do admin; preservar armazenamento seguro de chaves e escopos.
- Aceite: Testar com provider mock, erro/timeout, autenticação e isolamento; não enviar dados reais ao Manifest em teste; não expor segredo ou ferramenta sem autorização.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 03

**Persistência e backups — STEP-003**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 02.
- Objetivo e escopo: Inventariar arquivos e semântica de sincronização; criar contrato de armazenamento mantendo JSON padrão, implementar PostgreSQL opcional com transações, revisões e migração idempotente. Preservar IDs, passkeys, rotinas, histórico, tokens, uploads e chaves; manifesto de arquivos, checksums e rollback testado.
- Aceite: Teste de restauração em ambiente descartável; contagens, integridade, isolamento, concorrência e comparação dos registros; migração real só com aprovação e backup.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 04

**Navegação e identidade — STEP-004**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 03.
- Objetivo e escopo: Usar openGym como entrada principal, adicionar navegação para nutrição e dashboard com resumo da API irmã. Avaliar OIDC disponível e identidade estável; não compartilhar cookies. Preservar modos offline e fallback.
- Aceite: Fluxos mobile/web, pareamento revogável, escopos e segregação por usuário; comportamento offline/erro; aceite visual humano.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 05

**Aplicativo integrado — STEP-005**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 04.
- Objetivo e escopo: Validar PWA primeiro; avaliar shell Capacitor único com navegação integrada e login seguro; manter bridges nativas e sincronização; gerar APK próprio somente com licença de mídia e assinatura autorizadas.
- Aceite: Testes de instalação, atualização e pareamento em ambiente controlado; sem release/store/deploy automático; aceite humano.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.
