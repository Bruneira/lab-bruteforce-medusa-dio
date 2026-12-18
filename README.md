# Lab de Força Bruta — Kali Linux e Medusa (Desafio DIO)

Repositório criado para entregar o desafio prático da DIO sobre ataques de força bruta, *password spraying* e medidas de defesa em ambientes controlados.

## O que foi estudado
- **Reconhecimento e enumeração:** identificar serviços ativos, portas abertas e possíveis usuários antes de testar credenciais.
- **Força bruta em FTP:** como funcionam tentativas automatizadas quando o serviço usa senhas fracas ou padrão.
- **Password spraying em SMB:** testar poucas senhas comuns em vários usuários ao mesmo tempo para tentar driblar bloqueios rápidos de conta.
- **Autenticação Web (DVWA):** entender como os formulários de login enviam parâmetros, sessões e mensagens de erro.

## Como se proteger disso na prática
- Usar senhas fortes e ativar **MFA** sempre que possível.
- Limitar tentativas de login (*rate limiting*) e bloquear temporariamente após vários erros seguidos.
- Evitar protocolos legados/inseguros expostos (tipo FTP sem criptografia) e acompanhar os logs de acesso para pegar anomalias.

---
*Obs.: todo o conteúdo aqui é apenas para fins de estudo em laboratório.*
