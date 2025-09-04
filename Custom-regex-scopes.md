>[!TIP]
Reference: https://www.cursorless.org/docs/user/customization/#experimental-cursorless-custom-regex-scopes

## Examples

<!-- Added 6 trailing spaces so that "copy" button doesn't overlap with regex; open to alternative work arounds (only needed on longest regex) -->
| Spoken form | Regex | Notes | Example |
|---|---|---|---|
|dotted|<pre lang="regex">"[\w.]+"</pre>|Matches dotted expression | `one.two.three`|
|pair math|<pre lang="regex">"\$[^$]*\$"      </pre>|Matches latex inlined math expression. May fail to match if line has unmatched expressions. | `$e^{\pi i}=-1$`|
|inside math|<pre lang="regex">"[^$]*"</pre>|Matches interior of a latex inlined math expression | `e^{\pi i}=-1`|
| chain pipe | <pre lang="regex">(?:%>%\|%<>%\|%T>%\|\|>)</pre> | Matches R pipe operators | `%>%`, `%<>%`, `%T>%`, `\|>` |
| inside chain | <pre lang="regex">(?<=(?:%>%\|%<>%\|%T>%\|\|>)\s*)\S.*?\S(?=\s*(?:%>%\|%<>%\|%T>%\|\|>))</pre> | Matches content between pipe operators in R chains | `filter(x > 0)` |
| head chain | <pre lang="regex">(?<=(?:%>%\|%<>%\|%T>%\|\|>)\s*)\S[^\|%\n]*</pre> | Matches content from current position until next pipe operator  | `mutate(y = x * 2) %>%` |
| tail chain | <pre lang="regex">\S.*?\S?(?=\s*(?:%>%\|%<>%\|%T>%\|\|>))</pre> | Matches content from pipe until current position | ` %>% filter(x > 0)` |


>[!NOTE]
>Feel free to add your own examples here.