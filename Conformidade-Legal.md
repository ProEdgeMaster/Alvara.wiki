# Conformidade Legal e Normativa

Esta página descreve o enquadramento legal e normativo que fundamenta o Alvará, com particular ênfase no Decreto-Lei 10/2024, nas Portarias complementares, no Regulamento eIDAS e nas normas harmonizadas ETSI EN 319 ao abrigo do Regulamento (UE) n.º 1025/2012.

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
| Formato de assinatura | XAdES (ETSI EN 319 132), PAdES (ETSI EN 319 142), CAdES (ETSI EN 319 122), JAdES |
| Contentor | ASiC-S (ETSI EN 319 162-1) |
| Nível mínimo | BASELINE-T (com carimbo do tempo qualificado) |
| TSA | Qualificada, listada na EU Trust Service List |
| Nível recomendado | XAdES-LT / BASELINE-LT (com OCSP/CRL incorporados) |

Os formatos exigidos pela Portaria 71-A/2024 são normas harmonizadas ao abrigo do Reg. (UE) n.º 1025/2012, pelo que a sua adoção confere **presunção de conformidade com o eIDAS**.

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

## Regulamento (UE) n.º 1025/2012 — Normalização europeia

O **Reg. (UE) n.º 1025/2012** estabelece o **quadro europeu de normalização** e define o mecanismo pelo qual a Comissão Europeia emite mandatos de normalização ao ETSI, CEN e CENELEC.

### Relevância para assinaturas digitais

Ao abrigo deste regulamento, o ETSI publicou a **série EN 319** de normas harmonizadas para assinaturas eletrónicas avançadas (AdES). Estas normas:

- São **obrigatoriamente aceites** por todos os Estados-Membros.
- Conferem **presunção de conformidade** com os requisitos do eIDAS.
- São referenciadas explicitamente pela **Portaria 71-A/2024** como os formatos exigidos.

### Normas ETSI EN 319 aplicáveis

| Norma | Formato | Aplicação no Alvará |
|---|---|---|
| ETSI EN 319 102-1 | Validação AdES | Motor de validação EU DSS (relatórios de conformidade) |
| ETSI EN 319 122-1 | CAdES | Assinaturas em formato CAdES (PDF PAdES subjacente) |
| ETSI EN 319 132-1 | XAdES baseline | Assinatura DWFX/IFC em modo XAdES + ASiC-S |
| ETSI EN 319 142-1 | PAdES baseline | Assinatura PDF (visível/invisível) |
| ETSI EN 319 162-1 | ASiC-S | Contentor de assinatura (.asics) para DWFX/IFC |

### Assinatura nativa DWFX e Reg. 1025/2012

A assinatura nativa DWFX (incorporada no ficheiro .dwfx) **não está abrangida por nenhuma norma ETSI EN 319** e, por conseguinte, não goza da presunção de conformidade com o eIDAS conferida pelo Reg. 1025/2012. Para efeitos de conformidade regulatória plena, recomenda-se o modo **XAdES + ASiC-S**.

---

## Matriz de conformidade

| Requisito | Assinatura nativa DWFX | XAdES-B-B | XAdES-T | XAdES-LT |
|---|:---:|:---:|:---:|:---:|
| Assinatura eletrónica avançada (Art. 26 eIDAS) | Sim | Sim | Sim | Sim |
| Digest SHA-256 | Sim | Sim | Sim | Sim |
| Formato XAdES (ETSI EN 319 132) | Não | Sim | Sim | Sim |
| Contentor ASiC-S (ETSI EN 319 162) | Não | Sim | Sim | Sim |
| Norma harmonizada Reg. 1025/2012 | Não | Sim | Sim | Sim |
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
- Enquadramento legal completo: eIDAS, DL 10/2024, Portaria 71-A/2024, **Reg. (UE) 1025/2012 / ETSI EN 319**
- Conclusões estruturadas com verificações ponto a ponto

Para **validação em lote**, o separador *Validar Lote* processa múltiplos ficheiros e gera um **relatório consolidado** com tabela-resumo e secções expansíveis por documento.

---

## Recomendações por caso de uso

### Submissão em portal de licenciamento (Licenciamento Zero, etc.)

- Ativar **XAdES + ASiC-S** para DWFX (Ferramentas › Configurações › Segurança).
- Manter **TSA configurada** (padrão: AMA).
- Manter **LTV ativo** (padrão).
- Resultado: ficheiro `.asics` com XAdES-LT, conforme DL 10/2024, Portaria 71-A/2024 e ETSI EN 319 132/162.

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
| Reg. Normalização | [EUR-Lex — Reg. (UE) 1025/2012](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=CELEX:32012R1025) |
| XAdES baseline | [ETSI EN 319 132-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31913201/) |
| PAdES baseline | [ETSI EN 319 142-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31914201/) |
| CAdES baseline | [ETSI EN 319 122-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31912201/) |
| ASiC-S | [ETSI EN 319 162-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31916201/) |
| Validação AdES | [ETSI EN 319 102-1](https://www.etsi.org/deliver/etsi_en/319100_319199/31910201/) |
| RFC 3161 (TSA) | [IETF RFC 3161](https://tools.ietf.org/html/rfc3161) |
| EU Trust Service List | [ec.europa.eu/tools/lotl](https://eidas.ec.europa.eu/efts/browser/screen/tLBrowser) |

---

## Aviso legal

O Alvará é uma ferramenta técnica que implementa os mecanismos criptográficos descritos. O utilizador é o único responsável por:
- Verificar que o certificado utilizado tem a classe adequada ao ato jurídico em causa.
- Cumprir os requisitos específicos de cada portal de submissão.
- Garantir que o conteúdo dos ficheiros assinados é correto e definitivo antes da assinatura.

Os autores do Alvará não assumem qualquer responsabilidade pela validade jurídica das assinaturas produzidas.
