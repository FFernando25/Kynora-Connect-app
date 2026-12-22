# KYNORA CONNECT — pacote legal e privacidade

**Status: RASCUNHO DE TRABALHO — NÃO PUBLICAR COMO DOCUMENTO FINAL.**

Este diretório reúne os documentos e requisitos de privacidade do KYNORA CONNECT. O conteúdo precisa ser validado contra o comportamento real do aplicativo, a configuração final dos fornecedores e revisão de profissional jurídico brasileiro antes do lançamento.

## Dados institucionais informados
- Marca/projeto: KYNORA STUDIOS
- Aplicativo: KYNORA CONNECT
- E-mail de privacidade e suporte: kynorasupport@gmail.com
- Idade mínima planejada: 13 anos
- Responsável indicado pelo projeto: KYNORA STUDIOS (empresa)

> **Pendência crítica:** confirmar a razão social exata da pessoa jurídica responsável, CNPJ, endereço físico, país de estabelecimento e contato do encarregado/canal LGPD. “KYNORA STUDIOS” pode ser apenas nome fantasia/marca; não publicar como se fosse pessoa jurídica registrada sem confirmar.

## Documentos
- [Política de Privacidade](privacy-policy.md)
- [Termos de Uso](terms-of-use.md)
- [Diretrizes da Comunidade](community-guidelines.md)
- [Aviso de Privacidade do RADAR](radar-location-notice.md)
- [Solicitação de exclusão de conta](account-deletion.md)
- [Programa interno de privacidade e segurança](internal-privacy-security.md)
- [Requisitos de implementação para o Claude](implementation-brief.md)

## Princípios obrigatórios
1. Privacidade por padrão e minimização de dados.
2. Nenhuma localização é compartilhada antes de escolha afirmativa e específica.
3. Entrar no RADAR é opcional; sair deve encerrar a divulgação e remover a presença ativa.
4. O proprietário/admin não recebe acesso secreto a mensagens, arquivos ou localização.
5. Não declarar criptografia ponta a ponta, anonimato, retenção, exclusão automática ou certificações que ainda não tenham sido implementados e testados.
6. Usuários de 13 a 17 anos exigem experiência apropriada à idade, melhor interesse, salvaguardas e fluxo de responsável legal definido com assessoria jurídica.
7. Nenhuma coleta de localização em segundo plano sem explicação destacada, permissão do sistema e escolha separada do usuário.

## Antes do lançamento
- [ ] Confirmar pessoa jurídica, razão social, CNPJ e endereço.
- [ ] Definir formalmente o papel e contato do encarregado/canal de privacidade.
- [ ] Revisão jurídica dos documentos e do fluxo para menores de 18 anos.
- [ ] Inventariar SDKs, permissões Android, dados coletados e subprocessadores reais.
- [ ] Definir prazos específicos de retenção por categoria e testar exclusão.
- [ ] Publicar política e página externa de exclusão em URL pública, estável e acessível.
- [ ] Preencher Data safety do Google Play de acordo com o app final.
- [ ] Testar RLS e Storage com contas distintas e testes negativos.
- [ ] Testar exportação, correção, revogação de consentimento e exclusão.
- [ ] Registrar versão/data dos documentos e guardar evidências de aceite.

## Referências oficiais
- Lei nº 13.709/2018 (LGPD): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- ANPD — crianças e adolescentes: https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-divulga-enunciado-sobre-o-tratamento-de-dados-pessoais-de-criancas-e-adolescentes
- Google Play — User Data: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Play — Account deletion: https://support.google.com/googleplay/android-developer/answer/13327111

Última revisão deste rascunho: 22/12/2026.
