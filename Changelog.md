# Changelog

Todas as alterações relevantes são documentadas neste ficheiro, seguindo o formato Keep a Changelog e Semantic Versioning.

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

- **Assinatura IFC** — suporte completo para ficheiros `.ifc` com XAdES-LT + ASiC-S (ETSI EN 319 162-1)
- **Assinatura DWFX com XAdES + ASiC-S** — nova opção em Configurações › Segurança
- **Configuração da TSA** — campo editável com suporte para AMA, Multicert, DigitalSign e outras TSAs qualificadas EU
- **Opção LTV** — incorporação de OCSP/CRL no contentor ASiC-S para validação a longo prazo
- **Manual do Utilizador** — nova secção "Quadro Legal" com DL 10/2024, Portaria 71-A/2024, Portaria 71-B/2024 e eIDAS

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
