# Speech Filter v1.2.0

OneComme speech-only filter. Extract into `%APPDATA%\onecomme\plugins` while OneComme is closed. Existing state.json is not included. Restart and enable the plugin. Open its settings page and refresh with Ctrl+Shift+R.

New defaults: remove channel-point images and HTML tags, decode HTML entities. Other image alt text is retained. User exclusions accept exact case-insensitive names or `id:USER_ID` (case-sensitive ID). Existing settings are migrated. The general HTML option also removes channel-point tags when enabled; disable both options to retain them. Regex rules match original and cleaned text. No comment display changes.

Node.js mock tests passed; live OneComme/VOICEVOX integration and actual user-name fields remain unverified. User IDs use comment.data.userId when available.


Mute channel point redemptions entirely (enabled by default). Disable to retain the existing image stripping behavior. Detection uses the reward image class or URL.
