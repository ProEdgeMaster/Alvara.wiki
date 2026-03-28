# Alvará — Wiki

**Alvará** é uma aplicação desktop gratuita para Windows que permite assinar e validar digitalmente ficheiros de projeto de construção — **DWFX**, **IFC** e **PDF** — em conformidade com o **DL 10/2024**, a **Portaria 71-A/2024**, o **Regulamento eIDAS (UE) 910/2014** e as **normas harmonizadas ETSI EN 319** ao abrigo do **Reg. (UE) n.º 1025/2012**.

---

## Navegação rápida

| Área | Página |
|---|---|
| Instalar a aplicação | [Instalação](Instalacao) |
| Começar em 5 minutos | [Início Rápido](Inicio-Rapido) |
| Como utilizar — passo a passo | [Guia do Utilizador](Guia-do-Utilizador) |
| Cartão de Cidadão, PFX, Windows Store | [Certificados Digitais](Certificados-Digitais) |
| Tecnologia XAdES + ASiC-S | [Assinatura XAdES / ASiC-S](Assinatura-XAdES-ASiC-S) |
| DL 10/2024, eIDAS, conformidade | [Conformidade Legal](Conformidade-Legal) |
| Todas as opções de configuração | [Configurações](Configuracoes) |
| Resolver erros comuns | [Resolução de Problemas](Resolucao-de-Problemas) |
| Historial de versões | [Changelog](Changelog) |

---

## Funcionalidades principais

- **Assinar DWFX** — assinatura nativa (compatível com Autodesk Design Review) ou XAdES-LT + ASiC-S (conformidade eIDAS plena / Portaria 71-A/2024)
- **Assinar IFC** — contentor ASiC-S com XAdES-T/LT, SHA-256, carimbo do tempo RFC 3161
- **Assinar PDF** — PAdES com assinatura visível (posicionamento livre por página) ou invisível
- **Converter e assinar** — DOCX e DOC convertidos automaticamente para PDF/A antes de assinar
- **Assinatura em lote** — vários ficheiros em simultâneo (.pdf, .dwfx, .ifc, .docx); escolha de modo DWFX por sessão
- **Validar assinaturas** — separador *Validar* com validação completa via EU DSS (XAdES/PAdES, qualificação eIDAS, LTV) + validação nativa DWFX, verificação OCSP em tempo real e detecção local de conformidade PDF/A
- **Validar em lote** — separador *Validar Lote*: múltiplos ficheiros, relatório individual por ficheiro e relatório consolidado HTML
- **Relatório de Conformidade** — HTML auto-contido por ficheiro com SHA-256, nível eIDAS, OCSP, PDF/A, enquadramento DL 10/2024 / Portaria 71-A/2024 / Reg. (UE) 1025/2012 (ETSI EN 319)
- **Explorador ASiC-S** — inspecionar e extrair conteúdos de contentores .asics
- **Anexar PDF** — anexar documentos complementares a um ficheiro PDF principal
- **Certificados suportados** — Cartão de Cidadão, PFX/P12, Windows Certificate Store (incl. Autenticação.gov)
- **Temas** — claro, escuro ou automático (segue as preferências do sistema)
- **Integração com o Windows** — menu "Enviar Para", arrastar e largar, 24 idiomas

---

## Versão atual

**1.0.5.1** — consulte o [Changelog](Changelog) para o historial completo.

---

## Requisitos mínimos

| Componente | Requisito |
|---|---|
| Sistema operativo | Windows 10 x64 ou superior |
| .NET Windows Desktop Runtime | 10.0.5 (incluído no Setup.exe) |
| Software Autenticação.gov | Necessário apenas para Cartão de Cidadão |

---

## Licença

Distribuído sob a licença **MIT**. O utilizador é o único responsável pela validade legal das assinaturas produzidas face à legislação aplicável.
