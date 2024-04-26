You can define custom scopes in `user/cursorless-settings/experimental/regex_scope_types.csv`

> [!TIP]
> Use `visualize [scope]` to see a live preview of the regex scope (must save `regex_scope_types.csv` to see changes)

---
Command `visualize dotted` with the following scope type `dotted,"[\w.]+"`

![image](https://github.com/cursorless-dev/cursorless/assets/13824365/b54263a3-74b7-40d5-a1aa-cd7bbe86430b)

## Examples

<!-- Added 6 trailing spaces so that "copy" button doesn't overlap with regex; open to alternative work arounds (only needed on longest regex) -->
| Spoken form | Regex | Notes|
|---|---|---|
|dotted|<pre lang="regex">"[-\w.]+"      </pre>|Matches dotted expression such as `one.two.three`|

>[!NOTE]
>Feel free to add your own examples here.