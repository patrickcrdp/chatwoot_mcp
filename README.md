# Chatwoot MCP Server (`v1.1.0`)

Servidor MCP (`Stdio`, Docker, Cloudflare Workers) para gestão e triagem do Chatwoot (`CHATWOOT_ALLOWED_INBOX_IDS` opcional para trava LGPD).

## 27 Ferramentas MCP
- **Diagnóstico, Canais e Equipes (8):** `chatwoot_get_profile`, `chatwoot_setup`, `chatwoot_list_inboxes`, `chatwoot_update_inbox`, `chatwoot_list_agents`, `chatwoot_list_teams`, `chatwoot_upsert_team`, `chatwoot_manage_team_members`
- **Taxonomia, Atributos, Atalhos e Automação (9):** `chatwoot_list_labels`, `chatwoot_upsert_label`, `chatwoot_delete_label`, `chatwoot_list_custom_attributes`, `chatwoot_create_custom_attribute`, `chatwoot_list_canned_responses`, `chatwoot_upsert_canned_response`, `chatwoot_list_automation_rules`, `chatwoot_upsert_automation_rule`
- **Triagem, Conversas e Contatos (10):** `chatwoot_get_conversation_counts`, `chatwoot_list_conversations`, `chatwoot_get_conversation_messages`, `chatwoot_send_message`, `chatwoot_update_conversation`, `chatwoot_assign_conversation`, `chatwoot_set_conversation_labels`, `chatwoot_bulk_triage_conversations`, `chatwoot_search_contacts`, `chatwoot_update_contact`

## Build e `.env` (`Stdio`)
```bash
npm install && npm run build
cp .env.example .env   # preencher CHATWOOT_BASE_URL, CHATWOOT_ACCOUNT_ID, CHATWOOT_API_TOKEN
```

```json
{
  "mcpServers": {
    "chatwoot": {
      "command": "node",
      "args": ["/caminho/absoluto/chatwoot-mcp/dist/stdio.js"],
      "env": {
        "CHATWOOT_BASE_URL": "https://chatwoot.seudominio.com.br",
        "CHATWOOT_ACCOUNT_ID": "1",
        "CHATWOOT_API_TOKEN": "SEU_TOKEN_AQUI"
      }
    }
  }
}
```

## Docker e Cloudflare Workers
- **Docker:** `docker compose up -d --build`
- **Cloudflare Workers:** configurar secrets (`wrangler secret put CHATWOOT_API_TOKEN`) e rodar `npm run deploy`.
