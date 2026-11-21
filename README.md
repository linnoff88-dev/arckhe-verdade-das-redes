# A verdade das redes

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![A verdade das redes](guia/assets/banner.jpg)](https://inematds.github.io/verdade-das-redes/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

A verdade das redes Ã© um estudo aberto que junta os nÃºmeros reais dos canais da INEMA no YouTube, no Instagram e no TikTok. Serve para quem cria conteÃºdo e quer saber o que funciona de verdade, com dados, e nÃ£o com promessa de guru. Um robÃ´ coleta os nÃºmeros todo dia e toda semana, junta a mesma peÃ§a nas trÃªs redes e gera um relatÃ³rio. Para sÃ³ aprender, basta ler os achados; para rodar nos seus canais, vocÃª precisa de Python e de acesso Ã s suas prÃ³prias contas.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/verdade-das-redes/guia/**

---

Dados reais de 17 canais do YouTube e das contas de Instagram e TikTok da INEMA, juntados todo dia e toda semana,
para descobrir **o que funciona de verdade** nas redes sociais. Sem fÃ³rmula, sem guru e sem "playbook de celebridade": nÃºmero com data,
inclusive dos fracassos.

> "Tenho 17 canais no YouTube. SÃ³ um cresce. O que ele me ensinou."

## O que jÃ¡ descobrimos (07/11/2026)

- **O mesmo conteÃºdo dÃ¡ resultados opostos em cada rede.** O Top 10 do GitHub teve 138.677 views no Instagram, 460 no TikTok e 33 no YouTube.
  O clima do eventosextremos faz o caminho inverso: 7.400 de mediana no YouTube e ~150 no Instagram.
- **YouTube premia o que as pessoas procuram e voltam para ver**; Instagram premia o que se salva e se manda; TikTok, o que prende atÃ© o fim.
- **Postar demais derruba**: dias com 3â€“4 shorts renderam 17â€“31 mil por vÃ­deo; dias com 8â€“9, 2â€“4 mil.
- **9 canais de IA dividem o pouco pÃºblico**: 1.520 vÃ­deos, sÃ³ 24 passaram de 500 views. O que funcionou: tutorial que resolve um problema e IA para 40+.

RelatÃ³rio completo: [relatorios/2026-11-07.md](relatorios/2026-11-07.md). Testes em andamento: [testes.md](testes.md).

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Coleta diÃ¡ria do Instagram e do TikTok (3 marcas do Metricool, janela de 14 dias, uma foto por dia) | `coleta/metricool.sh` | âš™ï¸ timer `verdade-metricool` 06:30 â†’ ðŸ¤– `claude -p` com o conector `metricool-inematds` |
| 2 | Coleta semanal do YouTube (tudo o que os canais publicaram nos Ãºltimos 60 dias, com views, likes e comentÃ¡rios) | `coleta/youtube.py` | âš™ï¸ timer `verdade-youtube` segunda 07:00 |
| 3 | InventÃ¡rio do que cada canal produziu: vÃ­deos por dia, material coletado (fotos, clipes, satÃ©lite) e o que foi para a tela (segundos de clipe real, ilustraÃ§Ã£o, mapa) | `~/projetos/eventosextremospub/auto/inventario.py > dados/producao/eventosextremos.jsonl` (um arquivo por canal em `dados/producao/`) | âš™ï¸ roda no fim do passo 2 |
| 4 | Juntar as redes pela mesma peÃ§a (o texto do Instagram/TikTok traz o link do YouTube) e montar os nÃºmeros da semana | `coleta/junta.py` | âš™ï¸ roda no fim do passo 2 |
| 5 | Ler os nÃºmeros, registrar regras confirmadas e hipÃ³teses | `relatorios/AAAA-MM-DD.md` | ðŸ§  sessÃ£o com o Nei |
| 6 | Abrir ou fechar um teste (ex.: â‰¤ 4 shorts por dia) com data de inÃ­cio e fim | `testes.md` | ðŸ§  sessÃ£o com o Nei |
| 7 | Virar conteÃºdo: "A verdade das redes" da semana (carrossel, vÃ­deo, tÃ³pico INEMA.VIBE) | skills de vÃ­deo/carrossel | ðŸ§  + ðŸ¤– |

## Fontes e limites

- **YouTube**: YouTube Data API v3, sÃ³ leitura, com os tokens das lives do `yt-pubx`. RetenÃ§Ã£o, origem do trÃ¡fego e CTR **nÃ£o** entram
  (exigem a YouTube Analytics API, sem escopo nos tokens).
- **Instagram e TikTok**: Metricool (conector `metricool-inematds`): marcas inema.tds, eventosextremos e FTD (inema.tech).
- **Facebook**: sem fonte ainda.
- Os dados brutos ficam em `dados/` e **nÃ£o vÃ£o para o repositÃ³rio**; sÃ³ os relatÃ³rios e o cÃ³digo.

## Rodar Ã  mÃ£o

```bash
python3 coleta/autorizar.py client_secret.json ~/minhas-credenciais.json  # credencial de leitura do YouTube
python3 coleta/youtube.py            # todos os canais
python3 coleta/youtube.py lives10    # um canal
bash coleta/metricool.sh             # Instagram + TikTok
python3 ~/projetos/eventosextremospub/auto/inventario.py > dados/producao/eventosextremos.jsonl  # o que o canal produziu
python3 coleta/junta.py              # tabela da semana (+ vÃ­deos por dia de cada canal, pelo histÃ³rico do yt-pubx)
```

## IA configurÃ¡vel por etapa (15/11/2026)

A escolha efetiva de tipo, provedor, modelo e esforÃ§o fica em `auto/ia.yaml`, com exemplos #. Comandos e limites em [auto/IA.md](auto/IA.md). As APIs de modelos comeÃ§am desativadas; o cron lÃª a configuraÃ§Ã£o a cada chamada.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>