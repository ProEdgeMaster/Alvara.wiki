# Guia do Utilizador

---

## Interface principal

A janela principal divide-se em três áreas:

| Área | Descrição |
|---|---|
| **Painel superior** | Barra de menus (Ficheiro, Certificado, Ações, Ferramentas, Ajuda) |
| **Painel central** | Zona de largada, estado da assinatura e controlos de assinatura |
| **Barra de estado** | Mensagens de progresso e resultado das operações |

---

## Abrir um ficheiro

A aplicação aceita os seguintes formatos:

| Formato | Tratamento |
|---|---|
| `.dwfx` | Assinatura nativa ou XAdES-LT + ASiC-S |
| `.ifc` | Sempre XAdES-LT + ASiC-S |
| `.pdf` | Assinatura PAdES (visível ou invisível) |
| `.docx`, `.doc` | Convertido para PDF antes de assinar |

Métodos de abertura:
- **Arrastar e largar** o ficheiro sobre a zona central
- Menu **Ficheiro › Abrir**
- **Enviar Para** no Explorador de Ficheiros (clique direito › Enviar Para › Assinar com Alvará)
- Argumento de linha de comandos: `Alvara.exe "caminho\para\ficheiro.dwfx"`

Ao abrir, a aplicação verifica automaticamente se o ficheiro já está assinado e apresenta o emblema correspondente. Para ficheiros DOCX ou DOC, é apresentada uma sobreposição animada durante a conversão para PDF.

---

## Estado da assinatura

Após abrir um ficheiro, a aplicação apresenta um dos seguintes estados:

| Estado | Significado |
|---|---|
| **Sem assinatura** | O ficheiro não contém assinatura digital |
| **Assinado** | O ficheiro contém uma assinatura íntegra |
| **Assinado (não validado)** | Assinatura presente mas não verificada contra OCSP/CRL |

---

## Selecionar o certificado

No painel **Certificado**, escolha o método de assinatura. Consulte [Certificados Digitais](Certificados-Digitais) para configurar cada método.

### Cartão de Cidadão

Requer:
- Cartão de Cidadão inserido no leitor de cartões
- Software Autenticação.gov instalado e em execução

Clique em **Atualizar CC**. A aplicação deteta automaticamente o certificado de assinatura.

### Ficheiro PFX

1. Clique em **Usar PFX**.
2. Navegue até ao ficheiro `.pfx` ou `.p12`.
3. A palavra-passe será solicitada no momento da assinatura.

### Windows Certificate Store

1. A aplicação lista os certificados instalados em `CurrentUser\My` e `LocalMachine\My`.
2. Selecione o certificado pretendido na janela de seleção do Windows.

Os certificados instalados pelo software **Autenticação.gov** aparecem automaticamente nesta lista.

---

## Assinar

Após selecionar o ficheiro e o certificado, clique em **Assinar Documento**.

### Fluxo para PDF

Antes de assinar, escolha o modo no seletor que aparece acima do botão:

- **Visível** *(predefinição)* — abre a janela de posicionamento da assinatura. Arraste um retângulo sobre a página pretendida para definir onde o elemento visual ficará no documento (nome, data, entidade certificadora). Use o navegador de páginas para escolher a página.
- **Invisível** — aplica a assinatura criptográfica sem qualquer elemento gráfico, preservando o layout do documento.

### Fluxo para DWFX

**Modo predefinido:**
1. A assinatura digital é incorporada diretamente no ficheiro `.dwfx`.
2. O ficheiro resultante é compatível com Autodesk Design Review.

**Modo XAdES + ASiC-S** (requer ativação em Ferramentas › Configurações › Segurança):
1. O ficheiro original é incluído num contentor ZIP conforme ETSI EN 319 162-1.
2. É obtido carimbo do tempo RFC 3161 da TSA configurada (XAdES-T).
3. Se LTV ativo, são incorporadas respostas OCSP e listas CRL (XAdES-LT).
4. O ficheiro resultante tem extensão `.asics`.

### Fluxo para IFC

O IFC segue sempre o fluxo XAdES + ASiC-S. O nível de assinatura obtido depende da configuração da TSA e do LTV.

### Fluxo para DOCX / DOC

O documento é convertido automaticamente para PDF e segue o fluxo PDF descrito acima.

### Confirmação de assinatura

Se a opção **Exigir confirmação antes de assinar** estiver ativa (predefinição), é apresentada uma janela de confirmação com os detalhes do certificado antes de prosseguir.

---

## Validar assinatura

A validação consulta os servidores OCSP/CRL da autoridade certificadora e verifica:
- Integridade do ficheiro (hash SHA-256)
- Validade temporal do certificado
- Estado de revogação em tempo real

**Como validar:**
1. Abra um ficheiro assinado.
2. Clique em **Validar Assinatura** (visível quando o ficheiro está assinado), ou aceda a **Ações › Validar Assinatura**.
3. Aguarde a resposta dos servidores OCSP/CRL (limite: 15 segundos).

**Resultados possíveis:**

| Resultado | Significado |
|---|---|
| **Válido** | Certificado válido, não revogado, cadeia reconhecida |
| **Revogado** | O certificado foi revogado pela autoridade emissora |
| **Expirado** | O certificado ultrapassou a data de validade |
| **Cadeia não reconhecida** | Não foi possível verificar a cadeia de certificação |
| **Erro de rede** | Não foi possível contactar os servidores OCSP/CRL |

> A validação requer ligação à internet. Em redes corporativas, verifique se os endereços OCSP/CRL do certificado estão acessíveis.

---

## Menu Certificado

| Opção | Descrição |
|---|---|
| **Cartão de Cidadão** | Detetar certificado CC no leitor |
| **Ficheiro PFX** | Selecionar ficheiro `.pfx` / `.p12` |
| **Windows Store** | Listar certificados instalados no sistema |
| **Validar Assinatura** | Verificar a assinatura do ficheiro aberto (OCSP/CRL) |
| **Autenticacao.gov** *(validação externa)* | Abre o portal de validação da AMA |
| **eIDAS Dashboard** *(validação externa)* | Abre o portal de validação eIDAS da Comissão Europeia |

---

## Menu Ferramentas

| Opção | Descrição |
|---|---|
| **Configurações** | Abre a janela de configurações (CONFIGURAÇÃO) |
| **Manual do Utilizador** | Abre o manual integrado na aplicação (DOCUMENTAÇÃO) |

---

## Menu Ajuda

| Opção | Descrição |
|---|---|
| **Sobre** | Versão da aplicação e informações de licença |

---

## Linha de comandos

A aplicação pode ser invocada com um argumento para abrir diretamente um ficheiro:

```
Alvara.exe "C:\Projectos\planta_piso0.dwfx"
```

Esta funcionalidade é utilizada internamente pela integração **Enviar Para**.
