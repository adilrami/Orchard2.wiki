# Support for attachments via IMessageChannel.

We should at least support sending attachments via the default ISmtpChannel. This would be a non-breaking change, hence good for 1.9.x

# More alternates for Layout Elements.

The only usable shape alternate for e.g. Projection Element is Elements.Projection.Detail which you can use to override all instances of the element. Now you can combine this with URL alternates, but you're out of luck if you want to override the shape template of multiple elements on the same page.

Apart from introducing some explicit technical name property for all elements (like it is for widgets) we could generate alternates bases on the HTML ID and class names of an element.

# WebApi.
Make a WebApi Controller in Orchard module and register api route with Routeattribute

# Refactor Extension Harvest to use Streams.

# Modules/Themes organization.

We'd keep the current folders, Themes and Modules, but would not make an assumption on what they contain, and also have these folder only because they are defined in the configuration so that people can put everything in Extensions if they want. The manifest name would make the distinction: theme.json and module.json as they might have different schemas.

# New out-of-box default theme

As discussed in weekly meeting 2016-02-09, I'd like to try and drive the efforts towards a new default theme for Orchard. I thought the first step should be laying down a set of design goals and requirements, so I've been doing some background thinking this weekend and here is a summary of what I'd like to accomplish.

## Design Goals

### Visually appealing yet customizable/extensible

Whereas TheThemeMachine heavily favors customizability and extensibility over visual appeal, the new theme should strive to serve both these needs. The markup should be very clean and semantic (not littered with presentational classes) while the stylesheets should render that markup in a visually appealing way.

### We should consider the following scenarios of customization:

Customizing the theme "in-place" by changing out LESS/SASS variables
Customizing by adding new overriding stylesheets, but leave most markup (shape templates) intact
Customizing by overriding shape templates
By carefully considering how stylesheets are structured, by basing the theme on a known framework such as Bootstrap, and by utilizing preprocessor variables, I think we can both be beautiful and make life a breeze for theme authors when using the new theme as a base.

### Generic yet unmistakably Orchard

I have approached @ryandrewburnett to help with the visual design, and he has responded enthusiastically.

The theme should look generic enough to appeal to a wide audience and work well for most simple web sites, but it should also have a few key elements which make it look "unmistakably Orchard". There is a balance to be stricken here, but I think a good starting point would be to use a few Orchard visuals (such as the logo and icons) along with using the traditional Orchard green as an accent color.

In any case, all of these things should be configurable. The theme should look slightly Orchard out of the box, but site owners should be able to easily change out these logos, visuals and colors from the admin UI.

### Heavier or layouts, lighter on global zones

TheThemeMachine was constructed for a world without layouts. Layouts were sort of bolted on as an afterthought. The new theme, by contrast, should fully embrace layouts and elements, which means going easier on global zones and widgets.

This does not mean the new theme should have no global zones - it just means it doesn't need nearly as many of them as TheThemeMachine. Having some global zones is still very much necessary to place navigation widgets, to emit INotifier messages to the front-end, and so on.

In the new theme these global zones should be primarily vertically oriented (positioned above and below the Content zone) leaving the Content zone to span the full width of the page to enable greater control by site editors of page layout. It's probably important for most editors these days to be able to use modern design constructs right from the layout editor, such as "stage" visuals and full-width page sections with alternating background visuals.

### Responsive

Needless to say, the new theme should be fully responsive.

Scope

### TheThemeMachine still remains

First of all, TheThemeMachine should not be removed. It should still be considered the "core" theme of Orchard from a module development perspective. Today TheThemeMachine is really not contained in the theme only - it is actually spread out across all modules in the code base. Most core modules today containing core templates for their shapes do so assuming TheThemeMachine as the target. This means the theme itself contains very few templates. This should continue to be the case, i.e. we will not be touching the shape templates in modules.

Instead the new theme will contain overrides of all these shape templates, which means the new theme will contain a lot of shape templates. This should be considered a good thing, as it will also make customization much easier. Custom theme authors will no longer have to search the whole codebase to find the original shape template to override, instead they can base their theming effort on what they see right in front of them in the new theme, systematically going through all the shape templates and make sure they adhere to their customization needs.

### Covers all non-deprecated functionality

The new theme should contain shape templates and styling for all non-deprecated functionality in Orchard, not just the features enabled by default. For example, if you enable Orchard.Search on your site, it should already just work and look good.

Also comes with new out-of-box recipes

As part of this effort we need to refresh the out-of-box recipes also, for multiple reasons:

They should enable the new theme instead of TheThemeMachine.
They should create content that is more taylored to the new theme.
The current ones are generally outdated and use commands for things that should now be done using proper recipe steps.
We might keep the old recipes but deprecate them.

### Includes overhaul of setup page to match

To create a smooth and coherent out-of-box experience for Orchard, as part of this effort we should also update the look and feel of the setup page to match the visual design of the new theme.

### Functional Requirements

### Skinnable

As mentioned above, the new theme should have a default appearance that is generic yet unmistakably Orchard. However it should also be sufficiently configurable from the admin UI to allow site owners to differentiate their sites visually, and change these "Orchardy" defaults to something that's more unique to them.

There are many potential ways to do this, but I believe a good starting point would be:

Make the site logo configurable from the admin UI
Make the primary and accent colors configurable from the admin UI
Make the fonts configurable from the admin UI
Allow custom stylesheets to be added from the admin UI, either by URL or by pasting in the actual stylesheet contents. The theme should render the custom stylesheets after any theme stylesheets in the document head.
We might potentially utilize the work done by @sfmskywalker on a framework for theme settings.

### RTL support

The new theme should fully support right-to-left cultures.

Technical Requirements

Based on Bootstrap 3/4

The general consensus in the community seems to be that the new theme should be based on Bootstrap. There are two main reasons for this:

Not re-inventing too many wheels
Making it easy to extend/customize the theme
In particular no. 2 means anyone who is familiar with Bootstrap markup and stylesheet structure will find it immediately familiar and easy to adapt the theme to their needs. Theme authors don't have to spend a lot of time learning and understanding the theme; instead they can just employ the knowledge and experience they already have because the theme is structured in a very predictably Bootstrap kind of way.

Bootstrap 4 is currently in alpha 3, and it's reasonable to expect it will reach RTM this year. We may consider going straight to Bootstrap 4 for the new theme. There are many benefits over Bootstrap 3 - flexbox support stands out as a personal favorite. This would also require adding support for SASS to the Gulp pre-processing pipelines, which is something we have already wanted to do.

### Built for modern browsers

The new theme should not compromise cleanness for compat. The general workflow should be to implement according to web standards/specs, develop/test on a modern browser of choice, and finally do a round of wider browser testing close to release to ensure compat across the gamut of modern, standards-compliant browsers.

In particular, IE10 now has a market share of 0.6 % globally, and we should consider it an unsupported browser for the new theme. This allows us to rely on flexbox support among other things to keep the quality high and the implementation clean.

For the few people out there who feel they need compat with older browsers, we can refer them to TheThemeMachine which is still kept around.

### Uses Gulp preprocessing pipeline for everything

The new theme should fully utilize the Gulp preprocessing pipeline, both for its own resources but also for its dependencies such as Bootstrap. By integrating with Bootstrap on the LESS/SASS layer, the new theme can override styling of Bootstrap constructs by overriding LESS/SASS variables and overriding/augmenting Bootstrap mixins. This dramatically reduces the amount of actual output CSS needed.

For example, instead of the browser having to load both bootstrap.min.css and theme.min.css where the latter is largely an override of things in the former, the Gulp pipeline can render one bootstrap.min.css from the Bootstrap LESS/SASS files combined with variable/mixin overrides provided by the theme.

In line with the principles already employed for client-side resources in Orchard, internal and dependency resources alike should go through the same preprocessing pipeline including transformation, minification and bundling.

### No compat with TheThemeMachine

The new theme should not strive to acheive any kind of markup compat with TheThemeMachine; there is no reasonable use case for this. There are likely very few sites that use TheThemeMachine for production use, most site owners will have built a custom theme or used another. Folks who have built custom modules that target TheThemeMachine can optionally update them to be compatible with the new theme instead, but they don't have to. As mentioned above, the cases where people are actually using these modules' default TheThemeMachine-based rendering for production use are probably very few anyway.

### Feedback

Do you agree with these goals and requirements? Do you disagree with anything in particular? Is there something I haven't covered that you think should be called out? Please voice your opinions in the comments, and I'll regularly update this text as the discussion unfolds and a sense of agreement emerges on specific points.