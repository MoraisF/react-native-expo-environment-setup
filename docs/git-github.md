# Git e GitHub — Versionamento e publicação

Este documento apresenta os principais comandos Git para versionar projetos e publicar alterações no GitHub.

## 1. O que é Git?

Git é um sistema de controle de versão distribuído que permite acompanhar alterações no código, criar branches e colaborar com outros desenvolvedores.

## 2. O que é GitHub?

GitHub é uma plataforma de hospedagem de repositórios Git, permitindo compartilhar projetos, revisar código e trabalhar em equipe.

## 3. Configurar o Git

Configure seu nome:

```bash
git config --global user.name "Seu Nome"
```

Configure seu e-mail:

```bash
git config --global user.email "seu-email@example.com"
```

Verifique as configurações:

```bash
git config --global --list
```

## 4. Clonar um repositório existente

Para baixar um repositório do GitHub:

```bash
git clone https://github.com/usuario/repositorio.git
```

Entre na pasta:

```bash
cd repositorio
```

## 5. Inicializar um repositório

Caso esteja criando um projeto local do zero:

```bash
git init -b main
```

## 6. Verificar alterações

```bash
git status
```

Esse comando mostra arquivos modificados, novos arquivos e alterações ainda não adicionadas ao commit.

## 7. Adicionar arquivos

Para adicionar todos os arquivos:

```bash
git add .
```

Para adicionar um arquivo específico:

```bash
git add README.md
```

## 8. Criar um commit

```bash
git commit -m "docs: add environment setup documentation"
```

O commit registra um conjunto de alterações no histórico do repositório.

## 9. Configurar o repositório remoto

Adicione o endereço do repositório GitHub:

```bash
git remote add origin https://github.com/MoraisF/react-native-expo-environment-setup.git
```

Verifique:

```bash
git remote -v
```

Se o repositório já tiver um remoto chamado `origin`, não execute novamente o comando `git remote add`.

## 10. Atualizar e publicar alterações

Antes de enviar alterações para o GitHub, sincronize a branch principal:

```bash
git pull --rebase origin main
```

Depois:

```bash
git add .
git commit -m "docs: update setup guides"
git push origin main
```

Se não houver alterações para registrar, o Git informará que não há nada para commit.

## 11. Trabalhar com branches

Crie uma nova branch:

```bash
git checkout -b docs/update-documentation
```

Publique a branch:

```bash
git push -u origin docs/update-documentation
```

Após publicar, é possível abrir um Pull Request no GitHub para revisar e integrar as alterações na branch `main`.

## 12. Convenção de commits

Utilize mensagens curtas e descritivas.

Exemplos:

- `feat`: nova funcionalidade.
- `fix`: correção de problema.
- `docs`: alteração na documentação.
- `refactor`: melhoria estrutural do código.
- `test`: criação ou alteração de testes.
- `chore`: tarefas de manutenção.

Exemplo:

```bash
git commit -m "docs: add macOS environment setup"
```

## 13. Autenticação no GitHub

O GitHub não aceita mais senha da conta para autenticação Git via HTTPS.

Utilize a autenticação pelo navegador, Git Credential Manager ou um Personal Access Token, conforme a configuração disponível.

Documentação:

https://docs.github.com/en/authentication

## 14. Boas práticas

- Faça commits pequenos e objetivos.
- Utilize mensagens descritivas.
- Não envie arquivos de dependências, como `node_modules`.
- Não publique senhas, tokens ou arquivos `.env`.
- Utilize branches para desenvolver novas funcionalidades.
- Revise as alterações antes de realizar o push.

## Repositório deste guia

https://github.com/MoraisF/react-native-expo-environment-setup.git

## Referências oficiais

- https://git-scm.com/doc
- https://docs.github.com/
- https://docs.github.com/en/get-started/using-git/about-git