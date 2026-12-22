# Requisitos de implementação — Privacidade e Legal

**Para Claude Desktop e desenvolvimento Android.** Integrar sem sobrescrever trabalho não relacionado. Conferir a arquitetura real antes de criar arquivos ou migrations.

## Telas
1. Onboarding com links para Política de Privacidade, Termos e Diretrizes.
2. Aceite separado e versionado dos Termos e Política, com data/hora, versão e usuário; não usar caixas pré-marcadas.
3. Central de Privacidade em Configurações.
4. Controles RADAR com opt-in explícito, botão de sair/invisível e explicação de localização.
5. Permissões Android solicitadas somente no contexto do recurso.
6. Bloquear e denunciar usuário.
7. Solicitar cópia dos dados.
8. Corrigir dados do perfil.
9. Revogar consentimentos opcionais.
10. Excluir conta no app, com confirmação clara e informação sobre efeitos.
11. Página web externa de solicitação de exclusão, pública e sem login, com fluxo funcional conectado ao backend.

## Regras de produto
- Idade mínima 13; bloquear menores de 13 anos no cadastro. Não confiar apenas em data digitada para concluir identidade/idade.
- Usuários de 13–17: criar salvaguardas adequadas e não liberar RADAR por padrão; não habilitar RADAR para menores antes de aprovação jurídica e avaliação de risco.
- Nunca tornar localização visível por padrão.
- Ao sair do RADAR, parar atualizações de localização, remover presença no backend e limpar dados locais em cache.
- Admin não pode ler conversas, abrir anexos ou consultar localização privada por painel secreto.
- Denúncias devem abrir acesso apenas ao material necessário e apenas para equipe autorizada, com log de auditoria.
- Não afirmar E2EE sem implementação e auditoria.
- Não usar localização em background sem justificativa, declaração em destaque, permissão Android adequada e opt-in separado.
- Não coletar contatos, microfone, câmera ou lista de apps sem recurso real que exija isso.

## Banco e backend
- Criar tabelas mínimas para legal_document_versions, user_legal_acceptances, privacy_requests e consent_records somente após revisar schema existente.
- RLS em todas as tabelas expostas.
- Usuário só pode ler seus próprios aceites e solicitações; não pode alterar registros de auditoria/aceite para falsificar histórico.
- Escrita de eventos sensíveis deve ocorrer por fluxo server-side validado, sem expor service_role no cliente.
- Registrar versão, timestamp, tipo de documento e identificador do usuário; evitar guardar IP ou device fingerprint sem necessidade documentada.
- Implementar exclusão como workflow idempotente: revogar sessões, retirar presença, excluir/anonimizar dados e arquivos associados, tratar mensagens conforme política, preservar somente retenções justificadas e concluir com status verificável.
- Não apagar conteúdo de outras pessoas indiscriminadamente; definir tratamento de mensagens em conversas compartilhadas e cópias de segurança.
- Implementar expiração de presença RADAR e anexos conforme prazos aprovados.
- Validar políticas do bucket privado e paths exigidos pelas policies existentes:
  - CHAT: chat/<conversation_uuid>/<sender_uuid>/<filename>
  - SHARE: share/<transfer_uuid>/<sender_uuid>/<filename>
- Testar com pelo menos duas contas independentes, incluindo tentativa de leitura, update, delete e upload cruzado não autorizado.

## Entregáveis e critérios de aceite
- Telas e fluxos reais, não apenas protótipos.
- Testes automatizados de RLS e exclusão.
- Registro de aceite e revogação verificável.
- Nenhum segredo no APK/repositório.
- Atualizar política pública sempre que o comportamento real mudar.
- Listar dados/permissões/SDKs reais para preenchimento correto do Google Play Data safety.
- Não declarar pronto enquanto a URL pública de privacidade e a URL externa de exclusão não estiverem ativas e testadas.

## Pendências do responsável
- Confirmar razão social, CNPJ e endereço da empresa.
- Definir processo legal de adesão de adolescentes.
- Aprovar prazos de retenção.
- Aprovar os textos com advogado.
