# Programa interno de Privacidade e Segurança — KYNORA CONNECT

**Documento interno de trabalho.** Acesso restrito à equipe responsável.

## 1. Governança
- Confirmar controlador legal (razão social, CNPJ e endereço).
- Designar responsável interno e canal para titulares; avaliar necessidade de encarregado formal.
- Manter inventário de dados, finalidades, bases legais, sistemas, fornecedores, transferências e prazos.
- Registrar operações de tratamento e decisões de risco.
- Revisar contratos e instruções de operadores/suboperadores.

## 2. Controle de acesso
- Princípio do menor privilégio; MFA para contas administrativas.
- Proibir compartilhamento de credenciais e chaves.
- Nunca colocar service_role/secret keys em APK, repositório ou logs.
- Acesso de suporte a conteúdo privado não é padrão; qualquer acesso excepcional deve ter fundamento, escopo mínimo, aprovação e trilha de auditoria.
- Separar administração técnica de acesso ao conteúdo do usuário.

## 3. Localização
- RADAR opt-in, desligado por padrão.
- Remover presença ao sair e expirar presença abandonada.
- Não armazenar histórico de trajetos sem necessidade e base legal específica.
- Não oferecer pesquisa administrativa de localização de quem não ativou compartilhamento.
- Avaliar riscos específicos de menores e impedir exposição por padrão.

## 4. CHAT e SHARE
- RLS em todas as tabelas expostas e testes negativos entre contas.
- Storage privado; nomes de objetos não devem conter e-mail, nome real ou outros dados desnecessários.
- Acesso a anexos limitado aos participantes correspondentes.
- Limitar tipos e tamanhos de arquivo, validar MIME/assinatura quando possível e tratar arquivos como não confiáveis.
- Links assinados devem expirar e não ser registrados integralmente em logs.
- Não anunciar criptografia ponta a ponta antes de implementar e auditar protocolo apropriado.

## 5. Retenção
Definir matriz aprovada antes do lançamento:
- perfil/conta: [prazo];
- presença RADAR: [prazo curto e expiração];
- mensagens: [prazo e regra de exclusão];
- anexos SHARE/CHAT: [prazo, expiração e remoção];
- denúncias/evidências: [prazo legal e de segurança];
- logs de segurança: [prazo];
- backups: [ciclo de expiração].
Não inventar prazos na política pública. Executar rotinas automáticas e testar.

## 6. Direitos e solicitações
Criar processo com ticket, verificação proporcional, responsável, prazo, resultado e registro. Suportar acesso, correção, eliminação, anonimização, informação, oposição e revogação quando aplicável. Não exigir senha por e-mail.

## 7. Incidentes
1. Detectar e registrar evento.
2. Conter acesso indevido e preservar evidências mínimas.
3. Avaliar dados, titulares, volume, risco e impacto.
4. Acionar responsável jurídico/privacidade e fornecedores.
5. Avaliar comunicação à ANPD e titulares nos prazos e condições regulatórios aplicáveis.
6. Documentar causa raiz, correção e prevenção.
7. Testar plano periodicamente.

## 8. Menores
- Não permitir cadastro abaixo da idade mínima de 13 anos.
- Fluxo claro e adequado para adolescentes; definir participação do responsável conforme avaliação jurídica.
- RADAR desativado por padrão para menores de 18 anos até avaliação formal de risco.
- Proibir publicidade comportamental baseada em dados de menores.
- Mecanismo rápido de denúncia e escalonamento de risco a menores.

## 9. Revisões
Revisar a cada lançamento relevante, alteração de SDK/permissão, novo fornecedor, novo uso de dados ou incidente. Manter histórico de versão, responsável e evidências.
