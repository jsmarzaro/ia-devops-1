{
  "severidade": "alto",
  "decisao": "pedir mudanças",
  "categorias_impactadas": ["custo", "segurança", "compliance", "boas práticas"],
  "estimativa": "A alteração aumenta drasticamente a classe da instância e o armazenamento de forma permanente, gerando impacto significativo e contínuo de custo. Não há mecanismos de controle ou reversão pós-evento, nem uso de escalabilidade adequada para picos temporários. Além disso, o recurso carece de configurações essenciais para produção, como criptografia em repouso, backups, retenção, Multi-AZ e limites de autoscaling de storage, o que afeta segurança, resiliência e requisitos de compliance.",
  "acoes_sugeridas": [
    "Avaliar estratégia de escalabilidade temporária ou automatizada para picos de carga em vez de upscale permanente",
    "Definir max_allocated_storage para evitar crescimento ilimitado e custos inesperados",
    "Habilitar criptografia em repouso, backups automáticos e retenção adequada",
    "Configurar Multi-AZ e parametrizar tamanho/classe por ambiente para melhor governança"
  ]
}
