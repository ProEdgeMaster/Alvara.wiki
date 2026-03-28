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

**Causa:** O instalador não é suficientemente reconhecido pelo SmartScreen da Microsoft.

**Solução:** Clique em **Mais informações** e depois em **Executar mesmo assim**. O executável está assinado com Authenticode — pode verificar com:

```powershell
Get-AuthenticodeSignature "Alvara-1.0.4.0-Setup.exe"
```

---

## Problemas com o Cartão de Cidadão

### "Cartão de Cidadão não detetado"

**Verificações:**
1. Confirme que o cartão está inserido no leitor e o leitor está ligado ao computador.
2. Abra a aplicação **Autenticação.gov** — o cartão deve aparecer na janela principal.
3. Se o cartão não aparecer, reinstale o software Autenticação.gov.
4. Experimente outro cabo USB ou porta USB diferente.
5. Reinicie o serviço PC/SC:

```powershell
Restart-Service SCardSvr
```

### "PIN bloqueado"

**Causa:** O PIN de assinatura foi introduzido incorretamente mais de 3 vezes.

**Solução:** Desbloqueie o cartão com o PUK na aplicação Autenticação.gov, ou dirija-se a um balcão do IRN (Instituto dos Registos e do Notariado).

### "Certificado do CC expirado"

**Causa:** O Cartão de Cidadão ultrapassou o prazo de validade ou o certificado expirou antes do cartão.

**Solução:** Renove o Cartão de Cidadão num balcão do IRN. A renovação emite um novo par de chaves e certificado.

---

## Problemas com PFX

### "Palavra-passe incorreta"

Verifique a palavra-passe do ficheiro PFX. Tenha em atenção:
- A palavra-passe é sensível a maiúsculas/minúsculas.
- Caracteres especiais podem ser afetados pelo esquema do teclado.

### "Ficheiro PFX danificado ou inválido"

O ficheiro pode estar corrompido. Tente exportar novamente o certificado a partir do Windows Certificate Store ou do sistema onde o certificado foi criado.

### "Certificado não tem chave privada"

O ficheiro PFX exportado não incluía a chave privada. Ao exportar, certifique-se de que a opção **"Exportar a chave privada"** está selecionada.

---

## Problemas de assinatura

### "Erro ao assinar o ficheiro — ficheiro em uso"

**Causa:** O ficheiro está aberto noutro programa (ex.: Autodesk Design Review).

**Solução:** Feche o ficheiro no outro programa antes de assinar.

### "Ficheiro já está assinado — não é possível re-assinar"

**Causa:** O DWFX já contém uma assinatura digital e o modo in-place não permite múltiplas assinaturas no mesmo ficheiro (por defeito).

**Solução:**
- Ative a opção **Criar cópia assinada** (Configurações › Segurança), para trabalhar sempre sobre uma cópia.
- Ou remova a assinatura existente antes de re-assinar.

### "A TSA não respondeu — assinatura sem carimbo do tempo"

**Causa:** O servidor TSA configurado não está acessível (timeout, rede corporativa, firewall).

**Efeito:** A assinatura recua para XAdES-B-B (sem carimbo do tempo).

**Soluções:**
- Verifique a ligação à internet.
- Em redes corporativas, confirme que o URL da TSA está acessível através do proxy/firewall.
- Experimente uma TSA alternativa (ex.: `http://timestamp.multicert.com`).
- Se a TSA continuar inacessível e precisar de XAdES-T ou LT, contacte o administrador de rede.

### "XAdES-T em vez de XAdES-LT"

**Causa:** A opção **LTV** está ativa mas a consulta OCSP/CRL falhou (servidores inacessíveis, timeout).

**Efeito:** O Alvará produz XAdES-T (com carimbo do tempo mas sem OCSP/CRL incorporados).

**Soluções:**
- Verifique a ligação à internet.
- Confirme que os URL de OCSP e CRL do certificado (disponíveis na extensão AIA do certificado) são acessíveis.
- Consulte os detalhes do certificado para identificar os URL de OCSP: `certutil -dump certificado.cer`.

---

## Problemas com ficheiros ASiC-S

### "O ficheiro .asics não é reconhecido pelo portal BIM"

**Causa:** O portal pode não suportar o formato ASiC-S, ou a validação interna do portal falha por razões específicas.

**Verificações:**
1. Valide o `.asics` num validador de referência: **EU DSS** (ec.europa.eu/digital-building-blocks/DSS) ou **Autenticação.gov**.
2. Confirme que o nível de assinatura é XAdES-T ou superior (o portal pode rejeitar XAdES-B-B).
3. Confirme que a TSA utilizada é qualificada e listada na EU Trust Service List.
4. Contacte o suporte do portal com o resultado da validação DSS.

### "O ficheiro .asics não abre no Autodesk Design Review"

Este comportamento é esperado. O Autodesk Design Review abre ficheiros `.dwfx` nativos, não contentores ASiC-S. Para revisão no Design Review, utilize o modo padrão (desativando a opção XAdES para DWFX nas Configurações).

Para submissão legal, utilize o `.asics`; para revisão interna, utilize o `.dwfx` nativo.

---

## Problemas de validação

### "Erro de rede ao validar (timeout 15 s)"

**Causa:** Os servidores OCSP/CRL da autoridade certificadora não respondem dentro do limite de tempo.

**Soluções:**
- Verifique a ligação à internet.
- Em redes corporativas, confirme que os servidores OCSP/CRL são acessíveis.
- A validação não é bloqueante — pode continuar a trabalhar e tentar mais tarde.

### "Cadeia de certificação não reconhecida"

**Causa:** Os certificados de raiz e intermédios da autoridade emissora não estão instalados no Windows.

**Solução para CC português:** Instale os certificados raiz da SCEE (Sistema de Certificação Eletrónica do Estado) disponíveis em [pki.cartaodecidadao.pt](https://pki.cartaodecidadao.pt).

---

## Recolher informação de diagnóstico

Se o problema persistir, recolha informação de diagnóstico para suporte:

```powershell
# Versão do .NET instalada
dotnet --list-runtimes

# Versão do Windows
winver

# Registos da aplicação
Get-Content "$env:APPDATA\Alvara\audit.log" -Tail 50
```

Comunique o problema em [GitHub Issues](../../issues) com:
- Descrição detalhada do problema
- Sistema operativo e versão do Windows
- Versão do Alvará
- Mensagem de erro completa
- Saída dos comandos de diagnóstico acima
