# v2.6.13
## 12/07/2026

1. [](#improved)
    * The skeleton package gets its plugins and themes from their main branches, as Grav and Trilby Media renamed master to main, and the 1.7 package builds with Grav 1.7.53.12
    * Section 2's learning objectives stay a separate paragraph when the guide is moved to Docsify
    * README: the converters' new addresses, and the bridge is now the Grav Docsify Bridge

# v2.6.12
## 11/16/2026

1. [](#improved)
    * Description (as shown on getgrav.org) names its twin, Open Course Space, in matching wording
    * New screenshot.jpg, showing the example guide's home page as it looks now
    * README: which features load from other sites (Font Awesome from cdnjs in the Grav 2 version, Embedly cards)
    * README: new screenshots in Quark 2's look, in light and dark mode
    * README: tagline matches Open Course Space's ("An open home for one guide or many…")

# v2.6.11
## 11/16/2026

1. [](#improved)
    * Named Open Publishing Space (was Open Publishing Space 2), to match its twin, Open Course Space – addresses and settings are unchanged

# v2.6.10
## 11/16/2026

1. [](#improved)
    * Getting Started: how the home page works, a step for the Guides welcome text, and links that open the pages and settings it mentions
    * Removed `config/versions.yaml`, which Grav writes itself on install

# v2.6.9
## 11/13/2026

1. [](#improved)
    * The Guides page is now the home page, with a card for each guide – turning on the Sample Guide adds a second card, and with just one guide the logo goes straight to it (Quark 2 Open Publishing 1.2.5)
    * Getting Started, README and Read Me page: the Guides page as the home page, and Hide from Menu for each new guide

# v2.6.8
## 11/13/2026

1. [](#improved)
    * Getting Started in Admin: how editing works, naming the site and adding a logo, a step for the guide's cover, and Admin's own Add Page and Copy page instead of copying folders
    * Sample Guide: a starting point for your own guide, with the same page types and settings as Open Education Essentials, and writing prompts on its pages in place of placeholder text

# v2.6.7
## 11/13/2026

1. [](#improved)
    * README and Read Me page: how to give a guide its own address (such as a subdomain for a talk or class), with Grav's environment configuration
    * Standard Page and Read Me examples: a visible page title (a `#` heading), so each page has one main heading for screen readers
    * Getting Started in the Admin 2 sidebar (Grav 2 package, with the Admin2 Site ReadMe plugin): the first steps to make the example guide your own, add another guide and remove what you don't need
    * README: Removing the Examples

# v2.6.6
## 11/09/2026

1. [](#improved)
    * Includes Quark Open Publishing 3.5.1 and Quark 2 Open Publishing 1.1.1: footnotes on guide pages, glossaries, and figures and tables numbered by section
    * README: guide footnotes, glossaries and the Number Figures and Tables setting, and what a converted Pressbooks book brings (footnotes, table captions and its glossary)

# v2.6.5
## 10/29/2026

1. [](#improved)
    * Includes the LaTeX Math and Mermaid plugins, now on getgrav.org, so the formula and flowchart examples work in a new site

# v2.6.4
## 10/28/2026

1. [](#improved)
    * Getting Started with OER page: a flowchart for choosing between adopting, adapting or creating OER, drawn with the Mermaid plugin
    * Maintaining an Open Reader page: a Correcting a Formula example, showing a reader's fix to a formula as a one-line change, drawn with the LaTeX Math plugin
    * Example guide: a Side Box under the side list on every page, inviting readers to reuse the guide under its CC BY 4.0 license (Quark 2 Open Publishing 1.0.3 or Quark Open Publishing 3.4.24)
    * Footer: the links to hibbittsdesign.org and Grav use https (the http address for hibbittsdesign.org doesn't load)
2. [](#bugfix)
    * My Theme: a leftover Quark 2 Open Publishing folder without Quark 2 no longer stops the site – My Theme then uses Quark Open Publishing

# v2.6.3
## 10/22/2026

1. [](#improved)
    * Update to Quark 2 Open Publishing 1.0.0 (Grav 2), the theme's first stable release, with a README section on updating from an earlier version
    * Grav's cache is on by default, so pages load faster; Grav still notices edited pages straight away (existing sites can turn it on in Configuration → System → Caching)
    * README and Read Me page: taking a guide offline (moving its folder out of user/pages, as unpublishing its home page leaves its pages reachable at their addresses)
    * README: Site Setup in its own sections, with short how-tos and a table of each guide's settings

# v2.6.2
## 10/18/2026

1. [](#improved)
    * Update to Quark Open Publishing 3.4.20 (Grav 1.7) and Quark 2 Open Publishing 0.9.65 (Grav 2): complete French and German translations
    * Open Education Essentials: section pages' headings no longer repeat the names of their own pages, so the side list doesn't show a page's heading and a page with the same name (for example LMS Embedding) one under the other

# v2.6.1
## 10/18/2026

1. [](#improved)
    * Update to Quark Open Publishing 3.4.19 (Grav 1.7) and Quark 2 Open Publishing 0.9.64 (Grav 2): a Hide from Menu setting, so a guide can stay on the Guides page without a menu item, plus the reader improvements since (the / key for search, the section you're reading marked in the side list, Keep My Place returning to that section, a Previous/Next bar on phones, and tapping an image to see it larger)
    * Guides page, Read Me page and README: using the Guides page as the home page, with each guide's Hide from Menu setting keeping the guides out of the menu
    * Read Me page: the embedding example describes the demo's home page, whichever page that is
    * README: importing a Pressbooks book now offers a clear choice – the book as the only guide, or alongside other guides on the Guides page – and drops the Previous/Next tip, as top and bottom is now the default
    * README and Read Me page: a link to the new multi-guide demo
    * Open Education Essentials: a Creative Commons license chart, with its attribution as a caption, on the Creative Commons Licenses page (it can be tapped or clicked to see it larger)

# v2.6.0
## 10/17/2026

1. [](#new)
    * Example Guides page (a Guides List page, with a card for each guide) and Sample Guide (a second guide, with placeholder sections), both unpublished – publish them to see a site with more than one guide
1. [](#improved)
    * Update to Quark Open Publishing 3.4.12 (Grav 1.7) and Quark 2 Open Publishing 0.9.57 (Grav 2): a Guides List page type, [hideifembedded] and [showifembedded] shortcodes, a [badge] shortcode and page badges, "On this page" sections in the side list (with the Page TOC plugin), and search that leaves out pages inside an unpublished page
    * README and Read Me page: more than one guide, with the Guides page and Sample Guide

# v2.5.3
## 10/16/2026

1. [](#improved)
    * Update to Quark Open Publishing 3.4.11 (Grav 1.7) and Quark 2 Open Publishing 0.9.55 (Grav 2): arrow keys to move between guide pages (handy when presenting), a [topics] shortcode for an A–Z topics index, image captions from an italic line under an image, a Cover Image Alt Text setting, and image heights that keep an image and its text on screen together; Quark Open Publishing also gains a "Skip to content" link

# v2.5.2
## 10/15/2026

1. [](#improved)
    * Update to Quark Open Publishing 3.4.8 (Grav 1.7) and Quark 2 Open Publishing 0.9.53 (Grav 2): print styles, a full text link for guides (Grav 2), and embedded pages without site navigation, including blog posts and pages that redirect
    * README: every callout shortcode is listed, and the full text link for guides is described (Grav 2 version)
    * Sample pages: the blog, Standard Page and the unpublished examples are now numbered 15–19, so a converted Pressbooks book (numbered 10.) appears right after the sample guide, and 02–09 are free for new pages; the hidden Search page has no number

# v2.5.1
## 10/11/2026

1. [](#improved)
    * README: shorter Pressbooks steps, choosing Grav Open Publishing Space as the converter's destination

# v2.5.0
## 10/09/2026

1. [](#improved)
    * Sample pages: the Custom Page Types example is removed, and Read Me is now 20.readme, leaving 08–19 free for new pages, so a converted Pressbooks book (numbered 10.) fits in without renaming
    * No "Setup Git Sync" link is shown before Git Sync is connected to a repository; the Read Me page and README say where to set it up in the Admin Panel (its own menu item in Grav 2, or Plugins → Git Sync in Grav 1.7)
    * README: the Pressbooks Converter steps use its new name and address
    * Update to Quark Open Publishing 3.4.1 (Grav 1.7) and Quark 2 Open Publishing 0.9.46 (Grav 2)
    * README: how to fix "template not found" on guide pages when moving an existing site to Quark 2 Open Publishing
    * The Read Me page describes the "This page as Markdown" link
    * The home page introduces Grav Open Publishing Space and its theme, with the sample guide as an example

# v2.4.0
## 10/09/2026

1. [](#new)
    * The "This page as Markdown (.md)" link is on by default, below the page content (Grav 2 version)
1. [](#improved)
    * Include the Copy as Markdown Button plugin, turned off (turn it on in Plugins for a copy button on pages)
    * My Theme 2.0.0
    * Update to Quark 2 Open Publishing 0.9.45 (Grav 2 version) and Quark Open Publishing 3.4.0 (Grav 1.7 version)
    * Update README

# v2.3.2
## 10/08/2026

1. [](#improved)
    * Describe Open Publishing Space as an open guide or book site, with a blog and almost any other Grav page alongside it
    * Heading Weight setting in My Theme, with lighter headings (Quark 2 Open Publishing)
    * Update to Quark 2 Open Publishing 0.9.44 (Grav 2 version) and Quark Open Publishing 3.3.7 (Grav 1.7 version)
    * Update README

# v2.3.1
## 10/06/2026

1. [](#improved)
    * Updated screenshot.

# v2.3.0
## 10/06/2026

1. [](#new)
    * The Grav 2 version now uses the Quark 2 Open Publishing theme; the Grav 1.7 version keeps Quark Open Publishing
1. [](#improved)
    * My Theme works with either theme, and shows the settings of the theme that's installed
    * Accessible heading levels in the Open Education Essentials guide
    * The Open Education Essentials guide uses Section Page sub-pages, as in Helios Open Reader
    * Update to Quark 2 Open Publishing 0.9.41 (Grav 2 version) and Quark Open Publishing 3.3.4 (Grav 1.7 version)
    * Update README

# v2.2.0
## 10/04/2026

1. [](#improved)
    * Open Education Essentials guide now has its own cover image and a small cover, so its section cards show right away
    * Lighter introduction on the guide's home page, with more about the guide below the section cards
    * Update to Quark Open Publishing 3.2.0
    * Update README

# v2.1.0
## 10/04/2026

1. [](#new)
    * Make the Open Education Essentials guide the homepage, grouped into two parts – the same guide as in the Helios Open Reader demo
    * Add GitHub Markdown Alerts plugin 1.1.1 to the Grav 1.7 package
1. [](#improved)
    * Update to Quark Open Publishing 3.1.0
    * Unpublish the Modular Page Inject, Multi-Section Page and Custom Page Types examples, rather than hiding them from the menu
    * Update README

# v2.0.0
## 10/04/2026

1. [](#new)
    * Add Multi-Page Content demo, using the new Section List page type
    * Add search with the SimpleSearch plugin
    * Add GitHub Markdown Alerts plugin (Grav 2)
1. [](#improved)
    * Update to Quark Open Publishing 3.0.2
    * Turn on larger text on phones
    * Hide the earlier Multi-Section Page and the Search page from the menu
    * Rename "Open Publishing (Blogging) Space" to "Open Publishing Space"
    * Update README for multi-page content and search
    * Point documentation links to the README on GitHub
    * Use Grav's default jQuery 3

# v1.10.0
## 10/02/2026

1. [](#new)
    * 2026 Refresh: add Dark Mode option (Off, On, Auto) to the inherited theme, default Off
1. [](#improved)
    * Rewrite README in streamlined style with homepage and interior page screenshots
    * Point documentation link to the README

# v1.9.0
## 10/01/2026

1. [](#improved)
    * Remove Custom Presentation Link Text option from inherited theme, as legacy Presentation plugin support has been removed
    * Remove unused Add Presentation Admin page blueprint and Presentation plugin configuration
    * Remove legacy NextGen Editor configuration and README mention

# v1.8.2
## 08/24/2026

1. [](#new)
    * Update default skeleton download to Grav 2.0

1. [](#improved)
    * Add 1.7|2.0 compatibility flags to default inherited theme

# v1.8.1
## 05/19/2026

1. [](#improved)
    * Streamlined dependencies to improve Grav 2 compatibility
    * Restore Grav 1.7 Custom Admin plugin (Customadmin Grav2 no longer needed)

# v1.8.0
## 04/22/2026

1. [](#improved)
    * Streamlined dependencies to improve Grav 2 compatibility
    * Updated Customadmin plugin to custom Customadmin Grav2 with Admin2 (Grav 2) CSS and JS support, maintaining full backward compatibility with Admin1

# v1.7.9
## 03/26/2026

1. [](#improved)
    * Updated to Grav 1.7.49.5

# v1.7.8
## 08/31/2025

1. [](#improved)
    * Changed skeleton author information to HibbittsDesign.org
    * Updated example demo pages

# v1.7.7
## 07/17/2024

1. [](#improved)
    * Updated to Grav 1.7.46

# v1.7.6
## 10/12/2023

1. [](#improved)
    * Updated to Grav 1.7.43

1. [](#bugfix)   
    * Removed example Twitter(X) in sidebar

# v1.7.5
## 07/05/2023

1. [](#improved)
    * Updated to Grav 1.7.42.1

# v1.7.4
## 10/14/2022

1. [](#improved)
    * Updated to Grav 1.7.37.1

# v1.7.3
## 07/06/2022

1. [](#improved)
    * Updated to Grav 1.7.34

# v1.7.2
## 02/15/2022

1. [](#improved)
    * Updated to Grav 1.7.30

# v1.7.1
## 09/27/2021

1. [](#improved)
    * Updated to Quark Open Publishing v2.3.0

# v1.7.0
## 09/27/2021

1. [](#improved)
    * Updated to Quark Open Publishing v2.2.9

# v1.6.9
## 09/26/2021

1. [](#improved)
    * Updated to Grav 1.7.22

# v1.6.8
## 04/19/2021

1. [](#improved)
    * Updated to Grav 1.7.12

# v1.6.7
## 03/21/2021

1. [](#improved)
    * Updated example demo pages

# v1.6.6
## 01/31/2021

1. [](#improved)
    * Updated Admin Panel blueprints for Grav 1.7
    * Updated Admin Panel bar dropdown menu items

# v1.6.5
## 01/20/2021

1. [](#improved)
    * Updated to Grav 1.7.1

# v1.6.4
## 07/03/2020

1. [](#improved)
    * Updated example demo pages
1. [](#bugfix)
    * Removed old Google font option for Grav 1.7 upgrade compatibility

# v1.6.3
## 02/19/2020

1. [](#bugfix)
    * Removed deprecated GitSync config variable

# v1.6.2
## 02/13/2020

1. [](#improved)
    * Updated example demo pages

# v1.6.1
## 01/21/2020

1. [](#improved)
    * Added new `filter` taxonomy item to site config
    * Updated example demo pages

# v1.6.0
## 12/17/2019

1. [](#improved)
    * Moved 'Add Presentation' command to Admin Panel 'Add' dropdown menu

# v1.5.9
## 10/17/2019

1. [](#improved)
    * Removed MyTheme option to hide homepage in menubar (set the 'visible' option to 'false' on homepage for same functionality)

# v1.5.8
## 10/06/2019

1. [](#improved)
    * Grav 1.7 Flex Pages ready

# v1.5.7
## 10/04/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.6
## 06/23/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.5
## 06/10/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.4
## 06/03/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.3
## 05/10/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.2
## 05/04/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.1
## 04/27/2019

1. [](#improved)
    * Updated example demo pages

# v1.5.0
## 04/11/2019

1. [](#new)
    * Enhanced support for the Presentation Plugin (thanks @OleVik)
    * Updated default demo pages

# v1.3.9
## 02/03/2019

1. [](#new)
    * Added support for 'visible' option setting in Section-type pages. For existing Section-type pages, ensure that any current 'visible: false' values are removed for those pages to be included.
    * Added Theme option to show/hide menubar dropdowns
1. [](#improved)
    * Updated example demo pages

# v1.3.8
## 01/07/2019

1. [](#bugfix)
    * Restored correct default settings for Archives Plugin

# v1.3.7
## 12/30/2018

1. [](#improved)
    * Updated MyTheme default settings

# v1.3.6
## 12/16/2018

1. [](#improved)
    * Added choice of parent page for "Add Blog Item" Admin Panel dialog

# v1.3.5
## 12/16/2018

1. [](#improved)
    * Better support for multiple blogs (including Featured Posts, Popular Tags and default settings for the Archives Plugin)

# v1.3.4
## 12/12/2018

1. [](#improved)
    * Updated example demo pages

# v1.3.3
## 11/09/2018

1. [](#improved)
    * Updated example demo pages

# v1.3.2
## 10/19/2018

1. [](#improved)
    * Restored skeleton display name from Open Blogging Space to Open Publishing Space
    * Updated skeleton screenshot
    * Updated example demo pages

# v1.3.1
## 10/17/2018

1. [](#improved)
    * Includes Git Sync 2.0 Plugin

# v1.3.0
## 10/10/2018

1. [](#improved)
    * Testing changing skeleton display name from Open Publishing Space to Open Blogging Space
    * Updated skeleton screenshot
    * Updated example demo pages

# v1.2.9
## 10/07/2018

1. [](#improved)
    * Updated example demo pages, including section-type page

# v1.2.8
## 08/23/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.7
## 08/21/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.6
## 08/18/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.5
## 08/06/2018

1. [](#improved)
    * Updated skeleton screenshot

# v1.2.4
## 08/01/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.3
## 07/31/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.2
## 07/13/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.1
## 07/02/2018

1. [](#improved)
    * Updated example demo pages

# v1.2.0
## 06/12/2018

1. [](#improved)
    * Updated example demo pages

# v1.1.9
## 06/10/2018

1. [](#improved)
    * Updated default ReadMe page

# v1.1.8
## 04/29/2018

1. [](#improved)
    * Updated example demo pages

# v1.1.7
## 04/28/2018

1. [](#improved)
    * Changed default theme to Quark Open Publishing
    * Updated example demo pages for default Quark Open Publishing theme
    * Updated default ReadMe page

# v1.1.6
## 03/16/2018

1. [](#improved)
    * Updated example demo pages
    * Changed skeleton author information to Hibbitts Design

# v1.1.5
## 03/12/2018

1. [](#improved)
    * Includes Grav 1.41 and Admin Panel 1.71, with Font Awesome selected by default for solid icons at 1rem font size

# v1.1.4
## 03/09/2018

1. [](improved)
    * Included most recent Open Publishing Space theme

# v1.1.3
## 02/23/2018

1. [](#new)
    * Added optional Admin Panel config for creating new pages with Route choice
1. [](improved)
    * Updated example demo pages

# v1.1.2
## 01/23/2018

1. [](#new)
    * Added default content for pages created using Admin Panel button bar
1. [](improved)
    * Further adjustments to Admin Panel button bar labels and descriptive text

# v1.1.1
## 01/22/2018

1. [](improved)
    * Revised Admin Panel button bar label to "Add Blog Item"

# v1.1.0
## 01/21/2018

1. [](#new)
    * Added experimental "Add Standard Page" and "Add Homepage Blog Item" buttons in Admin Panel
1. [](#improved)
    * Updated example demo pages

# v1.0.9
## 01/16/2018

1. [](#improved)
    * Updated default Blog page settings

# v1.0.8
## 01/11/2018

1. [](#new)
    * Added experimental support for new 'summaryonly' URL flag to only display summary on blog posts
    * Added experimental support for new 'hidepagetitle' URL flag to hide page title
    * Added Auto Date plugin as dependency
    * Added support for opening links in top window

# v1.0.7
## 12/19/2017

1. [](#new)
    * Added MediaPicker functionality for (blog) item header images
1. [](#improved)
    * Updated example demo pages

# v1.0.6
## 11/23/2017

1. [](#new)
    * Added example 'Twitter Feed' page for use with included Page Inject plugin
    * Added example 'Embed.ly Card' page for use with included Page Inject plugin
    * Added support for modular page content to be displayed above blog entry list
    * Added example 'highlight-item' page in '_demo' pages folder for use with included Page Inject plugin
    * Added example 'reminders' page in '_demo' pages folder for use with included Page Inject plugin
    * Added support for blog header image credit storage in external meta file
1. [](#improved)
    * Updated embed.ly card page template and blueprint with alignment option
    * Revised name of sidebar folder from 'sidebar-markdown-widget' to 'sidebar'

# v1.0.5
## 10/25/2017

1. [](#improved)
    * Improved display of Git Sync links within pages
    * Improved footer display when displaying Git Sync link
    * Improved default handling after initial installation of theme

# v1.0.4
## 10/23/2017

1. [](#new)
    * Further streamlined Git Sync setup step by automating 'Edit in Git' tree URL calculation

# v1.0.3
## 10/16/2017

1. [](#new)
    * Added Markdown-based Footer page

# v1.0.2
## 10/11/2017

1. [](#new)
    * Added support for blog post title icons (default and per page)
1. [](#bugfix)
    * 'featured' posts are now only displayed on their parent blog page (to support multiple blogs on one site)
    * Fixed incorrect position of image credit in very wide Browser windows

# v1.0.1
## 10/09/2017

1. [](#improved)
    * Adjusted position of Alternative Text field in Blueprint
1. [](#bugfix)
    * Fixed incorrect position of image credit in very wide Browser windows
    * Changed page header option name from `hidefrompostlist` to `hide_from_post_list`

# v1.0.0
## 10/06/2017

1. [](#new)
    * Added support for image alt text on blog post image headers
    * Added support for image captions on blog post image headers
    * Added page header option to hide posts from blog index

# v0.9.4
## 09/22/2017

1. [](#improved)
    * Improved global handling of 'chromeless' display mode for embedded pages (thanks Ricardo)
    * Changed default Admin Panel widgets to Maintenance, Statistics and Page Updates (to make Page Updates more immediately visible) and removed Content Padding

# v0.9.3
## 09/22/2017

1. [](#improved)
    * Updated included Antimatter Open Publishing theme

# v0.9.2
## 08/30/2017

1. [](#new)
    * Added OER Schema plugin as skeleton dependency
    * Added TNTSearch plugin as skeleton dependency

# v0.9.1
## 08/22/2017

1. [](#improved)
    * Updated example pages
    * Updated included Antimatter Open Publishing theme

# v0.9.0
## 08/17/2017

1. [](#new)
    * ChangeLog started...
