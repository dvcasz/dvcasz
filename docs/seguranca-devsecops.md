# Segurança e DevSecOps

[← Voltar ao início](../README.md)

Trabalho numa empresa de cibersegurança: segurança não é fase do projeto, é parte do "pronto".

## Checklist de hardening (aplicado antes de produção)

- [ ] Autenticação obrigatória, preferencialmente integrada ao SSO corporativo
- [ ] Controle de acesso por perfil (quem visualiza × quem executa)
- [ ] Nenhuma credencial no código: cofre de segredos ou variáveis protegidas
- [ ] Comunicação criptografada (TLS), inclusive com validação de certificado em integrações internas
- [ ] Validação e sanitização de toda entrada do usuário
- [ ] Contas de serviço com mínimo privilégio
- [ ] Logs de auditoria das ações
- [ ] Dependências atualizadas e varredura de vulnerabilidades no CI
- [ ] Controle de versão e processo de deploy definidos
- [ ] Backup e plano de recuperação, quando aplicável

## Definition of Done para produção

Um projeto só é concluído quando:

1. o backlog está finalizado ou formalmente descartado;
2. o checklist de hardening foi aplicado;
3. documentação técnica e manual de uso estão publicados;
4. há responsável definido pela sustentação;
5. a área cliente validou a entrega.

## Case: 182 alertas de dependências → 0

**Contexto:** uma plataforma em produção acumulava 182 alertas abertos do Dependabot (2 críticos, 67 altos, 99 médios, 14 baixos) em três manifestos (pip e npm).

**Abordagem:**

- Extração completa dos alertas, com faixa afetada e versão corrigida de cada um.
- Percepção-chave: o trabalho é de **upgrade de dependência**, não de correção alerta a alerta. Os 182 alertas se concentravam em 40 pacotes; um único upgrade chegava a fechar 30 alertas.
- Priorização por **severidade × exposição real × esforço × risco de regressão**. O que roda em produção vem antes do que é só build. Saltos de versão major isolados em itens próprios.
- **Mitigação imediata** do item mais grave (execução remota via debugger) antes de qualquer sprint.
- Alertas sem correção publicada viram **risco aceito documentado**, sem travar a sprint.
- Trilha de 4 sprints em paralelo ao roadmap de produto.
- **Prevenção no fim:** Dependabot configurado e auditoria no CI, com a primeira rodada automática já mergeada.

**Resultado:** 0 alertas abertos e processo para não voltar a acumular.

## Gestão de segredos

- Inventário completo de segredos antes de migrar para o cofre (Key Vault), feito como parte do spike de arquitetura.
- Migração em fases, com identidade gerenciada onde a plataforma permite.
- **Checklist pós-auditoria de chaves:** quando uma chave aparece onde não devia, o roteiro é rotacionar, reaplicar a configuração e revogar a antiga no provedor de identidade, nessa ordem, e registrar.

## Controle de acesso

- RBAC por automação, com concessões individuais ou por grupo do Entra ID.
- Papéis claros: operador, aprovador, admin global, leitor.
- Fluxo de aprovação antes de enviar entregas ao cliente.
- Permissão revalidada no servidor a cada ação; a interface nunca é prova de autorização.

## Segurança na borda

- Validação do header de origem do CDN (`X-Azure-FDID`) no backend, devolvendo 403 quando ausente ou divergente.
- Ingress restrito à origem do CDN, NSGs nas subnets e imagens com tag de versão (não `:latest`) como itens de hardening de infraestrutura.
- Proteção contra excesso de requisições ajustada ao número de proxies confiáveis à frente da aplicação.
- Admin Portal publicado atrás de proxy **ZTNA**, nunca exposto diretamente.

## Privacidade e LGPD

Além de software, conduzo projetos de privacidade com metodologia de produto:

- **Revisão do RoPA** (registro das operações de tratamento) em 5 sprints, com template e estrutura organizacional configurados na plataforma de privacidade e disparo em ondas para as áreas.
- Automação de disparo em massa de avaliações (RoPA, DPIA pré-preenchida, maturidade, reavaliação de fornecedores) e de relatórios de fornecedores e PCI DSS.
- Pareceres técnicos sobre execuções em massa, com conferência na API da plataforma antes de responder ao cliente.
