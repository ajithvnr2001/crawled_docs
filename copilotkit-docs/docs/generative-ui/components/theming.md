---
url: https://docs.copilotkit.ai/generative-ui/components/theming/
title: Theming
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:18.584536+00:00
---

# Theming

> Source: https://docs.copilotkit.ai/generative-ui/components/theming/

Declarative/[Components and surfaces](https://docs.copilotkit.ai/generative-ui/components)

# Theming

Give the standard components your colors and fonts, and turn on dark mode.

Copy MarkdownOpen

## What is this?Copy Anchor Link

The standard components look neutral by default. You want them to use your accent color, your font, and your dark mode.

Every color, radius, shadow, and font of the standard components is a CSS variable. Set the variables with the `theme` option:

ReactAngularVue

Copy Text
    
    
    <CopilotKitProvider
      runtimeUrl="/api/copilotkit"
      generativeUI={{
        ui: standardUI,
        theme: {
          "--a2ui-color-accent": "#d97706",
          "--a2ui-font-family": "Inter, sans-serif",
          "--a2ui-radius-md": "10px",
        },
      }}
    >

The keys are typed. A name that the components do not read, such as `"--a2ui-color-acent"`, is a type error.

React Native

React Native has no standard catalog and no CSS variables, so its `GenerativeUIProvider` has no `theme` prop: passing one is a type error, and a `theme` passed from JavaScript, or through a cast, is dropped, with a warning in development. Style the components of your own catalog with `StyleSheet`, as you style the rest of your app. See [Generative UI with your own components](https://docs.copilotkit.ai/react-native#generative-ui-with-your-own-components).

## The variablesCopy Anchor Link

Group| Variables  
---|---  
Accent and controls| `--a2ui-color-accent`, `--a2ui-color-on-accent`, `--a2ui-color-control`, `--a2ui-color-focus`  
Surfaces| `--a2ui-color-surface`, `--a2ui-color-surface-secondary`, `--a2ui-color-surface-elevated`, `--a2ui-color-panel`, and more `--a2ui-color-surface-*`  
Text| `--a2ui-color-text-default`, `--a2ui-color-text-secondary`, `--a2ui-color-text-tertiary`, and the `--a2ui-color-text-*` status colors  
Borders| `--a2ui-color-border-default`, `--a2ui-color-border-subtle`, `--a2ui-color-border-strong`, `--a2ui-color-border-control`  
Shape and type| `--a2ui-radius-*`, `--a2ui-shadow-xs` to `--a2ui-shadow-md`, `--a2ui-font-family`  
Charts| `--a2ui-chart-1` to `--a2ui-chart-6`  
  
Your editor lists all of them when you type a key in `theme`. To type a theme in its own file, use `GenerativeUITheme`:

ReactAngularVue

Copy Text
    
    
    import type { GenerativeUITheme } from "@copilotkit/react-core/v2/generative-ui";
    
    export const theme: GenerativeUITheme = { "--a2ui-color-accent": "#d97706" };

## Dark modeCopy Anchor Link

Dark mode is built in. The standard components switch to dark colors when an ancestor has the `dark` class, the same rule as the CopilotKit chat:

Copy Text
    
    
    <html class="dark">

If your app already switches dark mode with a `dark` class, there is nothing to do. To follow the system setting, set the class with a small script in the `<head>`, so the page does not flash:

ReactAngularVue

Copy Text
    
    
    const colorSchemeScript = `(() => {
      const media = matchMedia("(prefers-color-scheme: dark)");
      const apply = () => document.documentElement.classList.toggle("dark", media.matches);
      apply();
      media.addEventListener("change", apply);
    })();`;
    
    <head>
      <script dangerouslySetInnerHTML={{ __html: colorSchemeScript }} />
    </head>;

## Colors for each modeCopy Anchor Link

Values at the top level of `theme` apply in light and in dark mode. Values in `dark` replace them in dark mode only:

Copy Text
    
    
    theme: {
      "--a2ui-color-accent": "#d97706",
      dark: {
        "--a2ui-color-panel": "#1f2937",
        "--a2ui-color-surface": "#111827",
      },
    },

So a brand accent goes at the top level once, and only the colors that differ in dark mode go in `dark`.

## The mapCopy Anchor Link

The `Map` component draws a light basemap, and a dark one in dark mode. Set your own [MapLibre style](https://maplibre.org/maplibre-style-spec/) for each mode:

Copy Text
    
    
    theme: {
      mapStyle: "https://tiles.example.com/light.json",
      dark: { mapStyle: "https://tiles.example.com/dark.json" },
    },

## Set variables in CSSCopy Anchor Link

You can also set the variables in your stylesheet, on the `.a2ui-surface` element that wraps every surface:

Copy Text
    
    
    .a2ui-surface {
      --a2ui-color-accent: #d97706;
    }

A value in `theme` wins over the same variable in your CSS.

Your accent, font, and dark colors now apply to every standard component, in the chat and on the page.

How is this guide?

GoodBad

[Previous PageState and actions](https://docs.copilotkit.ai/generative-ui/components/state-and-actions)[Next PageTransports](https://docs.copilotkit.ai/generative-ui/components/transports)
