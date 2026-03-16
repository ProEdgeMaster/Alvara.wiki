# Assinatura XAdES / ASiC-S

Esta página descreve a arquitetura técnica das assinaturas produzidas pelo Alvará para ficheiros IFC e (opcionalmente) DWFX.

---

## Visão geral

O Alvará implementa dois mecanismos de assinatura distintos:

| Mecanismo | Ficheiros | Norma | Compatibilidade |
|---|---|---|---|
| **Assinatura nativa** | DWFX (predefinição) | ECMA-376, Open Packaging Convention | Autodesk Design Review, qualquer leitor OPC/XPS |
| **XAdES + ASiC-S** | IFC (sempre), DWFX (opcional), PDF | ETSI EN 319 132, ETSI EN 319 162, ETSI EN 319 122 | Portais BIM eIDAS, validadores XAdES/PAdES |

---

## Contentor ASiC-S (Associated Signature Containers)

O formato **ASiC-S** (ETSI EN 319 162-1) é um contentor ZIP com estrutura normalizada:

```
ficheiro.asics  (ZIP)
├── mimetype                    ← não comprimido, primeiro elemento
├── planta_piso0.dwfx           ← (ou .ifc) — ficheiro original
└── META-INF/
    └── signatures.xml          ← assinatura XAdES
```

### Regras de conformidade ASiC-S

- O elemento `mimetype` é o **primeiro** no arquivo ZIP, **sem compressão** (stored), para permitir a deteção rápida do tipo MIME.
- O tipo MIME do contentor é `application/vnd.etsi.asic-s+zip`.
- Só pode existir **um** ficheiro de dados no contentor (ASiC-S, por oposição ao ASiC-E que admite múltiplos).
- A assinatura está sempre em `META-INF/signatures.xml`.

### Tipos MIME dos ficheiros de dados

| Formato | Tipo MIME |
|---|---|
| IFC | `application/x-step` |
| DWFX | `model/vnd.dwfx+xps` |

---

## Níveis XAdES

O Alvará produz assinaturas nos seguintes níveis, consoante a configuração:

### XAdES-B-B (baseline)

- Assinatura XML com `SignedInfo`, `SignatureValue`, `KeyInfo` e `SignedProperties`.
- Inclui referência ao ficheiro de dados (digest SHA-256), referência às propriedades assinadas e o certificado de assinatura incorporado em `KeyInfo/X509Data`.
- Cadeia de certificação completa incorporada (`X509Certificate` para cada elemento da cadeia).

### XAdES-T (com carimbo do tempo)

- Exige uma TSA (Time Stamping Authority) configurada.
- O Alvará envia o hash SHA-256 do `SignatureValue` à TSA via protocolo RFC 3161.
- A resposta da TSA (token de carimbo do tempo) é incorporada como elemento `SignatureTimeStamp` dentro de `UnsignedSignatureProperties`.
- Garante prova da existência da assinatura no momento indicado pelo carimbo.

### XAdES-LT (com dados de validação a longo prazo)

- Requer XAdES-T como pré-requisito.
- O Alvará consulta os servidores OCSP e/ou descarrega as CRL da autoridade emissora do certificado de assinatura.
- As respostas OCSP e CRL são incorporadas no elemento `RevocationValues` dentro de `UnsignedSignatureProperties`.
- Permite validar a assinatura **sem acesso à internet**, anos após a assinatura, pois toda a prova de não revogação está incorporada no próprio ficheiro.

---

## Processo técnico de assinatura

### 1. Preparação do contentor

```
1. Criar arquivo ZIP em memória
2. Escrever "mimetype" (stored, sem compressão) como primeiro elemento
3. Adicionar o ficheiro de dados (deflate)
4. Construir estrutura META-INF/
```

### 2. Cálculo do digest do ficheiro

```
SHA-256(ficheiro_de_dados) → Reference[@URI="nome_ficheiro"]
```

### 3. Construção do XAdES-B-B

```xml
<Signature>
  <SignedInfo>
    <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
    <SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
    <Reference URI="ficheiro.ifc">          <!-- digest do ficheiro -->
    <Reference URI="#SignedProperties">     <!-- digest das propriedades -->
  </SignedInfo>
  <SignatureValue>...</SignatureValue>
  <KeyInfo>
    <X509Data>                              <!-- certificado + cadeia -->
  </KeyInfo>
  <Object>
    <QualifyingProperties>
      <SignedProperties>
        <SignedSignatureProperties>
          <SigningTime>2025-01-15T10:30:00Z</SigningTime>
          <SigningCertificateV2>            <!-- hash SHA-256 do cert -->
```

### 4. Assinatura RSA

- Canonicalização XML do `SignedInfo` com C14N exclusivo.
- Assinatura RSA-SHA256 com a chave privada do certificado.
- O valor da assinatura é colocado em `SignatureValue`.

### 5. Carimbo do tempo (XAdES-T)

```
hash = SHA-256(SignatureValue)
token = TSA.Request(hash, nonce, requireCert=true, algorithm=SHA-256)
→ incorporado em UnsignedSignatureProperties/SignatureTimeStamp
```

### 6. Dados LTV (XAdES-LT)

```
Para cada certificado na cadeia:
  1. Consultar OCSP (RFC 6960) — CertID calculado com SHA-1 (obrigatório por RFC)
  2. Ou descarregar CRL (RFC 5280) se OCSP não disponível
  3. Incorporar em RevocationValues/OCSPValues ou RevocationValues/CRLValues
```

### 7. Escrita do contentor final

```
META-INF/signatures.xml ← XML com todos os elementos XAdES
→ fechado e escrito em disco como .asics
```

---

## Algoritmos criptográficos

| Função | Algoritmo |
|---|---|
| Digest de ficheiro e certificado | SHA-256 |
| Digest para OCSP CertID | SHA-1 (obrigatório por RFC 6960) |
| Algoritmo de assinatura | RSA-SHA256 |
| Canonicalização XML | C14N 1.0 (http://www.w3.org/TR/2001/REC-xml-c14n-20010315) |
| Timestamp (TSA) | SHA-256 |

---

## Servidor TSA (Time Stamping Authority)

O Alvará utiliza por defeito a TSA da **AMA (Agência para a Modernização Administrativa)**:

```
http://ts.cartaodecidadao.pt/tsa/server
```

Esta TSA é qualificada e listada na **EU Trust Service List** portuguesa. As alternativas qualificadas incluem:

| TSA | URL |
|---|---|
| AMA / Cartão de Cidadão | `http://ts.cartaodecidadao.pt/tsa/server` |
| Multicert | `http://timestamp.multicert.com` |
| DigitalSign | Consultar documentação do prestador |

Para conformidade com eIDAS (Art. 42.º do Reg. 910/2014), o carimbo do tempo deve ser emitido por uma **TSA qualificada** listada na EU Trust Service List.

A TSA pode ser configurada em **Ferramentas › Configurações › Segurança › Servidor TSA**.

---

## Assinatura nativa DWFX (predefinição)

Quando a opção XAdES não está ativa para DWFX, o Alvará utiliza o mecanismo nativo do Open Packaging Convention:

- A assinatura é incorporada directamente nas **Relationships** e **Parts** do ZIP do DWFX.
- Utiliza `System.IO.Packaging.PackageDigitalSignatureManager` do .NET.
- O algoritmo de digest é SHA-256; o algoritmo de assinatura é RSA-SHA256.
- O ficheiro resultante é idêntico ao original em formato e abre normalmente no Autodesk Design Review.
- **Não é conforme com XAdES nem com ASiC-S** — não é adequado para submissão em portais BIM que exijam eIDAS ou DL 10/2024.

---

## Validação de assinaturas XAdES

Para validar externamente um ficheiro `.asics` produzido pelo Alvará:

- **DSS (Digital Signature Services)** da Comissão Europeia — [ec.europa.eu/digital-building-blocks/DSS](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/Digital+Signature+Services+-+DSS) — ferramenta de referência open-source.
- **Autenticação.gov** — validador online português.
- Portais BIM conformes com DL 10/2024 (ex.: Licenciamento Zero).

O validador interno do Alvará (botão **Validar Assinatura**) verifica assinaturas nativas em DWFX. Para validar ASiC-S/XAdES, utilize um dos validadores externos acima.
