# Custom actions

If you're using [Calva](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva), you may want to add the following to your `experimental/actions_custom.csv` (see [customization docs](https://www.cursorless.org/docs/user/customization/#experimental-cursorless-custom-ide-actions) if you're not familiar with custom actions):

```csv
slurp,paredit.slurpSexpForward
barf,paredit.barfSexpForward
```

That will enable you say eg `"slurp air"`, `"barf bat and cap"`, etc to apply Calva's "slurp" and "barf" commands to cursorless targets. If there are other Calva commands you want to add as well, you can have a look at [this video 🎬](https://youtu.be/oWUJyDgz63k?si=mw-KPhjFoqbcgGOp) on how to find command IDs for commands you use.