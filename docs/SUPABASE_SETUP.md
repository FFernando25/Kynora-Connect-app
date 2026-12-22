# Supabase — KYNORA CONNECT

- Project ref: `yzpshnulgylgwfklgaum`
- URL: `https://yzpshnulgylgwfklgaum.supabase.co`
- Região: São Paulo (`sa-east-1`)

## Chave publicável
Configure a chave publicável no ambiente local/build do aplicativo. Ela é destinada a clientes, mas não substitui RLS. Nunca use secret key ou `service_role` no APK.

## Estrutura já criada
- profiles
- user_roles
- radar_presence
- conversations
- conversation_members
- chat_messages
- connection_requests
- file_transfers
- user_blocks

## Ainda necessário
1. Configurar Google OAuth no Supabase e Google Cloud.
2. Criar bucket privado para anexos e políticas Storage restritas aos participantes/autores.
3. Validar políticas RLS com testes para usuários distintos.
4. Definir retenção e limites para uploads.
5. Configurar deep links de autenticação e recuperação de senha.

Não registrar coordenadas de usuários que não consentiram. Ao sair do Radar, limpar a presença e as coordenadas.
