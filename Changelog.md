# Changelog

Todas as alterações relevantes são documentadas neste ficheiro, seguindo o formato Keep a Changelog e Semantic Versioning.

---

## [1.0.5.2] — 2026-03-28

### Corrigido

- **Janela de consentimento — tema escuro** — as caixas informativas (dados recolhidos / não recolhidos) tinham fundos com cores fixas claras (`#E7F5FF`, `#FFF9DB`) ilegíveis no tema escuro; substituídas por `SukiCardBackground` (recurso dinâmico que se adapta ao tema); borda completa adicionada para visibilidade em ambos os temas; cor do subtítulo migrada para `SukiLowText`

### Documentação

- **Wiki** — referências a OPC (*Open Packaging Convention*) substituídas por «assinatura nativa DWFX»
- **Wiki** — referências à Portaria 71-B/2024 removidas
- **Wiki** — referências ao Reg. (UE) 1025/2012 e às normas ETSI EN 319 removidas; textos simplificados sem perda de precisão técnica

---

## [1.0.5.0] — 2026-03-23

### Adicionado

- **Validação de assinaturas PDF e ASiC-S via EU DSS** — novo separador *Validar* com zona de largagem unificada; envia o ficheiro para o servidor EU DSS configurado e apresenta o resultado completo: indicação global (TOTAL_PASSED / INDETERMINATE / TOTAL_FAILED), formato XAdES/PAdES, qualificação eIDAS (QESig, AdESig-QC, …), carimbo de tempo, LTV, OCSP/CRL embutido
- **Detalhes OCSP embutido** — extraídos do DiagnosticData DSS: servidor OCSP (CN), data de produção e validade da resposta
- **LTV a três camadas** — resultado autoritativo do `ValidationProcessArchivalData` / `ValidationProcessLongTermData` do DetailedReport DSS; fallback à presença de token OCSP no DiagnosticData; fallback ao nível do formato da assinatura
- **Verificação OCSP em tempo real** — após validação DSS, consulta automática ao servidor OCSP da CA em background; badge compacto verde/vermelho/laranja no canto superior direito do cartão de resultado; tratamento explícito de falhas de rede
- **Conformidade PDF/A** — perfil detectado localmente via Syncfusion (`PdfLoadedDocument.Conformance`) assim que o ficheiro é carregado, independente do DSS; validade e mensagens de erro/aviso provenientes do DSS após validação; linha de resumo PDF/A visível directamente no painel de detalhes do resultado
- **Separador Lote responsivo** — cabeçalhos e área de estado durante execução convertidos de `Grid` fixo para `WrapPanel`; botões quebram para linha seguinte quando a janela é reduzida

### Melhorado

- **Badge OCSP** — estado de conformidade PDF/A com três valores explícitos (`PdfAIsConforme`, `PdfAValidIsFalse`, `PdfAConformanceUnknown`) para evitar ambiguidade no binding `bool?` → `IsVisible` do Avalonia
- **ValidationMessages DSS** — extracção separada de `Error`, `Warning` e `Info` do bloco `ValidationMessages` de `PDFAInfo`; campos `PdfAErrors`, `PdfAWarnings` e `PdfAInfos` independentes em `DssValidationResult`

### Corrigido

- **Badge "Conforme" visível indevidamente** — `IsVisible` ligado a `bool?` retorna `true` quando o valor é `null` no Avalonia; substituído por propriedade `bool` explícita `PdfAIsConforme`
- **Badge "Desconhecido" redundante** — removido; a ausência de badge de conformidade é suficiente quando o DSS não devolve o campo `valid`

---

## [1.0.4.4] — 2026-03-17

### Adicionado

- **Separador Metadados em Configurações** — campos editáveis `Producer`, `Author` (predefinido), `Subject` (predefinido) e `Keywords` (predefinidos) para personalizar os metadados dos PDFs produzidos
- **`Producer` por defeito `"Alvará"`** — conforme ISO 19005 §6.7.3 (campo obrigatório em PDF/A); versões anteriores não definiam o campo, causando alertas em validadores como veraPDF

### Melhorado

- **Interface Configurações** — separadores de secção com cabeçalhos e cards visuais; layout de duas colunas (label + controlo) nas preferências de selecção; espaçamento redesenhado
- **Menu Ferramentas** — reestruturado com secções: *CONFIGURAÇÃO* (Configurações) e *DOCUMENTAÇÃO* (Manual do Utilizador); validadores externos movidos para o menu Certificado em secção *VALIDAÇÃO EXTERNA*
- **Zona de largagem** — suporte ODT removido (Syncfusion DocIO não suporta importação ODT); formatos suportados actualizados: DOC / DOCX / PDF / DWFX / IFC
- **Conversão de metadados** — `Title`, `Author`, `Subject` e `Keywords` do documento de origem são preservados na conversão PDF/A; campos em falta preenchidos pelos valores predefinidos das Configurações

### Corrigido

- **`InvalidDataException` ao verificar ficheiros IFC** — tentativa de abrir o pacote DWFX era feita em ficheiros de outras extensões; adicionada guarda de extensão `.dwfx` antes de tentar abrir o pacote

---

## [1.0.4.3] — 2026-03-17

### Corrigido

- **Conversão para PDF/A** — PDFs não conformes são agora convertidos correctamente para o nível PDF/A configurado (PDF/A-2b, PDF/A-3b, PDF/A-3u ou PDF/A-4); a versão anterior apenas actualizava a etiqueta de metadados XMP sem efectuar conversão estrutural (incorporação de fontes, perfis ICC, etc.)

---

## [1.0.4.2] — 2026-03-16

### Adicionado

- **Assinatura PDF — visível ou invisível** — novo seletor acima do botão Assinar, visível apenas para ficheiros PDF: modo *Visível* (predefinição) abre o diálogo de posicionamento da assinatura no documento; modo *Invisível* aplica a assinatura criptográfica sem elemento gráfico, preservando o layout do PDF
- **Indicador de progresso na conversão** — sobreposição animada apresentada enquanto ficheiros DOC, DOCX ou ODT são convertidos para PDF; o botão Assinar fica inativo durante a conversão
- **Ícones de formatos na zona de largagem** — quando nenhum ficheiro está carregado, são apresentados ícones de DOCX, DOC, ODT, PDF, DWFX e IFC
- **Acessibilidade WCAG 2.2 nível AA** — rótulos de leitores de ecrã em todos os botões e campos, regiões de estado anunciadas automaticamente, rácios de contraste corrigidos em toda a interface

### Alterado

- Legenda da zona de largagem simplificada para "Arrasta um Ficheiro…" nos 24 idiomas suportados
- Manual do utilizador actualizado: nova secção de assinatura PDF, formatos DOC/DOCX/ODT documentados

### Corrigido

- Crash ao iniciar causado por animação incompatível com o Avalonia no indicador de conversão

---

## [1.0.4.1] — 2026-03-14

### Adicionado

- **DI container** — `ISettingsService`, `IAuditService`, `IAnalyticsService` extraídos como interfaces; serviços injetados nos ViewModels por construtor
- **Registo de auditoria** (ISO 27001 A.8.15) — cada operação de assinatura gera um registo CSV com timestamp, certificado, ficheiro e resultado
- **Integração SIEM** — saída configurável: NDJSON/CLEF, Syslog UDP/TCP (RFC 3164/5424), Windows Event Log
- **Tab Depuração em Configurações** — nível de log, tamanho máximo do ficheiro, retenção em dias, botão para abrir o último log
- **Resiliência HTTP** (Polly v8) — retry exponencial (3 tentativas) e timeout de 30 s em todos os pedidos OCSP e TSA

### Corrigido

- Falsos erros de rede na validação de certificados com CAs raiz sem endpoints OCSP/CRL
- `RevocationStatusUnknown` tratado como aviso (não erro), alinhado com a prática PKI padrão
- Servidor TSA já não consegue bloquear indefinidamente durante o streaming da resposta
- `FormatException` em números de série OCSP com comprimento ímpar

### Alterado

- `settings.json` protegido com Windows DPAPI — nenhuma configuração sensível em texto claro no disco
- Passwords PFX zeradas em memória (`Array.Clear`) após utilização
- Logs enriquecidos com `SessionId`, `CorrelationId`, `MachineName` e `ThreadId`
- Suporte a ficheiros `.ifc` no "Enviar Para"

---

## [1.0.4] — 2025-03-06

### Adicionado

- **Assinatura IFC** — suporte completo para ficheiros `.ifc` com XAdES-LT + ASiC-S
- **Assinatura DWFX com XAdES + ASiC-S** — nova opção em Configurações › Segurança
- **Configuração da TSA** — campo editável com suporte para AMA, Multicert, DigitalSign e outras TSAs qualificadas EU
- **Opção LTV** — incorporação de OCSP/CRL no contentor ASiC-S para validação a longo prazo
- **Manual do Utilizador** — nova secção "Quadro Legal" com DL 10/2024, Portaria 71-A/2024 e eIDAS

### Alterado

- Desempenho na construção da cadeia de certificados XAdES
- Indicador de nível de assinatura (XAdES-LT / XAdES-T / XAdES-B-B)

---

## [1.0.3] — 2025-02

### Adicionado

- **Cartão de Cidadão** — integração via middleware pteid
- **Menu Enviar Para** — clique direito no Explorador › Enviar Para › Assinar com Alvará
- **Janela Sobre**, **Manual integrado**, **Configurações** (tema, pasta de saída, telemetria)
- **Telemetria anónima opt-in** via Aptabase, com janela de consentimento no primeiro arranque
- **Instalador Burn** (Setup.exe) com .NET 10 Desktop Runtime embutido

---

## [1.0.0] — 2025-01

### Adicionado

- Assinatura DWFX com certificado PFX e Windows Certificate Store
- Verificação automática de assinatura ao abrir (emblema verde)
- Validação com OCSP/CRL em tempo real
- Drag & drop, temas claro/escuro, instalador MSI, licença MIT
