[![arckhe-curso-kling-ai — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/)

# Kling AI v6.2 — do Básico ao Multi-Shot

Curso aberto e gratuito. 15 aulas em 5 módulos; estilo OSWork v6.2.

Fontes autorais em `context/conteudo-base.json` e `context/aulas-editoriais.json`; remontar com `python3 montar.py`. Motor oficial em `assets/`. Imagens Codex documentadas em `context/imagens-codex.json`.

As imagens são ilustrações didáticas, não resultados de vídeo. Nenhuma geração Kling foi executada para produzir os exemplos. Práticas pedem acesso real; recursos ausentes devem ficar pendentes.

Estimativa de estudo e produção: 6–10 horas, além de filas e repetições. Pré-requisito: gerar e montar um vídeo simples.

## English / Español

[English](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/en/) · [Español](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/es/)

Textos traduzidos com GPT-6 Luna por subagentes nativos da assinatura Codex, sem API externa. Ilustrações originais compartilhadas; progresso e anotações separados por idioma.

Após montar o português, reaplique os catálogos salvos:

```sh
python3 scripts/i18n_local.py build .
python3 scripts/verify_i18n.py .
node scripts/check_i18n_browser.cjs . /tmp/curso-i18n-checks
```

Requer Python/BeautifulSoup e os pacotes locais Babel/Playwright indicados nos scripts. A montagem não chama modelos nem redes. Mudanças na fonte PT exigem revisar os catálogos `i18n/`. O motor oficial `assets/curso.js` é preservado; a proteção de importação é gerada em `assets/curso-i18n.js` e nas edições traduzidas.

Evidências em `context/validacao-i18n.md`. Revisões por agentes são simuladas, não testes com alunos reais.

<!-- arckhe-backlink:v1 -->
## Mais no ARCKHÉ AI

- [Ficha completa deste curso](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/cursos/291-kling-ai-v6-2-do-basico-ao-multi-shot/)
- [Guia: como aprender inteligência artificial](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/aprender-inteligencia-artificial/)
- [Todos os cursos](https://linnoff88-dev.github.io/arckhe-curso-kling-ai/cursos/)
<!-- /arckhe-backlink:v1 -->
