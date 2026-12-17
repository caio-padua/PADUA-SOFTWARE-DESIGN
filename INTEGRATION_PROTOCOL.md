# INTEGRATION_PROTOCOL — Governança de integração PADUA/PAX
Versão 1.0 | 17/12/2026 | válido para Lovable, Replit, ChatGPT, Claude, Manus, Gemini e outros agentes autorizados.

## 1. Regra de entrada (obrigatória)
Antes de planejar, escrever ou alterar uma funcionalidade citada pelo Dr. Caio:
1. Abra e leia **ECOSYSTEM_MAP.json**, na raiz deste repositório, pela integração GitHub autorizada. Leia a revisão atual, e não uma cópia memorizada. Se for um índice, resolva o catálogo privado indicado por ele, com a sua própria autorização. Não exponha o catálogo privado em locais públicos.
2. Resolva o nome/alias do sistema para um único identificador estável; verifique IDs, URL, repositório e branch de origem. Se houver divergência, preserve os dois registros e leia a configuração real; jamais escolha por semelhança.
3. Leia os contratos existentes no repositório dono do serviço, os documentos de coordenação do projeto e a última revisão do código do front-end. Inspecione o componente real, rótulo, evento, campos, validações, estado, destino e resposta esperada; não imagine como a tela funciona.
4. Confirme qual agente é o escritor de cada recurso, conforme a cartilha e a fila. Nada de duas filas, duas fontes de verdade ou dois agentes alterando o mesmo recurso simultaneamente.
5. Se uma conexão estiver indisponível, tente um conector autorizado alternativo. Registre o bloqueio específico, prossiga nas etapas independentes, peça só a autorização ou decisão ausente. Não solicite o endereço de um projeto já identificado no catálogo.

## 2. Fachada → motor → fachada, sem o CEO como mensageiro
- Lovable é o dono da experiência visual e dos eventos da interface.
- Replit é o dono das regras de negócio, dados e integrações quando o vínculo está comprovado. Nem todo projeto tem motor dedicado.
- GitHub é o código/versionamento; o mapa central é um diretório, não uma cópia integral de código, contratos ou credenciais.
- ChatGPT, Claude, Manus e Gemini consultam o mesmo catálogo por seus respectivos conectores autorizados. A instalação de um conector, isoladamente, não ativa leitura automática em todas as conversas. A regra precisa estar na instrução persistente do agente e ser testada.
- O mecanismo de comunicação entre agentes é o registro de coordenação do projeto, com contrato versionado e evidência de commit. Não use uma conversa como fonte única.

## 3. Exemplo: "Crie o back-end do botão Agendar Exame do PAXCARE"
Exemplo de uma ordem, **não** afirmação de que este botão ou rota existe.
- Encontre PAXCARE no mapa. Leia o front-end e seu commit e identifique o evento real.
- Consulte os contratos/botões do motor indicado. Reutilize um contrato compatível; caso não exista, especifique uma operação nova com identificador permanente.
- Descreva primeiro o fluxo visual e estados (carregando, sucesso, erro, acesso negado); modele a regra, a autenticação, o tenant, os dados e o contrato da API. Evite rota duplicada, tela oca e valor de negócio fixo no código.
- Construa e teste na homologação, sem trocar a publicação em produção. Retorne a referência do contrato e o commit de implementação ao agente visual, para que ele conecte a tela e confirme o comportamento.
- Se o nome do botão não existir no código observado ou houver dois botões iguais, diga qual evidência falta; não invente campos, código ou atendimento concluído.

## 4. Contrato mínimo para cada operação
Identificador de operação, sistema e responsável, versão, método, rota ou evento, entrada e saída tipadas, validação, autenticação, autorização por tenant, status de sucesso/erro, efeitos no banco, idempotência quando aplicável, regras editáveis e referências a testes. Webhooks: validar origem/assinatura quando aplicável; deduplicar entregas, reconhecer e reprocessar com segurança; nunca enviar segredo ao front-end. O contrato canônico vive no repositório do serviço; o mapa aponta para ele.

## 5. Chaves e autorização
Use preferencialmente a integração GitHub nativa/gerenciada por cada plataforma. Quando a automação do Replit exigir um token, leia a variável GITHUB_TOKEN **ou a credencial já configurada para o fluxo autorizado** exclusivamente no servidor/cofre de Secrets, com escopo mínimo por repo e prazo de expiração. Jamais inclua valor no código, no mapa, em prompts, prints, logs ou no navegador do usuário. Não use a mesma chave para todos os agentes; separar leitura de escrita/administração. Não alterar segredos existentes sem avaliar a dependência; nunca presumir que um token de um repo lê os demais. Não criar ou ampliar credenciais sem autorização específica.

## 6. Multi-tenant e qualidade
- Derivar tenant_id da sessão/autorização no servidor; nunca confiar no tenant vindo arbitrariamente do cliente.
- Aplicar isolamento de dados, consulta, escrita, arquivos, eventos, permissões e auditoria; usar dados sintéticos e ambientes isolados.
- Preços, regras e limites parametrizados/editáveis; monetização quando aplicável, sem cobrança ou publicação não autorizada.
- Log determinístico: PASS/FAIL real para cálculo, regra, contrato, idempotência quando pertinente, leitura/escrita A→B negada e regressão.
- Log semântico: PASS/FAIL real para resolução de nome/alias, reconhecimento do evento observado, ambiguidade e ausência de dado; sem alucinar vínculos ou rotas.
- Entregar commit, branch, teste executado, saída e evidência visual. "Não executado" não equivale a PASS.

## 7. Atualização do mapa e dos contratos
Um escritor por recurso. Atualizar o mapa com evidência de fonte, data, ID estável e estado (observado, confirmado por commit, pendente, pretendido, não verificado). Alterações de nome preservam ID e histórico; ausência de informação é null/pendente, não inferência. O contrato do serviço continua no seu repositório dono. Não reescrever história nem editar a fila de outro agente. Se houver catálogo operacional existente, apontar para ele e ler sua revisão atual; não criar uma cópia divergente. Registrar mudanças via commit e coordenação.

## 8. Teste de ativação
Em cada agente autorizado, realizar teste somente leitura: localizar um sistema por nome, abrir o mapa, recuperar a revisão do front-end e o catálogo de contratos do motor, identificar evento concreto ou reportar ausência, e mostrar evidência. A sincronização de skills vale apenas após leitura e verificação nessa ferramenta. Não confundir acesso GitHub com conexão automática, nem igualdade de commit com sync bidirecional.
