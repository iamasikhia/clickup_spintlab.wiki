## Biome Setup

In order to maintain consistent code styling formatting, we will be using [Biome](https://biomejs.dev/), a relatively new tool that combines the functionality of ESLint and Prettier which you may be used to.

It is already installed as a dev dependency, so please follow the instructions below as to how to set it up for your IDE.

### To setup Biome for VS Code:

Please install the [Biome VS Code extension](https://marketplace.visualstudio.com/items?itemName=biomejs.biome) from the VS Code Marketplace.

To make Biome your default formatter open a supported file (such as a `.ts` or `.tsx` file) and:
1. Open the *Command Palette* (through the view tab or ctrl+shift+P / ⌘+shift+P)
2. Select *Format Document With*
3. Select *Configure Default Formatter*
4. Select *Biome*

To have Biome automatically format and fix on save in VS Code:
1. Set `editor.formatOnSave` setting to `true`
2. Update VS Code’s `editor.codeActionsOnSave` setting to include the following:
```
{
  "editor.codeActionsOnSave": {
    "source.fixAll.biome": "explicit"
  }
}
```

See more details [here](https://biomejs.dev/reference/vscode/#formatting).

If you do not wish to enable automatic formatting/fixing please see usage instructions [[here](https://biomejs.dev/guides/getting-started/#usage)](url).

### For other IDEs:
Please see this page [here](https://biomejs.dev/guides/editors/first-party-extensions/) in the Biome documentation and follow the steps for your respective IDE.

