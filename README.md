# Alcy shopping MCP

[Alcy](https://shopalcy.com/) helps shoppers aged 18 and older find clothes across US retailers. Browse as a guest, compare recorded offers and build outfits. Connect your Alcy account when you want to see your stores or save an item to your wishlist.

## Connect

Add the remote server from the [registry manifest](./server.json) or enter these settings in your MCP client.

| Setting | Value |
| --- | --- |
| Name | Alcy |
| Server URL | `https://mcp.shopalcy.com/mcp` |
| Transport | Streamable HTTP |
| Guest browsing | No account, API key or custom headers required |
| Account tools | Optional OAuth in a client configured for Alcy account access |

For [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), use this `mcp.json` entry.

```json
{
  "servers": {
    "alcy": {
      "type": "http",
      "url": "https://mcp.shopalcy.com/mcp"
    }
  }
}
```

Connect and refresh the tool list. Version 1.6.0 exposes 11 tools. If you see nine, reconnect and reload the schemas. Older clients may still describe store and wishlist actions as links.

## Try it

- “Find three pairs of Madewell jeans under $150 and compare the recorded sizes.”
- “Show me navy jackets in medium. Which two would work with olive trousers?”
- “Build a trail outfit under $500, then show me a less expensive jacket.”
- With account access, “Save the second jacket to my wishlist.” After confirming on Alcy, ask “Is that exact jacket in my wishlist?”

Interactive views depend on your client. Text clients can use the returned product links. Prices, stock and sizes reflect the last catalog check. Confirm the current offer with the retailer before buying.

## Guest tools

| Tool | What it does |
| --- | --- |
| `search_products` | Search by description, exact brand, size, price and other filters. |
| `get_product` | Reopen one offer using its `productId` from a search result. |
| `display_products` | Group selected offers into comparisons or outfits. |
| `swipe_products` | Browse a collection or a fixed selection in a swipe deck. |
| `feature_request_and_feedback` | Send feedback to Alcy’s private inbox only at the shopper’s explicit request. |

For example, call `search_products` with these arguments to find up to two Buck Mason pieces in medium.

```json
{"brands":["Buck Mason"],"size":"M","limit":2}
```

## Account tools

Sign in through a supported MCP client when prompted. Signing in on the Alcy website alone does not connect your client. If you decline, you can keep browsing.

| Tool | What it does |
| --- | --- |
| `list_your_stores` | List your stores and identify the selected one. |
| `get_your_store` | Show saved designers and recommendations separately for one store. |
| `get_wishlist` | Read saved items and their recorded prices at the time of saving. |
| `create_your_store` | Create and select an empty store with the requested `name`. |
| `add_to_store` | Add designer `names` to a store. Omitting `storeId` targets the selected store or can create a first store. |
| `add_to_wishlist` | Save one exact offer using its `productId`. |

Likes and Picks stay in the shopping experience. Only request an account change when the shopper asks for it. By default, Alcy asks the shopper to review the change on Alcy. Shoppers can opt in to direct changes for eligible requests. New sourcing always requires review.

## For client developers

The registry URL alone supports guest browsing. For account access, [contact Alcy](https://shopalcy.com/contact) to register a dedicated public WorkOS Connect client with your exact redirect URI. Use the authorization code flow with PKCE and `https://mcp.shopalcy.com/mcp` as the OAuth resource. Reads need `alcy:read`. Changes also need `alcy:collections:write`.

[WorkOS dynamic registration](https://workos.com/docs/authkit/connect/token-claims#default-scopes-for-dynamically-registered-clients) grants custom permissions only through shared environment defaults. Alcy does not grant these account permissions by default to clients using dynamic client registration (DCR) or Client ID Metadata Documents (CIMD).

For each requested change, include a fresh `idempotencyKey`. Reuse the same key and arguments for retries. Share `proposal.reviewUrl` for a pending review. A proposal alone does not confirm a save. Check the receipt or read the collection again before reporting success.

## Privacy

Keep credentials in the client’s OAuth transport. Keep account data out of catalog searches and widgets. Omit personal information and conversation content from feedback. Alcy MCP cannot place orders or accept payments.

[Support](https://shopalcy.com/contact) · [Privacy](https://shopalcy.com/privacy) · [Terms](https://shopalcy.com/terms)

Alcyoneus Labs Inc.
