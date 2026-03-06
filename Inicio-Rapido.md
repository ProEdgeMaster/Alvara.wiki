# Início Rápido

Assine o seu primeiro ficheiro em menos de 5 minutos.

---

## 1. Instale a aplicação

Descarregue e execute o **`Alvara-1.0.4.0-Setup.exe`** da [página de releases](../../releases/latest). Consulte [Instalação](Instalacao) para mais detalhes.

---

## 2. Abra um ficheiro

Tem três formas de abrir um ficheiro DWFX ou IFC:

- **Arraste** o ficheiro para a janela da aplicação (arrastar e largar).
- Menu **Ficheiro › Abrir** e selecione o ficheiro pretendido.
- No Explorador de Ficheiros, clique com o botão direito no ficheiro e escolha **Enviar Para › Assinar com Alvará**.

---

## 3. Selecione o certificado

No painel **Certificado**, escolha o método de assinatura:

| Opção | Quando utilizar |
|---|---|
| **Cartão de Cidadão** | Tem o CC inserido no leitor e o software Autenticação.gov instalado |
| **Ficheiro PFX** | Tem um ficheiro `.pfx` ou `.p12` com a sua chave privada |
| **Windows Certificate Store** | Tem o certificado instalado no Windows (incluindo através da app Autenticação.gov) |

---

## 4. Assine

Clique no botão **Assinar**.

- Para **DWFX**: a assinatura é incorporada diretamente no ficheiro (OPC in-place) — compatível com Autodesk Design Review. Se tiver a opção XAdES ativa nas Configurações, é gerado um contentor `.asics` em alternativa.
- Para **IFC**: é sempre gerado um contentor `.asics` com XAdES-LT (carimbo do tempo + OCSP/CRL incorporados).

O ficheiro assinado é guardado na **Pasta de Saída** definida nas Configurações, ou na mesma pasta do original se esta não estiver definida.

---

## 5. Valide (opcional)

Para confirmar que a assinatura é válida:

1. Abra o ficheiro assinado.
2. Clique em **Validar Assinatura** (ou menu **Ações › Validar Assinatura**).
3. A aplicação consulta os servidores OCSP/CRL em tempo real e apresenta o resultado: **Válido**, **Revogado**, **Expirado** ou **Erro de rede**.

---

## Próximos passos

- [Guia do Utilizador](Guia-do-Utilizador) — funcionamento detalhado de cada funcionalidade
- [Certificados Digitais](Certificados-Digitais) — configurar Cartão de Cidadão, PFX e Windows Store
- [Configurações](Configuracoes) — ajustar opções de assinatura, TSA, temas e privacidade
- [Conformidade Legal](Conformidade-Legal) — enquadramento DL 10/2024 e eIDAS
