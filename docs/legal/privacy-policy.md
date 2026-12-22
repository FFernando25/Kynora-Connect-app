# Política de Privacidade — KYNORA CONNECT

**RASCUNHO — sujeito a revisão jurídica e validação técnica. Não publicar antes de preencher os campos pendentes.**

**Última atualização do rascunho:** 22/12/2026  
**Controlador:** [RAZÃO SOCIAL COMPLETA DA PESSOA JURÍDICA] (“KYNORA STUDIOS”)  
**CNPJ:** [PREENCHER]  
**Endereço:** [PREENCHER]  
**Contato de privacidade:** kynorasupport@gmail.com  
**Aplicativo:** KYNORA CONNECT

## 1. Quem somos e a quem esta política se aplica

Esta política explica como o controlador do KYNORA CONNECT trata dados pessoais quando uma pessoa cria uma conta ou utiliza RADAR, CHAT e SHARE. O nome empresarial, CNPJ e endereço do controlador devem ser preenchidos antes da publicação. KYNORA STUDIOS é a marca informada para o projeto e não deve ser confundida com uma pessoa jurídica registrada sem confirmação.

## 2. Dados que podem ser tratados

A lista definitiva deverá ser conferida com o código, permissões Android, SDKs e serviços efetivamente ativados. O projeto prevê as seguintes categorias:

- **Conta e autenticação:** endereço de e-mail, identificador de usuário, método de login e dados necessários para manter a sessão. Se o login Google for habilitado, poderão ser recebidos os dados básicos autorizados pelo usuário.
- **Perfil:** nome de exibição, foto e informações que o próprio usuário decidir cadastrar.
- **RADAR e localização:** localização aproximada ou coordenadas somente quando a pessoa conceder a permissão do sistema e ativar voluntariamente sua presença. A localização não deve ser coletada continuamente quando o RADAR estiver desligado.
- **CHAT:** conteúdo de mensagens, identificadores dos participantes, datas de envio e informações técnicas necessárias para entregar e proteger as conversas.
- **SHARE:** nome, tipo, tamanho e caminho interno dos arquivos, identificadores do remetente/destinatário e estado da transferência. O conteúdo de arquivos será tratado para viabilizar a transferência e o armazenamento solicitado.
- **Segurança e suporte:** bloqueios, denúncias, registros técnicos e eventos de segurança necessários para investigar abuso, proteger contas e responder a solicitações.
- **Dispositivo e diagnóstico:** somente dados técnicos estritamente necessários, conforme os SDKs e permissões que forem realmente implementados.

Não se deve coletar contatos, microfone, câmera, inventário de aplicativos ou localização em segundo plano sem necessidade real, aviso específico e autorização adequada.

## 3. Finalidades e bases legais

Cada finalidade deverá ter sua base legal documentada antes do lançamento. Conforme o caso concreto, poderão ser aplicáveis execução de contrato/procedimentos preliminares, cumprimento de obrigação legal, exercício regular de direitos, proteção da vida/incolumidade, prevenção à fraude e consentimento. Dados sensíveis e dados de crianças/adolescentes exigem análise própria. Não utilizar legítimo interesse como justificativa genérica para localização precisa ou dados sensíveis.

A localização do RADAR depende de escolha afirmativa, permissão do sistema e controles de visibilidade. A autorização do Android não substitui a explicação clara nem a escolha dentro do aplicativo.

## 4. Como funcionam RADAR, CHAT e SHARE

### RADAR
A presença é opcional. Antes de aparecer, a pessoa deverá receber uma explicação clara e escolher entrar. O modo invisível/desativado deve interromper atualizações e remover a presença ativa. A localização aproximada deve ser preferida. Não revelar endereço residencial ou coordenadas precisas a desconhecidos. Para menores de 18 anos, o RADAR deve permanecer desativado por padrão e passar por avaliação específica de segurança e adequação etária antes de ser disponibilizado.

### CHAT
As conversas são privadas entre os participantes autorizados. O acesso administrativo não deve oferecer leitura secreta de conversas. Conteúdo poderá ser processado por infraestrutura técnica para entregar e armazenar mensagens, aplicar controles de segurança e cumprir obrigações legais. **Não afirmar que o CHAT possui criptografia ponta a ponta até que ela seja implementada, auditada e ativada.**

### SHARE
Arquivos armazenados pelo serviço devem ficar em bucket privado, com autorização restrita aos participantes da transferência. Links temporários, se utilizados, devem expirar. A transferência direta entre dispositivos, se implementada, deverá explicar quais dados de sinalização/metadados passam pelo servidor.

## 5. Compartilhamento com fornecedores e terceiros

O serviço utiliza Supabase como infraestrutura de backend e banco de dados, com projeto hospedado na região de São Paulo (sa-east-1), conforme a configuração atual do projeto. Isso não significa que todos os dados ou subprocessadores permaneçam necessariamente no Brasil; a lista de subprocessadores, locais de tratamento, transferências internacionais e salvaguardas deverá ser verificada nos contratos e configurações vigentes antes da publicação.

Se login Google, notificações push, hospedagem de páginas, análise de falhas ou outros SDKs forem adicionados, eles deverão ser listados aqui com suas finalidades e dados compartilhados. Não vender dados pessoais para publicidade.

## 6. Segurança

O projeto utiliza controles de acesso no banco e no armazenamento, incluindo RLS e políticas de Storage. Serão aplicados, conforme implementação: autenticação, privilégio mínimo, proteção de credenciais, criptografia em trânsito e em repouso oferecida pelos provedores, logs de segurança limitados, revisão de permissões e correção de vulnerabilidades. Nenhum sistema é absolutamente invulnerável.

Chaves secretas e service_role nunca devem ser incluídas no APK ou em código público.

## 7. Retenção e eliminação

Os dados serão mantidos apenas pelo período necessário às finalidades informadas, obrigações legais, prevenção a fraude e exercício regular de direitos. **Os prazos específicos ainda precisam ser definidos e publicados por categoria**. Solicitações de exclusão devem remover ou anonimizar dados associados quando não houver base legal para retenção. Eventuais cópias de segurança podem persistir por período técnico limitado, a ser informado após validação da política real de backup.

## 8. Direitos dos titulares

A pessoa poderá solicitar, conforme aplicável: confirmação do tratamento, acesso, correção, anonimização/bloqueio/eliminação de dados excessivos ou tratados em desconformidade, portabilidade quando regulamentada e viável, informação sobre compartilhamentos, informação sobre consentimento e sua revogação, oposição nos casos legais e revisão de decisões automatizadas quando aplicável.

Solicitações: **kynorasupport@gmail.com**. O canal deverá confirmar a identidade de forma proporcional e responder nos prazos legais aplicáveis.

## 9. Crianças e adolescentes

A idade mínima planejada para criar conta é 13 anos. O serviço não deve permitir cadastro de menores de 13 anos. Para usuários de 13 a 17 anos, serão adotadas salvaguardas apropriadas à idade, linguagem clara, minimização de dados, proteção contra contato abusivo e avaliação do melhor interesse. A base legal, eventual participação/consentimento de responsáveis, verificação de idade e acesso a recursos como RADAR deverão ser definidos e revisados por assessoria jurídica antes do lançamento. Não presumir que marcar uma caixa de aceite resolve as exigências legais relativas a menores.

## 10. Alterações

Mudanças relevantes serão comunicadas de forma clara, com nova data/versão. Quando necessário, será solicitado novo consentimento antes de aplicar uma finalidade incompatível com a autorização anterior.

## 11. Contato

Dúvidas ou solicitações sobre privacidade: **kynorasupport@gmail.com**.

**Pendências antes da publicação:** razão social/CNPJ/endereço; encarregado/canal formal; inventário real de SDKs e dados; bases legais por finalidade; prazos de retenção; subprocessadores e transferências internacionais; fluxo de menores; URL pública estável.
