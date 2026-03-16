# Instalação

## Pré-requisitos

| Componente | Obrigatório | Notas |
|---|---|---|
| Windows 10 x64 ou superior | Sim | Windows 11 recomendado |
| .NET 10.0.5 Windows Desktop Runtime | Sim | O Setup.exe instala automaticamente |
| Software Autenticação.gov | Apenas para CC | [autenticacao.gov.pt/cc-aplicacao](https://www.autenticacao.gov.pt/cc-aplicacao) |

---

## Instalação para utilizadores finais (recomendada)

1. Descarregue o ficheiro **`Alvara-1.0.4.2-Setup.exe`** na [página de releases](https://github.com/ProEdgeMaster/Alvara/releases/latest).
2. Execute o ficheiro. O Setup:
   - Instala automaticamente o .NET 10.0.5 Windows Desktop Runtime se não estiver presente.
   - Oferece a opção de instalar o software **Autenticação.gov** (necessário para assinar com Cartão de Cidadão).
   - Cria atalho no Menu Iniciar e no Ambiente de Trabalho.
   - Regista a entrada **Enviar Para › Assinar com Alvará** no Explorador de Ficheiros.
3. Clique em **Instalar** e aguarde a conclusão.

> O Setup.exe contém o Runtime embutido — não é necessária ligação à internet durante a instalação.

---

## Instalação empresarial (GPO / SCCM / Intune)

Para ambientes geridos, utilize o **MSI** diretamente:

```
msiexec /i Alvara-1.0.4.2.msi /qn
```

### Parâmetros úteis

| Parâmetro | Efeito |
|---|---|
| `/qn` | Instalação silenciosa sem interface |
| `/l*v install.log` | Grava log de instalação |
| `INSTALLDIR="C:\Programas\Alvara"` | Pasta de instalação personalizada |

### Pré-requisitos para MSI silencioso

O MSI **não** instala o .NET Runtime automaticamente. Em ambientes geridos, assegure que o **.NET 10.0.5 Windows Desktop Runtime x64** está instalado antes de distribuir o MSI.

Download do Runtime:
```
winget install Microsoft.DotNet.DesktopRuntime.10 --architecture x64
```

---

## Instalar / remover integração "Enviar Para"

A integração com o menu **Enviar Para** do Explorador de Ficheiros é instalada automaticamente pelo Setup.exe e removida pela desinstalação.

Para gerir manualmente:

```powershell
# Instalar
.\tools\Install-SendTo.ps1

# Remover
.\tools\Uninstall-SendTo.ps1
```

---

## Desinstalar

Abra **Definições do Windows › Aplicações** (ou **Painel de Controlo › Programas**), selecione **Alvará** e clique em **Desinstalar**.

A desinstalação remove a aplicação, os atalhos e a entrada "Enviar Para". As definições do utilizador (pasta `%APPDATA%\Alvara`) não são removidas automaticamente.

---

## Verificar a assinatura Authenticode do instalador

O executável principal e o instalador são assinados com Authenticode. Para verificar:

```powershell
Get-AuthenticodeSignature "Alvara-1.0.4.2-Setup.exe" | Select-Object Status, SignerCertificate
```

O campo `Status` deve apresentar `Valid`.
