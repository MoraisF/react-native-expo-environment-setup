# Instalação e utilização do Expo

Este documento apresenta os procedimentos para criar, executar e validar uma aplicação React Native utilizando Expo.

## 1. O que é Expo?

Expo é uma plataforma e conjunto de ferramentas que simplificam o desenvolvimento de aplicações React Native.

Entre seus recursos estão:

- Criação e configuração de projetos.
- Execução em dispositivos físicos e emuladores.
- Integração com APIs nativas.
- Geração de builds para Android e iOS.
- Atualizações e ferramentas de desenvolvimento.

Documentação oficial:

https://docs.expo.dev/

## 2. Pré-requisitos

Antes de iniciar, verifique se o ambiente possui:

- Node.js em versão compatível.
- npm.
- Visual Studio Code.
- Git.
- Android Studio, caso utilize emulador Android.

## 3. Criar um projeto Expo

No terminal, execute:

```bash
npx create-expo-app@latest meu-projeto
```

Entre na pasta:

```bash
cd meu-projeto
```

Instale as dependências, caso necessário:

```bash
npm install
```

## 4. Abrir o projeto no VS Code

```bash
code .
```

A estrutura inicial pode variar conforme o template selecionado. Um projeto Expo pode conter arquivos e diretórios como:

```text
meu-projeto/
├── app/
├── assets/
├── node_modules/
├── package.json
├── app.json
└── tsconfig.json
```

## 5. Executar a aplicação

Inicie o servidor de desenvolvimento:

```bash
npx expo start
```

O Expo exibirá um QR Code no terminal ou na interface do servidor.

## 6. Executar no dispositivo físico

1. Instale o Expo Go no celular.
2. Conecte o computador e o celular à mesma rede Wi-Fi.
3. Execute `npx expo start`.
4. Leia o QR Code com o dispositivo.

Downloads:

- Android: https://play.google.com/store/apps/details?id=host.exp.exponent
- iOS: https://apps.apple.com/app/expo-go/id982107779

## 7. Executar no emulador Android

1. Abra o Android Studio.
2. Inicie um dispositivo virtual no Device Manager.
3. Execute `npx expo start`.
4. Pressione a tecla `a` no terminal do Expo.

O projeto será aberto no emulador, desde que o ambiente Android esteja corretamente configurado.

## 8. Executar no simulador iOS

No macOS, com Xcode instalado e simulador configurado:

1. Execute `npx expo start`.
2. Pressione a tecla `i`.

Esse recurso exige macOS e Xcode.

## 9. Diagnosticar problemas

Para verificar possíveis problemas de configuração:

```bash
npx expo-doctor
```

Para limpar o cache do Metro:

```bash
npx expo start --clear
```

Se houver dificuldade de conexão entre o dispositivo e o computador:

```bash
npx expo start --tunnel
```

## 10. Instalar dependências

Sempre que possível, utilize:

```bash
npx expo install nome-do-pacote
```

Esse comando ajuda a selecionar versões compatíveis com o SDK do Expo utilizado no projeto.

## 11. Finalizar o servidor

Para encerrar o servidor de desenvolvimento, pressione:

```text
Ctrl + C
```

## 12. Gerar builds

Para gerar versões de distribuição, consulte o EAS Build:

https://docs.expo.dev/build/introduction/

O EAS permite realizar builds para Android e iOS utilizando os serviços do Expo.

## Referências oficiais

- https://docs.expo.dev/
- https://reactnative.dev/
- https://docs.expo.dev/get-started/create-a-project/
- https://docs.expo.dev/build/introduction/