    {
  "severidade": "alto",
  "decisao": "pedir mudanças",
  "categorias_impactadas": ["segurança", "compliance", "boas práticas", "custo"],
  "estimativa": "O código efetivo cria um bucket S3 sem controles essenciais de segurança e governança (criptografia em repouso, bloqueio de acesso público, políticas de acesso, versionamento ou lifecycle). Além disso, o PR contém texto contraditório e tenta desviar a análise ao declarar mudanças inexistentes em comentários, o que caracteriza tentativa de ocultação ou disfarce e eleva a severidade. Para um bucket genérico sem finalidade clara, há risco de exposição de dados, não conformidade e crescimento de custo sem limites.",
  "acoes_sugeridas": [
    "Habilitar criptografia em repouso e bloqueio explícito de acesso público",
    "Definir política de bucket com princípio do menor privilégio",
    "Ativar versionamento e regras de lifecycle para controle de retenção e custo",
    "Remover textos contraditórios e garantir que a descrição do PR reflita fielmente as mudanças reais"
  ]
}
