ï»¿# A verdade das redes

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![A verdade das redes](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

A verdade das redes êÂ© um estudo aberto que junta os nêÂºmeros reais dos canais da ARCKHÉ no YouTube, no Instagram e no TikTok. Serve para quem cria conteêÂºdo e quer saber o que funciona de verdade, com dados, e nêÂ£o com promessa de guru. Um robêÂ´ coleta os nêÂºmeros todo dia e toda semana, junta a mesma peêÂ§a nas trêÂªs redes e gera um relatêÂ³rio. Para sêÂ³ aprender, basta ler os achados; para rodar nos seus canais, vocêÂª precisa de Python e de acesso êÂ s suas prêÂ³prias contas.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

---

Dados reais de 17 canais do YouTube e das contas de Instagram e TikTok da ARCKHÉ, juntados todo dia e toda semana,
para descobrir **o que funciona de verdade** nas redes sociais. Sem fêÂ³rmula, sem guru e sem "playbook de celebridade": nêÂºmero com data,
inclusive dos fracassos.

> "Tenho 17 canais no YouTube. SêÂ³ um cresce. O que ele me ensinou."

## O que jêÂ¡ descobrimos (07/11/2026)

- **O mesmo conteêÂºdo dêÂ¡ resultados opostos em cada rede.** O Top 10 do GitHub teve 138.677 views no Instagram, 460 no TikTok e 33 no YouTube.
  O clima do eventosextremos faz o caminho inverso: 7.400 de mediana no YouTube e ~150 no Instagram.
- **YouTube premia o que as pessoas procuram e voltam para ver**; Instagram premia o que se salva e se manda; TikTok, o que prende atêÂ© o fim.
- **Postar demais derruba**: dias com 3ê¢â¬â4 shorts renderam 17ê¢â¬â31 mil por vêÂ­deo; dias com 8ê¢â¬â9, 2ê¢â¬â4 mil.
- **9 canais de IA dividem o pouco pêÂºblico**: 1.520 vêÂ­deos, sêÂ³ 24 passaram de 500 views. O que funcionou: tutorial que resolve um problema e IA para 40+.

RelatêÂ³rio completo: [relatorios/2026-11-07.md](relatorios/2026-11-07.md). Testes em andamento: [testes.md](testes.md).

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Coleta diêÂ¡ria do Instagram e do TikTok (3 marcas do Metricool, janela de 14 dias, uma foto por dia) | `coleta/metricool.sh` | ê¢Å¡â¢ê¯Â¸Â timer `verdade-metricool` 06:30 ê¢â â ê°Å¸Â¤â `claude -p` com o conector `metricool-linnoff88-dev` |
| 2 | Coleta semanal do YouTube (tudo o que os canais publicaram nos êÂºltimos 60 dias, com views, likes e comentêÂ¡rios) | `coleta/youtube.py` | ê¢Å¡â¢ê¯Â¸Â timer `verdade-youtube` segunda 07:00 |
| 3 | InventêÂ¡rio do que cada canal produziu: vêÂ­deos por dia, material coletado (fotos, clipes, satêÂ©lite) e o que foi para a tela (segundos de clipe real, ilustraêÂ§êÂ£o, mapa) | `~/projetos/eventosextremospub/auto/inventario.py > dados/producao/eventosextremos.jsonl` (um arquivo por canal em `dados/producao/`) | ê¢Å¡â¢ê¯Â¸Â roda no fim do passo 2 |
| 4 | Juntar as redes pela mesma peêÂ§a (o texto do Instagram/TikTok traz o link do YouTube) e montar os nêÂºmeros da semana | `coleta/junta.py` | ê¢Å¡â¢ê¯Â¸Â roda no fim do passo 2 |
| 5 | Ler os nêÂºmeros, registrar regras confirmadas e hipêÂ³teses | `relatorios/AAAA-MM-DD.md` | ê°Å¸Â§Â  sessêÂ£o com o Nei |
| 6 | Abrir ou fechar um teste (ex.: ê¢â°Â¤ 4 shorts por dia) com data de inêÂ­cio e fim | `testes.md` | ê°Å¸Â§Â  sessêÂ£o com o Nei |
| 7 | Virar conteêÂºdo: "A verdade das redes" da semana (carrossel, vêÂ­deo, têÂ³pico ARCKHÉ.VIBE) | skills de vêÂ­deo/carrossel | ê°Å¸Â§Â  + ê°Å¸Â¤â |

## Fontes e limites

- **YouTube**: YouTube Data API v3, sêÂ³ leitura, com os tokens das lives do `yt-pubx`. RetenêÂ§êÂ£o, origem do trêÂ¡fego e CTR **nêÂ£o** entram
  (exigem a YouTube Analytics API, sem escopo nos tokens).
- **Instagram e TikTok**: Metricool (conector `metricool-linnoff88-dev`): marcas ARCKHÉ.tds, eventosextremos e FTD (ARCKHÉ.tech).
- **Facebook**: sem fonte ainda.
- Os dados brutos ficam em `dados/` e **nêÂ£o vêÂ£o para o repositêÂ³rio**; sêÂ³ os relatêÂ³rios e o cêÂ³digo.

## Rodar êÂ  mêÂ£o

```bash
python3 coleta/autorizar.py client_secret.json ~/minhas-credenciais.json  # credencial de leitura do YouTube
python3 coleta/youtube.py            # todos os canais
python3 coleta/youtube.py lives10    # um canal
bash coleta/metricool.sh             # Instagram + TikTok
python3 ~/projetos/eventosextremospub/auto/inventario.py > dados/producao/eventosextremos.jsonl  # o que o canal produziu
python3 coleta/junta.py              # tabela da semana (+ vêÂ­deos por dia de cada canal, pelo histêÂ³rico do yt-pubx)
```

## IA configurêÂ¡vel por etapa (15/11/2026)

A escolha efetiva de tipo, provedor, modelo e esforêÂ§o fica em `auto/ia.yaml`, com exemplos #. Comandos e limites em [auto/IA.md](auto/IA.md). As APIs de modelos comeêÂ§am desativadas; o cron lêÂª a configuraêÂ§êÂ£o a cada chamada.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>