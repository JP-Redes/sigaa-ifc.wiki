# Arquitetura

```
App (Expo / React Native)  ──HTTPS──▶  nginx / Cloudflare  ──▶  API (Node + Fastify, Docker)  ──▶  SIGAA
```

O app não fala direto com o SIGAA. A API faz o login com os dados do aluno, mantém a sessão só na memória, lê as páginas do SIGAA e devolve JSON. O app guarda apenas o token de sessão.

## Repositório

| Pasta | Conteúdo | Documentação |
|---|---|---|
| `app/` | App Expo SDK 58, React Native 0.88, React 19.3, TypeScript | [`app/README.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/app/README.md) |
| `api/` | API Node 24 + Fastify 5 + cheerio, em Docker atrás do nginx | [`api/README.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/api/README.md) |
| `docs/` | Segurança, geração do APK e imagens | [`docs/`](https://github.com/JP-Redes/sigaa-ifc/tree/main/docs) |
| `design/` | Telas de referência do visual | [`design/`](https://github.com/JP-Redes/sigaa-ifc/tree/main/design) |
| `.github/` | CI, build do APK e modelos de issue e PR | [Actions](https://github.com/JP-Redes/sigaa-ifc/actions) |

## API
- Rotas principais: `/login`, `/me`, `/detalhes`, `/semestres`, `/turma`, `/arquivo`, `/documento`, `/foto`, `/logout`. Tabela completa e variáveis de ambiente em [`api/README.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/api/README.md).
- Testes com HTML de exemplo e contra um SIGAA falso (`npm test`).
- Os tipos da API (`api/src/types.ts`) e do app (`app/src/data/types.ts`) precisam casar; a CI confere.

## App
- Tema claro e escuro, Manrope, ícones Phosphor (`src/theme.ts`, `src/components/`).
- Sem `EXPO_PUBLIC_API_URL`, abre em **modo demonstração** com dados fictícios.
- Aviso de atualização: `src/data/atualizacao.ts` lê o `versao.json` da última Release.

## CI e releases
- **[CI](https://github.com/JP-Redes/sigaa-ifc/actions/workflows/ci.yml):** testes e tipos da API e do app em cada push e PR.
- **[Compilar APK](https://github.com/JP-Redes/sigaa-ifc/actions/workflows/android-apk.yml):** cada tag `v*` compila, assina com a chave do projeto, confere a assinatura e publica o APK e o `versao.json` na Release. As linhas `- ` da tag anotada viram as novidades do aviso de atualização.

Passo a passo, chave de assinatura e EAS Build em [`docs/APK.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/docs/APK.md). Segurança em [`docs/SEGURANCA.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/docs/SEGURANCA.md).
