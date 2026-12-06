# Configuração do ambiente — Windows

Este documento apresenta o passo a passo para preparar um ambiente de desenvolvimento React Native utilizando Expo no Windows.

## 1. Instalar Node.js

Acesse:

https://nodejs.org/

Baixe uma versão LTS compatível com o Expo utilizado no projeto.

Execute o instalador e mantenha as opções padrão, incluindo a instalação do npm.

Após a instalação, abra o PowerShell e execute:

```powershell
node -v
npm -v
```

## 2. Instalar Git

Acesse:

https://git-scm.com/downloads/win

Baixe e instale o Git for Windows.

Verifique:

```powershell
git --version
```

## 3. Instalar Visual Studio Code

Acesse:

https://code.visualstudio.com/

Baixe e instale o VS Code.

Para abrir um projeto pelo terminal:

```powershell
code .
```

## 4. Instalar Android Studio

Acesse:

https://developer.android.com/studio

Baixe e instale o Android Studio.

Durante a configuração, instale:

- Android SDK
- Android SDK Platform
- Android SDK Build-Tools
- Android Emulator
- Android SDK Command-line Tools

## 5. Configurar variáveis de ambiente

O caminho padrão do Android SDK no Windows costuma ser:

```text
%LOCALAPPDATA%\Android\Sdk
```

Para configurar:

1. Abra o menu Iniciar.
2. Pesquise por Variáveis de Ambiente.
3. Selecione Editar as variáveis de ambiente do sistema.
4. Clique em Variáveis de Ambiente.
5. Em Variáveis do usuário, crie `ANDROID_HOME`.
6. Informe o caminho do Android SDK.

Exemplo:

```text
C:\Users\SEU_USUARIO\AppData\Local\Android\Sdk
```

Na variável `Path`, adicione:

```text
%ANDROID_HOME%\platform-tools
%ANDROID_HOME%\emulator
%ANDROID_HOME%\cmdline-tools\latest\bin
```

Feche e abra novamente o terminal.

Verifique:

```powershell
echo $env:ANDROID_HOME
adb version
```

## 6. Configurar o emulador Android

1. Abra o Android Studio.
2. Acesse Device Manager.
3. Clique em Create Virtual Device.
4. Escolha um dispositivo.
5. Selecione uma imagem de sistema.
6. Finalize a configuração.
7. Inicie o emulador.

## 7. Validar o ambiente

Execute no PowerShell:

```powershell
node -v
npm -v
git --version
adb version
```

## 8. Próxima etapa

Com o ambiente configurado, siga o guia:

[Instalação e utilização do Expo](expo-setup.md)

## Observação

O Expo permite desenvolver aplicações Android e iOS no Windows. Entretanto, a compilação e execução em simulador iOS local exigem macOS e Xcode. Para testar em um iPhone, pode-se utilizar um dispositivo físico com Expo Go, respeitando as limitações do aplicativo.

## Referências oficiais

- https://nodejs.org/
- https://git-scm.com/
- https://developer.android.com/studio
- https://code.visualstudio.com/