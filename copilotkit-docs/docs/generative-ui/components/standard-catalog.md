---
url: https://docs.copilotkit.ai/generative-ui/components/standard-catalog/
title: Standard catalog
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:19.063468+00:00
---

# Standard catalog

> Source: https://docs.copilotkit.ai/generative-ui/components/standard-catalog/

Declarative/[Components and surfaces](https://docs.copilotkit.ai/generative-ui/components)

# Standard catalog

Use the 69 standard components, drop the ones you do not want, and replace any of them with your own.

Copy MarkdownOpen

## What is this?Copy Anchor Link

You want the agent to answer with tables, charts, and forms today, not after you build a component library. `standardUI` is a catalog of 69 ready-made components that the agent already knows how to use. The 18 components of the A2UI 1.0 basic catalog are in it under their A2UI names and props (`Image.url`, `CheckBox.value`, `Row.justify: "spaceBetween"`, `weight` for flex-grow); the rest extend the catalog.

React Native

The standard components render DOM, so React Native has no `standardUI` yet. Build a catalog of your own native components with `createGenerativeUI`; see [Catalogs](https://docs.copilotkit.ai/generative-ui/components/catalogs) and [Generative UI with your own components](https://docs.copilotkit.ai/react-native#generative-ui-with-your-own-components).

Use it as it is:

ReactAngularVue

Copy Text
    
    
    import { standardUI } from "@copilotkit/react-core/v2/generative-ui";
    
    <CopilotKitProvider runtimeUrl="/api/copilotkit" generativeUI={{ ui: standardUI }}>

## What is in itCopy Anchor Link

Group| Components  
---|---  
Layout| [`Box`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/box), [`Column`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/column), [`Row`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/row), [`Grid`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/grid), [`GridItem`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/grid#grid-item), [`Card`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/card), [`Flow`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/flow), [`FlowItem`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/flow#flow-item), [`Carousel`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/carousel), [`CarouselItem`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/carousel#carousel-item), [`CarouselMediaItem`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/carousel#carousel-media-item), [`Spacer`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/spacer), [`Divider`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/divider), [`Tabs`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/tabs)  
Text| [`Title`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/title), [`Text`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/text), [`Caption`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/caption), [`Label`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/label), [`Bold`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/bold), [`Italic`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/italic), [`Underline`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/underline), [`Strikethrough`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/strikethrough), [`Badge`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/badge), [`Blockquote`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/blockquote), [`Code`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/code), [`Markdown`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/markdown), [`Math`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/math), [`ShimmerText`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/shimmer-text), [`Link`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/link), [`Tooltip`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/tooltip)  
Inputs| [`Button`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/button), [`Pressable`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/pressable), [`Form`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/form), [`TextField`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/text-field), [`TextArea`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/text-area), [`Select`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/select), [`CheckBox`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/check-box), [`Radio`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/radio), [`RadioGroup`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/radio-group), [`Slider`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/slider), [`SegmentedControl`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/segmented-control), [`ChoicePicker`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/choice-picker), [`DateTimeInput`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/date-time-input)  
Data| [`Table`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/table), [`TableSection`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/table#table-section), [`TableRow`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/table#table-row), [`TableCell`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/table#table-cell), [`List`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/list), [`ListItem`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/list#list-item), [`Chart`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/chart), [`Map`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/map)  
Media| [`Image`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/image), [`Icon`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/icon), [`Favicon`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/favicon), [`Svg`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/svg), [`Video`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/video), [`AudioPlayer`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/audio-player), [`HtmlView`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/html-view)  
Feedback and overlay| [`PulseIndicator`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/pulse-indicator), [`FlashcardFlip`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/flashcard-flip), [`Popover`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/popover), [`PopoverTrigger`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/popover#popover-trigger), [`PopoverContent`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/popover#popover-content), [`Modal`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/modal)  
Composites| [`LinkCard`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/link-card), [`Citation`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/citation), [`FollowUp`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/follow-up), [`EntityCard`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/entity-card), [`ImageGrid`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/image-grid)  
  
A few things to know:

  * **Inputs keep what users type.** When the agent binds an input to a value, what the user types stays. A later agent update cannot write over it.
  * **`Button` and `Pressable` can act in the browser.** `href` opens a URL, and `Button` with `copy` copies text, with no message to the agent.
  * **`Map` needs one package.** Run `npm install maplibre-gl` if your agent draws maps. Without it, the map shows a list of the places. In Angular, also add `provideGenerativeUIMap()` from `@copilotkit/angular/generative-ui/map` to the root providers. In Vue, also add `app.use(GenerativeUIMap)` from `@copilotkit/vue/v2/generative-ui/map`.
  * **`Chart` needs no extra install in React.** It uses `recharts`, which comes with CopilotKit. In Angular, `Chart` draws with `chart.js` and `Icon` with `lucide`: install them and add `provideGenerativeUIChart()` and `provideGenerativeUIIcons()` from the `/chart` and `/icons` entries of `@copilotkit/angular/generative-ui`. Without them, a chart shows its data as a table and an icon shows nothing. In Vue, `Chart` draws with `chart.js`: install it and add `app.use(GenerativeUIChart)` from `@copilotkit/vue/v2/generative-ui/chart`. Without it, a chart shows its data as a table. Icons work with no setup.



Component details:

  * **Every input validates.** `checks` holds the `Checkable` rules of A2UI 1.0: `[{ "condition": { "@call": "email", "args": { "value": { "@path": "/form/email" } } }, "message": "Enter a valid email" }]`. An input shows the first failed message once the user has been in it, and a `Button` with the same checks is disabled while one fails. A failed check gives an A2UI `ValidationResult`. The built-in validators set a `code`: `required`, `pattern`, `tooShort`, `tooLong`, `notANumber`, `tooSmall`, `tooLarge`, or `email`. A result with `severity: "warning"` or `"info"` (from a bound result or your own validator) shows its message in its own color. It does not make the input invalid or disable the `Button`.
  * **`Video` takes any URL.** A video file plays in the native player, with `captions` as WebVTT tracks; a YouTube link shows a poster until the user presses play, then loads the privacy-enhanced embed. A page on another video site (Vimeo, Loom, TikTok, …) and a file that fails to load show a link card instead of a dead player. YouTube is the only provider that embeds; to embed another one, replace the component.
  * **`Tabs` takes a list of panels.** `tabs: [{ "title", "child" }]`, with the id of each panel.



Each standalone component has a dedicated page with the existing live examples, copyable surface operations, and API reference. Structural parts are documented on their parent component's page. Previews use local sample data and do not require a model connection.

For the positional order of each component in A2UI Express, see [Positional parameter order](https://docs.copilotkit.ai/generative-ui/components/catalogs#positional-parameter-order).

## Add your own componentsCopy Anchor Link

Put your components on top of the standard ones with `extends`:

ReactAngularVue

Copy Text
    
    
    import { createGenerativeUI, standardUI } from "@copilotkit/react-core/v2/generative-ui";
    
    export const appUI = createGenerativeUI({
      id: "acme/app@1",
      extends: [standardUI],
      components: {
        ProductCard: { component: ProductCard, props: productSchema },
      },
    });

See [Catalogs](https://docs.copilotkit.ai/generative-ui/components/catalogs) for how to declare a component.

## Drop componentsCopy Anchor Link

Every component makes the prompt a little longer. If your app never needs a map or a video, remove them. `omit` returns a copy of the catalog without them, and the agent does not see them:

Copy Text
    
    
    export const appUI = createGenerativeUI({
      id: "acme/app@1",
      extends: [standardUI.omit(["Map", "Video", "HtmlView"])],
      components: {},
    });

The names are typed, so a typo is a type error. Call `omit` once, at module level.

## Replace a componentCopy Anchor Link

Your app has its own card, with your shadows and spacing. `overrides` swaps the component of a standard component. The agent sees the same component as before, with the same props:

ReactAngularVue

Copy Text
    
    
    import {
      createGenerativeUI,
      standardUI,
      type GenerativeUIComponentProps,
    } from "@copilotkit/react-core/v2/generative-ui";
    
    function MyCard({ children }: GenerativeUIComponentProps<typeof standardUI, "Card">) {
      return <div className="rounded-2xl border p-6 shadow-sm">{children}</div>;
    }
    
    export const appUI = createGenerativeUI({
      id: "acme/app@1",
      extends: [standardUI],
      overrides: { Card: { component: MyCard } },
      components: {},
    });

  * Your component gets the props of the component it replaces. The types check this.
  * Only components of the catalogs in `extends` can be overridden. An unknown name is a type error.
  * You can combine both: `extends: [standardUI.omit(["Map"])]` with `overrides: { Card: ... }`.



Next: make the standard components match your brand with a [theme](https://docs.copilotkit.ai/generative-ui/components/theming).

How is this guide?

GoodBad

[Previous PageCatalogs](https://docs.copilotkit.ai/generative-ui/components/catalogs)[Next PageBox](https://docs.copilotkit.ai/generative-ui/components/standard-catalog/box)
