If you are using [community](https://github.com/talonhub/community), you can safely ignore this document.

If you'd like to use Cursorless Talon without community, you'll need the following somewhere in your talon home directory:

## Hard requirements

Cursorless won't work at all unless you have the following:

* [Vscode command client](https://github.com/pokey/talon-vscode-command-client) (also included in knausj under [`apps/vscode/command_client`](https://github.com/talonhub/community/tree/master/apps/vscode/command_client))
* capture: [<user.any_alphanumeric_key>](https://github.com/talonhub/community/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/keys.py#L76)
* app: [vscode](https://github.com/talonhub/community/blob/d57d65ae65a4b2d542ccfe44bc369569d46479c5/apps/vscode/vscode.py#L8)

## Action-specific requirements

### "phones"
* action: [actions.user.homophones_get(word: str) -> list[str]](https://github.com/talonhub/community/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/homophones.py#L198)

### "format camel"
* capture: [<user.formatters>](https://github.com/talonhub/community/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/formatters.py#L177)
* action: [actions.user.reformat_text(text: str, formatters: str) -> str](https://github.com/talonhub/community/blob/c80cf0f9495b0b8b4594764e827e1355101ca2ba/code/formatters.py#L272)

## Modifier-specific requirements

### n-th scopes, eg `"two tokens"`

* capture: [<number_small>](https://github.com/talonhub/community/blob/7e90a2ee91bc6e9e54b76bd5b4d4b9274372bdc3/core/numbers/numbers.py#L292-L294)

### ordinal scopes, eg `"first token"`

* capture: [<user.ordinals_small>](https://github.com/talonhub/community/blob/7e90a2ee91bc6e9e54b76bd5b4d4b9274372bdc3/core/numbers/ordinals.py#L69-L72)