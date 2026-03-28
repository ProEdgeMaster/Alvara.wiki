# Conformidade Legal e Normativa

Esta página descreve o enquadramento legal e normativo que fundamenta o Alvará, com particular ênfase no Decreto-Lei 10/2024 e nas Portarias complementares.

---

## Enquadramento português

### Decreto-Lei n.º 10/2024, de 5 de janeiro

O **DL 10/2024** estabelece o **regime jurídico da desmaterialização dos procedimentos de controlo prévio de operações urbanísticas**, tornando obrigatória a utilização de ficheiros digitais assinados para a instrução de processos de licenciamento.

**Artigos relevantes:**

| Artigo | Conteúdo |
|---|---|
| Art. 6.º | Obrigatoriedade de instrução em formato digital |
| Art. 7.º | Requisitos de assinatura eletrónica dos projetos |
| Art. 8.º | Responsabilidade do autor do projeto e coordenador |
| Art. 10.º | Formatos admitidos para entrega digital |

**Implicações para o Alvará:**
- Os ficheiros DWFX e IFC submetidos em portais de licenciamento devem conter assinatura eletrónica válida.
- Para submissão em portais que exijam conformidade plena com o DL 10/2024, recomenda-se ativar a opção **XAdES + ASiC-S** para ficheiros DWFX.
- Os ficheiros IFC são sempre assinados com XAdES-LT, conforme exigido.

---

### Portaria n.º 71-A/2024, de 27 de fevereiro

A **Portaria 71-A/2024** define os **requisitos técnicos para a assinatura eletrónica de projetos de arquitetura e especialidades** no âmbito do DL 10/2024.

**Requisitos técnicos estabelecidos:**

| Requisito | Especificação |
|---|---|
| Algoritmo de digest | SHA-256 ou superior |
| Formato de assinatura | XAdES, PAdES, CAdES, JAdES |
| Contentor | ASiC-S |
| Nível mínimo | BASELINE-T (com carimbo do tempo qualificado) |
| TSA | Qualificada, listada na EU Trust Service List |
| Nível recomendado | XAdES-LT / BASELINE-LT (com OCSP/CRL incorporados) |

A adoção dos formatos exigidos pela Portaria 71-A/2024 confere **presunção de conformidade com o eIDAS**.

O Alvará implementa todos estes requisitos na sua pipeline de assinatura XAdES + ASiC-S.

---

---

## Regulamento eIDAS — (UE) 910/2014

O **Regulamento eIDAS** (Electronic Identification and Authentication and Trust Services) estabelece o quadro legal europeu para as assinaturas eletrónicas.

### Níveis de assinatura

| Nível | Artigo eIDAS | Requisitos |
|---|---|---|
| Assinatura Eletrónica Simples (SES) | Art. 3(10) | Dados eletrónicos associados a signatário |
| Assinatura Eletrónica Avançada (AES) | Art. 26 | Ligada ao signatário, dados sob controlo exclusivo, deteta alterações, identifica signatário |
| Assinatura Eletrónica Qualificada (QES) | Art. 28 | AES + certificado qualificado + QSCD |

### Equiparação a assinatura manuscrita

O Art. 25.º §2 do eIDAS determina que uma **assinatura eletrónica qualificada** tem efeito jurídico equivalente a uma assinatura manuscrita em todos os Estados-Membros. As assinaturas produzidas com Cartão de Cidadão português satisfazem este requisito.

### Carimbos do tempo qualificados

O Art. 42.º do eIDAS estabelece os requisitos para **carimbos do tempo qualificados** (QTSPs):
- Ligação da data/hora aos dados com elevado grau de confiança.
- Emitidos por TSA qualificada listada na EU Trust Service List.
- Utilizam SHA-256 ou superior.

O Alvará utiliza por predefinição a TSA da AMA, qualificada e listada na EU Trust Service List portuguesa.

---

---

## Matriz de conformidade

| Requisito | Assinatura nativa DWFX | XAdES-B-B | XAdES-T | XAdES-LT |
|---|:---:|:---:|:---:|:---:|
| Assinatura eletrónica avançada (Art. 26 eIDAS) | Sim | Sim | Sim | Sim |
| Digest SHA-256 | Sim | Sim | Sim | Sim |
| Formato XAdES | Não | Sim | Sim | Sim |
| Contentor ASiC-S | Não | Sim | Sim | Sim |
| Carimbo do tempo qualificado (Art. 42 eIDAS) | Não | Não | Sim | Sim |
| Prova de não revogação incorporada (LTV) | Não | Não | Não | Sim |
| Portaria 71-A/2024 (nível mínimo) | Não | Não | Sim | Sim |
| Portaria 71-A/2024 (nível recomendado) | Não | Não | Não | Sim |
| Compatibilidade Autodesk Design Review | Sim | Não | Não | Não |

---

## Relatórios de Conformidade

O Alvará gera **Relatórios de Conformidade** em HTML auto-contido para cada ficheiro validado. Os relatórios incluem:

- Identificação do documento com **SHA-256** (impressão digital criptográfica)
- Resultado da validação (EU DSS ou validação nativa DWFX)
- Nível eIDAS da assinatura e classificação Portaria 71-A/2024
- Dados do certificado e estado de revogação OCSP em tempo real
- Conformidade PDF/A (ISO 19005)
- Enquadramento legal completo: eIDAS, DL 10/2024, Portaria 71-A/2024
- Conclusões estruturadas com verificações ponto a ponto

Para **validação em lote**, o separador *Validar Lote* processa múltiplos ficheiros e gera um **relatório consolidado** com tabela-resumo e secções expansíveis por documento.

---

## Recomendações por caso de uso

### Submissão em portal de licenciamento (Licenciamento Zero, etc.)

- Ativar **XAdES + ASiC-S** para DWFX (Ferramentas › Configurações › Segurança).
- Manter **TSA configurada** (padrão: AMA).
- Manter **LTV ativo** (padrão).
- Resultado: ficheiro `.asics` com XAdES-LT, conforme DL 10/2024 e Portaria 71-A/2024.

### Revisão interna / partilha com equipa

- Modo padrão é suficiente.
- O ficheiro abre diretamente no Autodesk Design Review.
- Não é necessário qualquer software adicional para visualizar.

### Arquivo a longo prazo (> 5 anos)

- XAdES-LT com LTV ativo é obrigatório para garantir validação futura sem acesso à internet.
- PDF deve cumprir PDF/A-2 ou PDF/A-3 (ISO 19005-2 / ISO 19005-3).
- Considerar renovação periódica da assinatura (re-signing com carimbo do tempo mais recente) para manter a validade ao longo do tempo.

---

## Referências normativas

| Documento | Referência |
|---|---|
| DL 10/2024 | [DRE — Decreto-Lei 10/2024](https://diariodarepublica.pt/dr/detalhe/decreto-lei/10-2024-867048188) |
| Portaria 71-A/2024 | [DRE — Portaria 71-A/2024](https://diariodarepublica.pt/dr/detalhe/portaria/71-a-2024-853867971) |
| Regulamento eIDAS | [EUR-Lex — Reg. (UE) 910/2014](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=CELEX:32014R0910) |
| RFC 3161 (TSA) | [IETF RFC 3161](https://tools.ietf.org/html/rfc3161) |
| EU Trust Service List | [ec.europa.eu/tools/lotl](https://eidas.ec.europa.eu/efts/browser/screen/tLBrowser) |

---

## Aviso legal

O Alvará é uma ferramenta técnica que implementa os mecanismos criptográficos descritos. O utilizador é o único responsável por:
- Verificar que o certificado utilizado tem a classe adequada ao ato jurídico em causa.
- Cumprir os requisitos específicos de cada portal de submissão.
- Garantir que o conteúdo dos ficheiros assinados é correto e definitivo antes da assinatura.

Os autores do Alvará não assumem qualquer responsabilidade pela validade jurídica das assinaturas produzidas.
