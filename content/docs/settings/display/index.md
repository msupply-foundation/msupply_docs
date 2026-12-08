+++
title = "Display Settings"
description = "Customise how the site looks for you"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The display settings section allows you to customise how the site looks. Some changes will only affect you, and others will be for all users of the site.

Let's explore what's possible...

## Viewing the display settings

To view the display settings, go to `Settings` in the lower section of the navigation panel:

![Location: nav](../images/admin_nav.png)

You will see the list of settings sections:

![Admin: collapsed](images/admin_collapsed.png)

You will see the `Display settings` at the top, click on this to view the options:

![Location: list](images/display_settings.png)

The `Custom theme` and `Custom logo` options are only shown to users with the `Access server administration` permission.

## Language

To change the language, click the current language next to `Language` and select from the list. Languages which are written right to left are marked `RTL`. The language selected will only affect you - each user can select the language which they want to view.

![Language](images/change_language.png)

The selected language will be used for everything you do on the site. If you reload the page, open a new tab, or come back to the site at a later date, then this language will be used. However if you view the site in a different browser (for example Firefox after changing the language in Chrome) you will need to select the language again.

## Custom logo

It is possible to use a custom logo for the site. The new logo will be shown for all users of the site, so take care! The logo shows in the left navigation and on the login screen. For example:

![Custom logo login](images/custom_logo_login.png)

![Custom logo login](images/custom_logo_nav.png)

The logo will need to be in the `svg` format. To update, simply

- enable the custom logo by clicking the `Custom logo` toggle switch
- copy the text of the .svg file and paste it into the text area
- click `Save`

To go back to the standard logo, turn the toggle switch off. This takes effect straight away, without saving.

![Edit custom logo](images/edit_logo.png)

## Custom theme

You can also configure a custom look for your site by using a custom theme. This is an advanced configuration feature and the changes you make here are shown to all users of the site so be careful!
To update the theme:

- enable the custom theme by clicking the `Custom theme` toggle switch
- the text area shows the saved theme or, if there isn't one, a one-line starting theme which sets the `brand` colour
- edit the theme and click `Save` to view the results

![Edit custom logo](images/edit_theme.png)

The theme sets the app's colours. Give a setting such as `brand` a hex colour, for example `{ "brand": "#0b6e99" }`: anything you leave out keeps its standard value, and separate `light` and `dark` blocks can set the colours for each mode. Hover over the information icon next to `Custom theme` for a reminder. To go back to the standard theme, turn the toggle switch off.

## Dark mode

Turn on the `Dark mode` toggle switch to show the site with a dark background. Like the language, this only affects you, on the device you are using.
