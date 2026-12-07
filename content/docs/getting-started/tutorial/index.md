+++
title = "Tutorial"
description = "Introductory tutorial for Open mSupply."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 20
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
+++

## Open mSupply Tutorial

This tutorial is designed to guide you through the basics of using Open mSupply.

## Logging in

1. For a start, you'll need to open your web browser. We like Firefox, but Chrome and its myriad children will also suffice.
2. Enter the web address (URL) of your mSupply server. In our case we're using https://demo-open.msupply.org - our test web site.
3. After pressing `enter` on your keyboard you'll be shown the login page

![login](images/log_in.png)

4. Enter your username and password and press `enter` on your keyboard, or click the `Log in` button. To check what you have typed, click the eye icon at the end of the `Password` field to show the password.

Below the `Log in` button there are two links:

- `Use old interface` opens the previous version of the Open mSupply interface
- The current language (`English` in the example above) lets you choose the language for the login page and the rest of Open mSupply

If everything is going well, you'll be taken into Open mSupply.
BUT if there was a problem, you'll see an error message, like this:

![login error](images/log_in_error.png)

The password field is cleared after a failed attempt. Try re-typing the username and password (note that both are case-sensitive).

If your user account has access to only one store, that store is opened for you when you log in. If you have access to more than one store, you'll be asked which store to open (see below), unless you have chosen to always open a particular store. You can change stores at any time after logging in (see the <a href="#footer">footer</a>).

### Store selection

If your user account has access to **more than one** store which is **enabled**, after successfully logging in you'll be shown the `Select a store` screen:

![store selection](images/store_selection.png)

Click a store to open it straight away. You can also use the up/down arrow keys to highlight a store and then press the `Enter` key.

If you have access to seven or more stores, there is also a `Search by name or code` box at the top. Type part of a store's name or code to shorten the list, then click the store or press `Enter`.

Your default store and the store you last used are shown at the top of the list, above `All stores`, with a badge to identify them:

- `Default` This is the store which is designated the _Default store_ for the <a href="https://docs.msupply.org.nz/admin:managing_users?s%5B%5D=default%20store#login_rights_tab">user in mSupply</a>
- `Last used` The store which was most recently logged into by this user

#### Always open the store I pick

This is the toggle at the bottom of the screen:

- **If you leave** `Always open the store I pick` **off**, the store selector will appear
  again the next time you log in, letting you pick a store each time

- **If you turn on** `Always open the store I pick` before selecting a store, your preference
  to skip the selector is saved for **your username**. The next time you log in with
  that same username, the store selector is skipped automatically and you go straight
  into the store chosen here.

To change the `Always open the store I pick` setting later, click the store name in the <a href="#footer">footer</a>. The same toggle is at the bottom of the `Select a store` window.

<div class="note">The preference is saved <b>per username</b> on the device/browser you are using. If two
people use the same computer with different usernames, each person's choice is
remembered independently – one person turning the toggle on does not affect the other.</div>

## Navigating around

The main menu is on the left side of the screen. On a large screen it is open by default, showing the name of each menu item. On a smaller screen it is closed by default, showing only the icons. On a very narrow screen the menu is hidden, and you open it with the menu button in the page header.

To open or close the menu, click the arrow button at the top right edge of the menu, next to the logo (shown as `«` when the menu is open). The menu stays open or closed, even after you reload the page, until you change it again. Clicking the logo takes you to the `Home` page.

If the menu is closed, hovering over (or tapping) a menu icon shows that item's name, or the list of pages in that section, so you can choose one without opening the whole menu.

![Main navigation](images/main_nav.png)

The menu is split into two groups. The upper group holds the areas you use day to day, such as `Home`, `Replenishment`, `Inventory`, `Distribution`, `Dispensary`, `Cold chain`, `Programs` and `Reports`. The lower group holds `Catalogue`, `Manage`, `Settings` and `Help`. Which items you see depends on your permissions and on how your store is set up. Synchronisation is not in the menu: it is shown in the <a href="#footer">footer</a>.

On some screens you'll see that the header shows a heading, such as `Internal Orders` in the example above. Clicking on a specific order then changes that heading to `Internal Orders / [the order number]`. You are able to click on the `Internal Orders` part to return to the list – or use the main navigation on the left.

### Keyboard shortcuts

There are keyboard shortcuts used throughout Open mSupply. Rather than remember them all, to get started you simply have to remember the combination `control (ctrl)`+`k` (Windows and Linux) or `cmd (⌘)`+`k` (Mac)

This will bring up the command window, no matter which page you are on:

![CommandK](images/cmd_k.png)

This lists the commands available to you, in alphabetical order, such as `Go to: Activities` to open that page. Where a command also has a keyboard shortcut, the shortcut is shown in brackets after its name. For example, pressing `Alt+D` (or `Option+D` on a Mac) on your keyboard will take you to the `Home` page (unless you are entering text into an input field!).

You can click on an item in the list using your mouse, or start typing to search the available commands. The search also finds close matches, so typing `sto` lists `Go to: Stock movements`, `Go to: Stocktakes` and `Go to: Stores` along with looser matches such as `Go to: Customer Requisitions`:

![CommandK](images/cmd_k_filtered.png)

You can then use the arrow keys on the keyboard to move up and down the list and press `Enter`/`Return` on the highlighted line.

There are also various places where specific keyboard shortcuts are available. An example is the tab control used in both Stocktakes and Inbound Shipments. Here you can use `control`+`1` to navigate to the first tab (Quantities) or `control`+`2` for the second tab (Pricing) etc. If you press `+` on your keyboard, you can add a new batch.

![Inbound tabs](images/is_edit_keyboard_shortcuts.png)

#### Discovering shortcuts as you go

You don't have to open the shortcut window to find out which shortcuts apply to the screen you are on. Press and hold the `Control (Ctrl)` or `Alt` key (`Option (⌥)` on a Mac) and a small badge appears next to every button that has a keyboard shortcut, showing the key combination that activates it – for example `Alt+N` to add a new record, `Alt+S` to save, or `Escape` to cancel.

Release the key and the badges disappear. This is a quick way to learn the shortcuts for the buttons in front of you.

![Keyboard shortcut indicator hint](images/shortcut-indicators.png)

#### Moving around tables with the keyboard

Lists and tables throughout Open mSupply can be navigated without the mouse:

- Use the `↓` and `↑` arrow keys to move the highlight down and up the rows. The highlighted row is shown with a shaded background.
- Press `Enter` to open the highlighted row – the same as clicking it.

## Footer

The bottom of the screen contains some useful information and is shown on every screen. On the left are the current store and the current user. On the right is the synchronisation status, for example the number of records waiting to be synchronised. Click the synchronisation status to start a synchronisation straight away, or click the arrow at the far right (`Sync details`) to see the synchronisation details. On a central server the footer is orange and also shows a `Central server` marker (see [Open mSupply Central Server](/docs/getting-started/central-server/)).

![Footer](images/footer.png)

Some users have access to more than one store. To change the store which is currently selected, simply click on the store name in the footer. This opens the `Select a store` window:

![Select store dialog showing a list of available stores](images/store_switcher.png)

The current store is at the top of the list, marked `Current`. Click another store to open it, or click `Cancel` to close the window without changing stores. The store name in the footer will be updated, and from now on all actions will be in the newly selected store. You can also turn the `Always open the store I pick` toggle on or off here (see [Store selection](#store-selection)).

You can view your user information by clicking on your username:

![Admin](images/admin_button.png)

This shows your name, username and email address. You can also log out from here by clicking `Logout`. You will be asked to confirm before you are logged out.

![User modal](images/user_modal.png)

To select another language, go to `Settings` in the main menu, open the `Display settings` section and click the current language next to `Language`. Choose a language from the list. The change applies straight away, without needing to save. Languages that are read from right to left are marked `RTL`. You can also choose the language on the login page.

![Footer](images/footer_select_language.png)

You can [view and edit your store properties](/docs/manage/facilities/#editing-your-store-properties) from the `Select a store` window too. Click the store name in the footer, then click `Edit this store` at the top of the window:

![Footer: store edit](images/footer_store_edit.png)

## Help!

If you get stuck at any time when using the site, click on the `Help` menu item, at the bottom of the main menu.

![Docs](images/help_nav.png)

Use the [Help](/docs/help/help) page to access the Open mSupply User Guide (where you are now!) The Help page is also where you can reach out to us with any feedback or support requests.
