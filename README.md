# Music Together

## Sobre o projeto

O Music Together é um aplicativo Android de produção musical colaborativa, desenvolvido com Kotlin e Jetpack Compose no Android Studio.

O objetivo do projeto é permitir que diferentes músicos gravem suas próprias faixas de áudio, compartilhem projetos e produzam músicas coletivamente, mesmo estando em locais diferentes.

## Funcionalidades desenvolvidas

- Interface inicial personalizada.
- Interface de estúdio musical.
- Criação e exclusão de projetos.
- Armazenamento local de projetos.
- Permissão de acesso ao microfone.
- Gravação de áudio em tempo real.
- Cronômetro de gravação e reprodução.
- Reprodução individual de faixas.
- Exclusão de gravações.
- Renomeação de faixas.
- Controle individual de volume.
- Silenciamento e reativação de faixas.
- Armazenamento permanente das gravações e configurações.
- Importação de arquivos de áudio do celular.
- Seletor nativo de arquivos do Android.
- Importação de áudio em segundo plano.

## Nova atualização — Reprodução multipista

Implementação inicial de um sistema de reprodução simultânea utilizando múltiplas instâncias do MediaPlayer.

Recursos adicionados nesta atualização:

- Reprodução conjunta de várias faixas.
- Interrupção simultânea da reprodução.
- Controle de volume individual durante a reprodução conjunta.
- Silenciamento independente de instrumentos.
- Gerenciamento dos recursos de reprodução.
- Preparação para futuras funcionalidades de gravação multipista.

Esta atualização está em fase de testes.

## Tecnologias utilizadas

- Kotlin
- Jetpack Compose
- Android Studio
- Android SDK
- MediaRecorder
- MediaPlayer
- MediaMetadataRetriever
- SharedPreferences
- JSON
- Kotlin Coroutines
- Git
- GitHub

## Estrutura do projeto

- MainActivity.kt
- TelaInicial.kt
- TelaEstudio.kt
- ProjetoMusical.kt
- GerenciadorProjetos.kt
- FaixaAudio.kt
- GerenciadorAudio.kt

## Próximas funcionalidades

- Atualização da quantidade de faixas na tela inicial.
- Gravação enquanto outras faixas são reproduzidas.
- Sincronização precisa de áudio.
- Visualização real das ondas sonoras.
- Exportação da música completa.
- Cadastro e autenticação de usuários.
- Integração com Firebase.
- Armazenamento de projetos na nuvem.
- Compartilhamento de projetos.
- Controle de propriedade das faixas.
- Colaboração musical online.
- Publicação do aplicativo.

## Status do projeto

Em desenvolvimento ativo, com funcionalidades locais testadas em um dispositivo Android real.

O projeto também tem como finalidade o aprendizado prático de programação, desenvolvimento mobile, gerenciamento de arquivos, processamento de áudio e arquitetura de aplicativos Android.
