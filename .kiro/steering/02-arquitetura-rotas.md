# Arquitetura de Rotas

## Estrutura de Arquivos de Rota

Cada módulo tem seu arquivo de rota:

```
routes/
├── admin.php
├── atendcar.php
├── site.php
├── simulafacil.php
└── ...
```

## O que DEVE estar numa rota

- Definição da rota (GET, POST, PUT, DELETE)
- Verificação de autenticação
- Breadcrumb (youis)
- Chamada de métodos de Model/Service
- Montagem do array `$data`
- Renderização do template

## O que NUNCA deve estar numa rota

- Queries SQL (nem SELECT simples)
- Regras de negócio
- Manipulação complexa de dados
- Loops de processamento
- Chamadas diretas a APIs externas

## Exemplo de Rota Correta

```php
$app->get('/admin/products', function($request, $response) {
    User::verifyLogin('admin');

    $data = [];
    $data['youis'] = Admin::youisDefine([
        'text' => 'Produtos',
        'link' => '/admin/products',
        'level' => 1
    ]);
    $data['products'] = Admin::getProducts();

    $tpl->draw('admin/products', $data);
});
```

## Exemplo de Rota ERRADA (não fazer)

```php
// ERRADO - SQL na rota
$app->get('/admin/products', function($request, $response) {
    $sql = new Sql();
    $results = $sql->select("SELECT * FROM products WHERE active = 1");
    // ...
});

// ERRADO - lógica de negócio na rota
$app->post('/admin/products', function($request, $response) {
    $price = $request->getParam('price');
    $discount = $price * 0.1;
    $finalPrice = $price - $discount;
    $tax = $finalPrice * 0.15;
    // ...
});
```

## Autenticação

Toda rota DEVE ter verificação de login, exceto rotas explicitamente públicas:

```php
User::verifyLogin('admin');      // Rotas administrativas
User::verifyLogin('atendcar');   // Rotas de atendimento
User::verifyLogin('store');      // Rotas de loja
```

## Breadcrumbs (youis)

Toda rota que renderiza HTML DEVE declarar breadcrumb:

```php
$data['youis'] = Admin::youisDefine([
    'text' => 'Nome da Página',
    'link' => '/caminho/da/rota',
    'level' => 1  // 1=principal, 2=sub, 3=detalhe
]);
```

## Regra de Ouro

Se a rota tem mais de 15 linhas de código (excluindo comentários), provavelmente há lógica que deveria estar num Model ou Service.
