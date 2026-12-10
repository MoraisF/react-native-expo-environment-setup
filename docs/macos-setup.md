# Configuração do ambiente — macOS

Este documento apresenta o passo a passo para preparar um ambiente de desenvolvimento React Native utilizando Expo no macOS.

## 1. Verificar a arquitetura do Mac

Abra o Terminal e execute:

```bash
uname -m
```

Resultados possíveis:

- `arm64`: processador Apple Silicon (M1, M2, M3, M4 ou posterior).
- `x86_64`: processador Intel.

Essa informação é importante para configurar corretamente o Homebrew.

## 2. Instalar o Homebrew

Homebrew é um gerenciador de pacotes para macOS.

Acesse o site oficial:

https://brew.sh/

Execute no Terminal o comando de instalação disponibilizado no site oficial.

Após a instalação, configure o PATH.

Para Apple Silicon:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Para Intel:

```bash
echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/usr/local/bin/brew shellenv)"
```

Verifique:

```bash
brew --version
```

## 3. Instalar Node.js

Recomenda-se utilizar uma versão LTS compatível com a versão do Expo do projeto.

Uma opção é instalar o NVM (Node Version Manager), que permite gerenciar diferentes versões do Node.js.

Consulte:

https://github.com/nvm-sh/nvm

Após instalar e configurar o NVM, execute:

```bash
nvm install --lts
nvm use --lts
```

Verifique as versões:

```bash
node -v
npm -v
```

## 4. Instalar Git e Watchman

```bash
brew install git watchman
```

Verifique:

```bash
git --version
watchman --version
```

## 5. Instalar Visual Studio Code

Baixe o editor:

https://code.visualstudio.com/

Após instalar, abra o VS Code.

Para habilitar o comando `code` no terminal:

1. Pressione `Cmd + Shift + P`.
2. Pesquise `Shell Command: Install 'code' command in PATH`.
3. Selecione a opção.
4. Abra novamente o Terminal.

Teste:

```bash
code --version
```

Para abrir um projeto:

```bash
code .
```

## 6. Instalar Android Studio

Baixe:

https://developer.android.com/studio

Durante a instalação, configure:

- Android SDK
- Android SDK Platform
- Android SDK Build-Tools
- Android Emulator
- Android SDK Command-line Tools

Abra o Android Studio e acesse:

Settings > Languages & Frameworks > Android SDK

No macOS, o caminho padrão do SDK costuma ser:

```text
$HOME/Library/Android/sdk
```

Configure as variáveis de ambiente no arquivo `~/.zprofile`:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

Aplique as alterações:

```bash
source ~/.zprofile
```

Verifique:

```bash
echo $ANDROID_HOME
adb version
```

## 7. Configurar o Xcode

Para desenvolver e executar aplicações iOS localmente, é necessário utilizar um Mac com Xcode.

Instale pela App Store:

https://developer.apple.com/xcode/

Após instalar, execute:

```bash
xcode-select --install
```

Abra o Xcode e aceite os termos de licença, caso solicitado.

## 8. Instalar CocoaPods

CocoaPods é utilizado para gerenciar dependências nativas iOS em projetos que necessitam de compilação nativa.

```bash
brew install cocoapods
```

Verifique:

```bash
pod --version
```

## 9. Validar o ambiente

Execute:

```bash
node -v
npm -v
git --version
brew --version
```

Para validar o Android:

```bash
adb version
```

## 10. Próxima etapa

Com o ambiente configurado, siga o guia:

[Instalação e utilização do Expo](expo-setup.md)

## Referências oficiais

- https://brew.sh/
- https://nodejs.org/
- https://github.com/nvm-sh/nvm
- https://developer.android.com/studio
- https://developer.apple.com/xcode/
- https://code.visualstudio.com/