<img src="assets/last-slide.png" width="48" height="48" alt="">

# Last Slide for Claude Code

Turn notes into a private presentation, change a single slide, add a live poll or rehearse with speaker notes. This plugin connects Claude Code to your Last Slide account using the **Create and edit** preset. It can change drafts, including ones shared with collaborators. Publishing, deleting presentations, changing sharing and reading audience reports are outside this preset.

```sh
claude plugin marketplace add Anas-Lees/last-slide-plugins --scope user
claude plugin install last-slide-edit@last-slide-edit --scope user
```

Restart Claude Code, open `/mcp`, select Last Slide and authenticate. Review the account and requested permissions on **last-slide.com**. Ask the assistant to call `check_connection` before editing.

> Turn my notes into five slides. Add a poll on slide four, verify the draft and give me its Studio link.

The assistant can receive presentation text and notes. Keep credentials out of chat. To stop access, revoke the grant in [Connected apps](https://last-slide.com/settings/ai/connect) and remove the plugin. See the [installation guide](https://github.com/Anas-Lees/last-slide-plugins#install) for setup and removal.

Published by Murhaf Abulees. The [MIT license](LICENSE) covers these integration files and their documentation. The Last Slide application and hosted service are excluded. No trademark rights are granted in the Last Slide name or logo.
