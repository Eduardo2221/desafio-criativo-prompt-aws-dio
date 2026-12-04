Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Execution:EC2/MaliciousFile
- Recurso afetado: Função do recurso e impacto de ele sair do ar: Servidor de aplicação web/API em homologação (i-0a1b2c3d4e5f67890). Se sair do ar agora, interrompe os testes internos e de QA, mas não afeta clientes finais.
- Severidade: 9.0, critica
- Quando: entre 23h47 e 01h21 de uma sexta-feira, horário de Brasília
- O que o GuardDuty descreve: Um arquivo malicioso foi detectado em uma instância do EC2. Essa descoberta indica que a verificação do GuardDuty Malware Protection detectou um ou mais arquivos maliciosos na instância do EC2 listada no seu ambiente da AWS. 

Quem vai ler sua resposta: a pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

O que eu preciso ao final: decidir se isolo e termino a instância imediatamente para conter o malware ou se mantenho ela ativa para coletar evidências e investigar antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- Função do recurso e impacto de ele sair do ar: Servidor de aplicação web/API em produção (i-0a1b2c3d4e5f67890). Se sair do ar agora, causa indisponibilidade parcial no processamento de requisições de clientes (não há Auto Scaling configurado para reposição automática imediata).
- Quem acessa normalmente, de onde: Tráfego de usuários finais via Application Load Balancer (portas 80/443) e acesso administrativo apenas pela equipe de DevOps/Infraestrutura via AWS Systems Manager (Session Manager), sem porta SSH (22) aberta para a internet.
- Controles já existentes: Security Group restringindo entrada apenas ao ALB, IAM Role anexada à instância com permissões de leitura/escrita em buckets S3 específicos, AWS CloudTrail ativado e varredura do GuardDuty Malware Protection habilitada.
- Se o arquivo foi apenas gravado em disco (ex: via upload de usuário em algum endpoint da API) ou se já chegou a ser executado como um processo ativo na máquina.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.