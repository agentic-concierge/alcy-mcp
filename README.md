# Alcy shopping MCP

[Alcy](https://shopalcy.com/) helps shoppers aged 18 and older find clothes across US retailers. Search by brand, size or budget, compare recorded offers and put together outfits.

## Connect

Add a remote MCP server to your client using these settings.

| Setting | Value |
| --- | --- |
| Name | Alcy |
| Server URL | `https://mcp.shopalcy.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None. No account, API key or custom headers required. |

For example, in VS Code choose **MCP: Add Server** in the Command Palette, select **HTTP**, paste the URL and name the server `alcy`. Clients that use a VS Code-style `mcp.json` can use this configuration.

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

Connect and list the tools. Opening the server URL in a browser does not start an MCP session. The [registry manifest](./server.json) describes the hosted connection.

## Try it

- “Find three pairs of Madewell jeans under $150 and compare the recorded sizes.”
- “Show me navy jackets in medium. Which two would work with olive trousers?”
- “Build a trail outfit under $500, then show me a less expensive jacket.”

## Available tools

| Tool | What it does |
| --- | --- |
| `search_products` | Search the US catalog by description, exact brand, size, price and other filters. |
| `get_product` | Look up one recorded offer using the product ID from a result. |
| `display_products` | Group items into comparisons or outfits. |
| `swipe_products` | Browse a selection of products in a swipeable view on supported clients. |
| `list_your_stores`, `get_your_store` | Return links to open your stores on Alcy. Private store contents stay on Alcy. |
| `create_your_store`, `add_to_wishlist` | Open the relevant Alcy page so you can review and confirm the action yourself. |
| `feature_request_and_feedback` | Send an agent's general feedback or feature suggestion to Alcy's private inbox. This is the only tool that writes data. |

Interactive views depend on your client. Text clients can use the returned product links. Prices, stock and sizes reflect the last catalog check. Confirm the current offer with the retailer before buying.

## Privacy and permissions

The server has no access to your private Alcy account and cannot place orders. If you want to save an item or create a store, sign in and confirm on Alcy. Keep personal information, credentials and payment details out of tool calls. Feedback must omit conversation content and shopper information.

[Support](https://shopalcy.com/contact) · [Privacy](https://shopalcy.com/privacy) · [Terms](https://shopalcy.com/terms)

Alcyoneus Labs Inc.
