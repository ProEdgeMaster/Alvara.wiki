# Configurações

A janela de configurações é acessível em **Ferramentas › Configurações**. Contém cinco separadores: **Geral**, **Segurança**, **Metadados**, **Depuração** e **Privacidade**. As alterações só ficam persistidas após clicar em **Guardar** (o botão fica vermelho quando existem alterações por guardar, e azul após guardar).

---

## Separador Geral

### Nome da Organização

Campo de texto livre. O nome da organização é registado nos metadados da assinatura digital e pode ser visível em ferramentas de visualização de assinaturas.

**Predefinição:** `Minha Organização`

### Pasta de Saída Predefinida

Define a pasta onde os ficheiros assinados são guardados. Clique em **Procurar...** para selecionar uma pasta.

- Se **definida**: os ficheiros assinados são sempre guardados nesta pasta, independentemente da localização do ficheiro original.
- Se **vazia**: os ficheiros assinados são guardados na mesma pasta que o ficheiro original (com sufixo `_assinado` ou extensão `.asics`).

**Predefinição:** vazio (mesma pasta do original)

### Tema

Controla o tema visual da aplicação:

| Opção | Comportamento |
|---|---|
| **Sistema (automático)** | Segue a preferência de tema do Windows (claro/escuro) |
| **Claro** | Força o tema claro, independentemente da preferência do sistema |
| **Escuro** | Força o tema escuro, independentemente da preferência do sistema |

**Predefinição:** Sistema (automático)

---

## Separador Segurança

### Exigir confirmação antes de assinar

Quando ativo, é apresentada uma janela de confirmação com os detalhes do certificado antes de cada assinatura. Permite verificar o certificado selecionado antes de prosseguir.

**Predefinição:** ativo

### Ativar registo de auditoria (Logs)

Quando ativo, é criado um ficheiro de log com o registo de cada assinatura efetuada (data/hora, ficheiro, certificado utilizado, resultado). O log é guardado em `%APPDATA%\Alvara\audit.log`.

**Predefinição:** ativo

### Criar cópia assinada do ficheiro original

Quando ativo, o ficheiro original não é modificado — é criada uma cópia com sufixo `_assinado` (para DWFX nativo) ou extensão `.asics` (para XAdES). Quando inativo, o ficheiro original é substituído pela versão assinada.

**Predefinição:** inativo (o ficheiro original é substituído)

### Assinar DWFX com XAdES + ASiC-S

Quando **inativo** (predefinição): os ficheiros DWFX são assinados com o mecanismo nativo in-place, compatível com Autodesk Design Review.

Quando **ativo**: os ficheiros DWFX são assinados com XAdES-LT + ASiC-S, idêntico ao fluxo IFC. O ficheiro resultante tem a extensão `.asics`. Este modo é necessário para submissão em portais BIM que exijam conformidade com DL 10/2024 e eIDAS.

> Os ficheiros IFC são sempre assinados com XAdES + ASiC-S, independentemente desta opção.

**Predefinição:** inativo

### Servidor TSA (Carimbo do Tempo RFC 3161)

URL da TSA (Time Stamping Authority) qualificada para a emissão de carimbos do tempo. Apenas relevante quando o modo XAdES está ativo (para IFC ou DWFX com XAdES).

| TSA | URL |
|---|---|
| AMA / Cartão de Cidadão (predefinição) | `http://ts.cartaodecidadao.pt/tsa/server` |
| Multicert | `http://timestamp.multicert.com` |
| DigitalSign | Consultar documentação do prestador |

Para conformidade com eIDAS (Art. 42.º), deve ser utilizada uma TSA qualificada listada na **EU Trust Service List**.

**Predefinição:** `http://ts.cartaodecidadao.pt/tsa/server`

### Validação a longo prazo (LTV) — embeber OCSP/CRL no contentor ASiC-S

Quando **ativo** (predefinição): as respostas OCSP e listas CRL da autoridade certificadora são incorporadas no contentor ASiC-S no momento da assinatura. Isto eleva a assinatura ao nível **XAdES-LT**.

Benefícios do LTV ativo:
- A assinatura pode ser validada **sem acesso à internet**, anos após a assinatura.
- A prova de não revogação está incorporada no próprio ficheiro.
- Conformidade com Portaria 71-A/2024 (nível recomendado).

Quando **inativo**: é produzida uma assinatura XAdES-T (com carimbo do tempo, mas sem OCSP/CRL). A validação futura requer acesso aos servidores da autoridade certificadora.

**Predefinição:** ativo

> Requer que o Servidor TSA esteja configurado e acessível. Se a TSA não responder, a assinatura recua automaticamente para XAdES-B-B.

---

## Separador Metadados

O separador **Metadados** permite personalizar os campos incorporados nos PDFs produzidos pela aplicação (conversão e assinatura).

### Producer

Identifica o software que produziu o PDF. Campo obrigatório em PDF/A (ISO 19005 §6.7.3).

**Predefinição:** `Alvará`

> Altere este campo apenas se necessitar de identificar um produtor diferente para efeitos de arquivo.

### Campos predefinidos

Estes valores são usados como **fallback** — apenas quando o documento de origem não contém o campo em questão. Se o documento já tiver `Author`, `Subject` ou `Keywords`, os valores originais são preservados.

| Campo | Descrição |
|---|---|
| **Author** (Autor predefinido) | Nome do autor a usar quando o documento de origem não tem autor definido |
| **Subject** (Assunto predefinido) | Assunto/descrição a usar quando o documento de origem não tem assunto definido |
| **Keywords** (Palavras-chave predefinidas) | Palavras-chave separadas por vírgula |

**Predefinição:** todos os campos vazios (sem fallback)

---

## Separador Depuração

O separador **Depuração** expõe controlos de log e integração SIEM para administradores e utilizadores avançados.

### REGISTOS

| Campo | Descrição | Predefinição |
|---|---|---|
| **Nível de log** | Verbosidade: Debug / Info / Warn / Error | `Info` |
| **Tamanho máx. (MB)** | Tamanho máximo de cada ficheiro de log antes de rodar | `2` MB |
| **Retenção (dias)** | Número de dias de logs a conservar | `30` dias |
| **Abrir último log** | Abre o ficheiro de log mais recente no editor predefinido | — |

Os logs são guardados em `%LOCALAPPDATA%\DWFXSigner\logs\`.

### INTEGRAÇÃO SIEM

Permite reencaminhar eventos de auditoria para sistemas externos de monitorização de segurança.

| Opção | Descrição |
|---|---|
| **Desativado** | Sem reencaminhamento externo (predefinição) |
| **NDJSON / CLEF** | Saída em ficheiro NDJSON compatível com Filebeat / Splunk Universal Forwarder |
| **Syslog UDP** | RFC 3164/5424 para servidor Syslog UDP |
| **Syslog TCP** | RFC 3164/5424 para servidor Syslog TCP |
| **Windows Event Log** | Registo no Event Log do Windows |

Ao selecionar Syslog UDP/TCP, são apresentados campos adicionais para **endereço** e **porta** do servidor.

---

## Separador Privacidade

### Permitir envio de dados anónimos de utilização (analytics)

Quando ativo, são enviados para a plataforma **Aptabase** (sediada na UE) dados anónimos e agregados sobre a utilização da aplicação:

**O que é enviado:**
- Número de arranques da aplicação
- Número de assinaturas realizadas
- Tipo de certificado utilizado (CC, PFX ou Store)

**O que NÃO é enviado:**
- Nomes de ficheiros ou caminhos
- Dados de certificados (sujeito, número de série, etc.)
- Qualquer informação pessoal identificável (PII)

A telemetria é desativada por omissão até que o utilizador dê consentimento explícito na janela apresentada no primeiro arranque.

**Predefinição:** inativo (até consentimento)

---

## Guardar e cancelar

| Botão | Comportamento |
|---|---|
| **Guardar** | Persiste todas as alterações e fecha a janela |
| **Cancelar** | Descarta todas as alterações e fecha a janela |

O botão **Guardar** muda de cor conforme o estado:

| Cor | Significado |
|---|---|
| Cinzento | Sem alterações por guardar |
| Vermelho | Existem alterações não guardadas |
| Azul | Guardado com sucesso (brevemente antes de fechar) |
