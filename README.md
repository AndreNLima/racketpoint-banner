# racketpoint-banner

Assets do **banner de campanha** do app **RacketPoint** (iOS/watchOS).

Este repositório é **público** de propósito: o app busca o manifesto via
`raw.githubusercontent.com` com **GET anônimo** (que só funciona em repositórios
públicos), enquanto o código do app permanece privado em `AndreNLima/RacketPoint`.

## Como funciona
O app lê `banner.json` a cada abertura (offline-first: cacheia a última imagem e só
re-baixa quando o `id` muda). Campos:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | String | Identificador da campanha. **Mude** para forçar o app a re-baixar a imagem. |
| `imageURL` | String | URL pública da imagem do banner (proporção ~1200×420). |
| `tapURL` | String? | Link aberto ao tocar no banner (campanha, site, ou `mailto:`). |
| `active` | Bool | `false` oculta o banner (app cai no asset embutido). |

## Trocar a campanha
1. Suba a nova imagem (ex.: `campanha-xyz.png`).
2. Edite `banner.json`: aponte `imageURL` para ela, ajuste `tapURL` e **troque o `id`**.
3. Commit + push. O app pega na próxima abertura.

Para **desligar** o banner: `"active": false`.
