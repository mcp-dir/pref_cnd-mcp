# Prefeituras: CND Municipal Unificada

### Prefeituras: CND Municipal Unificada para Claude, ChatGPT e agentes de IA

Emite a certidão negativa de débitos municipais da prefeitura informada (UF e município), com CPF, CNPJ ou inscrição municipal, numa consulta só para todos os municípios atendidos. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

- 📊 **1 ferramenta**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Prefeituras: CND Municipal Unificada` e **URL** `https://api.mcp.ai/p_pref_cnd`.

### Cursor

[➕ Instalar Prefeituras: CND Municipal Unificada no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=pref_cnd&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9wcmVmX2NuZCJ9)

### VS Code (Copilot Chat)

[➕ Instalar Prefeituras: CND Municipal Unificada no VS Code](vscode:mcp/install?name=pref_cnd&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_pref_cnd%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_pref_cnd
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Emitir a CND municipal do CNPJ 00.000.000/0001-00 em Santos, SP
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `pref_cnd_consultar` | Emite a certidão negativa de débitos municipais da prefeitura informada (UF e município), com CPF, CNPJ ou inscrição municipal, numa consulta só para todos os municípios atendidos. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_pref_cnd`.


---

## Suporte

- 📧 [pref_cnd@mcp.ai](mailto:pref_cnd@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/pref_cnd-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_pref_cnd` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
