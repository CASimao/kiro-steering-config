# N8N - Automações

## Arquitetura de Integração

```
[PHP App] → webhook POST → [N8N] → processamento → webhook callback → [PHP App]
```

O PHP nunca espera resposta síncrona do N8N. A comunicação é sempre:
1. PHP dispara webhook para N8N
2. N8N processa (pode demorar)
3. N8N chama webhook de callback no PHP com o resultado

## Disparando Workflow do PHP

```php
class N8NService
{
    public static function trigger(string $webhookUrl, array $payload, ?string $callbackRoute = null): array
    {
        $data = [
            'event' => $payload['event'] ?? 'generic',
            'data' => $payload,
            'timestamp' => date('c'),
        ];

        if ($callbackRoute) {
            $data['callback_url'] = getenv('APP_URL') . $callbackRoute;
        }

        return ApiService::post($webhookUrl, $data, [
            'Authorization: Bearer ' . getenv('N8N_WEBHOOK_TOKEN'),
        ]);
    }
}
```

## Recebendo Callback do N8N

```php
$app->post('/webhook/n8n/callback', function($request, $response) {
    // 1. Validar origem
    $token = $request->getHeader('Authorization');
    if ($token !== 'Bearer ' . getenv('N8N_WEBHOOK_TOKEN')) {
        return $response->withStatus(401);
    }

    // 2. Responder 200 imediatamente
    $body = json_decode($request->getBody(), true);

    // 3. Processar (idealmente via fila/cron, não inline)
    N8NService::processCallback($body);

    return $response->withStatus(200);
});
```


## Documentação de Workflows

Ao criar ou alterar automação N8N, documentar:

| Campo | Descrição |
|---|---|
| **Nome** | Nome descritivo do workflow |
| **Trigger** | O que dispara (webhook, cron, evento) |
| **Fluxo** | Sequência de nós principais |
| **Nós utilizados** | Lista de nós N8N usados |
| **Tratamento de erro** | O que acontece se falhar |
| **Retry** | Quantas tentativas, intervalo |
| **Output** | O que retorna/onde grava resultado |
| **Custo estimado** | Tokens AI, chamadas API, etc. |

## Princípios de Design N8N

1. **Menor custo operacional** — Avaliar se o workflow pode ser simplificado
2. **Idempotência** — Workflow pode rodar 2x sem efeito colateral
3. **Erro explícito** — Nunca engolir erro silenciosamente; notificar sempre
4. **Logs** — Gravar entrada/saída de cada execução crítica
5. **Modularidade** — Workflows pequenos e focados; usar sub-workflows para complexidade

## Tratamento de Erros em N8N

Todo workflow DEVE ter:

- **Error Trigger** ou **Try/Catch** em nós críticos
- **Notificação** ao time (WhatsApp, email, ou log em banco)
- **Dados de contexto** no erro (qual registro falhou, input recebido)

```
Erro detectado → Gravar log → Notificar → Retry (se aplicável) → Encerrar
```

## Segurança em Webhooks N8N

- Toda comunicação PHP ↔ N8N deve usar token de autenticação
- Nunca expor webhook N8N sem autenticação
- Payloads devem conter apenas IDs e dados mínimos (N8N busca detalhes se precisar)
- Validar assinatura HMAC quando disponível
