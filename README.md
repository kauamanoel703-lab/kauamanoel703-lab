name: Metrics
on:
  schedule: [{ cron: "17 4 * * *" }] # todo dia, 01:17 em Brasília
  workflow_dispatch:
  push:
    branches: [main]
    paths: [".github/workflows/metrics.yml"]

permissions:
  contents: write

jobs:
  github-metrics:
    runs-on: ubuntu-latest
    steps:
      - uses: lowlighter/metrics@latest
        with:
          token: ${{ secrets.METRICS_TOKEN }}
          user: kauamanoel703-lab
          filename: github-metrics.svg
          config_timezone: America/Recife
          config_display: columns # layout em duas colunas
          base: header, repositories

          # Hábitos: commits por hora, por dia e linguagens recentes
          plugin_habits: yes
          plugin_habits_facts: no
          plugin_habits_charts: yes
          plugin_habits_days: 30

          # Ícones de tecnologias (vêm dos tópicos que você marcar com estrela)
          plugin_topics: yes
          plugin_topics_mode: icons
          plugin_topics_sort: starred
          plugin_topics_limit: 20

          # Calendário de contribuições em 3D
          plugin_isocalendar: yes
          plugin_isocalendar_duration: half-year

          # Linguagens mais usadas
          plugin_languages: yes
          plugin_languages_limit: 8

          # OPCIONAL: notas do PageSpeed (precisa de um site seu publicado)
          # plugin_pagespeed: yes
          # plugin_pagespeed_url: https://seu-site.com
