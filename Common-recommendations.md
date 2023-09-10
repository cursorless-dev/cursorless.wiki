This page is dedicated to recommendations that are often given to new Cursorless users, but which are not directly tied to Cursorless.

* Add a "numb" or "number" prefix to [the Talon community number command](https://github.com/talonhub/community/blob/468fb16392e6a9907cb98e2526c1e5cbf3b5fc8d/core/numbers/numbers.talon).

* Set up VSCode to show "Find all" results in an editor rather than a sidebar. The setting is `"search.mode": "reuseEditor"`, or search for "search" in the settings UI.

* Add a `then` command to split Cursorless commands. If you want the command `"post line air"` to be interpreted as `post line` followed by `air` you can add `then: skip()` to a Talon file and then say `"post line then air"`.

* Run the VSCode code command `Preferences: Open Default Keyboard Shortcuts (JSON)` ("please default keyboard") to see a list of all VSCode commands.
