# Configuração do ambiente — Ubuntu

Este documento apresenta o passo a passo para configurar um ambiente de desenvolvimento React Native utilizando Expo no Ubuntu Linux.

## 1. Atualizar o sistema

Abra o terminal e execute:

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Instalar dependências básicas

```bash
sudo apt install -y curl git build-essential unzip
```

Verifique o Git:

```bash
git --version
```

## 3. Instalar Node.js com NVM

O NVM (Node Version Manager) permite instalar e alternar entre diferentes versões do Node.js.

Consulte o projeto oficial:

https://github.com/nvm-sh/nvm

Utilize o comando de instalação indicado na documentação oficial.

Após instalar, feche e abra novamente o terminal ou carregue as configurações:

```bash
source ~/.bashrc
```

Instale a versão LTS:

```bash
nvm install --lts
nvm use --lts
```

Verifique:

```bash
node -v
npm -v
```

## 4. Instalar Visual Studio Code

Acesse:

https://code.visualstudio.com/

Baixe a versão para Linux e siga as instruções de instalação.

Para abrir o VS Code pelo terminal:

```bash
code .
```

## 5. Instalar Android Studio

Acesse:

https://developer.android.com/studio

Baixe e instale o Android Studio.

Durante a configuração, instale:

- Android SDK
- Android SDK Platform
- Android SDK Build-Tools
- Android Emulator
- Android SDK Command-line Tools

## 6. Configurar variáveis de ambiente do Android

O caminho padrão do SDK no Linux costuma ser:

```text
$HOME/Android/Sdk
```

Edite o arquivo:

```bash
nano ~/.bashrc
```

Adicione ao final:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

Salve o arquivo e aplique as configurações:

```bash
source ~/.bashrc
```

Verifique:

```bash
echo $ANDROID_HOME
adb version
```

## 7. Configurar o emulador Android

1. Abra o Android Studio.
2. Acesse Device Manager.
3. Selecione Create Virtual Device.
4. Escolha um dispositivo.
5. Selecione uma imagem de sistema compatível.
6. Finalize a configuração e inicie o emulador.

## 8. Validar o ambiente

Execute:

```bash
node -v
npm -v
git --version
adb version
```

## 9. Próxima etapa

Com o ambiente configurado, siga o guia:

[Instalação e utilização do Expo](expo-setup.md)

## Observação

O desenvolvimento iOS com simulador e compilação local exige macOS e Xcode. No Ubuntu, é possível desenvolver aplicações React Native e executar testes Android.

## Referências oficiais

- https://ubuntu.com/
- https://nodejs.org/
- https://github.com/nvm-sh/nvm
- https://developer.android.com/studio
- https://code.visualstudio.com/