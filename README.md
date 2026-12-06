# meu-bot-video-app

O app **meu-bot-video**: o [meu-bot](https://github.com/diegofornalha/meu-bot) com a página Módulos na frente e o
módulo de vídeos cartoon de divulgação (`meu-bot-video`). É um **app derivado**: este repositório guarda só a ficha e os
ícones; o código é o do meu-bot, e cada release daqui é o meu-bot da mesma versão empacotado com esta ficha.

São dois apps, como o meu-bot, e os dois ficam instalados lado a lado:

| | meu-bot-video-staging (teste) | meu-bot-video (estável) |
|---|---|---|
| recebe | cada mudança, antes | o que passou pelo teste, junto com cada versão estável do meu-bot |
| baixar | [agentesgrok.com/meu-bot-video-staging](https://agentesgrok.com/meu-bot-video-staging) | [agentesgrok.com/meu-bot-video](https://agentesgrok.com/meu-bot-video) |
| sai para | Mac com chip Apple e Windows de 64 bits | Mac com chip Apple |
| ícone | com a faixa laranja STAGING | sem a faixa |

- Todas as versões ficam em [Releases](https://github.com/diegofornalha/meu-bot-video-app/releases). Depois de
  instalado, cada app se atualiza sozinho a partir daqui, no canal dele.
- **Ainda de uso interno:** a montagem do vídeo depende de ferramentas que o instalador ainda não traz.
- **Módulos:** hoje o app os baixa do repositório do produto (`meu-bot-video`, privado) com o acesso git de quem usa;
  sem acesso, a página diz "sem acesso aos módulos".
- **No Windows** o app é o cliente de uma máquina remota, como o meu-bot-staging.

## O que tem aqui

```
produto.json              a ficha do app de teste (nome, bundleId, portas 8850/2350/7850, abre em Módulos, produto
                          meu-bot-video); "windows": true liga o instalador do Windows, e o bloco "estavel" (portas
                          8851/2351/7851) faz o meu-bot gerar dela a ficha do app estável
assets/icon.svg           o ícone do app de teste, de origem (claquete + "mb" + play verde + faixa STAGING)
assets/icon.icns          o ícone do app de teste no Mac
assets/icon.ico           o ícone do app de teste no Windows
assets/icon-estavel.svg   o ícone do app estável, de origem (a mesma arte, sem a faixa)
assets/icon-estavel.icns  o ícone do app estável
```

Os ícones saem do SVG com `node scripts/icon.mjs <svg> <icns> [<ico>]`, num checkout do meu-bot.

Como um derivado funciona e como criar outro: [meu-bot-derivado-modelo](https://github.com/diegofornalha/meu-bot-derivado-modelo)
e o guia [docs/guia/derivados.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/derivados.md) do meu-bot.

Sugestão ou defeito do app em si vai para o [meu-bot](https://github.com/diegofornalha/meu-bot/issues): o código é de lá.
