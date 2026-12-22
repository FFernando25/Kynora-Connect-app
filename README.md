# KYNORA CONNECT

Aplicativo Android da KYNORA STUDIOS para descoberta consentida de pessoas próximas, conversas privadas individuais e compartilhamento de arquivos.

## Módulos
- **RADAR** — presença voluntária e localização aproximada, sempre com consentimento.
- **CHAT** — conversas privadas individuais e mensagens em tempo real.
- **SHARE** — transferência entre dispositivos, com alternativa de armazenamento privado quando necessário.

## Backend
Projeto Supabase: **KYNORA CONNECT DB**  
Project ref: `yzpshnulgylgwfklgaum`  
URL: `https://yzpshnulgylgwfklgaum.supabase.co`

Configure a chave publicável no ambiente de build/local properties. Nunca inclua `service_role`, secret keys ou credenciais administrativas no aplicativo.

O banco inicial já contém:
`profiles`, `user_roles`, `radar_presence`, `conversations`, `conversation_members`, `chat_messages`, `connection_requests`, `file_transfers` e `user_blocks`.

**Importante:** inspecione o schema e as políticas RLS existentes antes de criar migrations. Não desative RLS para contornar problemas.

## Requisitos de privacidade
- Entrar no RADAR exige escolha explícita.
- Visibilidade e compartilhamento de localização são permissões separadas.
- Sair do RADAR deve apagar/desativar a presença publicada.
- Conversas só podem ser acessadas por seus participantes.
- Arquivos devem usar armazenamento privado; nunca bucket público para conteúdo privado.

## Desenvolvimento
A arquitetura preferencial é Kotlin + Jetpack Compose, salvo justificativa técnica documentada. Mantenha UI, domínio, dados, autenticação e serviços separados.

## Build
O workflow de GitHub Actions será ativado quando a estrutura Gradle Android for adicionada. APKs de distribuição devem ser publicados em GitHub Releases; não comite keystores ou senhas de assinatura.
