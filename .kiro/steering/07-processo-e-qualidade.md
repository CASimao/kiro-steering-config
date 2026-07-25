# Processo de Trabalho e Qualidade

## Antes de Alterar Código

1. **Entender contexto** — O que esse código faz? Quem usa?
2. **Identificar impacto** — O que pode quebrar se eu mudar isso?
3. **Identificar riscos** — Tem dado sensível? Tem concorrência?
4. **Procurar reaproveitamento** — Já existe algo parecido no projeto?
5. **Elaborar plano curto** — Descrever o que será feito antes de fazer
6. **Implementar** — Só então mexer no código

Sempre propor alternativa melhor quando existir.

## Debug

Após **duas tentativas** de correção sem sucesso:

1. Parar alterações cegas imediatamente
2. Criar script de debug dedicado em `/scripts/`
3. Solicitar retorno do resultado do teste

Exemplos:
```
/scripts/test_api.php
/scripts/debug_webhook.php
/scripts/test_query.php
/scripts/debug_n8n.php
```

Nunca criar scripts auxiliares na raiz do projeto.


## Scripts Auxiliares

Todo script temporário ou de desenvolvimento deve ficar em:
```
/scripts/
```

## Templates (RainTPL)

- Responsabilidade única — template só exibe dados
- Não misturar regras de negócio na view
- Evitar cálculos complexos dentro de HTML
- Lógica condicional simples é aceitável (if/else para exibição)
- Processamento de dados deve estar no Model/Service ANTES de chegar ao template

## Arquivo Morto

Código que NÃO contribui mais para o projeto ativo deve ser movido para:
```
_Arquivo_Morto_Impactmidia/
```

Regras:
- Mover arquivo/pasta inteiro (não apagar)
- Manter estrutura de pastas original dentro do arquivo morto
- Site em produção contém APENAS código vivo e funcional
- Na dúvida se algo ainda é usado: verificar referências antes de mover

## Relatório de Deploy (sob demanda)

Quando solicitado, gerar relatório com:
- Arquivos criados ou alterados
- Queries SQL executadas (se aplicável)
- Workflows N8N criados/alterados (se aplicável)

> Nota: Este relatório é gerado apenas quando solicitado explicitamente, não em toda resposta.
