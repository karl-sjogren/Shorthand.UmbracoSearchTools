# Search tools for the Umbraco 19 backoffice

Shorthand.UmbracoSearchTools adds a few tools to the search section of the
Umbraco backoffice for sites that use Umbraco Search with the Examine provider.
The package major version follows the Umbraco major it supports:

| Package | Umbraco CMS | .NET |
| ------- | ----------- | ---- |
| 19.x    | 19.x        | 11   |

## What is included

- **Clear value cache.** An action on the index page, next to *Rebuild*, that
  removes the cached index values for every item in the index from the
  database. The next rebuild then runs the content indexers and property value
  handlers again instead of reusing stale values. The index keeps its current
  contents until it is rebuilt. Other indexes that contain the same items in
  the same state share these cached values, so they lose them too.
- **Lucene fields.** A box on the index page of Examine-backed indexes that
  lists every Lucene field name in the index. You can filter the list and copy
  a field name.

Both tools use a small backoffice API under
`/umbraco/shorthand-search-tools/api/v1`, which requires access to the
Settings section. The API is described in its own OpenAPI document,
`shorthandumbracosearchtools`.

The backoffice is available in English and Swedish.

## Installation

```shell
dotnet add package Shorthand.UmbracoSearchTools
```

The package requires `Umbraco.Cms.Search.Provider.Examine`. Composers register
the services and API automatically, and the backoffice extension loads from the
package's static web assets. No further setup is needed.

## Development

The backoffice client is a Vite and Lit project in
`src/Shorthand.UmbracoSearchTools/Client`. It builds into the project's
`wwwroot/App_Plugins/ShorthandUmbracoSearchTools` folder, which isn't checked
in. Build it before you pack the project. Packing fails if the client hasn't
been built.

```shell
cd src/Shorthand.UmbracoSearchTools/Client
yarn
yarn test
yarn build   # or `yarn watch` while developing
```

Then build, test and pack the .NET solution:

```shell
dotnet restore Shorthand.UmbracoSearchTools.slnx
dotnet build Shorthand.UmbracoSearchTools.slnx --no-restore
dotnet test Shorthand.UmbracoSearchTools.slnx --no-build
dotnet pack src\Shorthand.UmbracoSearchTools\Shorthand.UmbracoSearchTools.csproj --no-restore
```

The build is set up for one package variant per Umbraco major through the
`UmbracoMajorVersion` MSBuild property. Umbraco 19 is currently the only
supported value and the default. The package dependency range is
`[19.0.0, 20.0.0)`.

## Releasing

Maintain the `Version` value in `Directory.Build.props`, and update the install
command in `umbraco-marketplace-readme.md` to match. After the release
commit reaches `main`, create and push the matching version tag, for example
`19.0.0`. The tag must match the configured version and point to a commit on
`main`. CI runs the tests, builds the client, packs and publishes the package,
then creates the GitHub release. Protect release tags and configure NuGet
trusted publishing for the tag-triggered workflow. Package versions cannot be
reused.
