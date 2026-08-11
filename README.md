# Spotify Interface

Aplicativo Android que reproduz a interface da tela inicial do Spotify (Home). O projeto foi desenvolvido para a disciplina **Programação de Dispositivos Móveis** em **2024A**.

## Descrição

O aplicativo simula visualmente a página inicial do Spotify, com:

- Barra de pesquisa e filtros (All, Music, Podcasts);
- Seções de playlists e mixes (Soft Rock, Easy Rock, Daily Mixes, etc.);
- Carrosséis horizontais como "Made For You", "Your top mixes" e "Pop";
- Barra de navegação inferior (Home, Search, Your Library);
- Tema escuro com as cores oficiais do Spotify (#121212 e #1ed760);
- Fonte Circular utilizada pela marca.

## Tecnologias

- Linguagem: Java
- UI: XML (ConstraintLayout, CardView, ScrollView e HorizontalScrollView)
- Material Components (`BottomNavigationView`)
- Gradle 8.2 / Android Gradle Plugin 8.2.2
- compileSdk e targetSdk: 34
- minSdk: 24

## Pré-requisitos

- Android Studio (versão compatível com AGP 8.2)
- JDK 17
- Android SDK 34

## Como executar

1. Abra o projeto no Android Studio;
2. Aguarde a sincronização do Gradle;
3. Conecte um dispositivo ou inicie um emulador;
4. Execute o app (Shift + F10 ou botão Run).

## Estrutura do projeto

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/example/spotify/MainActivity.java
│   │   ├── res/
│   │   │   ├── drawable/      # imagens das playlists
│   │   │   ├── font/          # fontes Circular
│   │   │   ├── layout/        # activity_main.xml
│   │   │   └── values/        # cores, strings e temas
│   │   └── AndroidManifest.xml
│   ├── test/                  # testes unitários
│   └── androidTest/           # testes de instrumentação
├── build.gradle.kts
└── proguard-rules.pro
```

## Licença

Este é um projeto acadêmico, sem fins comerciais. As imagens e fontes são apenas ilustrativas.
