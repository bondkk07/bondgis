# BondGIS — guia do projeto para o Claude

Plataforma web de análise ambiental de imóveis rurais (CAR), voltada a bancos de
crédito agro, consultorias e técnicos. É uma ferramenta de **triagem e
priorização**, não laudo. Desenvolvedores: Gabriel Bond (`bondkk07`) e
Juninho Bonfante (`juninhobonfante6-spec`). Toda a interface é em **português
do Brasil**, em linguagem simples para quem não é especialista.

## Arquitetura (duas partes que precisam ficar compatíveis)

| Parte | Onde | Observação |
|---|---|---|
| Frontend | `index.html` (arquivo único, JS puro + Leaflet + turf) | Publicado no GitHub Pages: https://bondkk07.github.io/bondgis/ (branch `master`, raiz). `.nojekyll` precisa existir. |
| Backend | `backend/` (FastAPI + `earthengine-api`) | Google Cloud Run, serviço `bondgis-backend`, região `southamerica-east1`, projeto GCP `analise-ambiental-502803`. |

- O frontend escolhe o backend em `API_PADRAO` (`index.html`): `http://localhost:8000`
  quando aberto em localhost, senão a URL do Cloud Run. Dá para trocar em ⚙ Configurações.
- GitHub Pages não roda Python: tudo que precisa do Earth Engine fica no backend.
- **Regra do projeto:** toda mudança mantém front e back compatíveis no mesmo
  commit e continua rodando/depurando pelo VS Code (`.vscode/launch.json` tem o
  composto "frontend + backend"; `.vscode/tasks.json` sobe `serve.ps1` e o uvicorn).

## Abas (barra de ícones vertical à esquerda)

Importar (SICAR por código CAR, ZIP do CAR, lote/pasta) · MapBiomas · Satélite
(Sentinel-2) · Analisar · Erosividade · Camadas · Status das fontes · Configurações.

- **Padrão de navegação:** nova ferramenta = `<button data-tab="id" title="Nome">`
  em `#tabs` (ícone SVG 20×20 traço 1.8, estilo feather + `<span>` curto) e
  `<section class="painel" id="tab-id">` em `#painel-area`. Reusar os tokens/
  componentes CSS existentes (`.btn`, `.log`, `.hint`, toasts). Não usar abas horizontais.
- **Analisar** é retrato do presente (só Sentinel-2): composição de uso + cruzamentos
  C1–C4 + índice de conformidade. **Não reintroduzir MapBiomas nela**; histórico vai
  na aba MapBiomas.
- **Classificação Sentinel-2:** 7 classes por limiares heurísticos (`backend/sentinel.py`).
  Os limiares não são calibrados regionalmente; os relatórios dizem isso (`RESSALVAS`).
- **MapBiomas** (coleção 10.1) é lido pelo navegador em COG com geotiff.js. O bucket
  não envia CORS, então tudo passa pelo `/api/proxy` do backend com header `Range`.
  Sem backend no ar, a aba MapBiomas não carrega.
- **Erosividade (fator R)**: `backend/erosividade/` + `POST /api/erosividade`.
  Chuva do CHIRPS v3.0 (pêntadas, 1981 → último ano completo) via Earth Engine, ou
  médias informadas pelo usuário. Equação padrão Lombardi Neto & Moldenhauer (1992),
  classes de Carvalho (2008), período de retorno por Weibull, "Precisão de dados"
  alta/média/baixa. **O cálculo está validado: não alterar sem pedido explícito.**
- **Relatórios:** HTML aberto em modal com `<iframe srcdoc>` (`abrirRelatorio`), botão
  "Baixar PDF" imprime só o iframe. Identidade: cabeçalho escuro com etiqueta, verde
  `#1a7f4b` nos títulos/tabelas, quadros amarelos `.ressalva`, rodapé "Gerado por BondGis…".
- Área do imóvel: `calcularAreaHa` (área geodésica via turf).

## Rodar localmente

```powershell
# frontend (porta 8321)
powershell -NoProfile -ExecutionPolicy Bypass -File serve.ps1
# backend (porta 8000), dentro de backend/
python -m venv .venv; .venv\Scripts\pip install -r requirements.txt
.venv\Scripts\uvicorn main:app --reload --port 8000
```

- `backend/.env` (copiar de `.env.example`): no mínimo `EE_PROJECT=analise-ambiental-502803`.
  Em desenvolvimento, autentique com a sua conta Google (`earthengine authenticate`)
  em vez de chave de service account.
- Testes da erosividade (o console Windows é cp1252):
  `$env:PYTHONIOENCODING='utf-8'; .venv\Scripts\python -m erosividade.tests.test_propriedade`

## Publicar

- Frontend: push na `master` publica o Pages automaticamente.
- Backend: `gcloud run deploy bondgis-backend --source ./backend --region southamerica-east1`
  (detalhes em `DEPLOY_CLOUD_RUN_19-07-2026.md`). Em produção o Earth Engine usa a
  service account `bondgis-ee@…` pela identidade do Cloud Run (sem chave JSON).
  Mudou o backend → redeploy, senão o site publicado chama a versão antiga.
- Desligar/religar o site: Pages (`gh api … /pages`), visibilidade do repositório e
  Cloud Run (`--ingress internal` + remover `allUsers` de `roles/run.invoker`; o inverso para religar).

## Regras de trabalho

- **Credenciais nunca no código nem no git** (`backend/.env`, `backend/*.json` estão no
  `.gitignore`). Não mandar chave por WhatsApp/e-mail: cada desenvolvedor usa a própria
  conta Google com acesso ao projeto GCP.
- Fazer só o que foi pedido; mudanças fora do escopo, perguntar antes.
- Agora há dois desenvolvedores: trabalhar em **branch própria + Pull Request**, sem
  commit direto na `master` (a `master` publica o site).
- **Acentos:** o terminal do Windows é cp1252 e mostra acentos corrompidos. Para conferir
  texto real, grave em arquivo UTF-8 e leia o arquivo. Já houve mojibake gravado no
  `backend/sentinel.py`; sempre salvar em UTF-8 sem BOM.
- Ao dizer que algo funciona, verificar no navegador/API de verdade.

## Em andamento

- **Módulo "Perda de solo (EUPS)"** (A = R·K·LS·C·P), com visualizador 3D e relatórios
  técnicos para Erosividade e Perda de solo. Plano aprovado parcialmente; pendências:
  credenciais do Hidro-WebService da ANA (o serviço antigo `telemetriaws1` devolve a lista
  de estações, mas a série de chuva dá erro 500; o novo exige login), GEM-15 agora ou
  depois, limite de tamanho do imóvel. Earth Engine já lê ANADEM
  (`projects/et-brasil/assets/anadem/v1`, CC BY 4.0), Copernicus GLO-30, GEM-15 e
  MapBiomas 10.1 (`…/collection10_1/mapbiomas_brazil_collection10_1_coverage_v1`, até 2024).
