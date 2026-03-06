# Changelog

Todas as alteracoes relevantes sao documentadas neste ficheiro, seguindo o formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e [Semantic Versioning](https://semver.org/).

---

## [Nao publicado] — Alvara 1.0.4.0

### Adicionado

- **Assinatura IFC** — suporte completo para ficheiros `.ifc` com XAdES-LT + ASiC-S (ETSI EN 319 162-1)
  - Contentor ASiC-S conforme com o tipo MIME `application/x-step` para IFC
  - Carimbo do tempo RFC 3161 (XAdES-T) via TSA configuravel
  - OCSP/CRL incorporados no contentor (XAdES-LT) para validacao a longo prazo (LTV)
- **Assinatura DWFX com XAdES + ASiC-S** — nova opcao em Configuracoes › Seguranca
  - Desactivada por omissao (preserva compatibilidade com Autodesk Design Review)
  - Quando activa, processa DWFX com o mesmo pipeline do IFC (XAdES-LT + ASiC-S)
- **Configuracao da TSA** — campo editavel em Configuracoes › Seguranca
  - Pre-preenchido com a TSA da AMA (`http://ts.cartaodecidadao.pt/tsa/server`)
  - Suporte para Multicert, DigitalSign e outras TSAs qualificadas EU
- **Opcao LTV** — checkbox em Configuracoes › Seguranca, activa por omissao
  - Controla a incorporacao de OCSP/CRL no contentor ASiC-S
  - Eleva a assinatura para XAdES-LT quando activa; XAdES-T quando inactiva
- **Manual do utilizador** — actualizacao completa
  - Documentacao do fluxo IFC e dos dois modos DWFX
  - Nivel de assinatura XAdES produzido (B-B, T ou LT) indicado em cada cenario
  - Nova seccao "Quadro Legal" com DL 10/2024, Portaria 71-A/2024, Portaria 71-B/2024 e eIDAS
  - Tabela de conformidade (7 linhas) para cada nivel de assinatura

### Alterado

- **Desempenho** — eliminacao da dupla chamada `X509Chain.Build()` no pipeline XAdES
  - A cadeia de certificacao e construida uma unica vez e reutilizada em `EmbedCertificateChain` e `EmbedLtDataAsync`
  - Reducao do tempo de assinatura em cenarios com consulta OCSP/AIA
- **MimeType ASiC-S** — substituido `Encoding.ASCII.GetBytes(string)` por literal `u8` (`ReadOnlySpan<byte>`)
  - Zero alocacoes em heap para o campo `mimetype` do ZIP
- Indicador de nivel de assinatura na barra de progresso (XAdES-LT / XAdES-T / XAdES-B-B conforme configuracao)

---

## [1.0.3] — 2025-02

### Adicionado

- **Cartao de Cidadao** — integracao via middleware pteid (`pteidlib_dotnet8+.dll`)
- **Menu Enviar Para** — clique direito no Explorador › Enviar Para › Assinar com Alvara
- **Janela Sobre** — versao, licenca e informacao da aplicacao
- **Manual do utilizador** integrado na aplicacao
- **Configuracoes** — tema, pasta de saida, telemetria, confirmacao antes de assinar
- **Telemetria anonima opt-in** via Aptabase (desactivada por omissao ate consentimento)
- **Janela de consentimento** de telemetria no primeiro arranque
- **Instalador Burn** (Setup.exe) com .NET 10 Desktop Runtime embutido
- Opcao de instalar o software Autenticacao.gov a partir do Setup.exe

### Alterado

- Selector de certificado do Windows Store com filtro por data de validade

---

## [1.0.0] — 2025-01

### Adicionado

- **Assinatura DWFX** com certificado PFX
- **Assinatura DWFX** com Windows Certificate Store
- Verificacao automatica de assinatura ao abrir o ficheiro (emblema verde/cinzento)
- Janela de informacao da assinatura (sujeito, emissor, validade, numero de serie, integridade)
- **Validar Assinatura** — verificacao OCSP/CRL em tempo real, resultado imediato
- Entrada no menu de contexto do Windows: **Assinar com Alvara**
- Drag & drop de ficheiros DWFX para a janela principal
- Temas claro e escuro (segue as preferencias do sistema)
- Instalador MSI para distribuicao empresarial (GPO / SCCM)
- Licenca MIT com EULA incorporada no instalador
