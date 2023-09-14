# Custom actions

If you're using [Calva](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva), you may want to add the following custom actions to your `experimental/actions_custom.csv` (see [customization docs](https://www.cursorless.org/docs/user/customization/#experimental-cursorless-custom-ide-actions) if you're not familiar with custom action):

```csv
slurp,paredit.slurpSexpForward
barf,paredit.barfSexpForward
```

That will enable you say eg `"slurp air"`, `"barf bat"`, etc