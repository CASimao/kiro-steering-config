# Banco de Dados

## Regra Principal

Nenhum acesso ao banco pode existir em arquivos de rota. Toda query DEVE estar encapsulada em Models.

## Instanciação

Sempre usar:

```php
$sql = new Sql();
```

Nunca usar namespace completo quando a classe já está importada:

```php
// ERRADO
$sql = new \App\DB\Sql();
```

## Padrão de Query nos Models

```php
class Admin {
    public static function getProducts(): array
    {
        $sql = new Sql();
        return $sql->select(
            "SELECT id, name, price, status
             FROM products
             WHERE active = :active
             ORDER BY name ASC",
            [':active' => 1]
        );
    }

    public static function getProductById(int $id): array
    {
        $sql = new Sql();
        $results = $sql->select(
            "SELECT id, name, price, description, status
             FROM products
             WHERE id = :id",
            [':id' => $id]
        );
        return $results[0] ?? [];
    }
}
```

## Regras de Performance

- **Nunca usar SELECT *** — Listar apenas colunas necessárias
- **Usar índices** em colunas de WHERE, JOIN e ORDER BY
- **Avaliar impacto** antes de criar queries em tabelas grandes
- **Usar LIMIT** em listagens paginadas
- **Avaliar concorrência** em queries de UPDATE/INSERT em tabelas de alto tráfego

## Parâmetros Sempre Vinculados

Nunca concatenar valores diretamente na query:

```php
// ERRADO - vulnerável a SQL Injection
$sql->select("SELECT * FROM users WHERE id = " . $id);

// CORRETO - parâmetro vinculado
$sql->select("SELECT id, name FROM users WHERE id = :id", [':id' => $id]);
```

## Convenções de Nomenclatura

- Tabelas: snake_case, plural (`products`, `order_items`)
- Colunas: snake_case (`created_at`, `user_id`)
- Foreign keys: `tabela_singular_id` (`product_id`, `user_id`)
- Índices: `idx_tabela_coluna` (`idx_products_status`)

## Transações

Para operações que envolvem múltiplas tabelas:

```php
public static function createOrderWithItems(array $order, array $items): int
{
    $sql = new Sql();
    try {
        $sql->beginTransaction();

        $orderId = $sql->insert("INSERT INTO orders ...", [...]);

        foreach ($items as $item) {
            $sql->insert("INSERT INTO order_items ...", [...]);
        }

        $sql->commit();
        return $orderId;
    } catch (\Exception $e) {
        $sql->rollback();
        throw $e;
    }
}
```

## Bancos Utilizados

| Banco | Uso |
|---|---|
| MySQL | Aplicações principais, sites |
| PostgreSQL | Projetos com PgVector, Supabase |
| Supabase | Auth, Storage, Realtime, PgVector para embeddings |

## Migrations e Alterações Estruturais

Ao criar ou alterar estrutura do banco:
- Documentar a query DDL executada
- Informar índices criados
- Informar campos adicionados/removidos
- Avaliar impacto em queries existentes
