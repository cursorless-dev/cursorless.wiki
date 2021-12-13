To use cursorless with Talon the following is needed
* command server client 
* capture: <user.any_alphanumeric_key>

Requirement to use the homophones action
* action: actions.user.homophones_get(word: str) -> list[str]

Requirements to use the format action
* capture: <user.formatters>
* action: actions.user.reformat_text(text: str, formatters: str) -> str
