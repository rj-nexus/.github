<div align="center">
 
<img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/banner.svg" alt="RJ Nexus" width="100%"/>
 
<br/>
 
[Website](https://rjnexus.org) &nbsp;|&nbsp; [RJ CMS Core](https://github.com/rj-nexus/rj-nexus) &nbsp;|&nbsp; [Live Demo](#live-demo) &nbsp;|&nbsp; [Themes & Plugins](https://github.com/rj-nexus/rj-registration) &nbsp;|&nbsp; [Discussions](https://github.com/orgs/rj-nexus/discussions) &nbsp;|&nbsp; [Contribute](#contributing)
 
</div>
 
<img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/divider.svg" alt="" width="100%"/>
 
## About RJ Nexus
 
RJ Nexus is the home of **RJ CMS** and its growing ecosystem. This organization hosts the CMS core and publishes the plugins and themes that extend it.
 
RJ Nexus is a modern, self-hosted content management system built on **Laravel 12.74.0**. It is modular by design: plugins and themes are fully isolated from the core, so they can be installed, updated, and removed without touching it. You run it on your own server and keep full ownership of your data.
 
It ships with **RJBuilder**, a visual drag-and-drop page builder with **80+ widgets**, a built-in **Marketing Post Generator**, a dual AI engine, **75+ languages** with per-language URLs, a **two-layer caching system** (Response Cache + LiteSpeed LSCache), and a browser-based installer that works on any shared hosting or VPS.
 
> **Latest release.** RJ CMS v1.14.1 (RJ CORE 1) is a patch release that fixes the update notice that kept appearing after updating, by raising the core version. It follows v1.14.0, which added South Azerbaijani and Icelandic, a new information card in RJ Apps, missing translation keys, the missing `jv` language in the installer and improved error handling. See the [Changelog](https://github.com/rj-nexus/rj-nexus/blob/main/CHANGELOG.md) for details.
 
## Highlights in v1.14
 
<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/language.svg" alt="" width="48" height="48"/>
      <h4>New languages: 75+ in total</h4>
      <b>South Azerbaijani</b> (Cənubi Azərbaycan dili) and <b>Icelandic</b> (<code>is</code>) are now available. Missing JSON translation keys were also added, and the <code>jv</code> language that was missing in the installer is now included. See the <a href="https://rj-nexus.github.io/documents/#supported-languages">full language list</a> in the documentation.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/modular.svg" alt="" width="48" height="48"/>
      <h4>RJ Apps information card</h4>
      A new information card in RJ Apps gives you details about each app right where you manage it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/activity.svg" alt="" width="48" height="48"/>
      <h4>Better error handling</h4>
      Error handling is more reliable and clearer across the admin panel. Size errors in the language section now appear as a notification, together with general UI improvements and optimizations.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/changelog.svg" alt="" width="48" height="48"/>
      <h4>Update notice fix (v1.14.1)</h4>
      The core version check was still on an old version, so the "update available" notice kept showing up. The core version is raised, and the notice no longer appears after updating.
    </td>
  </tr>
</table>
 
## Live Demo
 
You can try RJ Nexus in the demo below.
 
> **Note:** The demo site may not run the latest version at the moment. It is provided only to give you an idea of how RJ Nexus looks and works.
 
| | | |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/update-1.11.1/globe.svg" width="20" height="20" alt="" /> | **Demo site** | [rj-nexus.onrender.com](https://rj-nexus.onrender.com) |
| <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/update-1.11.1/layers.svg" width="20" height="20" alt="" /> | **Admin panel** | Add `/admin` to the end of the demo URL: [rj-nexus.onrender.com/admin](https://rj-nexus.onrender.com/admin) |
| <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/update-1.11.1/file-text.svg" width="20" height="20" alt="" /> | **Email** | `admin@admin.com` |
| <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/update-1.11.1/file.svg" width="20" height="20" alt="" /> | **Password** | `admin123` |
 
## What we publish
 
<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/themes.svg" alt="" width="48" height="48"/>
      <h4><a href="https://github.com/rj-nexus/rj-registration">Themes & Plugins</a></h4>
      Isolated extensions with their own routes, views, migrations, and assets. Browse the full catalog in the <a href="https://github.com/rj-nexus/rj-registration">Themes & Plugins list</a>.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/ai.svg" alt="" width="48" height="48"/>
      <h4>AI tools</h4>
      A keyless Free AI for the dashboard and global search, plus OpenRouter integration for SEO, translation, writing, and coding help.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/changelog.svg" alt="" width="48" height="48"/>
      <h4><a href="https://rjnexus.org/en/docs">Documentation</a></h4>
      Guides and references for building plugins and themes on top of RJ CMS, available at <a href="https://rjnexus.org/en/docs">rjnexus.org/en/docs</a>.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/contribute.svg" alt="" width="48" height="48"/>
      <h4>Community</h4>
      Questions, suggestions, and complaints in <a href="https://github.com/orgs/rj-nexus/discussions">Discussions</a>, plus issues and pull requests from everyone building with RJ CMS.
    </td>
  </tr>
</table>
 
## Package catalog
 
| Package | Type | Status | Repository |
|---------|------|--------|------------|
| RJ CMS | Core | `v1.14.1`, stable | [rj-nexus/rj-nexus](https://github.com/rj-nexus/rj-nexus) |
| Form Builder | Plugin | stable | [rj-plugin-form-builder](https://github.com/mr-ruhid/rj-plugin-form-builder) |
| All themes & plugins | Catalog | Updated regularly | [rj-registration](https://github.com/rj-nexus/rj-registration) |
 
## Supported Languages
 
RJ Nexus supports **75+ languages**, including per-language URLs (for example `/en/about` and `/az/haqqimizda`) and automatic right-to-left display for RTL languages.
 
The full list with native names and text direction is in the [documentation center](https://rj-nexus.github.io/documents/#supported-languages). Want to add a language or improve a translation? Read the [translation guide](https://rjnexus.org/en/docs/translations).
 
## Repository conventions
 
To keep the ecosystem easy to browse, packages published under this organization follow a simple naming scheme.
 
| Prefix | Used for | Example |
|--------|----------|---------|
| `rj-plugin-*` | Plugins | `rj-plugin-form-builder` |
 
Every package repository should include a README with installation steps, supported RJ CMS versions, a changelog, and an MIT license, and should use the topics `rj-cms` and `rj-plugin`.
 
## Platform at a glance
 
| Layer | Technology |
|-------|------------|
| Backend | Laravel 12.74.0, PHP 8.2 |
| Database | MySQL |
| Frontend | Blade, Tailwind CSS v3, Alpine.js |
| Build tool | Vite |
| Caching | `laravel-responsecache`, `litespeed/lscache-laravel` |
| AI engine | OpenRouter and Free AI Proxy |
 
## Contributing
 
Contributions of every size are welcome, from bug reports to whole new plugins.
 
1. Open an issue before starting work on a large change.
2. Fork the repository and create a feature branch.
3. Follow PSR-12 coding standards.
4. Open a pull request with a clear description.
 
Have a question or suggestion? Start a thread in [Discussions](https://github.com/orgs/rj-nexus/discussions).
 
Want your plugin or theme listed? Open an issue in [rj-nexus/rj-nexus](https://github.com/rj-nexus/rj-nexus/issues) with the repository link and a short description.
 
<img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/svg/divider.svg" alt="" width="100%"/>
 
<div align="center">
 
Created by **Ruhid Javadov** &nbsp;|&nbsp; Released under the [MIT License](https://github.com/rj-nexus/rj-nexus/blob/main/LICENSE) &nbsp;|&nbsp; [rjnexus.org](https://rjnexus.org)
 
</div>
