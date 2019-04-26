## File Menu Items

<details>
<summary>Show/Hide CSS</summary>

```css
menupopup:not([id="BMB_bookmarksPopup"]),#BMB_bookmarksPopup menupopup[placespopup=true] > hbox 
{
    background-color:#064e9d!important
}
```
</details>



# For Tab Center Redux(Z)
**Note:** _**Download [Tab Center Redux(Z) 0.6.0](https://addons.mozilla.org/en-US/firefox/addon/tab-center-redux/versions/0.6.0) ─ CSS displays improperly with later versions.**_
# Tab Center Redux tweaks

To add custom CSS, open the extension's preferences page by either:
- Clicking on the gear icon in the sidebar.
- Or navigating to `about:addons` then clicking on the *Tab Center Redux* `Options` button.

You will find the Custom CSS at the bottom of that page.

## Change styling of unread tabs [#283](https://github.com/eoger/tabcenter-redux/issues/283)

<details>
<summary>Show/Hide CSS</summary>

```css
.tab[notselectedsinceload="true"] {
  font-style: italic;
}
```
</details>

## Reduce the dimming of unloaded/discarded tabs

<details>
<summary>Show/Hide CSS</summary>

```css
.tab.discarded .tab-title {
    opacity: 0.65; /* default is 0.5 */
}
.tab.discarded .tab-meta-image {
    opacity: 0.6; /* default is 0.45 */
}
```
</details>

## Use reversed tab order [#202](https://github.com/eoger/tabcenter-redux/issues/202)

<details>
<summary>Show/Hide CSS</summary>

```css
#tablist {
  flex-direction: column-reverse;
  display: flex;
  flex: 0 0 auto;
}
.tab.pinned {
  order: 1;
}
```
</details>

## Reduce height of tabs in compact mode

<details>
<summary>Show/Hide CSS</summary>

```css
#tablist-wrapper.shrinked .tab:not(.pinned) {
  height: 29px !important;
}
```
</details>

## Add white outline around favicons (dark theme)

<details>
<summary>Show/Hide CSS</summary>

```css
body.dark-theme .tab .tab-icon {
  filter: url('data:image/svg+xml;,<svg xmlns="http://www.w3.org/2000/svg"><filter id="s"><feColorMatrix type="matrix" values="0 0 0 0 1 0 0 0 0 1 0 0 0 0 1 -0.2125 -0.7154 -0.0721 1 0" /><feMorphology operator="dilate" radius="1"/><feComponentTransfer><feFuncA type="gamma" offset="0" amplitude="1" exponent="2"/></feComponentTransfer><feGaussianBlur stdDeviation="0.5"/><feComposite in="SourceGraphic" operator="over"/></filter></svg>#s');
}
```
</details>

## Change colors of icon border + bg, thumbnail border + bg

![Demonstration of less-bright icon/border colors on a dark theme](https://i.imgur.com/ImHEnq8.png)

<details>
<summary>Show/Hide CSS</summary>

```css
/* color for icon border + transparent icon bg */
#tablist-wrapper:not(.shrinked) #tablist .tab-icon-wrapper,
#tablist-wrapper:not(.shrinked) #pinnedtablist:not(.compact){
  background-color: silver;
}

/* color for thumbnail border */
#tablist-wrapper:not(.shrinked) #tablist .tab-meta-image.has-thumbnail,
#tablist-wrapper:not(.shrinked) #pinnedtablist:not(.compact) .tab-meta-image.has-thumbnail {
    border: 2px solid silver;
}

/* color for thumbnail bg color */
#tablist-wrapper:not(.shrinked) #tablist .tab-meta-image,
#tablist-wrapper:not(.shrinked) #pinnedtablist:not(.compact) .tab-meta-image  {
  background-color: #38383D;
}
```
</details>

## Hide scrollbar

<details>
<summary>Show/Hide CSS</summary>

```css
#tablist-wrapper {
  scrollbar-width: none;
}
```
</details>

## Autohide scrollbar

<details>
<summary>Show/Hide CSS</summary>

```css
.tab {
  max-width: 100vw;
}
#tablist {
  margin-right: -19px; /* Value from KDE's Breeze theme; adjust as needed */
  transition: margin-right 0s 1s;
}
#tablist:hover {
  margin-right: 0px;
  transition: margin-right 0s 4s;
}
#tablist-wrapper {
  overflow-x: hidden;
}
```
</details>
<br/>

For Firefox 64 and ulterior, with no animation (hiding of scrollbar can’t be animated with `scrollbar-width`):
<details>
<summary>Show/Hide CSS</summary>

```css
#tablist {
  scrollbar-width: none;
}
#tablist:hover {
  scrollbar-width: auto;
}
```
</details>

## Move scrollbar to the left

<details>
<summary>Show/Hide CSS</summary>

```css
#tablist {
  direction: rtl;
}
.tab {
  direction: ltr;
}
```
</details>

## Make scrollbar thinner

<details>
<summary>Show/Hide CSS</summary>

```css
#tablist {
  scrollbar-width: thin;
}
```
</details>

## Hide tab close button [#363](https://github.com/eoger/tabcenter-redux/issues/363)

<details>
<summary>Show/Hide CSS</summary>

```css
/* Hide close button */
.tab-close {
  display: none;
}
/* Fix title gradient */
.tab:hover:not(.pinned) > .tab-title-wrapper {
  mask-image: linear-gradient(to left, transparent 0, black 2em);
}
```
</details>

## Hide tab loading burst

<details>
<summary>Show/Hide CSS</summary>

```css
.tab-loading-burst {
  display: none;
}
```
</details>

## Hide tab context menu items ([#93](https://github.com/eoger/tabcenter-redux/issues/93#issuecomment-412805164))
<details>
<summary>Show/Hide CSS</summary>

```css
.contextmenu li:nth-child(01), /* Reload Tab */
.contextmenu li:nth-child(02), /* Mute Tab */
.contextmenu li:nth-child(04), /* Pin Tab */
.contextmenu li:nth-child(05), /* Duplicate Tab */
.contextmenu li:nth-child(06), /* Move to New Window */
.contextmenu li:nth-child(08), /* Reload All Tabs */
.contextmenu li:nth-child(09), /* Close Tabs Underneath */
.contextmenu li:nth-child(10), /* Close Other Tabs */
.contextmenu li:nth-child(12), /* Undo Close Tab */
.contextmenu li:nth-child(13) /* Close Tab */
{
display: none;
}
```
</details>

## Hide attention indicator on pinned tabs

<details>
<summary>Show/Hide CSS</summary>

```css
.tab.pinned.wants-attention {
  background-image: none !important;
}
```

</details>

## Hide muted audio icon (keeps it clickable, good for [Mute Sites by Default](https://github.com/abba23/mute-sites-by-default/issues/1))

<details>
<summary>Show/Hide CSS</summary>

```css
/* Hide in fullsize mode */
#tablist-wrapper .tab-icon-overlay.muted {
  opacity: .0;
}

/* Hide in compact mode */
#tablist-wrapper.shrinked .tab-icon-overlay.muted {
  opacity: .0;
}
```
</details>

## Hide top menu (New Tab/Search)

<details>
<summary>Show/Hide CSS</summary>

```css
#topmenu {
  display: none;
}
```
</details>

## Hide New Tab button

<details>
<summary>Show/Hide CSS</summary>

```css
#newtab {
  display: none;
}
```
</details>

## Hide New Tab button label

The button is still present, but is reduced to just the the plus icon.

<details>
<summary>Show/Hide CSS</summary>

```css
#newtab-label {
  display: none;
}
```
</details>

# [userChrome.css](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XUL/Tutorial/Modifying_the_Default_Skin) tweaks

To use the following tweaks, first:
1. Navigate to `about:support` and open your profile folder.
2. Create a file called `userChrome.css` in a directory called `chrome`.

You can then add your desired tweaks to the file.

## Hide the horizontal tab strip [#15](https://github.com/eoger/tabcenter-redux/issues/15)

### Step 1
Add the following CSS to your [userChrome.css](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XUL/Tutorial/Modifying_the_Default_Skin) file.
<details>
<summary>Show/Hide CSS</summary>

```css
#main-window:not([customizing]):not([tabsintitlebar="true"]) #TabsToolbar {
  visibility: collapse;
}
#navigator-toolbox {
  margin-top: 1px;
}
```
</details>

### Step 2
Navigate to [about:config](http://kb.mozillazine.org/About:config) and toggle `browser.tabs.drawInTitlebar` to `false`.

### Show tab strip if menu bar is visible

<details>
<summary>Show/Hide CSS</summary>

```css
#toolbar-menubar[inactive="true"] + #TabsToolbar {
  visibility: collapse !important;
}
```
</details>

## Hide sidebar with only one tab open

### Step 1

<details>
<summary>Show/Hide CSS</summary>

```css
#main-window[titlepreface^="[1] "] #sidebar-box[sidebarcommand="_0ad88674-2b41-4cfb-99e3-e206c74a0076_-sidebar-action"] {
  visibility: collapse;
}
```

</details>

### Step 2
Install the [Tab Count in Window Title](https://addons.mozilla.org/addon/tab-count-in-window-title/) extension.

## Hide sidebar header

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-box #sidebar-header {
  visibility: collapse;
}
```

</details>

### For Tab Center Redux only:

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-box[sidebarcommand="_0ad88674-2b41-4cfb-99e3-e206c74a0076_-sidebar-action"] #sidebar-header {
  visibility: collapse;
}
```

</details>

## Reduce height of sidebar header

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-box #sidebar-header * {
  margin-top: -3px !important;
  margin-bottom: -3px !important;
}
```
</details>

## Move sidebar header to the bottom

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-box {
  -moz-box-direction: reverse;
}
#sidebar-switcher-arrow {
  transform: rotate(180deg);
}
```
</details>

## Sidebar header improvements for dark theme [#244](https://github.com/eoger/tabcenter-redux/issues/244)

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-header {
  background: #0C0C0D;
  border-bottom: none !important;
}
#sidebar-splitter {
  border-right-color: #0C0C0D !important;
  border-left-color: #0C0C0D !important;
}
#sidebar-switcher-target,
#sidebar-close {
  filter: invert(100%);
}
```
</details>

## Set maximum width of the sidebar

<details>
<summary>Show/Hide CSS</summary>

```css
#sidebar-box {
  max-width: 192px;
}
```
</details>

## Floating auto-shrinking sidebar [#103](https://github.com/eoger/tabcenter-redux/issues/103) ([video preview](https://youtu.be/Y_rTY8tTAO8))

<details>
<summary>Show/Hide CSS</summary>

```css
/* Windows users might also want to consider setting
 * browser.tabs.drawInTitlebar to false in about:config
 */

#TabsToolbar {
  visibility: collapse !important;
}

#sidebar-box {
  overflow: hidden;
  min-width: 4vw;
  max-width: 4vw;
  position: fixed;
  transition: all 0.2s ease;
  border-right: 1px solid #ddd;
}

#sidebar-box:hover,
#sidebar-header,
#sidebar {
  min-width: 20vw !important;
  max-width: 20vw !important;
}

#sidebar-header,
#sidebar-splitter {
  display: none;
}

/*
 * ADJUST!
 * You need to subtract the height of the panels above sidebar: nav bar,
 * bokmarks bar, sidebar header, etc. -- whichever you have enabled.
 * 
 * 43px subtracted below is the height of the nav bar with default theme.
 * I don't have bookmarks bar enabled, and sidebar header is hidden with
 * CSS above, so this is all I need to do.
 * 
 * Compact nav bar height is 37px btw, if you use that.
 */
#sidebar {
  height: calc(100vh - 43px);
}

#sidebar-box:not([hidden]) ~ #appcontent {
  margin-left: 4vw;
}

#main-window[inFullscreen][inDOMFullscreen] #appcontent {
  margin-left: 0;
}

#main-window[inFullscreen] #sidebar {
  height: 100vh;
}
```
</details>

# Complete look'n'feels
## JZersche's zDark Theme
A dark theme with azure accents with autoshrinking sidebar showing just the favicons, hidden scrollbar. 
Mozilla Firefox 57.0b11 (Developer Edition)

**Visit [JZersche's zTCR Wiki Page](https://github.com/JZersche/mozilla-zdark-tcr/wiki/CSS-Tweaks-%E2%94%80-TCR-v0.6.0) for more information.**

**Note:** _**Use [Tab Center Redux 0.6.0](https://addons.mozilla.org/en-US/firefox/addon/tab-center-redux/versions/0.6.0) ─ CSS displays improperly with later versions.**_

This theme assumes that you use Firefox 57+ with the Dark theme enabled, 
In the Tab Center Redux's settings, Enable the dark theme, and set Compact to 'Always'.

**NEW UPDATE! | <b> Use the new userChrome.css here instead: <br> [NEW userChrome.css](https://pastebin.com/raw/vfAXxjfr) </b>**<br><br>
**Update 2019-4-26 | Tested and Working with Firefox Nightly 57.0b11 ─> 67.0b15**
**May work with older/newer versions also.**

### [Install](https://github.com/JZersche/mozilla-zdark-tcr/tree/modern)
[Flat](https://github.com/JZersche/mozilla-zdark-tcr/tree/flat) | 
[Modern](https://github.com/JZersche/mozilla-zdark-tcr/tree/modern) | 
[Modern (Large Tabs)](https://github.com/JZersche/mozilla-zdark-tcr/tree/Modern-(Large))

<br><a href="https://github.com/JZersche/mozilla-zdark-tcr/tree/flat" target="_blank" rel="noopener"><img src="https://i.imgur.com/ew9ZjNz.png" width="49%" /></a>
<a href="https://github.com/JZersche/mozilla-zdark-tcr/tree/modern" target="_blank" rel="nopener"><img src="https://i.imgur.com/cQfSbF4.png" width="49%" /></a>

Note: Close tabs by moving the cursor to the end of the tab and clicking. The close tab button is _hidden_.


## JZersche's Dark Context Menus
<details>
<summary>Show/Hide Info</summary>
Changes the Context Menus to match the Dark Theme.<br />
**2018-03-06 | Tested and Working with Firefox Developer Edition 60.0b1**

[Install (Opaque)](https://github.com/JZersche/mozilla-zdark-tcr/blob/master/Dark%20Context%20Menus.css)
 | [(Transparency)](https://github.com/JZersche/mozilla-zdark-tcr/blob/master/Dark%20Context%20Menus%20(Translucent).css) | [(Blue)](https://github.com/JZersche/mozilla-zdark-tcr/blob/master/Azure%20Context%20Menus%20(Blue).css) | [(RGB Easy Edit)](https://github.com/JZersche/mozilla-zdark-tcr/edit/master/RGB%20Context%20Menus.css)<br />
**_Use the RGB Version if you want to set your own colors._**

### Hide Right-Click Context Menu Icons
`#contentAreaContextMenu > :-moz-any(menuitem,menu) > .menu-iconic-left {visibility:hidden!important;}`
<br>Add this to your userChrome.css file.<br><br><b>Note: This only hides icons on the right-click menu.</b><br><br>
`--uc-light-bkgnd-color:#31363b;` ─ Determines Context Menu Background Color.
<br>Use #064e9d for Blue ─ Add 99 to the end for transparency.
<br>Use #31363b for Dark ─ Add 99 to the end for transparency.
<br><a href="#" target="_blank" rel="noopener"><img src="https://i.imgur.com/4qvQ8Pu.png" width="98%" /></a>
</details>