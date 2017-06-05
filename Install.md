To install the Stack Overflow-Dark style, you will first need the Stylus or Stylish browser extension/addon:

## Stylus (recommended)

* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/)
* [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)

## Stylish

* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/2108/)
* [Chrome](https://chrome.google.com/extensions/detail/fjnbnpbmkenffdnngjfgmeleoegfcffe)
* [Opera](https://addons.opera.com/en/extensions/details/stylish/)
* [Safari](http://sobolev.us/stylish/)
* [Firefox Mobile](https://addons.mozilla.org/en-US/firefox/addon/2108/)

The style can usually be installed automatically from userstyles.org, with Safari possibly being an exception, where you install the Style by using the 'S' button and searching for `StackOverflow Dark`. Manual installation is also possible, as described below.

## Automatic installation from userstyles.org

![selections](http://stylishthemes.github.io/StackOverflow-Dark/images/wiki/userstyles-options.png)

* Go to https://userstyles.org/styles/35345/ to find the Stack Overflow-Dark style.
* Below the description, click on the "Advanced Style Settings" button to reveal the settings and make your desired customizations:
  * Select a syntax highlighting theme. You can [preview some of the styles here](http://jmblog.github.io/color-themes-for-google-code-prettify/) (dark styles only).
  * Pick a base color scheme. Essentially all the links and highlighted panels on Stack Overflow will use this selected color.
  * Choose to include a background image
    * Use the default (this adds a base64 encoded image).
    * Provide a link to your own. Please see the [[Image]] wiki page for more details on how to do this to get around the Content Security Policy.
    * Or, upload an image (this converts the image into a base64 encoded code).
  * Choose how to apply the background image:
    * Tiled, or to fit the window (uses `background: cover`).
    * Attachment: fix or scrolled.
  * Pick a code tab size to be applied to all pre code blocks (only seen if tabs are used).
* Click the "Install Style" button below the screenshot.

## Manual installation

* Manual installation varies between browsers as described below.
* To build a custom style package, refer to the [[Build]] section.
* To manually edit the style and add cusomizations, refer to the [[Editing]] page for detailed instructions.

### Firefox

* In the browser, open the User Styles option page:
  * Either click on the Stylish icon.
  * Or, open the Firefox menu, click on Add-ons, then choose the "User Styles" tab.
* The "Install From URLs..." button can be used:
  * It installs the style directly from userstyles.org (using default settings).
  * Enter `https://userstyles.org/styles/35345/stackoverflow-dark`.
* Or, use the "Write New Style" button to open a new window:
  * Name the Style, "StackOverflow-Dark" or whatever you desire.
  * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd> then <kbd>Ctrl</kbd>+<kbd>C</kbd>) the default or (Grunt or manually) modified style, then paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space below the Style Name.
  * Check for Errors, Preview or Save.
  * Finally, open your favorite StackExchange site and enjoy happy retinas!

### Chrome and modern Opera

* Further style editing:
  * If you used Grunt, and set the `"webkit"` option to `true`, no further editing is needed.
  * Because webkit does not use `@-moz-document`, if not already done in the editing step, you will need to remove the entire first line of css

      ```css
      @-moz-document regexp("^https?://((gist|guides|help|status|developer)\.)?github\.com((?!generated_pages\/preview).)*$"), domain("render.githubusercontent.com") {
      ```

  * This will leave the comment at the top `/*! Stack Overflow Dark Theme...` of the style.
  * Now remove the closing bracket `}` from the end of the file.
* In the browser, open the User Styles option page.
  * Click on the Stylish icon, then choose "Manage installed styles".
  * Or, open the browser options, find the Extensions page ("More Tools" &gt; "Extensions" in Chrome) and choose Stylish options.
* Click on the "Write new style" button:
  * Name the Style, "StackOverflow-Dark" or whatever you desire.
  * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd> then <kbd>Ctrl</kbd>+<kbd>C</kbd>) the default or (Grunt or manually) modified style, then paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space next to the Style Name.
  * Now you'll need to update the "Applies to" section:
    * Select "URLs matching the regexp", then enter the following into the input next to it.

       ```js
       ^https?://((gist|guides|help|status|developer).)?github.com((?!generated_pages/preview).)*$
       ```

    * Click "Add".
    * Select "URLs on the domain", then enter

       ```js
       render.githubusercontent.com
       ```

    * If you are using an Enterprise version, then click "Add" again and enter the url of your site.
  * Finally, open your favorite StackExchange site and enjoy happy retinas!
