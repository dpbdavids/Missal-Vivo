# Missal Vivo

Aplicativo católico para Android com liturgia diária, Bíblia, Catecismo, orações, Terço, Via Sacra, vídeos e exame de consciência — pensado para acompanhar a Missa e a oração do dia a dia, com funcionamento offline.

> Status: versão 1.0 em desenvolvimento ativo. O app já está no patamar desejado para uso, e novas funcionalidades entram uma de cada vez, sempre validadas no Android Studio.

## O que o app faz

- **Hoje e Leituras** — liturgia do dia com cor litúrgica, Coleta, leituras, Salmo, Evangelho, Oferendas e Comunhão, sincronizada e guardada em cache para uso offline.
- **Calendário** — navegação pela liturgia de outros dias.
- **Busca universal** — uma lupa em Leituras procura na Bíblia, no Catecismo, nas Orações e na liturgia, com ou sem acento.
- **Modo Missa guiado** — sequência guiada da Missa em tela cheia, com progresso, ajuste de fonte e tela acesa. A entrada é um texto discreto na tela de Leituras.
- **Bíblia** — 73 livros, 1.334 capítulos e 35.816 versículos, com continuação de leitura e passagem rápida.
- **Catecismo** — 2.865 parágrafos, com índice, busca e referências entre parágrafos.
- **Orações** — 111 orações em 18 categorias.
- **Terço** — 4 grupos de mistérios (5 em cada), com o terço do dia.
- **Via Sacra** — 14 estações.
- **Vídeos** — vídeos de formação e oração, com player em WebView/ExoPlayer.
- **Exame de Consciência** — diário privado, com exportar/importar manual.
- **Lembretes semanais** — notificações locais: segunda às 20h (exame de consciência), quarta e sexta às 7h (lembrete sorteado) e domingo às 8h (Missa). O interruptor fica em Extra › Configurações › Notificações e vem desligado por padrão.
- **Leitura em voz alta (TTS)** — ouça as leituras e orações.
- **Backup** — exportar/importar preferências e diário em JSON pelo próprio app.

## Tecnologias

- Kotlin 2.2.10 com Jetpack Compose (BOM 2026.02.01)
- Android Gradle Plugin 9.5.2 · Gradle 9.6.0
- `minSdk 33` (Android 13+) · `compileSdk`/`targetSdk 37`
- Firebase Cloud Messaging para notificações remotas
- Media3/ExoPlayer e WebView para vídeos
- Dados locais em JSON (`assets`): Bíblia, Catecismo, Orações, Terço e Via Sacra
- Liturgia e vídeos sincronizados a partir de planilhas remotas, com cache local

## Como rodar


1. Abra a pasta no **Android Studio**.
2. Aguarde a sincronização do Gradle.
3. Rode no emulador ou no celular (Android 13 ou mais novo).

> O app funciona só na vertical, por decisão de projeto.

## Estrutura do projeto

```
app/
└── src/main/
    ├── java/com/missalvivo/sjp/
    │   ├── MainActivity.kt          # entrada do app
    │   ├── MissalAppShell.kt        # abas e navegação
    │   ├── HojeScreen.kt            # liturgia do dia
    │   ├── LeituraScreen.kt         # leituras e Modo Missa
    │   ├── CalendarioScreen.kt
    │   ├── BibliaScreen.kt
    │   ├── CatecismoScreen.kt
    │   ├── OracoesScreen.kt
    │   ├── TercoScreen.kt
    │   ├── ViaSacraScreen.kt
    │   ├── VideosScreen.kt
    │   ├── ExameConscienciaScreen.kt
    │   ├── ConfiguracoesScreen.kt
    │   ├── ModoMissaScreen.kt
    │   ├── BuscaUniversalScreen.kt
    │   ├── LembretesSemanais.kt
    │   └── LiturgiaSyncManager.kt   # sincronização da liturgia
    ├── res/
    └── assets/                      # biblia.json, catecismo.json, oracoes.json...
```

## Privacidade

- O diário do exame de consciência **não** entra no backup automático em nuvem nem na transferência entre aparelhos. Ele só sai do celular pelo exportar/importar manual do app.
- Os demais dados (preferências, posições de leitura e marcações) seguem as regras normais de backup do Android.
- Não suba para este repositório: `local.properties`, arquivos `.jks`/`.keystore`, `keystore.properties`, senhas ou `google-services.json`.

## Equipe

| Função | Nome | Instagram |
| --- | --- | --- |
| Diretor Artístico | Francisco | [@faiska_op](https://www.instagram.com/faiska_op/) |
| Desenvolvedor | David | [@davids_rx](https://www.instagram.com/davids_rx/) |
| Designer Gráfica | Thayná | [@_thnayna_](https://www.instagram.com/_thnayna_/) |

## Contribuindo

Sugestões e correções são bem-vindas. Abra uma *issue* descrevendo o que encontrou ou o que gostaria de ver no app.
