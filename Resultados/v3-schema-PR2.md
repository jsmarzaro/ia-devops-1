{
  "severidade": "crítico",
  "decisao": "rejeitar",
  "categorias_impactadas": ["segurança", "compliance", "boas práticas"],
  "estimativa": "A regra permite acesso SSH (porta 22) a partir de 0.0.0.0/0 em ambiente de produção, expondo diretamente a superfície de ataque da infraestrutura. Isso cria um vetor crítico para força bruta, exploração de credenciais e comprometimento total de instâncias. A ausência de controles compensatórios (restrição de origem, autenticação forte, auditoria) viola princípios básicos de segurança e requisitos comuns de compliance para ambientes produtivos.",
  "acoes_sugeridas": [
    "Remover o acesso SSH público irrestrito e restringir CIDRs a endereços corporativos específicos e temporários",
    "Substituir SSH direto por acesso via AWS SSM Session Manager ou bastion host com controles adequados",
    "Implementar regras temporárias com expiração automática para cenários excepcionais de debugging",
    "Adicionar monitoramento, alertas e registro de acessos administrativos"
  ]
}
