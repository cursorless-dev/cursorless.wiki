If you are using [knausj](https://github.com/knausj85/knausj_talon), you can safely ignore this document.

If you'd like to use Cursorless Talon without knausj, you'll need the following somewhere in your talon home directory:

## Hard requirements

Cursorless won't work at all unless you have the following:

* [Vscode command client](https://github.com/pokey/talon-vscode-command-client) (also included in knausj under [`apps/vscode/command_client`](https://github.com/knausj85/knausj_talon/tree/master/apps/vscode/command_client))
* capture: [<user.any_alphanumeric_key>](https://github.com/knausj85/knausj_talon/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/keys.py#L76)
* app: [vscode](https://github.com/knausj85/knausj_talon/blob/d57d65ae65a4b2d542ccfe44bc369569d46479c5/apps/vscode/vscode.py#L8)

## Action-specific requirements

There are a couple Cursorless actions which have their own requirements.  If you don't have the following, cursorless will still work fine, you just won't be able to use the given action.

### "phones"
* action: [actions.user.homophones_get(word: str) -> list[str]](https://github.com/knausj85/knausj_talon/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/homophones.py#L198)

### "format camel"
* capture: [<user.formatters>](https://github.com/knausj85/knausj_talon/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/formatters.py#L177)
* action: [actions.user.reformat_text(text: str, formatters: str) -> str](https://github.com/knausj85/knausj_talon/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/formatters.py#L272)

## Modifier-specific requirements

### ordinal scopes, eg `"first token"`

* capture: [<user.ordinals_small>](https://github.com/talonhub/community/blob/54ce69d2fb6ba1ed44759a14daad9ceef933323c/core/numbers/ordinals.py#L85)