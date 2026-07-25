# APIs e Integrações

## Princípios para Toda Chamada Externa

1. **Timeout definido** — Máximo 10 segundos para APIs externas
2. **Retry com backoff** — 3 tentativas, intervalo crescente (1s, 2s, 4s)
3. **Tratamento de erro** — Nunca deixar exceção de API estourar para o usuário
4. **Logs** — Registrar request/response em caso de falha
5. **Idempotência** — Operações que podem ser repetidas sem efeito colateral

## Padrão de Chamada HTTP (cURL)

```php
class ApiService
{
    public static function post(string $url, array $data, array $headers = []): array
    {
        $ch = curl_init();
        curl_setopt_array($ch, [
            CURLOPT_URL => $url,
            CURLOPT_POST => true,
            CURLOPT_POSTFIELDS => json_encode($data),
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => 10,
            CURLOPT_CONNECTTIMEOUT => 5,
            CURLOPT_HTTPHEADER => array_merge([
                'Content-Type: application/json',
            ], $headers),
        ]);

        $response = curl_exec($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        $error = curl_error($ch);
        curl_close($ch);

        if ($error) {
            error_log("[API ERROR] $url - $error");
            throw new \Exception("Falha na comunicação: $error");
        }

        return [
            'status' => $httpCode,
            'body' => json_decode($response, true),
        ];
    }
}
```

## Integrações Ativas

### Asaas (Gateway de Pagamento)

- **Auth:** API Key via header `access_token`
- **Base URL:** `https://api.asaas.com/v3` (produção) / `https://sandbox.asaas.com/api/v3` (sandbox)
- **Credencial:** `getenv('ASAAS_API_KEY')`
- **Docs:** https://docs.asaas.com/reference

```php
$headers = ['access_token: ' . getenv('ASAAS_API_KEY')];
```

### Supabase

- **Auth:** API Key + JWT
- **Base URL:** `getenv('SUPABASE_URL')`
- **Credencial:** `getenv('SUPABASE_KEY')` (anon) / `getenv('SUPABASE_SERVICE_KEY')` (admin)
- **Uso:** Auth, Storage, Database, PgVector (embeddings)

```php
$headers = [
    'apikey: ' . getenv('SUPABASE_KEY'),
    'Authorization: Bearer ' . getenv('SUPABASE_KEY'),
];
```

### Uazapi (WhatsApp)

- **Auth:** Token via header
- **Credencial:** `getenv('UAZAPI_TOKEN')`
- **Uso:** Envio de mensagens, notificações, automações WhatsApp

### OpenAI / Gemini / Claude

- **Auth:** Bearer token
- **Credenciais:** `getenv('OPENAI_API_KEY')`, `getenv('GEMINI_API_KEY')`, `getenv('CLAUDE_API_KEY')`
- **Uso:** Geração de texto, embeddings, análise de imagens

```php
$headers = ['Authorization: Bearer ' . getenv('OPENAI_API_KEY')];
```

### NanoBanana

- **Auth:** API Key
- **Credencial:** `getenv('NANOBANANA_API_KEY')`
- **Uso:** Processamento de imagens AI

## Padrão RESTful para APIs Próprias

Ao criar endpoints para consumo externo:

| Método | Uso | Exemplo |
|---|---|---|
| GET | Leitura | `GET /api/v1/products` |
| POST | Criação | `POST /api/v1/products` |
| PUT | Atualização completa | `PUT /api/v1/products/123` |
| PATCH | Atualização parcial | `PATCH /api/v1/products/123` |
| DELETE | Exclusão | `DELETE /api/v1/products/123` |

### Resposta Padrão

```php
// Sucesso
return json_encode([
    'success' => true,
    'data' => $result,
]);

// Erro
return json_encode([
    'success' => false,
    'error' => 'Descrição do erro',
    'code' => 'VALIDATION_ERROR',
]);
```

### Versionamento

- Sempre versionar APIs públicas: `/api/v1/`, `/api/v2/`
- Manter versão anterior ativa por no mínimo 30 dias após nova versão

## Webhooks Recebidos

Ao receber webhooks de serviços externos (N8N, Asaas, etc.):

```php
// 1. Validar origem (HMAC ou IP whitelist)
$signature = $request->getHeader('X-Webhook-Signature');
$payload = $request->getBody();
$expected = hash_hmac('sha256', $payload, getenv('WEBHOOK_SECRET'));

if (!hash_equals($expected, $signature)) {
    return $response->withStatus(401);
}

// 2. Responder 200 IMEDIATAMENTE (processar depois)
// 3. Ser idempotente (mesmo webhook pode chegar 2x)
// 4. Logar payload para debug
```

## OAuth2

Fluxo para integrações que usam OAuth2:

1. Redirecionar para tela de autorização
2. Receber callback com `code`
3. Trocar `code` por `access_token` + `refresh_token`
4. Armazenar tokens de forma segura (banco, criptografado)
5. Renovar `access_token` usando `refresh_token` antes de expirar
