Here are a list of common issues you might encounter, along with possible solutions:

### Typing a letter after a cursorless command

#### Scopes without a mark

Due to the way that cursorless allows you to omit marks (eg `"take funk"` instead of `"take funk this"`), the grammar can be slightly ambiguous to parse.  The most common example will be if you omit the mark (eg `"clear funk"`), and then try to type a letter (`"air"`).  In that case, when you say `"clear funk air"`, talon will parse it as a single command to clear the function with a gray hat over an `a`, which is usually what you mean.  However, if you did want to clear the function containing the cursor, and then type `"a"`, then the parse will be incorrect.  To work around this limitation, there are a few options:

- **Option 1**: pause after `"clear funk"` so that it is broken into two separate command phrases `"clear funk"`, then `"air"`
- **Option 2**: say `"clear funk this air"` instead, so that you make the mark explicit
- **Option 3**: add the command `then: skip()` to a talon file, which makes a command called `"then"` that does nothing, but can be used to break up the command phrase.  Then you can say `"clear funk then air"`

#### `"red"`

A similar ambiguity can arise if you use the default color name for `red` and the default letter name for `r` mapped in knausj, both of which are `"red"`.  In this case, if you say `"clear red air"`, it could be interpreted as either of the following:

* `"clear red"` (referring to token with a gray hat over `r`), followed by `"air"` (to type the letter `a`), or
* `"clear red air"` (referring to the red hat over an `a`).

Most of the time you’ll mean the latter, and that is how talon will interpret the command.  But occasionally you’ll want the former.  As above, you have a few options:

- **Option 1**: pause after `"clear red"` so that it is broken into two separate command phrases `"clear red"`, then `"air"`
- **Option 2**: change `r` to be eg `"risk"` or `"ram"` in your [talon alphabet](https://github.com/knausj85/knausj_talon/blob/d57d65ae65a4b2d542ccfe44bc369569d46479c5/code/keys.py#L6) to avoid the conflict
- **Option 3**: map a `then: skip()` command as above.  Then when you actually want the first behaviour, you’ll say `"clear red then air"`