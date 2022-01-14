# The big picture

Cursorless's major direction can be summed up as follows:

> Cursorless will become a spoken programming language enabling large-scale, structurally aware voice-controlled code generation and refactoring.

The goal is to enable levels of efficiency that aren't possible using today's keyboard-driven interfaces. Let's break down each component of the above statement.

## "spoken programming language"

There's two aspects here: one is "programming language", and the second is "spoken ... language". Let's take each in turn

### "programming language"

Today's cursorless grammar will become a full-fledged programming language inspired by [jq](https://stedolan.github.io/jq/). In the same way that jq enables powerful one-liners, which can easily grow into longer programs, we'd like cursorless commands to function like powerful "spoken one-liners", but also be chained into larger scale "spoken programs" that can transform your code in semantically rich ways by leveraging cursorless's deep integration with [tree-sitter](https://tree-sitter.github.io/tree-sitter/) and vscode. To get there, we need to make two major changes to the very core of cursorless.

Today, cursorless targets are flat, enabling only a single modifier to be applied to a given mark, eg `"funk air"`. We intend to make cursorless modifiers [fully compositional](https://github.com/pokey/cursorless-vscode/issues/69), so that they can be joined into long chains. Examples include:

- `"first line [in] every funk"`
- `"every string [in] block"`
- `"first past fourth char [of] funk name"`
- `"bring every reference to air as list"` (for creating a mark down list of every reference to a particular symbol)

In addition, cursorless targets need to be [unified and enriched](https://github.com/pokey/cursorless-vscode/issues/210) with additional semantic information. These intermediate forms will enable short utterances to describe powerful modifier chains. When the needs of a transformation extend beyond the limits of what the user can say in a single phrase, the intermediate forms can be persisted across phrase boundaries, either by using an [enhanced `that` mark](https://github.com/pokey/cursorless-vscode/issues/466) for impromptu chains, or by [bookmarking](https://github.com/pokey/cursorless-vscode/issues/46) intermediate steps of a chain, or even by bookmarking the chain itself as a reusable pipeline component.

See the [tracker project](https://github.com/pokey/cursorless-vscode/projects/1) for more info.

### "spoken ... language"

Because cursorless is spoken, there is the opportunity for users to speak in long continuous sentences, rather than short, choppy commands. Although it is possible to issue fairly long phrases today, there are still limitations due to the way that cursorless handles its targets today. A great example of this limitation is described in [#414](https://github.com/pokey/cursorless-vscode/issues/414). The best way to understand the type of limitations that exist today and how we plan to address them is to take a look at the [tracker project](https://github.com/pokey/cursorless-vscode/projects/2).

Beyond just removing technical limitations, an important aspect of attaining fluency is education. The learning curve for cursorless can be quite daunting, so we have [several efforts](https://github.com/pokey/cursorless-vscode/projects/3) underway to enable new users to get up to speed much faster, and existing users to rapidly improve fluency. In particular, the [cursorless tutorial](https://github.com/pokey/cursorless-vscode/pull/360) will give users hands-on experience editing real code and text using cursorless, and our [regular videos](https://www.youtube.com/channel/UCML02pamUSxtbwAcrUdVmXg) will also help users see cursorless in action and understand new features and concepts. To help users feel comfortable experimenting with long command chains, we intend to support a phrase-level snapshot-based [undo operation](https://github.com/pokey/cursorless-vscode/issues/317) that will allow a user to easily revert every operation performed by a single phrase, no matter how many files it touched.

## "large-scale, structurally aware"

There are two primary ways in which cursorless will be able to perform large-scale transformations.

### Enhanced multiple cursor operation

One of the great ironies with cursorless is that it is most powerful when used with multiple cursors. Using multiple cursors without cursorless can be like herding cats. The problem is that the operations supported by your editor are often too low level to work correctly at each cursor. For example let's say I have three strings on my clipboard, and I want them to replace each of the following strings:

```typescript
a = "hello world";
b = "high";
c = "I am a big old string";
```

Assuming I have a cursor in each string, with cursorless I can just say `"paste to string"`.

We'd like to expand this power further by introducing new scope types and actions, as well as expanding support for operations that are specifically targeted at multiple cursor manipulation.

Check out the [tracker project](https://github.com/pokey/cursorless-vscode/projects/7) for more details

### Operating on multiple files simultaneously

We'd also like to extend the powers of cursorless beyond operations within a single file. One of our inspirations for this type of operation is [Plop](https://plopjs.com/), a "micro-generator framework" that allows parametrized operations across multiple files. The [bookmarks](https://github.com/pokey/cursorless-vscode/issues/46) described above could be stitched together into a combined bookmark that spans multiple files. Each component of the combined bookmark can indicate how new items are inserted using a [stable snippet](https://github.com/pokey/cursorless-vscode/issues/443) with [smart holes](https://github.com/pokey/cursorless-vscode/issues/445).

For example, notice [how](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/src/core/constants.ts#L8) much [boilerplate](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L159-L161) is [needed](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L341) to [add](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L324-L326) a [cursorless](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L255) [hat](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L200-L202) [color](https://github.com/pokey/cursorless-vscode/blob/fc5057acd10cf2e644ff815a8e384f9ac03f5a8a/package.json#L238-L240). By getting users comfortable with applying syntactic transformations and constructing [lightweight snippets](https://github.com/pokey/cursorless-vscode/pull/310) as part as their daily workflows, building large-scale, semantically rich transformations will become second nature, rather than a chore.

See the [tracker project](https://github.com/pokey/cursorless-vscode/projects/8) for more about this and other new modes of interaction we have planned for cursorless.

# What else are we working on?

In addition to the big picture efforts above, we have several other projects under way to continue to improve cursorless.

## [Cursorless everywhere](https://github.com/pokey/cursorless-vscode/projects/6)

Today, cursorless is restricted to editing text in VSCode. We'd like to expand the places where the cursorless grammar can be used, both within VSCode and without.

## [A bit of polish](https://github.com/pokey/cursorless-vscode/projects/5)

The cursorless code base is quite stable, due to its extensive suite of >1000 tests. However, it is still a bit rough around the edges in a few places. We'd like to remove the surprises, and get Cursorless to the point where it always does exactly what you'd expect, and you never have to clean up after it (which is rare, but still happens here and there 😊).

## [Improved contributor experience](https://github.com/pokey/cursorless-vscode/projects/4)

We'd like to make it easy for anyone to roll up their sleeves and hack on cursorless. The cursorless code base is strongly typed, modular, and fairly well documented, but can still be a bit daunting for new contributors. We'd like to create a proper documentation hub, including an internal API reference, videos, architecture overviews, etc.
