# Conformidade Legal

Esta página descreve o enquadramento legal e normativo que fundamenta o Alvará, com particular ênfase no Decreto-Lei 10/2024 e nas Portarias complementares, bem como no Regulamento eIDAS da União Europeia.

---

## Enquadramento português

### Decreto-Lei n.o 10/2024, de 9 de janeiro

O **DL 10/2024** estabelece o **regime jurídico da desmaterialização dos procedimentos de controlo prévio de operações urbanísticas**, tornando obrigatória a utilização de ficheiros digitais assinados para a instrução de processos de licenciamento.

**Artigos relevantes:**

| Artigo | Conteudo |
|---|---|
| Art. 6.o | Obrigatoriedade de instrução em formato digital |
| Art. 7.o | Requisitos de assinatura eletrónica dos projetos |
| Art. 8.o | Responsabilidade do autor do projeto e coordenador |
| Art. 10.o | Formatos admitidos para entrega digital |

**Implicações para o Alvará:**
- Os ficheiros DWFX e IFC submetidos em portais de licenciamento devem conter assinatura eletrónica válida.
- Para submissao em portais que exijam conformidade plena com o DL 10/2024, recomenda-se activar a opcao **XAdES + ASiC-S** para ficheiros DWFX.
- Os ficheiros IFC são sempre assinados com XAdES-LT, conforme exigido.

---

### Portaria n.o 71-A/2024, de 27 de fevereiro

A **Portaria 71-A/2024** define os **requisitos técnicos para a assinatura eletrónica de projetos de arquitetura e especialidades** no âmbito do DL 10/2024.

**Requisitos técnicos estabelecidos:**

| Requisito | Especificacao |
|---|---|
| Algoritmo de digest | SHA-256 ou superior |
| Formato de assinatura | XAdES (XML Advanced Electronic Signatures) |
| Contentor | ASiC-S (ETSI EN 319 162-1) |
| Nivel minimo | XAdES-T (com carimbo do tempo qualificado) |
| TSA | Qualificada, listada na EU Trust Service List |
| Nivel recomendado | XAdES-LT (com OCSP/CRL incorporados) |

O Alvará implementa todos estes requisitos na sua pipeline de assinatura XAdES + ASiC-S.

---

### Portaria n.o 71-B/2024, de 27 de fevereiro

A **Portaria 71-B/2024** estabelece os **formatos de ficheiro admitidos** para os projetos de construção submetidos digitalmente:

| Disciplina | Formato obrigatório | Formato alternativo |
|---|---|---|
| Arquitetura | IFC (openBIM) | DWFX |
| Estruturas | IFC | DWFX |
| Especialidades MEP | IFC | DWFX |
| Documentos escritos | PDF/A | — |

**Nota:** A Portaria 71-B/2024 estabelece o IFC como formato de referência. O DWFX é admitido em portais compatíveis. Quando submetido DWFX em portais que exijam conformidade plena eIDAS, deve ser utilizado o modo XAdES + ASiC-S do Alvará.

---

## Regulamento eIDAS (UE) 910/2014

O **Regulamento eIDAS** (Electronic Identification and Authentication and Trust Services) estabelece o quadro legal europeu para as assinaturas eletrónicas.

### Níveis de assinatura

| Nivel | Artigo eIDAS | Requisitos |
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

## Matriz de conformidade

| Requisito | Assinatura nativa DWFX (padrão) | XAdES-B-B | XAdES-T | XAdES-LT |
|---|:---:|:---:|:---:|:---:|
| Assinatura electronica avancada (Art. 26 eIDAS) | Sim | Sim | Sim | Sim |
| Digest SHA-256 | Sim | Sim | Sim | Sim |
| Formato XAdES | Nao | Sim | Sim | Sim |
| Contentor ASiC-S | Nao | Sim | Sim | Sim |
| Carimbo do tempo qualificado (Art. 42 eIDAS) | Nao | Nao | Sim | Sim |
| Prova de nao-revogacao incorporada (LTV) | Nao | Nao | Nao | Sim |
| Portaria 71-A/2024 (nivel minimo) | Nao | Nao | Sim | Sim |
| Portaria 71-A/2024 (nivel recomendado) | Nao | Nao | Nao | Sim |
| Compatibilidade Autodesk Design Review | Sim | Nao | Nao | Nao |

---

## Recomendacoes por caso de uso

### Submissao em portal de licenciamento (Licenciamento Zero, etc.)

- Actitar **XAdES + ASiC-S** para DWFX (Ferramentas › Configuracoes › Seguranca).
- Manter **TSA configurada** (padrao: AMA).
- Manter **LTV activo** (padrao).
- Resultado: ficheiro `.asics` com XAdES-LT, conforme DL 10/2024 e Portaria 71-A/2024.

### Revisao interna / partilha com equipa

- Modo padrão e suficiente.
- O ficheiro abre directamente no Autodesk Design Review.
- Nao e necessario qualquer software adicional para visualizar.

### Arquivo a longo prazo (> 5 anos)

- XAdES-LT com LTV activo e obrigatorio para garantir validacao futura sem acesso a internet.
- Considerar renovacao periodica da assinatura (re-signing com carimbo do tempo mais recente) para manter a validade ao longo do tempo.

---

## Referencias normativas

| Documento | Referencia |
|---|---|
| DL 10/2024 | [DRE — Decreto-Lei 10/2024](https://dre.pt/dre/detalhe/decreto-lei/10-2024-880613) |
| Portaria 71-A/2024 | [DRE — Portaria 71-A/2024](https://diariodarepublica.pt/dr/detalhe/portaria/71-a-2024-853867971) |
| Portaria 71-B/2024 | [DRE — Portaria 71-B/2024](https://diariodarepublica.pt/dr/detalhe/portaria/71-b-2024-853867972) |
| Regulamento eIDAS | [EUR-Lex — Reg. (UE) 910/2014](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=CELEX:32014R0910) |
| XAdES baseline | [ETSI EN 319 132-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31913201/) |
| ASiC-S | [ETSI EN 319 162-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31916201/) |
| RFC 3161 (TSA) | [IETF RFC 3161](https://tools.ietf.org/html/rfc3161) |
| EU Trust Service List | [ec.europa.eu/tools/lotl](https://eidas.ec.europa.eu/efts/browser/screen/tLBrowser) |

---

## Aviso legal

O Alvará é uma ferramenta técnica que implementa os mecanismos criptográficos descritos. O utilizador é o único responsável por:
- Verificar que o certificado utilizado tem a classe adequada ao ato jurídico em causa.
- Cumprir os requisitos específicos de cada portal de submissão.
- Garantir que o conteúdo dos ficheiros assinados é correto e definitivo antes da assinatura.

A Anthropic e os autores do Alvará não assumem qualquer responsabilidade pela validade jurídica das assinaturas produzidas.
