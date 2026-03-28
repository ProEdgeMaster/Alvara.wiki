# Modo de assinatura para ficheiros DWFX

O Alvará oferece **dois modos de assinatura distintos para ficheiros DWFX**. A escolha correta depende do destino do ficheiro: revisão interna ou submissão a um portal de licenciamento.

---

## Os dois modos em resumo

| | Assinatura nativa | XAdES + ASiC-S |
|---|---|---|
| **Ativo por defeito** | Sim | Não — requer ativação |
| **Ficheiro resultante** | `.dwfx` (ficheiro original modificado) | `.asics` (contentor ZIP com o DWFX original dentro) |
| **Abre no Autodesk Design Review** | Sim | Não diretamente — o DWFX está dentro do `.asics` |
| **Norma harmonizada (Reg. 1025/2012)** | Não | Sim — ETSI EN 319 132 + EN 319 162 |
| **Conforme Portaria 71-A/2024** | Não | Sim (com TSA ativa) |
| **Conforme eIDAS (Art. 26/42)** | Parcialmente | Sim |
| **Carimbo do tempo** | Não | Sim (RFC 3161, TSA qualificada) |
| **Prova de não revogação (LTV)** | Não | Sim (OCSP/CRL incorporados) |
| **Válido em portais BIM / PEPU** | Depende do portal | Sim |

---

## Quando usar cada modo

### Use a assinatura nativa DWFX quando…

- O ficheiro é para **revisão interna**, coordenação de equipa ou arquivo de trabalho.
- O destinatário vai **abrir o ficheiro no Autodesk Design Review** e precisa de verificar a assinatura visualmente nessa aplicação.
- **Não** vai submeter o ficheiro a um portal de licenciamento municipal.

> O ficheiro resultante é um `.dwfx`, abre diretamente no Design Review e a assinatura é visível no painel de propriedades da aplicação.

---

### Use XAdES + ASiC-S quando…

- Vai **submeter o ficheiro a um portal de licenciamento** (Licenciamento Zero, PEPU, plataforma municipal).
- Necessita de conformidade plena com a **Portaria 71-A/2024** e o **DL 10/2024**.
- Precisa de um carimbo temporal qualificado que prove o momento exacto da assinatura.
- O ficheiro será arquivado a longo prazo (> 5 anos) e terá prova de não revogação no futuro sem acesso à internet.

> O ficheiro resultante é um `.asics`. Este é o formato exigido pelos portais que implementem a Portaria 71-A/2024 e o DL 10/2024. O DWFX original está preservado integralmente dentro do contentor e pode ser extraído a qualquer momento.

---

## Qual o risco de usar o modo errado?

Se submeter um `.dwfx` com assinatura nativa num portal que exija conformidade com a Portaria 71-A/2024, a submissão pode ser **rejeitada automaticamente** pelo portal ou considerada juridicamente inválida, porque:

- A assinatura nativa Autodesk Design Review não está em formato XAdES, exigido pela Portaria 71-A/2024.
- Não inclui carimbo temporal qualificado (exigido pelo Art. 42.º do eIDAS).
- Não inclui prova de não revogação (OCSP/CRL).

---

## Como ativar o modo XAdES + ASiC-S

1. Abra **Ferramentas › Configurações** (ou `Ctrl+,`).
2. Aceda ao separador **Segurança**.
3. Ative a opção **"Usar XAdES + ASiC-S para ficheiros DWFX"**.
4. Confirme que o **servidor TSA** está configurado (por defeito: `http://ts.cartaodecidadao.pt/tsa/server`).
5. Clique em **Guardar**.

A partir desse momento, todos os ficheiros DWFX serão assinados em modo XAdES e o ficheiro resultante terá extensão `.asics`.

---

## O ficheiro `.asics` — perguntas frequentes

**O ficheiro original fica alterado?**
Não. O DWFX original é incluído intacto dentro do contentor `.asics`. A assinatura está num ficheiro separado dentro do contentor (`META-INF/signatures.xml`).

**Como extraio o DWFX de dentro do `.asics`?**
O `.asics` é um ficheiro ZIP. O **7-Zip** abre-o diretamente sem renomear (clique direito › 7-Zip › Abrir arquivo). O Windows Explorer requer renomear a extensão para `.zip` antes de abrir. O DWFX original está na raiz do arquivo.

**Como valido uma assinatura `.asics` externamente?**
Utilize o [validador DSS da Comissão Europeia](https://ec.europa.eu/digital-building-blocks/DSS/webapp/validation) ou o portal [Autenticação.gov](https://www.autenticacao.gov.pt/validacao-de-assinaturas). Estes validadores reconhecem XAdES/ASiC-S e indicam o nível de conformidade obtido.

**O portal municipal aceita `.asics`?**
Portais conformes com o DL 10/2024 e a Portaria 71-A/2024 devem aceitar `.asics`. Se um portal específico tiver dúvidas, contacte o serviço de apoio do município e indique que o formato é ETSI EN 319 162-1 (ASiC-S) com XAdES-LT.

---

## Resumo visual

```
Ficheiro DWFX a assinar
        │
        ├─── Destinatário interno / Design Review?
        │         └─── Sim → Assinatura nativa Autodesk → ficheiro .dwfx
        │
        └─── Submissão a portal de licenciamento?
                  └─── Sim → XAdES + ASiC-S (ativar nas Configurações) → ficheiro .asics
```

---

## Ver também

- [Assinatura XAdES / ASiC-S](Assinatura-XAdES-ASiC-S) — arquitetura técnica detalhada
- [Conformidade Legal](Conformidade-Legal) — matriz de conformidade por nível de assinatura
- [Configurações](Configuracoes) — opções de segurança e TSA
