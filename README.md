# Documento no Brasil · publicação automática do feed

Artes dos carrosséis (`artes/`) e a agenda (`agenda.json`) do Instagram @docnobrasil.
O GitHub Actions (`.github/workflows/publicar.yml`) publica o post do dia às 10h (São Paulo), segunda, quarta e sexta.

Sem o token configurado, ele só **simula** (nada é publicado). Cada publicação fica registrada em `publicados.json`, então um post nunca sai duas vezes.

## Configuração (uma vez)

Em **Settings → Secrets and variables → Actions → New repository secret**:

| Segredo | O que é |
|---|---|
| `IG_ACCESS_TOKEN` | Token da Meta (usuário do sistema do Business Manager do Documento no Brasil) com `instagram_content_publish` |

## Testar

Aba **Actions → Publicar post do dia → Run workflow**, modo `verificar`.
