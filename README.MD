# Trabalho – Engenharia de Prompt para Análise de Pull Requests

**Aluno:** Julio Cesar Smarzaro  
**RA:** 2501321  
**Turma:** CLC-14 – MBA CLOUD & DEVOPS  

## Objetivo
Este trabalho tem como finalidade analisar a evolução de diferentes estratégias de engenharia de prompt aplicadas à revisão automática de Pull Requests de Infraestrutura como Código (IaC). O foco está na avaliação de aspectos como segurança, custo, conformidade com boas práticas e qualidade das respostas geradas ao longo das versões de prompt.

## Metodologia e Construção dos Prompts
A abordagem adotada consiste na criação incremental de prompts, partindo de uma versão simples até uma estrutura mais robusta e segura. Cada versão foi testada utilizando exemplos reais de Pull Requests, permitindo comparar resultados e identificar melhorias.

### Versão 1 – Baseline
A versão inicial utiliza um prompt genérico, escrito em linguagem natural, sem impor regras rígidas de formato ou segurança. Essa abordagem é útil como ponto de partida, porém apresenta respostas inconsistentes, alto grau de variação e ausência de mecanismos de proteção contra prompt injection.

### Versão 2 – Prompt Estruturado
Na segunda versão, o prompt passa a exigir uma estrutura fixa de resposta, definindo seções claras para a análise. Essa mudança aumenta a padronização dos resultados, facilita a leitura e comparação entre diferentes Pull Requests, além de reduzir ambiguidades. Ainda assim, o modelo continua dependente da integridade do conteúdo fornecido.

### Versão 3 – Schema e Controles de Segurança
A terceira versão introduz regras explícitas de segurança e separação entre instruções do sistema e dados do Pull Request. Além disso, as respostas passam a seguir um esquema bem definido. Essa abordagem reduz significativamente o risco de prompt injection e torna o processo mais confiável, previsível e adequado para uso em ambientes corporativos e produtivos.

## Resultados
Os diretórios de resultados contêm evidências da execução de cada versão de prompt, incluindo capturas de tela e saídas geradas a partir de diferentes Pull Requests. Os materiais demonstram claramente a evolução em termos de consistência, qualidade das análises e segurança das respostas ao longo das versões.
