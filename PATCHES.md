# MailCraft's Blitz

This branch is Blitz `v0.3.0-beta.8` (`f3e1f422d`) with the fixes MailCraft's HTML mail reading
needs, one commit per fix. A fix leaves this list once Blitz has it.

| Commit | Fix | Upstream |
|---|---|---|
| `45fcb9f02` | A replaced element's set width or height stays beside a larger min size of the other axis (`min-width:300px; height:0` is 300×0) | reported: [#1433](https://github.com/DioxusLabs/blitz/issues/1433) |
| `8b594be41` | A table cell's `height` is the least it may be: its content makes it taller | reported: [#1431](https://github.com/DioxusLabs/blitz/issues/1431) |
| `6fafa29ce` | In automatic table layout, a percentage column gets its share of a table with a width (`minmax(min-content, N%)`) | reported: [#1435](https://github.com/DioxusLabs/blitz/issues/1435) |
| `aafcf25ad` | In fixed table layout, columns with a length width share out a wider table's extra width when no column is `auto` | reported: [#1484](https://github.com/DioxusLabs/blitz/issues/1484) |
| `d1809f095` | In automatic table layout too, columns with a length width share out a wider table's extra width when no column is `auto` | to be reported |
| `b50cfb1ba` | A table's `align="center"` centres the table (auto inline margins), not its text | to be reported |
| `2ec0c6221` | The `background` attribute of `body` and the table elements is a presentational hint for `background-image` | to be reported |

The branch `mailcraft` is the one before, on beta.4. Of its twelve fixes, beta.8 has five itself:
`cellspacing` and `cellpadding`, resources whose URL can't be resolved, style sheets that fail to
load, HTML parsed without sniffing (`HtmlDocument::from_html`) and `bgcolor` as a legacy colour.

Gaps reported upstream that MailCraft works around in its own crate (`crates/html`):
[#1430](https://github.com/DioxusLabs/blitz/issues/1430) anonymous table boxes,
[#1434](https://github.com/DioxusLabs/blitz/issues/1434) an inline element holding a block.
