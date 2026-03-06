# Compilar a partir do codigo-fonte

---

## Pre-requisitos

| Ferramenta | Versao | Notas |
|---|---|---|
| [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | 10.0 ou superior | Obrigatorio |
| [Software Autenticacao.gov](https://www.autenticacao.gov.pt/cc-aplicacao) | Ultima versao | Obrigatorio para CC (inclui SDK pteid) |
| [WiX Toolset](https://wixtoolset.org/) | v4.0 ou superior | Apenas para criar o instalador MSI/Setup.exe |
| [Git](https://git-scm.com/) | Qualquer versao recente | Para clonar o repositorio |

---

## Clonar o repositorio

```powershell
git clone https://github.com/<org>/Alvara.git
cd Alvara
```

---

## Executar em desenvolvimento

```powershell
dotnet run
```

A aplicacao abre com o projeto de desenvolvimento. As dependencias NuGet sao descarregadas automaticamente na primeira execucao.

### Compilar sem executar

```powershell
dotnet build
```

O output e colocado em `bin\Debug\net10.0-windows\`.

---

## Instalar o WiX Toolset (para o instalador)

```powershell
dotnet tool install --global wix
wix extension add WixToolset.UI.wixext
wix extension add WixToolset.Util.wixext
wix extension add WixToolset.Bal.wixext
```

Verifique a instalacao:

```powershell
wix --version
```

---

## Criar o instalador

### Preparacao

Coloque os seguintes ficheiros na raiz do repositorio:

| Ficheiro | Obrigatorio | Notas |
|---|---|---|
| `windowsdesktop-runtime-10.0.*-win-x64.exe` | Sim (para Setup.exe) | Download em aka.ms/dotnet/10/windowsdesktop-runtime-win-x64-installer |
| `Autenticacao.gov_Win_x64_signed.msi` | Sim (para Setup.exe) | Download em autenticacao.gov.pt/cc-aplicacao |

### Executar o script de build

```powershell
.\tools\Build-MSI.ps1 -Version 1.0.4.0
```

**Para testes locais (sem assinatura Authenticode):**

```powershell
.\tools\Build-MSI.ps1 -Version 1.0.4.0 -SkipSigning
```

### Artefactos gerados

| Artefacto | Pasta | Utilizacao |
|---|---|---|
| `Alvara-1.0.4.0.msi` | `publish_msi\` | Distribuicao empresarial (GPO, SCCM, Intune) |
| `Alvara-1.0.4.0-Setup.exe` | `publish_msi\` | Distribuicao a utilizadores finais |

---

## Publicar (self-contained)

Para criar um executavel autonomo sem dependencia do Runtime instalado:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -o publish_x64\
```

---

## Estrutura do projecto

```
Alvara/
├── Models/
│   ├── AppSettings.cs          ← Modelo de configuracoes
│   ├── AnalyticsService.cs     ← Telemetria Aptabase
│   ├── AsicSService.cs         ← Pipeline XAdES + ASiC-S (IFC e DWFX)
│   ├── AvaloniaDialogService.cs← Servico de dialogos Avalonia
│   ├── CitizenCardService.cs   ← Integracao pteid (Cartao de Cidadao)
│   ├── IDialogService.cs       ← Interface do servico de dialogos
│   ├── SettingsService.cs      ← Persistencia de configuracoes (JSON)
│   ├── SigningService.cs       ← Assinatura OPC in-place (DWFX padrao)
│   └── ThemeService.cs         ← Gestao de tema (claro/escuro/sistema)
├── ViewModels/
│   ├── MainWindowViewModel.cs  ← ViewModel da janela principal
│   ├── SettingsViewModel.cs    ← ViewModel das configuracoes
│   └── SigningViewModel.cs     ← ViewModel do painel de assinatura
├── Views/
│   ├── AboutWindow.axaml(.cs)  ← Janela "Sobre"
│   ├── ConsentWindow.axaml(.cs)← Janela de consentimento de telemetria
│   ├── MainWindow.axaml(.cs)   ← Janela principal
│   ├── ManualWindow.axaml(.cs) ← Manual do utilizador integrado
│   ├── SendToSignWindow.axaml(.cs) ← Janela "Enviar Para" (assinatura rapida)
│   ├── SettingsWindow.axaml(.cs)   ← Janela de configuracoes
│   └── SigningView.axaml(.cs)  ← Vista de assinatura (painel central)
├── Assets/                     ← Icones e recursos visuais
├── tools/                      ← Scripts PowerShell (build, instalador, Send To)
├── installer/                  ← Ficheiros WiX (.wxs) para MSI e Setup.exe
├── docs/                       ← Pagina de produto (GitHub Pages)
├── wiki/                       ← Esta wiki (paginas Markdown)
├── App.axaml(.cs)              ← Ponto de entrada Avalonia
├── Program.cs                  ← Ponto de entrada .NET
├── DWFXSigner.csproj           ← Ficheiro de projecto
└── DWFXSigner.sln              ← Solucao Visual Studio
```

---

## Dependencias NuGet

| Pacote | Versao | Licenca | Finalidade |
|---|---|---|---|
| [Avalonia UI](https://avaloniaui.net/) | 11.3+ | MIT | Framework UI cross-platform |
| [Avalonia.Themes.Fluent](https://avaloniaui.net/) | 11.3+ | MIT | Tema visual Fluent Design |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | 8.2+ | MIT | MVVM source generators, RelayCommand, ObservableObject |
| [Kingas.Aptabase.Client](https://aptabase.com/) | 0.5+ | MIT | Telemetria anonima opt-in |

A dependencia pteid (`pteidlib_dotnet8+.dll`) e fornecida pelo software Autenticacao.gov e nao e um pacote NuGet — e referenciada directamente como assembly local.

---

## Contribuir

1. Faca fork do repositorio.
2. Crie um branch: `git checkout -b feature/minha-funcionalidade`
3. Faca commit das alteracoes: `git commit -m "feat: descricao da funcionalidade"`
4. Abra um Pull Request.

Consulte as [Issues abertas](../../issues) para funcionalidades pedidas ou bugs conhecidos.
