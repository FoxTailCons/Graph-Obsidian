---
source_file: "backend/services/assistente/scheduler.js"
type: "code"
community: "Community 3"
location: "L1"
tags:
  - graphify/code
  - graphify/EXTRACTED
  - community/Community_3
---

# scheduler.js

## Connections
- [[Empresa.js]] - `imports_from` [EXTRACTED]
- [[MensagemAssistente.js]] - `imports_from` [EXTRACTED]
- [[User.js]] - `imports_from` [EXTRACTED]
- [[UsuarioWhatsApp.js_1]] - `imports_from` [EXTRACTED]
- [[WhatsAppService]] - `imports` [EXTRACTED]
- [[_enviarAlertasProativos()]] - `contains` [EXTRACTED]
- [[_gerarResumoEmpresa()]] - `contains` [EXTRACTED]
- [[certidoesVencendo()]] - `imports` [EXTRACTED]
- [[contasAPagarVencendo()]] - `imports` [EXTRACTED]
- [[documentosRHVencendo()]] - `imports` [EXTRACTED]
- [[ferramentas.js]] - `imports_from` [EXTRACTED]
- [[formatarResumo()]] - `imports` [EXTRACTED]
- [[iniciar()]] - `imports_from` [EXTRACTED]
- [[iniciarScheduler()]] - `indirect_call` [INFERRED]
- [[node-cron_1]] - `imports_from` [EXTRACTED]
- [[obrasAtrasadas()]] - `imports` [EXTRACTED]
- [[pararScheduler()]] - `indirect_call` [INFERRED]
- [[resumoDoDia()]] - `imports` [EXTRACTED]
- [[resumos.js]] - `imports_from` [EXTRACTED]
- [[server.js]] - `dynamic_import` [EXTRACTED]
- [[tenantContext.js]] - `dynamic_import` [EXTRACTED]
- [[whatsappindex.js]] - `imports_from` [EXTRACTED]

#graphify/code #graphify/EXTRACTED #community/Community_3