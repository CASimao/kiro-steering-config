# Stack e Convenções Gerais

## Stack Principal

- **Backend:** PHP 8+ com Slim Framework
- **Templates:** RainTPL
- **Frontend:** JavaScript, jQuery, Bootstrap
- **Bancos:** MySQL, PostgreSQL, Supabase (com PgVector)
- **Automações:** N8N
- **Imagens:** Imagick + Rembg (remoção de fundo)
- **Python:** Scripts auxiliares e integrações AI

## Prioridades (nesta ordem)

1. Segurança
2. Escalabilidade
3. Performance
4. Manutenção
5. Simplicidade

## Princípios Obrigatórios

- DRY — Não repetir lógica. Antes de criar função, procurar se já existe similar.
- KISS — Solução mais simples que resolve o problema.
- Clean Code — Nomes descritivos, funções curtas, responsabilidade única.
- PSR-12 — Estilo de código PHP.
- PEP8 — Estilo de código Python.

## Proibido

- Hardcode de valores (usar .env ou config)
- Duplicação de lógica
- Código morto (mover para arquivo morto)
- Acoplamento excessivo entre módulos
- Secrets/credenciais no código

## Padrão de Classes

Usamos classes com métodos estáticos (Active Record simplificado):

```php
Admin::getProducts();
Store::getOrders();
Simulafacil::getSimulacoes();
AIStudio::processImage();
```

Cada domínio tem sua classe. Funções genéricas reutilizáveis ficam em `functions.php`.

## Padrão de Variáveis em Rotas

Usar sempre array `$data` para passar dados ao template:

```php
$data = [];
$data['products'] = Admin::getProducts();
$data['youis'] = Admin::youisDefine([...]);
$tpl->draw('template_name', $data);
```

Evitar montagem manual de múltiplas sub-variáveis soltas.
