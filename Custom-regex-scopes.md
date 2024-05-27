>[!TIP]
Reference: https://www.cursorless.org/docs/user/customization/#experimental-cursorless-custom-regex-scopes

## Examples

<!-- Added 6 trailing spaces so that "copy" button doesn't overlap with regex; open to alternative work arounds (only needed on longest regex) -->
| Spoken form | Regex | Notes | Example |
|---|---|---|---|
|dotted|<pre lang="regex">"[\w.]+"</pre>|Matches dotted expression | `one.two.three`|
|pair math|<pre lang="regex">"\$[^$]*\$"      </pre>|Matches latex inlined math expression. May fail to match if line has unmatched expressions. | `$e^{\pi i}=-1$`|
|inside math|<pre lang="regex">"[^$]*"</pre>|Matches interior of a latex inlined math expression | `e^{\pi i}=-1`|

>[!NOTE]
>Feel free to add your own examples here.