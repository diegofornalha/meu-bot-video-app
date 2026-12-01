# meu-bot-video-app

O **meu-bot-video-staging**: o [meu-bot](https://github.com/diegofornalha/meu-bot) com a página Módulos na frente e o
módulo de vídeos cartoon de divulgação (`meu-bot-video`). É um **app derivado**: este repositório guarda só a ficha e o
ícone; o código é o do meu-bot, e cada release daqui é o meu-bot da mesma versão empacotado com esta ficha.

- **Baixar:** [agentesgrok.com/meu-bot-video-staging](https://agentesgrok.com/meu-bot-video-staging), ou a release mais
  recente em [Releases](https://github.com/diegofornalha/meu-bot-video-app/releases). Depois de instalado, o app se
  atualiza sozinho a partir daqui.
- **Versão de teste, ainda de uso interno:** a montagem do vídeo depende de ferramentas que o instalador ainda não traz.
- **Módulos:** hoje o app os baixa do repositório do produto (`meu-bot-video`, privado) com o acesso git de quem usa;
  sem acesso, a página diz "sem acesso aos módulos".
- **Para Mac com chip Apple.**

## O que tem aqui

```
produto.json        a ficha do app (nome, bundleId, portas 8850/2350/7850, abre em Módulos, produto meu-bot-video)
assets/icon.svg     o ícone, de origem (claquete + "mb" + play verde)
assets/icon.icns    o ícone que vai no app
```

Como um derivado funciona e como criar outro: [meu-bot-derivado-modelo](https://github.com/diegofornalha/meu-bot-derivado-modelo)
e o guia [docs/guia/derivados.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/derivados.md) do meu-bot.

Sugestão ou defeito do app em si vai para o [meu-bot](https://github.com/diegofornalha/meu-bot/issues): o código é de lá.
