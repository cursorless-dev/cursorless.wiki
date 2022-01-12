# The big picture

Cursorless's major direction can be summed up as follows:

> Cursorless will become a spoken programming language enabling large-scale, structurally aware voice-controlled code generation and refactoring.

This direction will enable levels of efficiency that aren't possible using today's keyboard-driven interfaces. Let's break down each component of the above statement.

## "spoken programming language"

There's two aspects here: one is "programming language", and the second is "spoken ... language". Let's take each in turn

### "programming language"

Today, cursorless targets are flat, enabling only a single modifier to be applied to a given mark, eg `"funk air"`. We intend to make cursorless modifiers [fully compositional](https://github.com/pokey/cursorless-vscode/issues/69), so that they can be joined into long chains. Examples include:

- `"first line [in] every funk"`
- `"every string [in] block"`
- `"first past fourth char [of] funk name"`
- `"bring every reference to air as list"` (for creating a mark down list of every reference to a particular symbol)

In addition to these inline chained targets, the targets can be stored in an [intermediate form](https://github.com/pokey/cursorless-vscode/issues/210) to enable even longer chains than can be uttered in a single command, either by using an [enhanced `that` mark](https://github.com/pokey/cursorless-vscode/issues/466) for impromptu chains, or by [bookmarking](https://github.com/pokey/cursorless-vscode/issues/46) intermediate steps of a chain, or even by bookmarking the chain itself as a reusable pipeline component.

See the [tracker project](https://github.com/pokey/cursorless-vscode/projects/1) for more info.

### "spoken ... language"

Because cursorless is spoken, there is the opportunity for users to speak in long continuous sentences, rather than short, choppy commands. Although it is possible to issue fairly long phrases today, there are still limitations due to the way that cursorless handles its targets today. A great example of this limitation is described in [#414](https://github.com/pokey/cursorless-vscode/issues/414). The best way to understand the type of limitations that exist today is to take a look at the [tracker project](https://github.com/pokey/cursorless-vscode/projects/2).

Beyond just removing technical limitations, an important aspect of attaining fluency is education. The learning curve of cursorless can be quite daunting, so we have [several efforts](https://github.com/pokey/cursorless-vscode/projects/3) in place to enable new users to get up to speed much faster and existing users to take their abilities with cursorless to the next level. In particular, the [cursorless tutorial](https://github.com/pokey/cursorless-vscode/pull/360) will give users hands-on experience editing real code and text using cursorless, and our [regular videos](https://www.youtube.com/channel/UCML02pamUSxtbwAcrUdVmXg) will also help users see cursorless in action and understand new features and concepts.

## "large-scale"

There are two primary ways in which cursorless will be able to perform large-scale transformations.

## Operating on multiple files simultaneously

## Enhanced multiple cursor operation

## "structurally aware"

- new scope types project
- snippets with holes like agda

## "code generation"

- snippets enabling constructive
- plopjs thing
