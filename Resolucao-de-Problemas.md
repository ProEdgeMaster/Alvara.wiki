# Resolução de Problemas

---

## Problemas de instalação

### "Aplicação não inicia — .NET não encontrado"

**Causa:** O .NET 10 Windows Desktop Runtime não está instalado.

**Solução:**
- Se utilizou o `Setup.exe`, o Runtime deveria ter sido instalado automaticamente. Tente reinstalar.
- Se utilizou apenas o MSI: instale o Runtime manualmente.

```powershell
winget install Microsoft.DotNet.DesktopRuntime.10 --architecture x64
```

### "Windows protegeu o seu PC" (SmartScreen)

**Causa:** O instalador nao e suficientemente conhecido pelo SmartScreen da Microsoft.

**Solucao:** Clique em **Mais informacoes** e depois em **Executar mesmo assim**. O executavel e assinado com Authenticode — pode verificar com:

```powershell
Get-AuthenticodeSignature "Alvara-1.0.4.0-Setup.exe"
```

---

## Problemas com o Cartao de Cidadao

### "Cartao de Cidadao nao detectado"

**Verificacoes:**
1. Confirme que o cartao esta inserido no leitor e o leitor esta ligado ao computador.
2. Abra a aplicacao **Autenticacao.gov** — o cartao deve aparecer na janela principal.
3. Se o cartao nao aparecer, reinstale o software Autenticacao.gov.
4. Experimente outro cabo USB ou porta USB diferente.
5. Reinicie o servico PC/SC:

```powershell
Restart-Service SCardSvr
```

### "PIN bloqueado"

**Causa:** O PIN de assinatura foi introduzido incorrectamente mais de 3 vezes.

**Solucao:** Desbloqueie o cartao com o PUK na aplicacao Autenticacao.gov, ou dirija-se a um balcao do IRN (Instituto dos Registos e do Notariado).

### "Certificado do CC expirado"

**Causa:** O Cartao de Cidadao ultrapassou o prazo de validade ou o certificado expirou antes do cartao.

**Solucao:** Renove o Cartao de Cidadao num balcao do IRN. A renovacao emite um novo par de chaves e certificado.

---

## Problemas com PFX

### "Palavra-passe incorrecta"

Verifique a palavra-passe do ficheiro PFX. Tenha em atencao:
- A palavra-passe e sensivel a maiusculas/minusculas.
- Caracteres especiais podem ser afectados pelo layout do teclado.

### "Ficheiro PFX danificado ou invalido"

O ficheiro pode estar corrompido. Tente exportar novamente o certificado a partir do Windows Certificate Store ou do sistema onde o certificado foi criado.

### "Certificado nao tem chave privada"

O ficheiro PFX exportado nao incluia a chave privada. Ao exportar, certifique-se de que a opcao **"Exportar a chave privada"** esta seleccionada.

---

## Problemas de assinatura

### "Erro ao assinar o ficheiro — ficheiro em uso"

**Causa:** O ficheiro esta aberto noutro programa (ex: Autodesk Design Review).

**Solucao:** Feche o ficheiro no outro programa antes de assinar.

### "Ficheiro ja esta assinado — nao e possivel re-assinar"

**Causa:** O DWFX ja contem uma assinatura OPC e o modo in-place nao permite multiplas assinaturas no mesmo ficheiro (por defeito).

**Solucao:**
- Active a opcao **Criar copia assinada** (Configuracoes › Seguranca), para trabalhar sempre sobre uma copia.
- Ou remova a assinatura existente antes de re-assinar.

### "A TSA nao respondeu — assinatura sem carimbo do tempo"

**Causa:** O servidor TSA configurado nao esta acessivel (timeout, rede corporativa, firewall).

**Efeito:** A assinatura recua para XAdES-B-B (sem carimbo do tempo).

**Solucoes:**
- Verifique a ligacao a internet.
- Em redes corporativas, confirme que o URL da TSA e acessivel atraves do proxy/firewall.
- Experimente uma TSA alternativa (ex: `http://timestamp.multicert.com`).
- Se a TSA continuar inacessivel e precisar de XAdES-T ou LT, contacte o administrador de rede.

### "XAdES-T em vez de XAdES-LT"

**Causa:** A opcao **LTV** esta activa mas a consulta OCSP/CRL falhou (servidores inacessiveis, timeout).

**Efeito:** O Alvara produz XAdES-T (com carimbo do tempo mas sem OCSP/CRL incorporados).

**Solucoes:**
- Verifique a ligacao a internet.
- Confirme que os URL OCSP e CRL do certificado (disponiveis na extensao AIA do certificado) sao acessiveis.
- Consulte os detalhes do certificado para identificar os URL OCSP: `certutil -dump certificado.cer`.

---

## Problemas com ficheiros ASiC-S

### "O ficheiro .asics nao e reconhecido pelo portal BIM"

**Causa:** O portal pode nao suportar o formato ASiC-S, ou a validacao interna do portal falha por razoes especificas.

**Verificacoes:**
1. Valide o `.asics` num validador de referencia: **EU DSS** (ec.europa.eu/digital-building-blocks/DSS) ou **Autenticacao.gov**.
2. Confirme que o nivel de assinatura e XAdES-T ou superior (o portal pode rejeitar XAdES-B-B).
3. Confirme que a TSA utilizada e qualificada e listada na EU Trust Service List.
4. Contacte o suporte do portal com o resultado da validacao DSS.

### "O ficheiro .asics nao abre no Autodesk Design Review"

Este comportamento e esperado. O Autodesk Design Review abre ficheiros `.dwfx` nativos, nao contentores ASiC-S. Para revisao no Design Review, utilize o modo padrao OPC in-place (desactivando a opcao XAdES para DWFX nas Configuracoes).

Para submissao legal, utilize o `.asics`; para revisao interna, utilize o `.dwfx` OPC.

---

## Problemas de validacao

### "Erro de rede ao validar (timeout 15 s)"

**Causa:** Os servidores OCSP/CRL da autoridade certificadora nao respondem dentro do timeout.

**Solucoes:**
- Verifique a ligacao a internet.
- Em redes corporativas, confirme que os servidores OCSP/CRL sao acessiveis.
- A validacao nao e bloqueante — pode continuar a trabalhar e tentar mais tarde.

### "Cadeia de certificacao nao reconhecida"

**Causa:** Os certificados de raiz e intermedio da autoridade emissora nao estao instalados no Windows.

**Solucao para CC portugues:** Instale os certificados raiz da SCEE (Sistema de Certificacao Electronica do Estado) disponiveis em [pki.cartaodecidadao.pt](https://pki.cartaodecidadao.pt).

---

## Recolher informacao de diagnostico

Se o problema persistir, recolha informacao de diagnostico para suporte:

```powershell
# Versao do .NET instalada
dotnet --list-runtimes

# Versao do Windows
winver

# Logs da aplicacao
Get-Content "$env:APPDATA\Alvara\audit.log" -Tail 50
```

Reporte o problema em [GitHub Issues](../../issues) com:
- Descricao detalhada do problema
- Sistema operativo e versao do Windows
- Versao do Alvara
- Mensagem de erro completa
- Output dos comandos de diagnostico acima
