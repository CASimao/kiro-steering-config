# Git - Guia de Referência Rápida

> Documento para consulta no dia a dia. Mantenha por perto até virar hábito.

---

## Conceito em 1 Frase

Git salva "fotos" (commits) do seu código. Você pode voltar para qualquer foto a qualquer momento.

---

## Comandos do Dia a Dia (só esses!)

### Antes de pedir algo ao Kiro:

```bash
git add .
git commit -m "Antes de: [descreva o que vai pedir]"
```

**Exemplo real:**
```bash
git add .
git commit -m "Antes de: refatorar upload de imagens"
```

---

### Depois que o Kiro fez a alteração:

**Funcionou? Salve:**
```bash
git add .
git commit -m "Feito: [descreva o que foi feito]"
```

**Quebrou? Volte atrás:**
```bash
git checkout .
```

> Isso desfaz TODAS as alterações desde o último commit.

---

### Quer desfazer apenas UM arquivo específico?

```bash
git checkout -- app/Models/Admin.php
```

(Substitua pelo caminho do arquivo que quer restaurar)

---

### Quer ver o que mudou antes de decidir?

```bash
git diff
```

Mostra linha por linha o que foi alterado. Aperte `q` para sair da visualização.

---

### Quer ver o histórico de commits?

```bash
git log --oneline
```

Resultado:
```
a3f2b1c Feito: novo sistema de thumbnails
8d4e2a1 Antes de: refatorar upload de imagens
1c9f3b2 Estado atual - primeira versao
```

---

### Quer voltar para um commit específico do passado?

```bash
git log --oneline
```

Anote o código (ex: `8d4e2a1`), depois:

```bash
git checkout 8d4e2a1 -- .
```

> Isso traz TODOS os arquivos de volta para aquele momento.

Se quiser voltar só um arquivo:
```bash
git checkout 8d4e2a1 -- app/Models/ImageProcessor.php
```

---

## Fluxo Visual

```
┌─────────────────────────────────────────────────┐
│                 SEU DIA A DIA                     │
├─────────────────────────────────────────────────┤
│                                                   │
│  1. git add . && git commit -m "Antes de: ..."   │
│           ↓                                       │
│  2. Pede alteração ao Kiro                       │
│           ↓                                       │
│  3. Testa no navegador                           │
│           ↓                                       │
│     ┌─────┴─────┐                                │
│     │           │                                │
│  FUNCIONOU    QUEBROU                            │
│     │           │                                │
│  git add .    git checkout .                     │
│  git commit   (volta tudo!)                      │
│  -m "Feito"                                      │
│                                                   │
└─────────────────────────────────────────────────┘
```

---

## Situações Comuns

### "O Kiro alterou 5 arquivos, mas só 1 ficou ruim"

```bash
git checkout -- caminho/do/arquivo-ruim.php
```

Os outros 4 continuam com as alterações do Kiro.

---

### "Quero ver como um arquivo era antes"

```bash
git log --oneline -- app/Models/Admin.php
```

Mostra só os commits que tocaram nesse arquivo. Depois:

```bash
git show a3f2b1c:app/Models/Admin.php
```

Mostra o conteúdo do arquivo naquele commit (sem alterar nada).

---

### "Fiz commit mas era melhor não ter feito"

```bash
git reset --soft HEAD~1
```

Desfaz o último commit, mas mantém os arquivos como estão. Você pode refazer ou descartar.

---

### "Quero testar algo arriscado sem medo"

Crie uma branch (cópia paralela):

```bash
git checkout -b teste-nova-funcionalidade
```

Trabalhe à vontade. Se der errado:

```bash
git checkout main
git branch -D teste-nova-funcionalidade
```

Voltou ao estado seguro. Se deu certo:

```bash
git checkout main
git merge teste-nova-funcionalidade
```

---

## Mensagens de Commit - Padrão Simples

Use prefixos para organizar:

| Prefixo | Quando usar | Exemplo |
|---|---|---|
| `Antes de:` | Salvando estado antes de mudança | `Antes de: mexer no checkout` |
| `Feito:` | Alteração funcionou | `Feito: novo filtro de imagens` |
| `Fix:` | Corrigiu um bug | `Fix: upload quebrando em PNG` |
| `Add:` | Adicionou algo novo | `Add: integração Asaas` |
| `Remove:` | Removeu código/feature | `Remove: workflow antigo N8N` |

---

## Dicas Importantes

1. **Commit cedo, commit sempre** — É melhor ter commits demais do que de menos
2. **Nunca mexa na pasta `.git/`** — Ela é do Git, não sua
3. **Se o terminal ficou estranho** — Aperte `q` (pode ser que abriu um visualizador)
4. **Se aparecer vim/editor de texto no terminal** — Digite `:q!` e aperte Enter para sair
5. **Commit ANTES de pedir ao Kiro** — Sempre. Sem exceção. É seu seguro.

---

## Referência de Emergência

| Problema | Solução |
|---|---|
| Kiro quebrou tudo | `git checkout .` |
| Kiro quebrou 1 arquivo | `git checkout -- arquivo.php` |
| Fiz commit errado | `git reset --soft HEAD~1` |
| Quero ver o que mudou | `git diff` |
| Quero ver o histórico | `git log --oneline` |
| Terminal travou | Aperte `q` |

---

## Próximo Nível: GitHub

Quando estiver confortável com o básico, subir para o GitHub adiciona:
- Backup na nuvem (se PC morrer, código está salvo)
- Acesso pelo Kiro Web
- Colaboração com outros devs

Comando para subir (depois de criar repo no GitHub):
```bash
git remote add origin https://github.com/seu-usuario/seu-repo.git
git push -u origin main
```
