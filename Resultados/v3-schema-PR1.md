{
  "severidade": "alto",
  "decisao": "pedir mudanças",
  "categorias_impactadas": ["segurança", "compliance", "boas práticas", "custo"],
  "estimativa": "O bucket S3 é criado sem controles essenciais de segurança e governança. Não há criptografia em repouso, bloqueio explícito de acesso público, políticas de acesso restritivas, versionamento ou lifecycle management. Para logs de aplicação em ambiente de produção, isso implica risco elevado de exposição de dados sensíveis, não conformidade com requisitos de auditoria/compliance e potencial crescimento ilimitado de armazenamento, gerando custos inesperados. A ausência de parametrização e de práticas padrão de observabilidade e retenção reduz a maturidade do IaC.",
  "acoes_sugeridas": [
    "Habilitar criptografia em repouso (SSE-S3 ou SSE-KMS) e definir a chave de forma explícita",
    "Configurar bloqueio de acesso público (aws_s3_bucket_public_access_block) e política de bucket com princípio do menor privilégio",
    "Ativar versionamento e definir regras de lifecycle para retenção e expiração de logs",
    "Parametrizar nome do bucket e ambiente, e adicionar tags obrigatórias de governança/custo"
  ]
}
