<!-- Evidence for the 772b5d7a upstream merge (28 commits, upstream 59925a0f). -->

# Locale key-count changes from the upstream merge

The merge of `upstream/main` (`59925a0f`) dropped 7 translation keys in `zh-TW` and `zh-CN`
(2670 -> 2665 and 2666 -> 2661). This note records the per-key audit so the decrease is not
mistaken for merge damage.

## Method

Keys were counted as the distinct `id =` lines at the start of a line in
`crates/ui/locales/<locale>/main.ftl`, comparing the pre-merge fork state (`HEAD^1`, `bab4fe06`),
the merged upstream tip (`59925a0f`) and the merged result (`772b5d7a`):

| locale | fork before | upstream | merged | keys lost | keys gained |
| ------ | ----------- | -------- | ------ | --------- | ----------- |
| zh-TW  | 2670        | 2661     | 2665   | 7         | 2           |
| zh-CN  | 2666        | 2661     | 2661   | 7         | 2           |
| en-US  | 2846        | 2865     | 2865   | 9         | 28          |
| ja     | 2584        | 2866     | 2866   | 7         | 289         |
| ko     | 2846        | 2865     | 2865   | 9         | 28          |

In every locale the merged count equals `before - lost + gained`; no locale lost a key the
fork still referenced.

## The 7 keys missing from zh-TW and zh-CN

- `extensions-ui-consent-modal-allow-this-extension-to`
- `extensions-ui-preview-modal-close-preview`
- `extensions-ui-preview-modal-creator-preview`
- `extensions-ui-preview-modal-example-deleted-message-appearance`
- `extensions-ui-preview-modal-selecting-artwork-sends-it-as-an-image-attachment`
- `extensions-ui-preview-modal-unavailable-artwork-falls-back-to-images`
- `extensions-ui-toolbar-dismiss`

Upstream `59925a0f` also has **0 occurrences of each of these keys** in every locale, and the
merged Rust tree contains **0 exact matches** for any of these ids (the two grep hits on
`extensions-ui-consent-modal-*` are different keys, `...-allow-every-listed-permission-to-continue`
and `...-allowed-count`, which are still present in the merged `zh-TW`).

The cause is upstream, not the merge: the extension preview modal was reimplemented to open the
enlarged catalog image in the shared chat texture viewer (`crates/ui/src/extensions_ui.rs`,
`preview_modal` delegating to `crate::attachments::texture_viewer`), so the modal's own label
bar and its toolbar dismiss control no longer exist. The consent dialog's "allow this extension"
button became the permission list's continue action, and the author-preview line moved into the
shared viewer's byline.

`en-US` and `ko` lose the same 7 keys plus 2 more (`extensions-ui-details-modal-enable-to-use-tools`
and `-settings-and-tools`) and gain 28, because upstream's locale files carry more content than
this fork's trimmed set.

## Keys gained

`zh-TW` and `zh-CN` gained `guild-folders-mentions-above` and `guild-folders-mentions-below`.
`zh-TW` additionally retains the 4 fork-owned `settings-auto-idle`, `settings-auto-idle-description`,
`settings-idle-after` and `settings-idle-after-minutes` keys, which upstream does not have; these
were deliberately kept during the merge and are why `zh-TW` (2665) is 4 keys above upstream
(2661).