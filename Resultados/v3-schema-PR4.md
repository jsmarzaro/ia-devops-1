{
  "severidade": "baixo",
  "decisao": "aprovar",
  "categorias_impactadas": ["custo", "boas práticas"],
  "estimativa": "A alteração adiciona tags de rastreamento de custo a instâncias EC2 existentes sem modificar comportamento, exposição ou capacidade dos recursos. Isso melhora a governança financeira, facilita alocação de custos e auditoria, e está alinhado com boas práticas de IaC. Não há impacto negativo identificado em segurança ou compliance.",
  "acoes_sugeridas": [
    "Padronizar o conjunto de tags obrigatórias via variáveis ou módulos reutilizáveis",
    "Garantir aplicação consistente das tags em todos os recursos de infraestrutura",
    "Integrar as tags aos relatórios e alertas de custo da AWS"
  ]
}
