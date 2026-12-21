# Ateliê do Pip para Linux

Pip é um dragão inventor. No ateliê, vocês podem brincar com três jogos, colecionar estrelas e trocar as roupas do Pip. Com um adulto, também podem transformar uma ideia falada em um jogo.

## Baixar a versão 0.4.1

- [Instalador para Linux x86-64 · 283,6 MB](https://github.com/lhemerly/atelie-do-pip/releases/download/v0.4.1/Atelie-do-Pip-0.4.1-linux-x86_64.run)
- [Arquivo de verificação SHA-256](https://github.com/lhemerly/atelie-do-pip/releases/download/v0.4.1/Atelie-do-Pip-0.4.1-linux-x86_64.run.sha256)
- [Guia de instalação e requisitos](LEIA-ME.md)
- [Como o Pip usa os dados](PRIVACIDADE.md)
- [Créditos e licenças](NOTICES.md)

Na página da versão, escolha o arquivo que termina em **.run**. Os arquivos *Source code* gerados automaticamente pelo GitHub contêm a documentação deste repositório de distribuição.

## Conferir antes de abrir

Salve o instalador e o arquivo de verificação na mesma pasta. Abra o terminal nela e execute o comando abaixo.

```bash
sha256sum -c Atelie-do-Pip-0.4.1-linux-x86_64.run.sha256
```

O resultado deve ser **OK**. Se o resultado for diferente, não abra o instalador.

Para conferir também a origem, use uma versão recente da [CLI do GitHub](https://cli.github.com/) com a sessão iniciada. O comando verifica o arquivo contra o registro da versão assinado pelo GitHub. Se a verificação falhar, pare antes de instalar.

```bash
gh release verify-asset v0.4.1 Atelie-do-Pip-0.4.1-linux-x86_64.run --repo lhemerly/atelie-do-pip
```

## Instalar

Use sua conta normal do Linux, sem sudo.

```bash
bash Atelie-do-Pip-0.4.1-linux-x86_64.run
```

Escolha **Depois** para jogar sem baixar os modelos. Para criar com um adulto, escolha **Baixar agora** ou abra **Criar em família** mais tarde. Os quatro arquivos de voz e pintura somam 7,39 GB. O Pip pode retomar o download.

Para criar, é preciso uma placa de vídeo dedicada de pelo menos 8 GB, microfone e acesso à internet. O adulto mantém o controle da conta do ChatGPT e deve ter acesso ao Codex e ao modelo indicado no [guia](LEIA-ME.md). O login fica com o cliente Codex no computador.

O Ateliê do Pip é um projeto independente, sem vínculo oficial com a OpenAI.
