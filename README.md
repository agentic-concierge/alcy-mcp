# Alcy shopping MCP

[Alcy](https://shopalcy.com/) helps shoppers aged 18 and older find clothes across US retailers. Browse, compare recorded offers, get outfit suggestions and preview a look on a mannequin without signing in. Connect Alcy to rank a shortlist, revisit saved looks or use your stores and wishlist.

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

Connect and refresh the tool list. Version 1.7.0 offers 19 tools when account access, recommendations and mannequin images are enabled. Use `tools/list` to see the tools available to your client. Refresh after upgrading.

## Try it

- **Signed out or signed in** — “Find three pairs of Madewell jeans under $150 and compare the recorded sizes.”
- **Signed out or signed in** — “Show me navy jackets in medium. Which two would work with olive trousers?”
- **Signed out or signed in** — “Show me a trail outfit under $500 in a gallery, then swap the jacket for a cheaper one.”
- **Signed out or signed in** — “Build an outfit around these boots and show it on a mannequin.”
- **Signed in with collection write permission** — “Save the second jacket to my wishlist.” After confirming on Alcy, ask “Is that exact jacket in my wishlist?”

Interactive views depend on your client. Text clients can use the returned product links. Prices, stock and sizes reflect the last catalog check. Confirm the current offer with the retailer before buying.

## Signed out or signed in (11 tools)

| Tool | What it does |
| --- | --- |
| `search_products` | Search by description, exact brand, size, price and other filters. |
| `get_product` | Reopen one offer by `productId` or compare shops using a `sharedProductId`. |
| `find_brands` | Find designers by name or alias. |
| `get_brand_profile` | Read a designer’s profile and signature items when available. |
| `recommend_brands` | Find designers like your favorites. |
| `display_products` | Group selected offers into comparisons or outfits. |
| `swipe_products` | Browse a collection or a fixed selection in a swipe deck. |
| `recommend_outfits` | Get outfits built around a specific `productId`. |
| `generate_outfit_image` | Request a generated mannequin picture using selected catalog pieces. |
| `get_outfit_image` | Read the state and retrieve the JPEG by `lookKey` without starting a job. |
| `feature_request_and_feedback` | Send feedback to Alcy’s private inbox only at the shopper’s explicit request. |

For example, call `search_products` with these arguments to find up to two Buck Mason pieces in medium.

```json
{"brands":["Buck Mason"],"size":"M","limit":2}
```

## Signed in only (8 tools)

Sign in through a supported MCP client when prompted. Signing in on the Alcy website alone does not connect your client. If you decline, you can keep browsing.

| Tool | What it does | Required access |
| --- | --- | --- |
| `pick_outfits` | Rank combinations from rows of candidates with optional locked pieces. | Read |
| `get_saved_outfits` | Review saved looks and their prices when saved. | Read |
| `list_your_stores` | List your stores and identify the selected one. | Read |
| `get_your_store` | Show saved designers and recommendations separately for one store. | Read |
| `get_wishlist` | Read saved items and their recorded prices at the time of saving. | Read |
| `create_your_store` | Create and select an empty store with the requested `name`. | Read + collection write |
| `add_to_store` | Add designer `names` to a store. Omitting `storeId` targets the selected store or can create a first store. | Read + collection write |
| `add_to_wishlist` | Save one exact offer using its `productId`. | Read + collection write |

Likes and Picks stay in the shopping experience. Only request an account change when the shopper asks for it. By default, Alcy asks the shopper to review the change on Alcy. Shoppers can opt in to direct changes for eligible requests. New sourcing always requires review.

## Preview an outfit

Choose exact offer IDs from search, a product detail or a recommendation. To rank a shortlist while signed in, pass `pick_outfits` a `rows` array with `slot`, `productIds` and an optional `lockedProductId` from that row. Use top, bottom, shoes or layer. Preserve the shopper’s choices.

Only request generation when the shopper asks for a picture. Guests can generate a preview without signing in. Anyone with the lookup key can retrieve the catalog preview. For a connected request, the member must have generation permission and enable **Let your connected apps make changes** on [Connect Alcy](https://shopalcy.com/connect). Alcy sends the selected catalog photos and a mannequin reference to an external image provider. It accepts no personal photos, image URLs or prompts.

```js
const args = {
  figure: "men",
  pieces: [
    { slot: "top", productId: shirt.productId },
    { slot: "bottom", productId: trousers.productId },
    { slot: "shoes", productId: boots.productId },
  ],
  idempotencyKey: crypto.randomUUID(),
};
const result = await call("generate_outfit_image", args);
```

Use a `men` or `women` mannequin and at least two distinct offers. Use each slot once. A `dress` replaces top and bottom. Use `extra` for an accessory. The same pieces and figure can reuse a picture.

Check `isError` before reading `structuredContent.state`. A `ready` result includes an MCP image block with `mimeType: "image/jpeg"` and base64 `data`. For `making`, wait a few seconds and call `get_outfit_image` with the returned `lookKey`. For `failed`, check `canRetry` and ask before generating again. Label the picture as an AI illustration. It cannot predict fit or exact appearance.

## For client developers

The registry URL alone supports guest browsing. For account access, [contact Alcy](https://shopalcy.com/contact) to register a dedicated public WorkOS Connect client with your exact redirect URI. Use the authorization code flow with PKCE and `https://mcp.shopalcy.com/mcp` as the OAuth resource. Account reads need `alcy:read`. Store and wishlist changes additionally need `alcy:collections:write`. Mannequin generation through a connected account requires `alcy:read` and `alcy:outfits:generate`. Never retry a denied account request as a guest.

[WorkOS dynamic registration](https://workos.com/docs/authkit/connect/token-claims#default-scopes-for-dynamically-registered-clients) grants custom permissions only through shared environment defaults. Alcy does not grant these account permissions by default to clients using dynamic client registration (DCR) or Client ID Metadata Documents (CIMD).

For each requested change, include a fresh `idempotencyKey`. Reuse the same key and arguments for retries. Share `proposal.reviewUrl` for a pending review. A proposal alone does not confirm a save. Check the receipt or read the collection again before reporting success.

## Privacy

Keep credentials in the client’s OAuth transport. Keep account data out of catalog searches and widgets. Omit personal information and conversation content from feedback. Alcy MCP cannot place orders or accept payments.

[Support](https://shopalcy.com/contact) · [Privacy](https://shopalcy.com/privacy) · [Terms](https://shopalcy.com/terms)

Alcyoneus Labs Inc.
