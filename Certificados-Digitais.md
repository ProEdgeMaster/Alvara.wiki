# Certificados Digitais

O Alvará suporta três métodos de assinatura. Esta página descreve como configurar e utilizar cada um.

---

## Cartão de Cidadão

### Pré-requisitos

1. **Leitor de cartões** compatível com PC/SC (a maioria dos leitores USB modernos é compatível).
2. **Software Autenticação.gov** instalado. Disponível em [autenticacao.gov.pt/cc-aplicacao](https://www.autenticacao.gov.pt/cc-aplicacao).
3. **Cartão de Cidadão** válido e inserido no leitor.
4. Conhecimento do **PIN de assinatura** do cartão.

### Verificar a instalação do middleware

Abra a aplicação **Autenticação.gov** e confirme que o cartão é reconhecido. Se o cartão não aparecer, reinstale o middleware ou experimente outro leitor.

### Utilizar no Alvará

1. Insira o Cartão de Cidadão no leitor antes de abrir o Alvará.
2. No painel **Certificado**, selecione **Cartão de Cidadão**.
3. A aplicação deteta automaticamente o certificado de assinatura qualificada.
4. Clique em **Assinar**. Ser-lhe-á solicitado o PIN de assinatura do cartão.

> O certificado do Cartão de Cidadão é um **Certificado Qualificado** (QC) emitido pela AMA (Agência para a Modernização Administrativa), qualificado ao abrigo do Regulamento eIDAS e listado na EU Trust Service List. As assinaturas produzidas equivalem a uma assinatura manuscrita (Art. 25.º §2 do eIDAS).

### Problemas comuns

| Problema | Solução |
|---|---|
| Cartão não detectado | Reinstale o software Autenticação.gov; experimente outro leitor |
| PIN bloqueado | Desbloqueie com o PUK na aplicação Autenticação.gov ou num balcão do IRN |
| Certificado expirado | Renove o Cartão de Cidadão num balcão do IRN |

---

## Ficheiro PFX / P12

### O que é um ficheiro PFX

Um ficheiro `.pfx` (ou `.p12`) é um contentor PKCS#12 que contém a chave privada e o certificado digital, protegidos por palavra-passe. É tipicamente emitido por:
- Prestadores de Serviços de Confiança (PSC): Multicert, DigitalSign, SCEE
- Autoridades Certificadoras empresariais (Active Directory CS, etc.)

### Utilizar no Alvará

1. No painel **Certificado**, clique em **Selecionar PFX**.
2. Navegue até ao ficheiro `.pfx` ou `.p12`.
3. Introduza a palavra-passe quando solicitado.
4. O certificado é carregado em memória para a sessão actual (não é guardado permanentemente).

> A palavra-passe do PFX não é guardada pela aplicação. É solicitada a cada utilização.

### Boas práticas de segurança

- Guarde o ficheiro PFX num local seguro (cofre de palavras-passe, HSM ou unidade cifrada).
- Não partilhe o ficheiro PFX por correio electrónico ou repositórios de código.
- Utilize palavras-passe longas e aleatórias.
- Se a chave privada for comprometida, contacte imediatamente a autoridade emissora para revogar o certificado.

---

## Windows Certificate Store

### O que é o Windows Certificate Store

O Windows Certificate Store é o repositório de certificados do sistema operativo. Inclui:
- Certificados instalados pela aplicação **Autenticação.gov** (com Cartão de Cidadão ou CMD — Chave Móvel Digital)
- Certificados empresariais distribuídos via Group Policy
- Certificados pessoais instalados manualmente

### Localizar o armazenamento

```
certmgr.msc           # Armazenamento do utilizador actual
certlm.msc            # Armazenamento da máquina local (requer privilégios de administrador)
```

Ou no PowerShell:
```powershell
# Listar certificados com capacidade de assinatura digital
Get-ChildItem Cert:\CurrentUser\My | Where-Object { $_.HasPrivateKey }
Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.HasPrivateKey }
```

### Utilizar no Alvará

1. No painel **Certificado**, clique em **Selecionar do Armazenamento Windows**.
2. A aplicação lista os certificados com chave privada disponível em `CurrentUser\My` e `LocalMachine\My`.
3. Os certificados com capacidade de assinatura digital aparecem primeiro.
4. Selecione o certificado e clique em **OK**.

### Chave Móvel Digital (CMD)

A **Chave Móvel Digital** da AMA pode ser configurada para instalar o certificado qualificado no Windows Certificate Store através da aplicação Autenticação.gov. Desta forma, é possível assinar sem ter o Cartão de Cidadão físico presente.

---

## Comparação entre métodos

| Critério | Cartão de Cidadão | PFX | Windows Store |
|---|---|---|---|
| Tipo de certificado | Qualificado (QC) | Avançado ou Qualificado | Variável |
| Chave privada | No chip do cartão (não exportável) | Ficheiro (portátil) | No Windows (pode ser exportável) |
| Nível eIDAS | QES (assinatura qualificada) | AES ou QES | AES ou QES |
| Mobilidade | Requer leitor físico | Ficheiro portátil | Ligado ao Windows |
| Renovação | No IRN (balcão) | Junto da CA emissora | Junto da CA emissora |

---

## Nível de assinatura eIDAS

O nível da assinatura produzida depende do certificado utilizado:

| Nível | Requisitos | Art. eIDAS |
|---|---|---|
| **Assinatura Eletrónica Simples (SES)** | Qualquer dado eletrónico associado ao signatário | Art. 3(10) |
| **Assinatura Eletrónica Avançada (AES)** | Ligada ao signatário, dados sob controlo exclusivo, deteta alterações, identifica o signatário | Art. 26.º |
| **Assinatura Eletrónica Qualificada (QES)** | AES + certificado qualificado + QSCD (dispositivo seguro de criação de assinaturas) | Art. 28.º |

O Cartão de Cidadão português cumpre os requisitos de **QES**: a chave privada está protegida no chip QSCD do cartão e não é exportável.
