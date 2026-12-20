Source: https://core.telegram.org/bots/api#inputrichblockexpandableblockquotation
Snapshot: 2026-12-20T09:27:33Z

#### InputRichBlockExpandableBlockQuotation

A block quotation, corresponding to the HTML tag `<blockquote>` with the custom attribute `"expandable"`.

| Field | Type | Description |
| --- | --- | --- |
| type | String | Type of the block, always “expandable_blockquote” |
| blocks | Array of [InputRichBlock](https://core.telegram.org/bots/api#inputrichblock) | Content of the block |
| credit | [RichText](https://core.telegram.org/bots/api#richtext) | *Optional*. Credit of the block |