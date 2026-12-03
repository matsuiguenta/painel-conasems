# Painel CONASEMS — APS, MAC & Vigilância em Saúde

Painel animado para TV com os principais indicadores da **Atenção Primária (APS)**, da
**Média e Alta Complexidade (MAC)** e da **Vigilância em Saúde** do município monitorado,
coletados dos Painéis CONASEMS.

O painel foi pensado para ficar exposto na sala da Secretaria de Saúde: alterna as telas
automaticamente, atualiza os dados periodicamente e continua mostrando a última coleta
mesmo sem internet. O município e o logo da Secretaria são escolhidos em uma página de
configuração, sem editar código.

- Fontes: [Painéis CONASEMS](https://paineis.conasems.org.br) (SIAPS, SISMAC, Vigilância
  em Saúde e DATASUS/MS), endpoints públicos.
- Sem dependências externas: apenas **Python 3.10+** (biblioteca padrão) e um navegador.
- Roda no **Windows** com os iniciadores `.bat` ou em **Linux/Docker**, inclusive em um
  servidor interno com **Coolify**.
- 11 telas: capa, cobertura APS, produção APS, financiamento APS, visitas dos ACS,
  credenciamento/cofinanciamento, teto MAC, produção SIA/SIH, oncologia/saúde mental,
  vigilância em saúde e rede assistencial.

---

## Índice

- [Início rápido (Windows)](#início-rápido-windows)
- [Configuração do município e do logo](#configuração-do-município-e-do-logo)
- [Docker](#docker)
- [Produção com Coolify](#produção-com-coolify)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Volume, backup e restauração](#volume-backup-e-restauração)
- [Como os dados são atualizados](#como-os-dados-são-atualizados)
- [API](#api)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Segurança](#segurança)
- [Solução de problemas](#solução-de-problemas)

---

## Início rápido (Windows)

| Arquivo | O que faz |
| --- | --- |
| `iniciar.bat` | Sobe o servidor local e abre o painel na janela normal do navegador. |
| `iniciar-tv.bat` | Sobe o servidor e abre o painel em **tela cheia (kiosk)**, ideal para a TV. |

Dê um duplo clique em `iniciar-tv.bat` na máquina ligada à TV. O painel abre em
`http://localhost:8090/` e a configuração em `http://localhost:8090/config`.

Uso manual:

```bat
cd painel-conasems
python servidor.py                 :: abre o navegador automaticamente
python servidor.py --tv            :: modo TV (nao abre o navegador)
python servidor.py --porta 8090 --intervalo 30 --host 127.0.0.1
python coletor.py                  :: apenas coleta e grava os dados
```

### Teclas e controles

| Tecla / ação | Efeito |
| --- | --- |
| `→` / `←` | próxima / tela anterior |
| `Espaço` | pausa / retoma a rotação automática |
| `F` | entra / sai da tela cheia |
| ícone de engrenagem no rodapé | abre a configuração de município e logo |
| passar o mouse sobre o painel | pausa enquanto o mouse estiver sobre a tela |
| bolinhas no rodapé | ir direto para uma tela |

---

## Configuração do município e do logo

Acesse `http://localhost:8090/config` (ou clique na engrenagem no rodapé do painel).

1. **Município**: digite o nome, a UF ou o código IBGE. A lista usa a base completa do
   IBGE (5.571 municípios). Selecione a sugestão para confirmar UF e código.
2. **Logo**: envie uma imagem **PNG, JPG, WEBP ou SVG** de até **2,5 MB**. O logo aparece
   no cabeçalho do painel, na página de configuração e na pré-visualização.
3. Clique em **Salvar e atualizar dados**.

Ao trocar o município, os dados do município anterior são apagados do banco e do cache, e
uma nova coleta é disparada na hora (pode levar até um minuto). Depois de salvar, recarregue
a TV (`F5`) para aplicar o novo logo e município.

### Ordem e ativação das telas

Na mesma página de configuração, na seção **Telas do painel**, você pode:

- **Reordenar**: clique nas setas ↑ / ↓ ao lado de cada tela para mudar a ordem de exibição na TV.
- **Ativar/desativar**: use o interruptor ao lado de cada tela para ocultá-la da rotação automática.
- Pelo menos uma tela deve permanecer ativa. A ordem e a ativação são salvas em `dados/config.json`
  e aplicadas ao recarregar o painel.

A configuração fica em:

| Arquivo | Conteúdo |
| --- | --- |
| `dados/config.json` | município, caminho do logo e datas de atualização |
| `dados/config.js` | mesma configuração em JavaScript, carregada pelo painel |
| `dados/logo.png` (ou `.jpg`, `.webp`, `.svg`) | logo enviado |

> O código IBGE oficial tem 7 dígitos (ex.: `4102406`). Os Painéis CONASEMS usam o código
> de 6 dígitos, sem o dígito verificador (ex.: `410240`). O projeto converte
> automaticamente — não é necessário ajustar nada no painel.

---

## Docker

O projeto inclui `Dockerfile`, `docker-entrypoint.sh` e `docker-compose.yml`, sem dados de
execução na imagem. O diretório `/app/dados` é um volume persistente.

### Build e execução com Compose

```bash
docker compose up -d --build
```

Painel: <http://localhost:8090/> · Configuração: <http://localhost:8090/config>

```bash
docker compose logs -f        # acompanhar a coleta
docker compose ps             # ver o healthcheck
docker compose down           # parar (o volume de dados permanece)
```

### Build e execução manual

```bash
docker build -t painel-conasems .
docker run -d --name painel-conasems \
  -p 8090:8090 \
  -e PAINEL_INTERVALO_MINUTOS=30 \
  -v painel-dados:/app/dados \
  --restart unless-stopped \
  painel-conasems
```

A imagem usa `python:3.13-slim`, instala `gosu` e roda o servidor com o usuário `painel`
(UID/GID `10001`). O entrypoint ajusta o dono do volume e então baixa privilégios. O
healthcheck chama `GET /api/status` a cada 30 segundos.

---

## Produção com Coolify

1. Envie o projeto para um repositório Git (GitHub/GitLab) e, no Coolify, crie um novo
   recurso apontando para ele.
2. Escolha o build pack **Dockerfile** (ou use o `docker-compose.yml`).
3. Exponha a porta **8090** e configure o domínio interno, por exemplo
   `http://painel.saude.local:8090` ou um domínio com HTTPS pelo proxy do Coolify.
4. Crie um **volume persistente** mapeado para **`/app/dados`**. Sem ele, a configuração,
   o logo e o histórico são perdidos a cada deploy.
5. Defina as variáveis de ambiente desejadas (veja a tabela abaixo). O healthcheck pode
   usar o caminho **`/api/status`**.
6. Faça o deploy e acompanhe os logs. Na primeira execução o banco é criado e a primeira
   coleta é feita automaticamente; depois, o município pode ser alterado em `/config`.

Observações para o Coolify:

- Use **apenas uma réplica**. O coletor grava em SQLite e não há coordenação entre
  instâncias; duas réplicas atualizando o mesmo volume podem gerar conflitos.
- O volume precisa permitir escrita pelo UID `10001`. O entrypoint tenta corrigir o dono
  ao iniciar; se o armazenamento não permitir `chown`, ajuste as permissões no host.
- A troca de município faz uma coleta síncrona (até ~1 minuto). Se o proxy do Coolify
  tiver timeout muito baixo, aumente-o ou faça a troca pela rede interna.
- O fuso é definido por `TZ=America/Sao_Paulo` (padrão da imagem).

---

## Variáveis de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `PORT` | `8090` | Porta HTTP (também pode usar `--porta`). |
| `HOST` | `127.0.0.1` no Windows; `0.0.0.0` na imagem | Interface de escuta. |
| `PAINEL_INTERVALO_MINUTOS` | `30` | Intervalo inicial da atualização automática. Depois pode ser alterado em `/config`. |
| `PAINEL_DADOS` | `./dados` (ou `/app/dados` na imagem) | Pasta do banco, cache, configuração e logo. |
| `PAINEL_IBGE` | `4102406` | IBGE inicial, usado só quando ainda não existe `config.json`. |
| `PAINEL_MUNICIPIO` | `Bandeirantes` | Nome inicial do município. |
| `PAINEL_UF` | `PR` | UF inicial. |
| `PAINEL_SENHA` | `saude123` | Senha para acessar `/config` e salvar alterações (município, logo e telas). |
| `TZ` | `America/Sao_Paulo` na imagem | Fuso horário exibido no painel e nos horários da coleta. |

> As variáveis `PAINEL_IBGE`, `PAINEL_MUNICIPIO` e `PAINEL_UF` definem apenas o ponto de
> partida. Depois que `dados/config.json` existe, o que vale é a configuração salva em
> `/config`.

---

## Volume, backup e restauração

Guarde a pasta de dados inteira (no Docker, o volume montado em `/app/dados`):

| Arquivo | Necessário no backup? | Observação |
| --- | --- | --- |
| `config.json` | **Sim** | município e referência do logo |
| `logo.*` | **Sim** | imagem enviada |
| `conasems.db` | Recomendado | histórico de coletas |
| `cache.js` | Não | gerado novamente na próxima coleta |
| `config.js` | Não | gerado a partir de `config.json` |

Backup de um volume Docker:

```bash
docker run --rm -v painel-dados:/dados -v "$PWD:/backup" alpine \
  tar czf /backup/painel-dados-$(date +%F).tar.gz -C /dados .
```

Restauração:

```bash
docker run --rm -v painel-dados:/dados -v "$PWD:/backup" alpine \
  sh -c "rm -rf /dados/* && tar xzf /backup/painel-dados-AAAA-MM-DD.tar.gz -C /dados"
docker compose restart
```

No Windows, basta copiar a pasta `dados/` com o servidor parado.

---

## Como os dados são atualizados

1. Ao abrir/carregar a página, o navegador chama `GET /api/dados?refresh=1`.
2. O servidor só dispara uma nova coleta se a última tiver mais de ~5 minutos; entre duas
   coletas existe um intervalo mínimo de **180 segundos** para não sobrecarregar o CONASEMS.
3. Com a página aberta, ela consulta o servidor a cada **3 minutos**.
4. Em paralelo, o servidor atualiza sozinho a cada **30 minutos** (configurável em `/config`, entre 5 e 1440 minutos).
5. Toda coleta é gravada no SQLite **e** regravada em `dados/cache.js`.

### Competência da APS ainda sem produção

Quando o SIAPS abre uma nova competência antes de carregar a produção, os totais
chegam como zero. O coletor detecta esse caso e mantém a última competência com
valores, gravada em `dados/producao_ultima_valida.json`. Se ainda não houver esse
arquivo nem dados anteriores válidos, consulta a série histórica oficial
(`producao.php?option=medianovo`) e recupera a última competência com valores.
A tela mostra um aviso com a competência solicitada e a competência exibida.
O aviso aparece na primeira exibição do slide, pode ser fechado pelo botão × e
sai sozinho quando o slide volta na rotação seguinte. Cada recarga da página
mostra o aviso uma vez. Assim que a fonte publicar os números, a coleta seguinte
volta a usar a competência nova automaticamente.

### Funcionamento offline

- O último resultado fica em `dados/conasems.db` e em `dados/cache.js`.
- Se o servidor não responder ou a internet cair, a página usa o cache e mostra o selo
  **MODO CACHE**, com aviso e hora da última coleta.
- Mesmo abrindo `index.html` diretamente pelo `file://` (sem servidor) o painel funciona,
  desde que `dados/cache.js` exista. O logo também é carregado via `dados/config.js`.
- Quando a conexão volta, o painel se atualiza sozinho na próxima consulta.

---

## API

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Painel para TV. |
| `GET` | `/config` | Página de configuração (município, logo, telas e intervalo). |
| `GET` | `/api/dados` | Último resumo salvo; `?refresh=1` atualiza se estiver velho; `?force=1` força a coleta. |
| `GET` | `/api/status` | Situação do servidor, coleta, município e intervalo. Usado no healthcheck. |
| `GET` | `/api/config` | Configuração atual e situação da última coleta. |
| `GET` | `/api/municipios` | Lista `[IBGE, nome, UF]` dos municípios do IBGE. |
| `GET` | `/api/sessao` | Informa se a sessão de configuração está autenticada. |
| `POST` | `/api/login` | Valida a senha (`saude123` por padrão) e cria a sessão (cookie `painel_sessao`). |
| `POST` | `/api/logout` | Encerra a sessão de configuração. |
| `POST` | `/api/config` | Salva município, logo, ordem/ativação das telas e intervalo de atualização (requer sessão ativa). |
| `GET` | `/api/atualizar` | Força uma coleta agora. |

Exemplo de `POST /api/config`:

```json
{
  "ibge": "4102406",
  "logoDataUrl": "data:image/png;base64,...",
  "removerLogo": false,
  "slides": [
    {"id": "capa", "ativo": true},
    {"id": "cobertura", "ativo": true},
    {"id": "producao-aps", "ativo": false}
  ],
  "intervaloMinutos": 30
}
```

Use `"removerLogo": true` (sem `logoDataUrl`) para apagar o logo.

---

## Estrutura do projeto

```
painel-conasems/
├─ index.html            Painel + sprite de ícones SVG
├─ config.html           Página de configuração (município, logo, telas e intervalo)
├─ assets/
│  ├─ estilo.css         Tokens visuais, cartões, gráficos, animações, responsivo
│  ├─ app.js             Montagem das 11 telas, gráficos SVG, navegação e cache
│  └─ municipios.json    Base do IBGE (5.571 municípios)
├─ dados/                Runtime: SQLite, cache, config e logo (volume Docker)
├─ configuracao.py       Configuração, lista IBGE, URLs, logo e config.js
├─ coletor.py            Coleta os endpoints públicos e grava banco/cache
├─ servidor.py           Servidor HTTP, API e atualização em segundo plano
├─ Dockerfile            Imagem Linux com usuário sem privilégios e healthcheck
├─ docker-entrypoint.sh  Ajuste do volume e execução via gosu
├─ docker-compose.yml    Exemplo de execução local/produção
├─ iniciar.bat           Windows: inicia e abre o painel
├─ iniciar-tv.bat        Windows: inicia em modo kiosk para a TV
└─ README.md
```

### Banco de dados (SQLite)

| Tabela | Conteúdo |
| --- | --- |
| `coletas` | cada execução do coletor (data/hora, status, avisos) |
| `painel` | último payload completo (JSON) usado pela API |
| `indicadores` | valor mais recente de cada indicador |
| `historico` | série histórica dos indicadores a cada coleta |
| `series` | séries históricas (repasses, visitas, vacinação, internações etc.) |

### Endpoints do CONASEMS usados (públicos)

- APS: `atencao_basica_dados.php` (cobertura, homologação, pagamentos, ausência, produção,
  solicitações GAPS), `epidemiologia.php?option=visitaacs`, `producao.php?option=cofinanciamento`.
- MAC: `producao.php?option=producaoMac` (SIA/SIH), `producaoComplexidade`,
  `producaoFinanciamentoSia`, `oncologiaTempoTratamento`, `oncologiaCasos`, `saudeMental`.
- Vigilância: `vigilanciaemsaude.php` (`get_indicator_data`, `morbidadeHospitalar`,
  `get_srag_table_data`, `vigenciaCoberturaVacinal`, `nascidosVivosPaginado`) e
  `epidemiologia.php?option=Dengue`.
- Rede assistencial: `rede_assistencial_dados.php?option=resumo_completo`.
- Teto MAC: extraído dos cartões `saas-value` da página do painel MAC.

> A produção MAC considera todos os estabelecimentos do território, inclusive os de gestão
> estadual. Por isso o valor produzido pode ser maior que o teto municipal — o painel
> explica essa diferença na tela 7.

### Origem de cada informação

O documento [`ORIGEM_DADOS.md`](ORIGEM_DADOS.md) lista, tela por tela e cartão por cartão,
o endpoint oficial, o campo de origem e a regra de período usada — inclusive a regra de
`Acumulado parcial (AAAA)` da Vigilância. Use-o para conferência humana contra os Painéis
CONASEMS.

---

## Segurança

- A página `/config` e o `POST /api/config` são protegidos por senha.
  - A senha padrão é **`saude123`** (alterável com a variável `PAINEL_SENHA`).
  - Após o login, um cookie de sessão `painel_sessao` (HttpOnly, SameSite=Lax) dura 8 horas.
  - Há um limite de 5 tentativas de login por 5 minutos por IP.
- O servidor expõe apenas o painel, a configuração, `assets/`, `dados/cache.js`,
  `dados/config.js` e o logo configurado. Banco, código Python e logs não são servidos.
- Use o painel em rede interna ou coloque-o atrás de um proxy com autenticação
  (Coolify/Traefik, VPN etc.) antes de expor na internet.
- No Windows, o servidor escuta apenas em `127.0.0.1` por padrão. No Docker, escuta em
  `0.0.0.0` para receber o tráfego do proxy/porta publicada.
- O logo aceito é limitado a 2,5 MB e a tipos de imagem conhecidos (PNG, JPG, WEBP, SVG).

---

## Solução de problemas

| Sintoma | O que verificar |
| --- | --- |
| “Nenhum dado disponível” | Rode `python coletor.py` ou `iniciar.bat`; confira se `dados/cache.js` existe. |
| Porta 8090 ocupada | Outro servidor já está rodando; abra `http://localhost:8090/` ou use `--porta 8091`. |
| `python` não encontrado | Instale o Python 3.10+ marcando “Add to PATH”, ou use `py -3`. |
| Selo “MODO CACHE” | Sem internet ou servidor parado. Os dados continuam visíveis; atualiza sozinho quando voltar. |
| Aviso “Coleta parcial” | Algum endpoint do CONASEMS não respondeu; os demais dados continuam válidos. Tente atualizar em alguns minutos. |
| Container reinicia ou fica `unhealthy` | Veja `docker logs painel-conasems`; confirme que o volume `/app/dados` é gravável pelo UID `10001`. |
| Configuração não persiste no deploy | O volume `/app/dados` não está mapeado. |
| TV apaga a tela | Ajuste as configurações de energia do Windows (ou do dispositivo) para “nunca suspender”. |

---

## Créditos

Desenvolvido com ❤️ por **Rogério Matsui Guenta**

## Capturas dos slides (README)

A seguir, as 11 telas do painel como aparecerão na TV, com dados fictícios de demonstração.
As imagens mostram o layout e os componentes gráficos; os valores são exemplos e não
representam o município real. Verifique o documento [`ORIGEM_DADOS.md`](ORIGEM_DADOS.md) para
a origem oficial de cada informação.

| # | Tela | Visual |
|---|------|--------|
| 1 | Capa — visão geral | ![01-capa](docs/img/slides/01-capa.png) |
| 2 | Cobertura da APS | ![02-cobertura](docs/img/slides/02-cobertura.png) |
| 3 | Produção da APS | ![03-producao-aps](docs/img/slides/03-producao-aps.png) |
| 4 | Financiamento da APS | ![04-financiamento-aps](docs/img/slides/04-financiamento-aps.png) |
| 5 | Visitas domiciliares dos ACS | ![05-visitas-acs](docs/img/slides/05-visitas-acs.png) |
| 6 | Credenciamento e cofinanciamento | ![06-credenciamento](docs/img/slides/06-credenciamento.png) |
| 7 | Teto MAC e produção | ![07-mac-teto](docs/img/slides/07-mac-teto.png) |
| 8 | SIA/SIH | ![08-sia-sih](docs/img/slides/08-sia-sih.png) |
| 9 | Oncologia e Saúde Mental | ![09-onco-mental](docs/img/slides/09-onco-mental.png) |
| 10 | Vigilância em Saúde | ![10-vigilancia](docs/img/slides/10-vigilancia.png) |
| 11 | Rede Assistencial | ![11-rede](docs/img/slides/11-rede.png) |

*Os dados são fictícios de demonstração (município `Cidade Modelo - BR`, IBGE `0000000`).
Verifique o documento [`ORIGEM_DADOS.md`](ORIGEM_DADOS.md) para a origem oficial de cada informação.*

Desenvolvido com ❤️ por **Rogério Matsui Guenta**

Dados públicos dos Painéis CONASEMS / Ministério da Saúde. Layout e ícones inspirados na
identidade visual dos painéis, para uso interno das Secretarias de Saúde.
