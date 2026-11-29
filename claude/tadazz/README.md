# Tadazz Gameshow

Create and edit private quiz drafts from an AI conversation using your own Tadazz account. Browse authorized templates and themes, review questions, make targeted edits, undo supported edits, and preview the current revision when the chosen content and host support it. Ask to save a reviewed revision as a new private game.

## Connect and use

Connect the Tadazz connector in your AI host, sign in at tadazz.com and review the account permissions on Tadazz's consent page. On Claude, use the plugin's Connectors tab to connect the remote service. Organization policies may require an owner to add the connector first. Installation alone does not authenticate your account.

Try: "Create a private five-question general-knowledge quiz draft for adults, with four answers per question. Keep it as a draft for review." Then request a specific edit, a preview, and saving the exact reviewed version when you are satisfied.

The package contains workflow instructions and a remote MCP configuration. It runs no local server, shell command, lifecycle hook or background task. Requested tool inputs are sent only to https://tadazz.com/mcp; results can contain your selected quiz content, draft information, previews and download links. The host processes those results under its own terms and privacy settings. Secrets and reviewer credentials are not distributed with this package.

## Limits

A draft is separate from your game library. Saving creates a new private game and does not overwrite another game. A preview does not start a live room, cast real votes or change live scores. Export and package-authoring availability depend on your account, the running service and content rights. The tools do not buy licences or collect payment-card details; Tadazz purchases use the website checkout.

The fixed-client OAuth setup targets ChatGPT and Claude web, Desktop, mobile and Cowork through their directory connectors. Direct Claude Code loopback/CIMD OAuth is not supported. Directory availability depends on the respective publisher review; the existence of this source is not evidence that a listing is live.

## Documentation and support

- [Integration guide](https://tadazz.com/?view=integrations)
- [Support](https://tadazz.com/?view=support)
- [Privacy policy](https://tadazz.com/?view=privacy)
- [Terms and conditions](https://tadazz.com/?view=terms)

Tadazz is operated by Golda Sterling trading as Tadazz. The package retains the existing plugin author's attribution; the directory displays the identity actually verified by its portal. Tadazz-specific material is subject to the included proprietary rights notice. The hosted service remains governed by its applicable terms.
