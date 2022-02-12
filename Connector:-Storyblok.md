# drape.js Storyblok Plugin

This is a plugin for drape.js to integrate with Storyblok.

It contains:

- `FetchPage` connector to hook into storefront router
- `<blocks-repeater/>` component to render a `blocks` field

## Getting started

Install the package:

```
> npm install --save storefront-vue-storyblok
```

To make the visual editor work, include the below script in your `<head/>`. It can be excluded in production environment if wanted.

```js
<script src="//app.storyblok.com/f/storyblok-latest.js" type="text/javascript"></script>
```

Then hook up the connector to `FetchPage`:

```js
import { fetchPage } from '@drapejs/core'
import { fetchPageReceiver } from '@distancify/drapejs-storyblok'
import { configureCommand } from '@drapejs/invoker'

configureCommand(fetchPage)
  .addReceiver(fetchPageReceiver);
```

Then add the plugin to your Vue instance:

```js
import { defineAsyncComponent } from 'vue'
import { plugin as Storyblok } from '@distancify/drapejs-storyblok'

// Your block components should match your component ids in Storyblok
import Image from './blocks/Image.vue';

createApp(App)
  .use(StorefrontVue, {
    pageComponents: {
      // Your page component's property should match your content-type component ids in Storyblok
      Page: defineAsyncComponent(() => import('./pages/Page.vue')),
    },
    ...
  })
  .use(Storyblok, {
    token: process.env.STORYBLOK_TOKEN,
    fetchDraft: process.env.NODE_ENV == 'development',
    blockComponents: {
      Image
    },
  })
  .mount('#app');
```

## Helper Functions

The following helper functions can be injected into any component to interact with the connector.

- **getDataSourceKey** - Gets datasource entries from cache (if they are fetched)
- **fetchDataSourceKey** - Fetches a data source from Storyblok. Use *getDataSourceKey* to fetch cached entries. (Please note that only the first 1000 entries are fetched)
- **subscribeDataSourceKey** - Subscribe to changes in local cached data source entries (requires fetchDataSourceKey to be called)
- **unsubscribeDataSourceKey** - Unsubscribe from changes in local cached data source entries
- **resolveLinkKey** - Turns a Storyblok link field value into a url and name

### Home page

By default, the connector looks for a start page with slug '/home'. This can be overridden by calling the `setPathResolver()` function. The function will receive a `fetchPage` command and is expected to return the full path that the connector will fetch from Storyblok.

This could be useful for example when dealing with translatable content and you want to implement a start page after a language prefix in the path.

### Image Service Helpers

Storyblok has a useful image service that can be used to dynamically resize and crop images. This package contains a few helper functions to simplify this:

- **imageResize** - Resizes or crops an image to be contained within the given dimensions, using the image pointer's focus point if available.
- **imageFit** - Resizes an image to fit in the given dimensions.

The functions all return a copy of the image object. A `width` and `height` property is added to the returned object to simplify binding width/height attributes of `<img>` elements.

## Block Repeater

The plugin registers a global components `<block-repeater :blocks="[blocks]" />` that can be used to dynamically render an array of blocks.

### Block Margins

The `<block-repeater/>` supports adding margins between blocks using a naming convention of block field names:

- marginTop
- marginBottom

If a block contains fields with these keys, their values will be added to the `style` attribute of the block.

## Rich Text Field Component

The plugin registers a global component that can render Storyblok Rich Text fields. It has full support for all tags, including blocks.

```html
<rich-text :value="block.richTextField"/>
```

## Draft vs Published Content

The connector automatically fetches the draft version if it detects itself running inside Storybloks visual editor. If you want to force draft fetching, for example during development, you can use the `fetchDraft` options:

```js
.use(Storyblok as Vue.Plugin, {
  token: process.env.STORYBLOK_TOKEN,
  fetchDraft: process.env.NODE_ENV == 'development'
  blockComponents: {
    Image
  },
})
```

## Translations

The connector works natively with translated content/fields. Simply add the language slug to the path. Translated pages will be available to the app using the `$page.alternates` array.

Also alternative versions configured in Storyblok will appear in `$page.alternates` although without the `lang` property.

## Link Fields URL Resolver

The plugin provides a function through the `resolveLinkKey` that can be used to turn a Link field into a URL and name. The function expects a function that returns the link value. This is to enable reactivity on nested values when the link changes in Storyblok editor.

```ts
const resolveLink = inject(resolveLinkKey, () => null as any);
const link = resolveLink(() => props.block.link);
```

### Rewriting Resolved Links

It's possible to register a rewrite of the resolved URL (path) as follows. This needs to be done within a component's setup function. A good idea is to call it in your main component, or a component directly beneath `router-view` if you want access to router provided data.

```ts
import { configureResolveLinkRewriter } from '@distancify/drapejs-storyblok';

export default {
  setup() {
    const route = inject(routeKey, {});

    configureResolveLinkRewriter((link) => {
      link.url = route.pathname + link.url;
      return link;
    });
  }
}
```

### Language of Resolved Links

`resolveLink` will resolve links to 'default' language by default. In order to resolve links to the current page's language, you can use `configureLanguageResolver` function:

```ts
import { configureLanguageResolver } from '@distancify/drapejs-storyblok';

export default {
  setup() {
    const page = inject(pageKey, {});
    configureLanguageResolver(() => page.__sb_lang);
  }
}
```