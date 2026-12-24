## Usage

Search browser history via the `bh` keyword and search bookmarks with `bm`.

Multiple words are combined with the *Default Search Operator* from the Workflow’s configuration: `AND` (all words must match) or `OR` (any word may match). Use `&` (e.g. `car&travel`) or `|` (e.g. `car|travel`) to override it for a single search.

Results are ranked by match quality, with entries matching all words and title matches shown first. Small typos in words of five or more letters are tolerated, so `githb` finds `GitHub`.

History and bookmarks of all profiles of Chromium-based browsers are searched, including the bookmarks of a signed-in account. Uncheck *Search all browser profiles* in the Workflow’s configuration to only search the default profile.

![Alfred search for bh](images/bh.png)

* <kbd>↩</kbd> Open bookmark.
* <kbd>⌘</kbd><kbd>↩</kbd> Show bookmark options.

Configure the [Hotkeys](https://www.alfredapp.com/help/workflows/triggers/hotkey/) to open the history or bookmarks search directly. Other workflows can open them with the [Call External Trigger](https://www.alfredapp.com/help/workflows/outputs/call-external-trigger/) object, using the trigger IDs `BrowserHistory` and `Bookmarks`.

Supported browsers include [Google Chrome](https://www.google.com/chrome/), [Chromium](https://www.chromium.org/chromium-projects/), [Brave](https://brave.com), [Brave Origin](https://brave.com/origin/), [Opera](https://www.opera.com), [Sidekick](https://www.meetsidekick.com), [Vivaldi](https://vivaldi.com), [Edge](https://www.microsoft.com/en-us/edge?form=MA13FJ), [Arc](https://arc.net), [Dia](https://www.diabrowser.com/), [Thorium](https://thorium.rocks/), [Comet](https://www.perplexity.ai/comet), [Crest](https://crestbrowser.com), [Helium](https://helium.computer), [ChatGPT Atlas](https://chatgpt.com/atlas), and [Safari](https://www.apple.com/safari/).
