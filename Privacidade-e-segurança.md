# Privacidade e segurança

Resumo para quem usa o app. A versão técnica completa está em [`docs/SEGURANCA.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/docs/SEGURANCA.md).

## Como seus dados passam
```
Celular  ──HTTPS──▶  API do projeto  ──▶  SIGAA
```
O app não fala direto com o SIGAA: a API do projeto entra no SIGAA em seu nome, lê as páginas e devolve só os dados. **Isso significa que você entrega sua senha do SIGAA ao servidor de quem hospeda a API.** Use o app só se confiar nesse servidor.

## Senha
- **No servidor:** existe só na memória durante o login. Não é gravada, não vai para log e não fica na sessão.
- **No celular:** só se você ligar **Salvar senha neste celular** (desligado por padrão). Ela fica no cofre do aparelho (Android Keystore), só é lida com o celular desbloqueado, não entra em backup e nunca sai do aparelho. Desligar a chave apaga na hora.
- ⚠️ Com a senha salva, quem desbloquear seu celular consegue entrar no app.

## Sessão
- O celular guarda só um **token de sessão**, no cofre do aparelho.
- A sessão expira depois de 30 min sem uso (no máximo 8 h). **Sair** encerra na hora.

## Dados no celular
- A cópia dos últimos dados (para o app abrir rápido) fica na pasta privada do app e é **apagada ao sair da conta**.
- Arquivos baixados são apagados ao sair e depois de 1 hora.
- Backup automático do Android desligado.

## Contra abuso
- 5 senhas erradas bloqueiam aquele usuário por 15 min.
- Limites de uso por aluno, para ninguém derrubar o serviço de todo mundo.

## APK
Os APKs oficiais são assinados com a chave do projeto e conferidos antes de publicar. **Baixe só pelas [Releases](https://github.com/JP-Redes/sigaa-ifc/releases/latest).**

## Encontrou uma falha?
Não abra issue pública: use o [aviso privado](https://github.com/JP-Redes/sigaa-ifc/security/advisories/new). Veja o [`SECURITY.md`](https://github.com/JP-Redes/sigaa-ifc/blob/main/SECURITY.md).
