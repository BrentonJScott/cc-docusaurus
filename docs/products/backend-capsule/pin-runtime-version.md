---
slug: "/products/backend-capsule/pin-runtime-version"
description: "Pin a language runtime version for your Backend Capsule so every build uses the version you need."
title: "How to Pin a Backend Runtime Version"
sidebar_label: "Pin a Runtime Version"
doc_type: how-to
relates_to: [] # Runtime pins are resolved at build time, platform-side. Not in codecaps-site.
---

import DocCardList from '@theme/DocCardList';

# How to Pin a Backend Runtime Version

Pin a language runtime version for your Backend Capsule so every build uses the version you need.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/supported-runtimes/', label: '📋 Supported runtimes', description: 'Check the version lines and pin formats for your language.'},
  ]}
/>

## Steps

1. **Pin Node.js**

   Add an `engines` field to `package.json`. Use `major.minor.x` to receive the latest patch on that line on each build:

   ```json
   {
     "engines": {
       "node": "24.x.x"
     }
   }
   ```

   To lock every build to one release, pin an exact version, such as `24.18.0`. You can also set `GOOGLE_NODEJS_VERSION` in the **Config** tab. If both are set, the environment variable takes precedence.

2. **Pin Python**

   Create a `.python-version` file in your project root. Use `major.minor` to receive the latest patch on that line:

   ```
   3.13
   ```

   To lock every build to one release, pin an exact patch version, such as `3.13.7`. You can also set `GOOGLE_PYTHON_VERSION` in the **Config** tab using `major.minor.x`, such as `3.13.x`. If both are set, the environment variable takes precedence.

3. **Pin Go**

   Go doesn't support version pinning through project files. In the **Config** tab, add the `GOOGLE_GO_VERSION` environment variable with `major.minor.x`, such as `1.25.x`. To lock every build to one release, use an exact version, such as `1.25.4`.

   The `go` directive in `go.mod` sets the minimum language version for your module but doesn't select the compiler used during the build.

4. **Pin Java**

   Java doesn't support version pinning through project files. In the **Config** tab, add the `GOOGLE_RUNTIME_VERSION` environment variable with a major version only, such as `21`. Don't use a patch release such as `21.0.11`. The platform resolves the latest patch on that JDK line at build time.

   Maven or Gradle compiler settings control compilation targets but don't select the JDK installed during the build.

5. **Pin Ruby**

   With Bundler, commit a `Gemfile.lock` that includes a `RUBY VERSION` entry, such as `ruby 3.4.9p0`. The platform uses the locked version and resolves the latest patch on that line.

   Without Bundler, set `GOOGLE_RUNTIME_VERSION` in the **Config** tab to an exact patch version, such as `3.4.9`. If you use Bundler, `GOOGLE_RUNTIME_VERSION` can't override the version in `Gemfile.lock`.

6. **Pin PHP**

   Set the PHP version in `composer.json` with `major.minor.*` to receive the latest patch on that line:

   ```json
   {
     "require": {
       "php": "8.4.*"
     }
   }
   ```

   Semver operators such as `^8.4` aren't equivalent to a line pin. Use `8.4.*` to get the latest patch on the 8.4.x line on each build.

7. **Pin .NET**

   Create a `global.json` in your project root. Use `major.*.*` to receive the latest patch on that SDK line:

   ```json
   {
     "sdk": {
       "version": "8.*.*"
     }
   }
   ```

   For reproducible builds, pin an exact SDK version, such as `8.0.401`. You can also set `GOOGLE_DOTNET_SDK_VERSION` or `GOOGLE_RUNTIME_VERSION` in the **Config** tab.

8. **Rebuild the app**

   Go to the **Deploy** tab and trigger a rebuild. For file-based pins, such as `package.json` or `.python-version`, push a new commit first. The new runtime version applies on the next build.

## Troubleshooting

<details>
<summary>My Ruby version doesn't change</summary>

With Bundler, the version in `Gemfile.lock` takes precedence over `GOOGLE_RUNTIME_VERSION`. Update the `RUBY VERSION` entry in `Gemfile.lock` instead.

</details>
