# Guia do Utilizador

---

## Interface principal

A janela principal divide-se em três áreas:

| Área | Descrição |
|---|---|
| **Painel superior** | Barra de menus (Ficheiro, Ferramentas, Ações, Ajuda) |
| **Painel central** | Informação do ficheiro aberto, estado da assinatura e controlos de assinatura |
| **Barra de estado** | Mensagens de progresso e estado da operação |

---

## Abrir um ficheiro

### DWFX

Formatos suportados: `.dwfx` (Autodesk Design Review / DWF XPS).

Métodos de abertura:
- Menu **Ficheiro › Abrir** — selecione um ficheiro `.dwfx`
- **Arrastar e largar** o ficheiro sobre a janela
- **Enviar Para** no Explorador de Ficheiros (clique direito › Enviar Para › Assinar com Alvará)
- Argumento de linha de comandos: `Alvara.exe "caminho\para\ficheiro.dwfx"`

Ao abrir, a aplicação verifica automaticamente se o ficheiro já está assinado e apresenta o emblema correspondente.

### IFC

Formatos suportados: `.ifc` (Industry Foundation Classes, openBIM).

O processo de abertura é idêntico ao do DWFX. Os ficheiros IFC são sempre assinados com XAdES-LT + ASiC-S, independentemente das opções de configuração.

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

Clique em **Usar Cartão de Cidadão**. A aplicação deteta automaticamente o certificado de assinatura do CC.

### Ficheiro PFX

1. Clique em **Selecionar PFX**.
2. Navegue até ao ficheiro `.pfx` ou `.p12`.
3. Introduza a palavra-passe do ficheiro quando solicitado.

### Windows Certificate Store

1. Clique em **Selecionar do Armazenamento Windows**.
2. A aplicação lista os certificados com capacidade de assinatura digital instalados em `CurrentUser\My` e `LocalMachine\My`.
3. Selecione o certificado pretendido e clique em **OK**.

Os certificados instalados pelo software **Autenticação.gov** aparecem automaticamente nesta lista.

---

## Assinar

Após selecionar o ficheiro e o certificado, clique em **Assinar**.

### Fluxo para DWFX

**Modo predefinido (OPC in-place):**
1. O ficheiro é copiado para a pasta de saída (ou para a mesma pasta com sufixo `_assinado`).
2. A assinatura digital é incorporada diretamente no contentor OPC/XPS do DWFX.
3. O ficheiro resultante é compatível com Autodesk Design Review.

**Modo XAdES + ASiC-S** (requer ativação em Ferramentas › Configurações › Segurança):
1. O ficheiro original é incluído num contentor ZIP conforme ETSI EN 319 162-1.
2. É gerado um ficheiro `META-INF/signatures.xml` com assinatura XAdES-B-B.
3. É obtido um carimbo do tempo RFC 3161 da TSA configurada (XAdES-T).
4. Se a validação LTV estiver activa, são incorporadas respostas OCSP e listas CRL (XAdES-LT).
5. O ficheiro resultante tem a extensão `.asics`.

### Fluxo para IFC

O IFC segue sempre o fluxo XAdES + ASiC-S (passos 1–5 acima). O nível de assinatura obtido depende da configuração da TSA e do LTV.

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
2. Clique no botão **Validar Assinatura** (visível quando o ficheiro está assinado), ou aceda a **Ações › Validar Assinatura**.
3. Aguarde a resposta dos servidores OCSP/CRL (limite: 15 segundos).

**Resultados possíveis:**

| Resultado | Significado |
|---|---|
| **Válido** | Certificado válido, não revogado, cadeia reconhecida |
| **Revogado** | O certificado foi revogado pela autoridade emissora |
| **Expirado** | O certificado ultrapassou a data de validade |
| **Cadeia não reconhecida** | Não foi possível verificar a cadeia de certificação |
| **Erro de rede** | Não foi possível contactar os servidores OCSP/CRL (limite de tempo excedido) |

> A validação requer ligação à internet. Em redes corporativas, verifique se os endereços OCSP/CRL do certificado estão acessíveis.

---

## Menu Ferramentas

| Opção | Descrição |
|---|---|
| **Configurações** | Abre a janela de configurações da aplicação |
| **Instalar Send To** | Regista a entrada no menu Enviar Para do Explorador |
| **Remover Send To** | Remove a entrada do menu Enviar Para |

---

## Menu Ajuda

| Opção | Descrição |
|---|---|
| **Manual do Utilizador** | Abre o manual integrado na aplicação |
| **Sobre** | Versão da aplicação e informações de licença |

---

## Linha de comandos

A aplicação pode ser invocada com um argumento para abrir diretamente um ficheiro (útil para scripts ou integrações):

```
Alvara.exe "C:\Projectos\planta_piso0.dwfx"
```

Esta funcionalidade é utilizada internamente pela integração **Enviar Para**.
