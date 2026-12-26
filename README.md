# Mega Brain, da Casa do Claude

Três skills em português para o Claude. **Skill** é um arquivo de texto com instruções. O Claude lê esse arquivo quando o assunto combina com ele.

| Skill | O que ela faz |
| :- | :- |
| `fala-facil` | Explica com palavras simples e frases curtas. |
| `pergunta-antes` | Vê se falta informação e faz até três perguntas. Se não falta, faz direto. |
| `arruma-ditado` | Transforma o que você falou no microfone num pedido claro, mostra o pedido e segue com ele. |

As três vêm juntas, num pacote chamado `mega-brain`.

## Instalar pelo site do Claude

O que você instala pelo site fica na sua conta. Vale também no celular e no Claude Code em que você entrou com a mesma conta.

1. Abra [claude.ai/customize/plugins](https://claude.ai/customize/plugins).
2. Clique em **Adicionar** e depois em **Adicionar marketplace**. Marketplace é uma lista de pacotes.
3. Cole `Casa-do-Claude/skills-da-casa`.
4. Abra o pacote **Mega Brain** e clique em **Adicionar**.
5. No marketplace que você adicionou, ligue **Sync automatically** (sincronizar automaticamente), se a opção aparecer.

## Instalar pelo Claude Code

No terminal:

```bash
claude plugin marketplace add Casa-do-Claude/skills-da-casa
claude plugin install mega-brain@casa-do-claude
```

A atualização automática vem desligada. Para ligar, digite `/plugin` dentro do Claude Code, abra a aba **Marketplaces**, escolha `casa-do-claude` e ligue o auto-update.

Para atualizar na hora:

```bash
claude plugin marketplace update casa-do-claude
claude plugin update mega-brain@casa-do-claude
```

## Usar

Converse normalmente. O Claude escolhe a skill sozinho. Se ele não usar, digite `/` e escolha a skill na lista.

## O que tem aqui dentro

Só texto. Nenhum programa, nenhum gancho e nenhuma conexão com outro serviço. Você pode ler tudo em [`plugins/mega-brain/skills`](plugins/mega-brain/skills).

## Remover

No site, abra o pacote, abra o menu dele e escolha remover. No terminal: `claude plugin uninstall mega-brain@casa-do-claude`.

---

Feito pela Casa do Claude (@casadoclaude.ia). Projeto independente, sem ligação com a Anthropic. Licença MIT.
