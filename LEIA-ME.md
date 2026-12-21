# Ateliê do Pip para Linux

Pip é um dragão inventor. Comece em **Quero brincar!** para jogar, ganhar estrelas e experimentar roupas sem internet, conta ou microfone. Em **Criar em família**, um adulto usa o Codex para transformar a ideia em um jogo junto com a criança.

## Antes de instalar

- Use Linux de 64 bits para processadores Intel ou AMD, com glibc 2.39 ou superior e as instruções AVX2, FMA e F16C. Abra uma sessão gráfica Wayland com OpenGL 3.3 e Mesa com renderização por software para os jogos isolados.
- Para criar jogos, o mínimo é uma **placa de vídeo dedicada de 8 GB** com Vulkan 1.2 ou mais recente. Feche outros programas que usem muito a placa. Recomendamos 16 GB de RAM ou mais.
- O áudio usa PipeWire com `pw-record` e `pw-play`. O modo de criação precisa de um microfone. O sistema precisa permitir a execução do Bubblewrap em espaços de nomes de usuário.
- Reserve **1,5 GB** livres para só brincar ou **9 GB** para criar, além do instalador e dos jogos que criar. Use Bash, GNU tar e os utilitários do sistema, incluindo `xz` na edição leve ou `gzip` na completa. O Zenity mostra as janelas da instalação.
- Para criar, o adulto precisa de internet e de uma conta do ChatGPT com acesso ao Codex e ao modelo `gpt-6.3-astra`. Aplicam-se os limites do plano. Esta edição usa o [login com o ChatGPT](https://developers.openai.com/codex/auth/) e recusa sessões com chave de API. As duas edições incluem Godot, o cliente Codex, Python e o sintetizador de sons. As credenciais ficam com o Codex no computador do adulto.

## Instalar

Baixe a **edição leve** e o arquivo de verificação `.sha256` na mesma pasta. No terminal, dentro dessa pasta, rode o primeiro comando. Se o nome do arquivo e o resultado **OK** aparecerem, rode o segundo. Uma soma de verificação detecta erros na transferência. Confira também a origem do instalador.

```bash
sha256sum -c Atelie-do-Pip-0.4.1-linux-x86_64.run.sha256
bash Atelie-do-Pip-0.4.1-linux-x86_64.run
```

Use sua conta normal, sem sudo. Na instalação, escolha **Baixar agora** para preparar a criação ou **Depois** para começar só com os jogos e a loja. Sem Zenity, siga as instruções do terminal. Depois procure **Ateliê do Pip** no menu de aplicativos. O atalho **Jogar sem internet** também abre o modo local.

### Voz e pintura

- Ao escolher o download, o computador busca quatro arquivos no Hugging Face, num total de até **7,39 GB**. O serviço recebe a conexão do computador e os pedidos dos arquivos. O download dispensa cadastro e não usa a conta do ChatGPT. A fala, o texto e os jogos ficam fora desses pedidos.
- Você pode pausar o download. Abra **Criar em família** com um adulto ou execute o comando abaixo para continuar. O Pip confere cada arquivo pelo tamanho e pela soma SHA-256. Quando o servidor permite, retoma da parte já recebida. Arquivos válidos de uma instalação anterior do Pip podem ser reaproveitados sem novo download.
- A **edição completa** inclui os mesmos quatro modelos. Se recebeu essa edição, use `Atelie-do-Pip-0.4.1-linux-x86_64-completo.run` e o arquivo `.sha256` correspondente nos comandos acima. Ela pode ser instalada sem internet. O Codex continua precisando de conexão para criar.

```bash
~/.local/opt/atelie-pip/current/start --models
```

Para instalar pelo terminal sem abrir, use `--install` ao fim do comando com Bash. Na edição leve essa opção baixa os modelos automaticamente. Acrescente `--skip-models` para evitar o download. A opção `--verify` confere o pacote sem instalar nem baixar modelos. Se a conexão cair, a instalação básica continua funcionando. As versões anteriores permanecem até a desinstalação.

## Criar juntos

1. Escolha **Criar em família** e leia o aviso com a criança. O adulto inicia a sessão no navegador se necessário. Volte ao Pip quando terminar. O teste de conexão não envia uma ideia.
2. Toque em **Falar com o Pip** e permita a gravação. Conte a ideia em português com as pausas que quiser. **Terminei!** desliga o microfone e transcreve no computador.
3. Leiam **Minha ideia**. **Contar mais** acrescenta à gravação. **Apagar tudo** descarta a ideia. O adulto aperta **Pode criar!** quando tiver conferido o texto. Evitem nomes, endereços, senhas e outros dados pessoais.
4. O texto aprovado vai para o Codex. A criação também pode enviar código, imagens e quadros do próprio jogo. Os arquivos de áudio da fala ficam na memória local durante a revisão. O Pip libera a gravação ao enviar, apagar, perder o foco ou fechar. A conta e as conversas do Codex seguem as configurações do serviço.
5. Quando o jogo estiver pronto, toque no fliperama. **Voltar ao ateliê** ou Esc volta ao Pip. Em **Meus jogos**, toque em uma capa para continuar, ou em **Novo jogo** para começar outra ideia.

A criação deve ser conduzida pelo adulto. Não entregue o acesso à sua conta a outra pessoa. Para menores de 13 anos, o adulto conduz a interação com o serviço. Confira os [termos de uso da OpenAI](https://openai.com/policies/terms-of-use/) e a [orientação para famílias](https://help.openai.com/en/articles/8313401-is-chatgpt-safe-for-all-ages). Os avisos do Pip orientam a família e não funcionam como bloqueio de acesso. Para brincar sem acessar o Codex, escolha o modo local.

## Estrelas e loja

- Encontre pares, complete flores, toque nas estrelas musicais e vença partidas. No ateliê, estoure bolhas, toque três vezes na geleia, ilumine as cinco estrelas ou repita uma melodia.
- Toque no saldo para ver as estrelas ganhas e gastas. Em **Meus jogos**, cada capa mostra as estrelas e o recorde daquele jogo quando ele tem uma pontuação.
- Na **Loja do Pip**, toque numa peça para experimentar. Só **Comprar e usar** desconta estrelas. Trocar entre peças que já são suas é grátis. Fechar uma prévia mantém a escolha anterior. Não há pagamentos em dinheiro.
- Os jogos e o saldo são compartilhados por quem usa a mesma biblioteca neste usuário do Linux. Para uma cópia de segurança, feche o Pip e copie toda a pasta `~/.local/share/pip-lab/library`, inclusive `stars.sqlite3`. Uma pontuação que nunca foi gravada numa versão antiga não pode ser recuperada.

## Ajuda

A janela de login pertence ao Codex. Se ela não aparecer, rode o primeiro comando no terminal e siga as instruções. O segundo comando testa o computador, o jogador isolado e o estado local do login. O terceiro testa a conexão com o Codex sem enviar uma ideia.

```bash
~/.local/opt/atelie-pip/current/start --login
~/.local/opt/atelie-pip/current/start --doctor
~/.local/opt/atelie-pip/current/start --check-codex
```

Se o diagnóstico indicar falta de áudio, confira o microfone no painel de som e instale os utilitários do PipeWire pela sua distribuição. Se o Linux bloquear o isolamento, prefira a versão oficial do Bubblewrap da sua distribuição e peça ajuda ao administrador. Mantenha as proteções do sistema ligadas. Enquanto isso, a loja e os brinquedos locais continuam disponíveis.

O comando abaixo desinstala o aplicativo e os modelos deste usuário. A biblioteca, as compras e a sessão do Codex permanecem no computador.

```bash
~/.local/opt/atelie-pip/current/start --uninstall
```

Consulte [NOTICES.md](NOTICES.md) para ver componentes e licenças.
