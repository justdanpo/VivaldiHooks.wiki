- [autocomplete-domain.js](#autocomplete-domainjs)
- [bookmarks-button.js](#bookmarks-buttonjs)
- [cookiepassword-highlight.css](#cookiepassword-highlightcss)
- [create-tab-with-middle-click.css](#create-tab-with-middle-clickcss)
- [ctrl-middleclick-reset-zoom.js](#ctrl-middleclick-reset-zoomjs)
- [dev-dumpVivaldi.js](#dev-dumpVivaldijs)
- [disable-VB-25302.js](#disable-VB-25302js)
- [download-tab.js](#download-tabjs)
- [fix-graveaccent-hotkey.js](#fix-graveaccent-hotkeyjs)
- [focused-window-title-color.css](#focused-window-title-colorcss)
- [go-button.js](#go-buttonjs)
- [jdhooks-startup-settings.js](#jdhooks-startup-settingsjs)
- [loading.js](#loadingjs)
- [move-window-buttons-maximized.js](#move-window-buttons-maximizedjs)
- [multiline-tabs.css](#multiline-tabscss)
- [newtab-middleclick-pasteandgo.js](#newtab-middleclick-pasteandgojs)
- [panel-floating-toggle.js](#panel-floating-togglejs)
- [panel-right-toggle-button.js](#panel-right-toggle-buttonjs)
- [progress-contrast.js](#progress-contrastjs)
- [qc-close-tab.js](#qc-close-tabjs)
- [small-vert-pinned-tabs.js](#small-vert-pinned-tabsjs)
- [speeddial-downloads.js](#speeddial-downloadsjs)
- [speeddial-shortcuts.js](#speeddial-shortcutsjs)
- [speeddial-spacing.js](#speeddial-spacingjs)
- [statusbar-at-the-top.css](#statusbar-at-the-topcss)
- [tab-scroll-to-top.js](#tab-scroll-to-topjs)
- [tab-size.js](#tab-sizejs)
- [tabspacing.css](#tabspacingcss)
- [tabstrip-dragndrop-text.js](#tabstrip-dragndrop-textjs)
- [treeview-spacing.js](#treeview-spacingjs)
- [unicode-url.js](#unicode-urljs)
- [window-panel-tab-switched-actions.js](#window-panel-tab-switched-actionsjs)
- [zoom-control-wheel.js](#zoom-control-wheeljs)
# autocomplete-domain.js
Addressfield autocomplete suggests domain first

![autocomplete-domain.js.png](images/hooks/autocomplete-domain.js.png)

# bookmarks-button.js
Bookmarks button in front of the address field or right click on "bookmarked" icon in the address field (depending on settings) to open bookmarks menu.

Separate button is hidden when Horizontal Main Menu enabled.

![bookmarks-button.js.png](images/hooks/bookmarks-button.js.png)

# cookiepassword-highlight.css
Cookies list highlightings adapted for deletion

![cookiepassword-highlight.css.png](images/hooks/cookiepassword-highlight.css.png)

# create-tab-with-middle-click.css
Middle click on a free space of the tab bar to create a new tab

# ctrl-middleclick-reset-zoom.js
Ctrl+middleclick on a webpage to reset zoom

# dev-dumpVivaldi.js
For hooks developers. See [Howto-dev](Howto-dev#modules)

# disable-VB-25302.js
Disables annying feature "Populate Find in Page dialog with current page text selection" (VB-25302)

![disable-VB-25302.js.png](images/hooks/disable-VB-25302.js.png)

# download-tab.js
Open download tab instead of side panel. Depends on "Open Download Panel Automatically" option.

![download-tab.js.png](images/hooks/download-tab.js.png)

# fix-graveaccent-hotkey.js
Make button `` `/~`` work in hotkeys

# focused-window-title-color.css
Different title colors for active/inactive windows

![focused-window-title-color.css.png](images/hooks/focused-window-title-color.css.png)

# go-button.js
Buttons allowing to open url/search via mouse

![go-button.js.png](images/hooks/go-button.js.png)

# jdhooks-startup-settings.js
Enable/disable hooks in Vivaldi settings. You have to restart Vivaldi to apply changes.

![jdhooks-startup-settings.js.png](images/hooks/jdhooks-startup-settings.js.png)

# loading.js
Fixes some loading progress indicator issues (i.e. delayed display)

# move-window-buttons-maximized.js
Removes window title of maximized window and moves window header's buttons to the address bar when tabbar is not at the top

![move-window-buttons-maximized.js.png](images/hooks/move-window-buttons-maximized.js.png)

# multiline-tabs.css
Multiline tabs. It's better to place tabbar at the bottom.

![multiline-tabs.css.png](images/hooks/multiline-tabs.css.png)

# newtab-middleclick-pasteandgo.js
Middle click on "+" button to Paste And Go

# panel-floating-toggle.js
"Floating Panel" toggle button at the side panel

![panel-floating-toggle.js.png](images/hooks/panel-floating-toggle.js.png)

# panel-right-toggle-button.js
Moves Panel Toggle button to the right when Panel Position is set to "Right Side"

![panel-right-toggle-button.js.png](images/hooks/panel-right-toggle-button.js.png)

# progress-contrast.js
Window colors taken from a webpage sometimes make progressbar invisible. The hook fixes that.

# qc-close-tab.js
Close tab button in QuickCommands (F2). Shift+Delete also works.

![qc-close-tab.js.png](images/hooks/qc-close-tab.js.png)

# small-vert-pinned-tabs.js
Small pinned tabs in vertical tab bar

![small-vert-pinned-tabs.js.png](images/hooks/small-vert-pinned-tabs.js.png)

# speeddial-downloads.js
"Downloads" section in Speed Dial

![speeddial-downloads.js.png](images/hooks/speeddial-downloads.js.png)

# speeddial-shortcuts.js
Keyboard shortcuts for the first 9 SpeedDial items

![speeddial-shortcuts.js.png](images/hooks/speeddial-shortcuts.js.png)

# speeddial-spacing.js
Configurable Speed Dial items geometry

![speeddial-spacing.js.png](images/hooks/speeddial-spacing.js.png)

# statusbar-at-the-top.css
Moves statusbar to the top

![statusbar-at-the-top.css.png](images/hooks/statusbar-at-the-top.css.png)

# tab-scroll-to-top.js
Click active tab to scroll to the top, click again to restore scroll position. Disable "Minimize Active Tab".

# tab-size.js
Configure tab sizes. Incompatible with [multiline-tabs.css](#multiline-tabscss)

![tab-size.js.png](images/hooks/tab-size.js.png)

# tabspacing.css
Removes extra spacing in some cases (native window, tabs at the bottom)

# tabstrip-dragndrop-text.js
Drag-n-drop text to tabstrip for search

# treeview-spacing.js
Configure tree views' item height

![treeview-spacing.js.png](images/hooks/treeview-spacing.js.png)

# unicode-url.js
National domains decoder

![unicode-url.js.png](images/hooks/unicode-url.js.png)

# window-panel-tab-switched-actions.js
Window panel actions on tab switch:
- auto expanding tab group containing current tab
- auto selection of current tab

Configurable.

# zoom-control-wheel.js
Mouse wheel over Zoom control to change zoom, middleclick to reset

