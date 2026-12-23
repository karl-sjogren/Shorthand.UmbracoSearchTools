# Search tools for Umbraco

A few extra tools for the search indexes in the Umbraco backoffice, for sites that use Umbraco Search with the
Examine provider.

## What you get

- **Clear value cache.** An action on the index page, next to *Rebuild*, that removes the cached index values for
  every item in the index. The next rebuild then runs the content indexers and property value handlers again
  instead of reusing stale values.
- **Lucene fields.** A box on the index page that lists every Lucene field name in an Examine-backed index. You can
  filter the list and copy a field name.
- The UI in English and Swedish.

## Getting started

Install the package. Its major version has to match your Umbraco version:

```shell
# Umbraco 19
dotnet add package Shorthand.UmbracoSearchTools --version 19.0.0
```

No further setup is needed. Open an index under **Settings > Search** in the backoffice to find the tools.

## Good to know

- **Requires Umbraco 19 and Umbraco Search with the Examine provider.** The Lucene fields box is only shown for
  Examine-backed indexes.
- **Clearing the cache doesn't change the index.** It keeps its current contents until you rebuild it.
- **Cached values are shared.** Other indexes that contain the same items in the same state lose their cached
  values too.
- **Users need access to the Settings section** to use the tools.

The [full documentation](https://github.com/karl-sjogren/Shorthand.UmbracoSearchTools#readme) has more details.
