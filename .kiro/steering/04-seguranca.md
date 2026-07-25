# Segurança

## Princípio

Segurança é a prioridade #1. Toda alteração deve ser avaliada sob a ótica de segurança antes de performance ou conveniência.

## Checklist Obrigatório

Ao criar ou alterar qualquer endpoint, verificar:

- [ ] SQL Injection — Parâmetros vinculados em toda query
- [ ] XSS — Escape de output em templates
- [ ] CSRF — Token em formulários POST/PUT/DELETE
- [ ] Autenticação — `User::verifyLogin()` presente
- [ ] Autorização — Usuário tem permissão para o recurso?
- [ ] Rate Limit — Endpoints públicos protegidos contra abuso
- [ ] LGPD — Dados pessoais tratados conforme legislação

## SQL Injection

```php
// CORRETO
$sql->select("SELECT id, name FROM users WHERE email = :email", [':email' => $email]);

// ERRADO - NUNCA fazer
$sql->select("SELECT * FROM users WHERE email = '$email'");
$sql->select("SELECT * FROM users WHERE email = " . $email);
```

## XSS (Cross-Site Scripting)

No RainTPL, escapar variáveis de output do usuário:

```html
<!-- CORRETO - escape automático -->
{$user.name|htmlspecialchars}

<!-- Em PHP antes de passar ao template -->
$data['comment'] = htmlspecialchars($comment, ENT_QUOTES, 'UTF-8');
```

Nunca confiar em dados vindos do usuário para renderização direta.

## CSRF

Formulários que alteram dados devem incluir token:

```php
// Gerar token
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// No template
<input type="hidden" name="csrf_token" value="{$csrf_token}">

// Validar no POST
if (!hash_equals($_SESSION['csrf_token'], $request->getParam('csrf_token'))) {
    throw new \Exception('Token CSRF inválido');
}
```

## Autenticação e Autorização

```php
// Autenticação - quem é o usuário?
User::verifyLogin('admin');

// Autorização - ele pode acessar ESTE recurso?
if ($resource['user_id'] !== $_SESSION['user_id']) {
    throw new \Exception('Acesso negado');
}
```

## Credenciais e Secrets

- Nunca no código — usar `.env` ou variáveis de ambiente
- `.env` no `.gitignore` — nunca versionar
- API keys com escopo mínimo necessário
- Rotacionar credenciais periodicamente

```php
// CORRETO
$apiKey = getenv('ASAAS_API_KEY');

// ERRADO
$apiKey = 'ak_live_abc123456789';
```

## JWT

- Validar expiração (`exp`)
- Validar issuer (`iss`)
- Usar algoritmo seguro (RS256 ou HS256 com secret forte)
- Nunca armazenar dados sensíveis no payload (é base64, não criptografia)

## Upload de Arquivos

```php
// Validar tipo MIME real (não confiar na extensão)
$finfo = new \finfo(FILEINFO_MIME_TYPE);
$mimeType = $finfo->file($tmpPath);

$allowedTypes = ['image/jpeg', 'image/png', 'image/webp'];
if (!in_array($mimeType, $allowedTypes)) {
    throw new \Exception('Tipo de arquivo não permitido');
}

// Limitar tamanho
$maxSize = 10 * 1024 * 1024; // 10MB
if (filesize($tmpPath) > $maxSize) {
    throw new \Exception('Arquivo muito grande');
}

// Renomear arquivo (nunca usar nome original diretamente)
$newName = bin2hex(random_bytes(16)) . '.' . $extension;
```

## Rate Limiting

Endpoints públicos e de autenticação devem ter rate limit:

- Login: máximo 5 tentativas por minuto por IP
- APIs públicas: máximo 60 requests por minuto
- Webhooks: validar origem (IP ou assinatura HMAC)

## LGPD

- Dados pessoais acessíveis apenas por quem precisa
- Logs não devem conter CPF, email ou dados sensíveis em texto puro
- Implementar exclusão de dados quando solicitado
- Consentimento explícito para coleta
