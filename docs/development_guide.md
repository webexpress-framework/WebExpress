![WebExpress-Framework](https://raw.githubusercontent.com/webexpress-framework/.github/main/docs/assets/img/banner.png)

# WebExpress

**WebExpress** is a lightweight web server that has been optimized for use in low-performance environments. Even on small systems, such as the Raspberry Pi, web applications can be operated efficiently. This is achieved through a small footprint with a low resource burden. Furthermore, **WebExpress** has a powerful and optimized plugin system, with a comprehensive API and application templates. This allows web applications to be easily and quickly integrated into a .NET language (e.g. C#).

# License

The software is freely available as open source (MIT). The software sources can be obtained from https://github.com/webexpress-framework/WebExpress. **WebExpress** is based on components that are available as open source:

- https://github.com/dotnet/core (MIT)
- [Microsoft.IdentityModel.JsonWebTokens](https://www.nuget.org/packages/Microsoft.IdentityModel.JsonWebTokens/) ([MIT](../licenses/Microsoft.IdentityModel.JsonWebTokens.lic))
- [Microsoft.IdentityModel.Protocols.OpenIdConnect](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.OpenIdConnect/) ([MIT](../licenses/Microsoft.IdentityModel.Protocols.OpenIdConnect.lic))

```
The MIT License (MIT)

Copyright (c) 2025 René Schwarzer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is 
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

# Vision of a new web framework

The development of a web application without the need to use HTML, CSS, or JavaScript, but exclusively using C#, could revolutionize web development. A web framework programmed entirely in C# offers numerous advantages. Modularity allows for the independent development and testing of components, facilitating reusability and maintenance. Plugins can be added to extend functionality without altering the core of the framework. Using such a framework can significantly reduce development time. Prepared components allow developers to focus on business logic, leading to faster time-to-market and reduced costs. Development, debugging, and deployment processes can be fully carried out with C# tools like Visual Studio. This provides a unified development environment that enhances efficiency and simplifies troubleshooting. The need to deal with various technologies is eliminated, reducing complexity and improving maintainability. Frameworks like Angular, React, or Vue.js require knowledge of HTML, CSS, and JavaScript. These technologies are powerful but also complex and require a steep learning curve. A C#-based framework eliminates these hurdles, enabling quicker onboarding and higher productivity. It simplifies web development, increases efficiency and productivity, and reduces complexity. With pre-built components and a unified development environment, high-quality web applications can be created faster and more cost-effectively. Such a framework could fundamentally change the way web applications are developed.

# Architecture

**WebExpress** is deliberately kept very simple. It consists only of basic functionalities for processing HTTP and HTTPS requests, an API and a plugin system for extending the functionalities. This means that **WebExpress** itself is not able to generate content. The plugin system is required for this. Plugins are .Net assemblies, which create content based on the **WebExpress** API. The plugins are loaded and executed by **WebExpress**. **WebExpress** controls the plugins and distributes the http(s) requests to the responsible plugin. The plugins answer the requests, create the content and transfer it to **WebExpress**. Finally, the content is delivered as an HTTP response via **WebExpress**. **WebExpress** uses `Kestrel` to process http(s) requests.

```
╔WebExpress════════════════════════════════════════════════════════════════════════════╗
║┌Plugin a---------------------------------------┐ ┌Plugin b--------------------------┐║
║¦                                               ¦ ¦                                  ¦║
║¦┌──────────────────┐┌──────────────────────────────────────────┐┌──────────────────┐¦║
║¦│ Application X    ││ Application y                            ││ Application z    │¦║
║¦│                  ││                                          ││                  │¦║
║¦│ ┌───────────┐    ││ ┌──────────┐  ┌─────────┐ ┌────────┐     ││ ┌───────────┐    │¦║
║¦│ │ Resources │    ││ │  Pages   │  │ RestAPI │ │ Assets │     ││ │ Resources │    │¦║
║¦│ └───────────┘    ││ └──────────┘  └─────────┘ └────────┘     ││ └───────────┘    │¦║
║¦│                  ││                                          ││                  │¦║
║¦│ ┌─────────┐      ││ ┌───────────┐ ┌───────────┐ ┌────────┐   ││ ┌───────────┐    │¦║
║¦│ │  Pages  │      ││ │ Fragments │ │ Resources │ │Identity│   ││ │ Fragments │    │¦║
║¦│ └─────────┘      ││ └───────────┘ └───────────┘ └────────┘   ││ └───────────┘    │¦║
║¦│                  ││                                          ││                  │¦║
║¦│ ┌────────┐       ││ ┌─────────────┐ ┌─────────┐ ┌────────┐   ││ ┌─────────────┐  │¦║
║¦│ │  Jobs  │       ││ │ StatusPages │ │ Events  │ │  Jobs  │   ││ │ StatusPages │  │¦║
║¦│ └────────┘       ││ └─────────────┘ └─────────┘ └────────┘   ││ └─────────────┘  │¦║
║¦│                  ││                                          ││                  │¦║
║¦└──────────────────┘└──────────────────────────────────────────┘└──────────────────┘¦║
║¦                                               ¦ ¦                                  ¦║
║¦┌──────────┐ ┌───────────────────┐             ¦ ¦ ┌────────┐                       ¦║
║¦│   I18N   │ │ ComponentManagers │             ¦ ¦ │  I18N  │                       ¦║
║¦└──────────┘ └───────────────────┘             ¦ ¦ └────────┘                       ¦║
║└-----------------------------------------------┘ └----------------------------------┘║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

**WebExpress** consists of several program libraries, which serve as the basis for **WebExpress** projects. The `WebExpress.WebCore.dll` program library provides basic functions for creating content and additional functions such as logging. The `WebExpress.WebUI.dll` and `WebExpress.WebApp.dll` packages provide controls and templates that facilitate the development of (business) applications. `WebExpress.WebIndex.dll` provides full-text indexing. The `WebExpress` host (`WebExpress.exe` on Windows, `dotnet WebExpress.dll` on every platform) represents the application that takes control of the individual functions and components. The host is generic and can be replaced by a host application of your own.

```
╔WebExpress.exe════════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                                 ┌──────────────┐                     ║
║                                                 │ WebIndex.dll │                     ║
║                                                 └───────▲──────┘                     ║
║                                                         │                            ║
║               ┌──────────────────────────────────────┐  │                            ║
║               │                                      │  └───┐                        ║
║         ┌─────▼───────┐       ┌───────────┐       ┌──┴──────┴──┐                     ║
║         │ WebCore.dll ◄───────┤ WebUI.dll ◄───────┤ WebApp.dll │                     ║
║         └─────────────┘       └───────────┘       └────────────┘                     ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

In the context of **WebExpress**, (web) applications are deployed. An application is the logical combination of Components. Components, in turn, are amalgamations of (web) elements. Elements reflect content (e.g. web pages). The relationships between **WebExpress**, packages, applications, and elements are illustrated in the following figure: 

```
╔WebExpress════════════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                      ┌WebPackage----------------------------------------------------┐║
║                      ¦                                                              ¦║
║ ┌────────────────┐ 1 ¦                       * ┌──────────┐  ┌────────────────────┐ ¦║
║ │ WebExpress.exe ├─────────────────────────────►  Plugin  │  │ external libraries │ ¦║
║ └────────────────┘   ¦                         └──▲────▲──┘  └────────────────────┘ ¦║
║                      ¦                          1 │  * │                            ¦║
║                      ¦           1 ┌──────────────┘    └──────┐ 1                   ¦║
║                      ¦        ┌────┴─────┐            * ┌─────┴─────┐*  1┌────────┐ ¦║
║                      ¦        │   I18N   │     ┌────────►Application◄────┤Identity│ ¦║
║                      ¦        └──────────┘     │        └─▲───▲───▲─┘    └────────┘ ¦║
║                      ¦                         │        * │ * │ * │                 ¦║
║                      ¦       ┌─────────────────┘          │   │   │                 ¦║
║                      ¦     1 │                 1 ┌────────┘ 1 │   └────────┐ 1      ¦║
║                      ¦  ┌────┴─────┐        ┌────┴─────┐ ┌────┴─────┐ ┌────┴─────┐  ¦║
║                      ¦  │ Fragment │        │   Job    │ │ Endpoint │ │   Event  │  ¦║
║                      ¦  └────▲─────┘        └──────────┘ └Δ──Δ──Δ──Δ┘ └──────────┘  ¦║
║                      ¦     * │                            ¦  ¦  ¦  ¦                ¦║
║                      ¦       │         ┌------------------┘  ¦  ¦  ¦                ¦║
║                      ¦       │         │           ┌---------┘  ¦  └--------┐       ¦║
║                      ¦       │    ┌────┴────┐ ┌────┴─────┐ ┌────┴─────┐ ┌───┴───┐   ¦║
║                      ¦       │    │ RestAPI │ │   Page   │ │ Resource │ │ Asset │   ¦║
║                      ¦       │    └─────────┘ └────┬─────┘ └──────────┘ └───────┘   ¦║
║                      ¦       │                   * │                                ¦║
║                      ¦       └─────────────────────┘                                ¦║
║                      └--------------------------------------------------------------┘║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

## Component model

The components of **WebExpress** and its applications are centrally managed in the `ComponentHub`. The following component managers are available in **WebExpress**:

|Component                   |Description
|----------------------------|---------------------
|ApplicationManager          |An application is the logical combination of functionalities into an application system. 
|AssetManager                |Assets like static JavaScript files are delivered by **WebExpress**.
|CertificateManager          |Loads and validates the shared X.509 certificate inventory, resolves production HTTPS certificates and provides status metadata through a replaceable store abstraction.
|ClusterManager              |Provides the cluster store and the cluster transport that let several instances of one deployment share state and live messages (see [Cluster model](#cluster-model)).
|EmailManager                |Provides shared text and HTML mail delivery, attachments, configurable providers, cluster duplicate protection and consistent diagnostics.
|EndpointManager             |Manages all endpoints (pages, resources, REST APIs, assets) that can be addressed with a URI.
|EventManager                |Manages and triggers events triggered by specific actions in the system.
|FragmentManager             |Are program parts that are integrated into defined areas of pages. The components extend the functionality or appearance of the page.
|HealthManager               |Discovers application health components and combines their results with framework availability for the global health endpoint.
|IdentityManager             |Issues and validates identity tokens and evaluates authorization policies and permissions.
|IdentityProviderManager     |Discovers authentication providers and manages their application and plugin lifetimes.
|IdentityTokenStoreManager   |Binds exactly one token store per application, which holds the refresh replay, challenge and revocation markers of the authentication.
|IncludeManager              |Manages the dynamic integration of JavaScript and CSS files into the HTML header in a defined order.
|IndexManager                |Manages the reverse indexes of the applications. Provided by `WebExpress.WebApp`.
|InternationalizationManager |Provides language packs for the internationalization of applications.
|JobManager                  |Jobs can be used for cyclic processing of tasks.
|LogManager                  |Allows to create, view, and delete logs used for troubleshooting and monitoring system performance.
|MessageQueueManager         |Handles the registration of message receivers and manages the distribution of messages via a bidirectional WebSocket connection. Enables real-time features such as notifications, status updates, and cross-system commands. Provided by `WebExpress.WebApp`.
|MetricsManager              |Collects framework metrics, shared instruments and discovered application metric components for the global Prometheus endpoint `/metrics`.
|NotificationManager         |Manages notifications that are displayed to users as pop-up windows. Provided by `WebExpress.WebUI`.
|PackageManager              |Management of packages that extend the functionality of **WebExpress**.
|PageManager                 |Manages the pages of the applications.
|PluginManager               |Management of extension addons that extend the functionality of **WebExpress**.
|ResourceManager             |Resources are contents that are delivered by **WebExpress**. These include, for example, websites that consist of HTML source code, arbitrary files (e.g. css, JavaScript, images) and REST interfaces, which are mainly used for communication via HTTP(S) with (other) systems.
|RestApiManager              |Manages the REST API endpoints of the applications.
|SessionManager              |Responsible for storing session data generated during the user session.
|SettingPageManager          |Manages the settings of the application.
|SitemapManager              |Manages the structure of the website, including navigation between different pages.
|SocketManager               |Manages persistent connections for real-time communication between server and client, via WebSocket protocol.
|StatusPageManager           |Represent HTML pages that are returned with a StatusCode other than 200.
|TaskManager                 |Management of ad-hoc tasks.
|ThemeManager                |Provides color and layout schemes for customizing applications.

In addition, you can create your own components and register them in the `ComponentHub`. The following UML diagram illustrates the relationships and internal structure of the `ComponentManager` and the components it manages:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║     ┌────────────────────────────────────────────────────────────┐                   ║
║     │ <<Interface>>                                              │                   ║
║     │ IComponentHub                                              │                   ║
║     ├────────────────────────────────────────────────────────────┤                   ║
║     │ AddManager:Event                                           │                   ║
║     │ RemoveManager:Event                                        │                   ║
║     ├────────────────────────────────────────────────────────────┤                   ║
║     │ HttpServerContext:IHttpServerContext                       │ 1                 ║
║     │ CertificateManager:ICertificateManager                     │                   ║
║     │ Managers:IEnumerable<IComponentManager>                    ├─────┐             ║
║     │ LogManager:ILogManager                                     │     │             ║
║     │ PackageManager:IPackageManager                             │     │             ║
║     │ PluginManager:IPluginManager                               │     │             ║
║     │ ApplicationManager:IApplicationManager                     │     │             ║
║     │ EventManager:IEventManager                                 │     │             ║
║     │ JobManager:IJobManager                                     │     │             ║
║     │ EndpointManager:IEndpointManager                           │     │             ║
║     │ ResourceManager:IResourceManager                           │     │             ║
║     │ ThemeManager:IThemeManager                                 │     │             ║
║     │ FragmentManager:IFragmentManager                           │     │             ║
║     │ HealthManager:IHealthManager                               │     │             ║
║     │ MetricsManager:IMetricsManager                             │     │             ║
║     │ SitemapManager:ISitemapManager                             │     │             ║
║     │ InternationalizationManager:IInternationalizationManager   │     │             ║
║     │ SessionManager:ISessionManager                             │     │             ║
║     │ TaskManager:ITaskManager                                   │     │             ║
║     │ …                                                          │     │             ║
║     ├────────────────────────────────────────────────────────────┤     │             ║
║     │ GetComponentManager(id):IComponentManager                  │     │             ║
║     │ GetComponentManager<TComponentManager>():TComponentManager │     │             ║
║     │ Remove(pluginContext)                                      │     │             ║
║     └────────────────────────────────────────────────────────────┘     │             ║
║                                                                        │             ║
║                                  ┌─────────────────────────────────────┘             ║
║                                * │                                                   ║
║                 ┌────────────────▼──────────────────┐                                ║
║                 │ <<Interface>>                     │                                ║
║                 │ IComponentManager                 │                                ║
║                 ├───────────────────────────────────┤                                ║
║                 └────────────────Δ──────────────────┘                                ║
║                                  ¦                                                   ║
║                                  ¦                                                   ║
║                     ┌────────────┴────────────┐         ┌───────────────┐            ║
║                     │ <<Interface>>           │         │ <<Interface>> │            ║
║                     │ IComponentManagerPlugin │         │ IComponent    │            ║
║                     ├─────────────────────────┤         ├───────────────┤            ║
║                     │ Register(pluginContext) │         └───────▲───────┘            ║
║                     │ Remove(pluginContext)   │               * │                    ║
║                     └────────────Δ────────────┘                 │                    ║
║                                  ¦                              │                    ║
║                                  ¦                              │                    ║
║                     ┌────────────┴────────────┐ 1               │                    ║
║                     │ MyComponentManager      ├─────────────────┘                    ║
║                     ├─────────────────────────┤                                      ║
║                     │ Register(pluginContext) │                                      ║
║                     │ Remove(pluginContext)   │                                      ║
║                     └─────────────────────────┘                                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

**WebExpress** supports the creation of `IComponent` instances using dependency injection. This allows dependencies to be automatically injected when an instance of a component is created. The following constructor parameters can be injected:

| Constructor Parameter | Description 
|-----------------------|-------------
| `IComponentHub`       | The central hub for managing all components. 
| `I<*>Manager`         | A specific manager from `IComponentHub` (e.g. `IResourceManager`).
| `IComponentId`        | The unique identifier of the component. 
| `IHttpServerContext`  | The context of the HTTP server.

By using dependency injection, it is ensured that all required dependencies are automatically provided when the instance of the component is created.

## Package model

**WebExpress** is designed by its open and modular plugin system, which supports many usage scenarios. The distribution of the plugins and other software components (e.g. Entity Framework) takes place as **WebExpress** packages. **WebExpress** is able to read these packages and execute the code in them. Packages can contain both managed code and native libraries (e.g. for Linux) and be dependent on other packages. The recursive resolution of the dependencies is done by **WebExpress**. The **WebExpress** packages are ZIP-compressed files that can provide libraries for multiple platforms. They have the `wxp` file extension. A **WebExpress** package has the following structure:

```
   📦 <packagename>.<version>.wxp
   ├─📁 lib
   │ └─📁 <plugin>
   │   └─📁 <tfm>
   │     └─📁 runtimes
   │       └─📁 <rid>
   ├─📁 settings
   ├─📁 licenses
   ├─📄 icon.<ext>
   ├─📄 readme.md
   ├─📄 privacypolicy.md
   └─📄 <packagename>.spec
```

|Directory/ File    |Description
|-------------------|-------------------
|lib                |This directory contains the libraries.
|plugin             |The build output of one plugin project of the package.
|tfm                |The target framework moniker (e.g. `net11.0`) the output was built for.
|runtimes           |Contains the platform-dependent libraries, if the plugin has any.
|rid                |A runtime identifier (RID) of the supported runtime (see .NET Runtime Identifier (RID) catalog). Each supported runtime is created in its own directory.
|settings           |The settings files (json) of the plugins. On installation they are deployed to the settings directory of the server, see [Plugin settings](#plugin-settings).
|licenses           |Storage location of all third-party licenses and your own license.
|icon               |The optional icon of the package.
|readme.md          |The description of the package contents for the user.
|privacypolicy.md   |The optional privacy policy of the package.
|packagename.spec   |The specification of the package.

The packages are versioned and can assume the following states:

```
┌───────────┐              ┌───────────┐
│ Available │              │  Disable  │
└────┬──────┘              └─────▲─────┘
     │                           │
     │ activate                  │
     │       ┌───────────┐       │ disable/enable
     └───────►  Active   ◄───────┘
             └───────────┘
```

- **Available** - The package is installed but not running: it waits for its dependencies, or its last start failed. `PackageCatalogItem.Problem` says which.
- **Active** - The package has been loaded and is ready for use. 
- **Disable** - The package has been disabled. The use of the package is not possible.

The `PackageManager` is responsible for provisioning the packages. This has the task of loading all packages and deactivating or removing them if desired. The following directories are used to store the packages and libraries: 

```
   📁 packages
   ├─📁 <package>
   │  └─📁 <start>
   ├─📁 .staging
   ├─📄 catalog.xml
   ├─📦 <package 1>.wxp
   ├─📦 <package …>.wxp
   └─📦 <package n>.wxp
```

|Directory/ File |Description
|----------------|-----------------------
|packages        |The home directory that contains the catalog and packages.
|package         |Each active package is unpacked in a separate directory. This directory contains the libraries of the **WebExpress** packages for the installed framework and platform.
|start           |Every start of a package unpacks into a fresh directory. On Windows the assemblies of the previous start stay locked until the runtime has collected their load context, so unpacking over them would fail; a directory that is still locked is removed on the next start of the server.
|.staging        |Uploads and backups are kept here while an operation runs. An upload reaches the packages directory only after it passed every check.
|catalog.xml     |The catalog.xml file collects all metadata (including the package state) of the installed packages.
|package.wxp     |Each installed package is kept as its packed archive for future actions (activation, update).

New packages can be installed on the fly by copying them into the packages directory by the user. The provisioning service cyclically scans the directory for new packages and loads them. A file carrying the id of an installed package is a copy and is ignored. If a package is to be deactivated without removing it, the `PackageManager` notes it in the catalog (state `Disable`). In addition, the directory of the deactivated package is deleted and all contents (components) are removed from the running **WebExpress**. When **WebExpress** boots up and initializes, the catalog is read and the disabled packages are excluded. A disabled package is activated by changing the state in the catalog and unpacking and loading the package into the package directory. When a package is deleted, it is removed from the package directory and from the catalog. The `PackageManager` manages the catalog; the class diagram at the end of the next section shows how it is accessed at runtime.

Dependencies are resolved in both directions:

- Every change of the package set ends with a round that starts each available package whose dependencies are active, until a round starts nothing. A package installed before its dependency waits and starts together with it; the order of the catalog does not matter. A dependency names a package id or the id of a plugin.
- A package other active packages depend on cannot be uninstalled (`IPackageManager.GetDependentPackages`). Deactivating it stops its dependents along - directly and indirectly - without disabling them: they wait and start again once it is activated. The same happens when its file disappears from the directory or a new version replaces it.
- A start that fails takes out again whatever got registered. A failed new installation leaves nothing behind; a failed update restores the previous version. An update whose dependencies are missing is refused before the running version is touched.
- A package whose plugin carries the id of a registered plugin - built in or of another package - is refused: unloading it would otherwise remove the plugin it collided with.

All changes go through the public operations of `IPackageManager`. They hold the lock of the scan, coordinate the instances of a cluster and announce the change to them; code that reproduces their steps from outside races the scan.

### Packages and statically deployed plugins

Not every plugin arrives as a package. A plugin that is referenced by the host project is deployed next to the host assembly and is loaded by the `PluginManager` from the application directory, without ever passing through the `PackageManager`. In a plain `dotnet build` deployment this is the normal case: every plugin is static, no `wxp` file exists, and `catalog.xml` is `<catalog />`.

The catalog therefore describes installed packages only, and reading `Catalog.Packages` answers a narrower question than "which plugins does this server run". The union of both is formed by `IPackageManager.GetPackages()`, which reports the catalog entries plus one entry per statically deployed plugin that no catalog entry accounts for. A management surface has to read that method; going to the catalog directly leaves out every statically deployed plugin.

|Property             |Installed package                   |Statically deployed plugin
|---------------------|------------------------------------|---------------------------------------
|`BuiltIn`            |`false`                             |`true`
|`SystemPlugin`       |`false`                             |`true` for a plugin marked `[assembly: SystemPlugin]`
|`File`               |The `wxp` file name.                |Empty - there is no package behind it.
|`State`              |`Available`, `Active` or `Disable`. |`Available`, `Active` or `Disable`.
|`Metadata`           |Read from the `spec` file.          |Read from the `IPluginContext`.
|Written to catalog   |As `<package>`.                     |When deactivated as `<disabled>id</disabled>`, when uninstalled as `<removed>file.dll</removed>`.
|Activate, deactivate |Apply.                              |Apply, except to a system plugin.
|Uninstall            |Apply.                              |Applies, except to a system plugin; the file goes on the next start.
|Update               |Apply.                              |Refused with a defined failure.

A statically deployed plugin is never added to `PackageCatalog.Packages`: a persisted built-in package entry would be read back as an installed package on the next start, would resolve to an empty package file name, and would be dropped again by the next directory scan as "no longer present". `UpdatePackage` refuses it up front, because there is no package file to replace it with. Deactivating it shuts its plugin down and withdraws it from the `PluginManager`; the assembly stays loaded, and activating registers a fresh plugin from that assembly. The decision is kept in `PackageCatalog.DisabledPlugins`, and on the next start such a plugin is withdrawn before anything of it boots.

Uninstalling withdraws the plugin the same way, but the assembly cannot be deleted right away: it is loaded into the default assembly load context and, on Windows, locked until the process ends. Its file name is kept in `PackageCatalog.RemovedPlugins`, and the next start deletes the file before the `PluginManager` loads anything. A file the host's dependency manifest (`*.deps.json`) lists is not deleted - the host would no longer start without it - but stays in the list and is left out of the loading on every start.

A system plugin - `webexpress.webui`, `webexpress.webapp` - carries the framework every application and the management surface are built on and can be neither deactivated nor uninstalled. Deduplication is by id - a plugin that is present both statically and as an installed package is reported once, as the package, which is the entry the operations can act on.

The management surface of `WebExpress.WebApp` also refuses to deactivate or remove the plugin of the application it is reached through, together with everything that plugin runs on: nothing would be left to activate it again with.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║         ┌───────────────────┐             ┌────────────────────────────────┐         ║
║         │ <<Interface>>     │             │ <<Interface>>                  │         ║
║         │ IComponentManager │             │ IComponentHub                  │         ║
║         ├───────────────────┤             ├────────────────────────────────┤         ║
║         └────────Δ──────────┘             │ PackageManager:IPackageManager │         ║
║                  ¦                        │ …                              │         ║
║                  ¦                        └───────────────┬────────────────┘         ║
║                  ¦                                      1 │                          ║
║      ┌───────────┴────────────────────┐                   │                          ║
║      │ <<Interface>>                  │ 1                 │                          ║
║      │ IPackageManager                ◄───────────────────┘                          ║
║      ├────────────────────────────────┤                                              ║
║      │ AddPackage:Event               │                                              ║
║      │ RemovePackage:Event            │                                              ║
║      ├────────────────────────────────┤                                              ║
║      │ Catalog:PackageCatalog         │── installed packages only                    ║
║      ├────────────────────────────────┤                                              ║
║      │ GetPackages()                  │── installed packages + built-in plugins      ║
║      │ GetPackage(id)                 │                                              ║
║      │ GetDependentPackages(id)       │── active packages that run on it             ║
║      │ InstallPackage(…)              │                                              ║
║      │ UploadPackage(…)               │                                              ║
║      │ ActivatePackage(id)            │──┐                                           ║
║      │ DeactivatePackage(id)          │──┼─ refuse a system plugin                   ║
║      │ UninstallPackage(id, settings) │──┘                                           ║
║      │ UpdatePackage(id, …)           │──── refuse a built-in entry                  ║
║      └────────────────────────────────┘                                              ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Plugin settings

Everything a server reads from a file lives in one directory, `settings`, next to the program: `webexpress.settings.json` with the settings of the server and one json file per plugin with the plugin's own settings. All files of the directory are merged into a single `IConfiguration` (the .NET configuration model), in alphabetical order of their names with the main file last, and environment variables prefixed `WEBEXPRESS_` on top. Because everything is merged, a plugin keeps its values under `Plugins` in a section named after its plugin id - two plugins can then never overwrite each other's values:

```json
{
  "Plugins": {
    "webexpress.tutorial.webapp": {
      "Greeting": "Hello, world!",
      "Database": { "ConnectionString": "..." }
    }
  }
}
```

A plugin reads its section through `IPluginContext.Settings`, which is that section and nothing else - the server's settings and those of other plugins are out of its reach:

```csharp
var greeting = PluginContext.Settings["Greeting"];
var database = PluginContext.Settings.GetSection("Database").Get<DatabaseOptions>();
```

The directory is watched, so a value read on every use follows an edit of the file without a restart. The settings of the server itself - endpoints, directories, culture - are bound once at start-up into `HttpServerSettings` and take a restart. The merged configuration is available as `IHttpServerContext.Configuration`; the directory as `IHttpServerContext.SettingsPath`.

A package ships the defaults of its plugin as a settings file named in the spec:

```xml
<settings>settings/webexpress.tutorial.webapp.settings.json</settings>
```

The `PackageBuilder` places the file under `settings/` in the package, and the `PackageManager` deploys it to the settings directory of the server on installation and reloads the configuration, so the plugin finds its section when it boots. A file that already exists there is never overwritten - it is the administrator's, and an update of the package keeps their changes. For the same reason uninstalling a package keeps the file; `UninstallPackage(id, removeSettings: true)` deletes it as well. A package may only set keys below `Plugins:<id>` of its own package id or of one of its plugins, which are named after their plugin sources; a file that reaches further is not deployed. A value in `webexpress.settings.json` overrides the plugin's file, which is where an administrator changes a default without touching the plugin's file.

## Plugin model

The plugin system can be used to extend both **WebExpress** and application functionalities. Each plugin must have exactly one plugin class that implements `IPlugin`. The following example demonstrates the implementation of a plugin:

```csharp
[Name("myplugin")]
[Description("description")]
[Icon("/assets/img/Logo.png")]
[Dependency("webexpress.webapp")]
[Application<MyApplication>()]
public sealed class MyPlugin : IPlugin
{
    public void Run() {}

    public void Dispose() {}
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining plugins:

|Attribute   |Type           |Multiplicity |Optional |Description
|------------|---------------|-------------|---------|--------------
|Name        |String         |1            |Yes      |The name of the plugin. This can be a key to internationalization.
|Description |String         |1            |Yes      |The description of the plugin. This can be a key to internationalization.
|Icon        |String         |1            |Yes      |The icon that represents the plugin graphically. The path refers to an embedded asset of the plugin. Without the attribute `IPluginContext.Icon` stays `null`, which is how a caller tells a plugin without an icon from one with it.
|Dependency  |String         |n            |Yes      |Defines a dependency on another plugin and is specified via the PluginId.
|Application |`IApplication` |n            |No       |A concrete class that implements IApplication or an interface that marks the application class that is to be extended.

The implemented methods from the interface cover the life cycle of the plugin. Meta information about the plugin is stored in the `PluginContext` and is available globally via the `PluginManager`. Below is a UML diagram that highlights the structure and connections between the `PluginManager` and plugins.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                                   ┌──────────────────────────────┐   ║
║                                                   │ <<Interface>>                │   ║
║                                                   │ IComponentHub                │   ║
║                                                 1 ├──────────────────────────────┤   ║
║          ┌───────────────────┐                ┌───┤ PluginManager:IPluginManager │   ║
║          │ <<Interface>>     │                │   │ …                            │   ║
║          │ IComponentManager │                │   └──────────────────────────────┘   ║
║          ├───────────────────┤                │                                      ║
║          └─────────Δ─────────┘                │                                      ║
║                    ¦                          │           ┌───────────────┐          ║
║                    ¦                          │           │ <<Interface>> │          ║
║                    ¦                          │           │ IContext      │          ║
║ ┌──────────────────┴───────────────────┐      │           ├───────────────┤          ║
║ │ <<Interface>>                        │ 1    │           └───────Δ───────┘          ║
║ │ IPluginManager                       ◄──────┘                   ¦                  ║
║ ├──────────────────────────────────────┤                          ¦                  ║
║ │ AddPlugin:Event                      │                          ¦                  ║
║ │ RemovePlugin:Event                   │              ┌───────────┴─────────────┐    ║
║ ├──────────────────────────────────────┤ 1          * │ <<Interface>>           │    ║
║ │ Plugins:IEnumerable<IPluginContext>  ├──────────────► IPluginContext          │    ║
║ ├──────────────────────────────────────┤              ├─────────────────────────┤    ║
║ │ GetPlugin(PluginId):IPluginContext   ├----------┐   │ Assembly:Assembly       │    ║
║ │ GetPlugin(Type):IPluginContext       │          ¦   │ PluginId:String         │    ║
║ └──────────────────────────────────────┘          ¦   │ PluginName:String       │    ║
║                                                   ¦   │ Manufacturer:String     │    ║
║                                                   ¦   │ Description:String      │    ║
║                                                   ¦   │ Version:String          │    ║
║                                                   ¦   │ Copyright:String        │    ║
║          ┌───────────────┐                        ¦   │ License:String          │    ║
║          │ <<Interface>> │                        ¦   │ Icon:IRoute             │    ║
║          │ IComponent    │                        ¦   │ Settings:IConfiguration │    ║
║          ├───────────────┤                        ¦   └─────────────────────────┘    ║
║          └──────Δ────────┘                        ¦                                  ║
║                 ¦                                 ¦                                  ║
║                 ¦                                 ¦                                  ║
║         ┌───────┴───────┐                         ¦                                  ║
║         │ <<Interface>> │                         ¦                                  ║
║         │ IPlugin       │                         ¦                                  ║
║         ├───────────────┤                         ¦                                  ║
║         │ Run()         │                         ¦                                  ║
║         └──────Δ────────┘                         ¦                                  ║
║                ¦                                  ¦                                  ║
╚════════════════¦══════════════════════════════════¦══════════════════════════════════╝
                 ¦                                  ¦               
╔MyPlugin════════¦══════════════════════════════════¦══════════════════════════════════╗
║                ¦                                  ¦                                  ║
║                ¦                                  ¦                                  ║
║          ┌─────┴─────┐                     create ¦                                  ║
║          │ MyPlugin  ◄----------------------------┘                                  ║
║          ├───────────┤                                                               ║
║          │ Run()     │                                                               ║
║          └───────────┘                                                               ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Plugin type catalog

The types a plugin contributes to an extension point - the framework's or an application's - are collected by `PluginTypeCatalog<TItem>` (`WebExpress.WebCore.WebPlugin`). A manager holds the catalog as a field (there is deliberately no manager base class): `Attach(componentHub, httpServerContext)` collects the plugins already loaded and follows `AddPlugin`/`RemovePlugin`, so a manager built before the plugins arrive misses none. A type is an item when it is a public top-level, sealed, non-abstract, closed class assignable to the contract with a public parameterless constructor (or built by a factory); any other type is skipped silently, a defective one (throwing constructor, no key, a duplicate key within its plugin) is logged and skipped. Every plugin's offer is kept in arrival order and the latest offer of a key is in use; a plugin that leaves takes only the keys it still provides, which fall back to another plugin's offer. `Register(item)` files an item that is no type and belongs to no plugin. With `PluginTypeBinding.Application` items are bound per plugin and application, as the `HealthManager`'s checks are. Details and an example: [Plugin type catalog](https://github.com/webexpress-framework/WebExpress.WebCore/blob/main/docs/plugin-type-catalog.md).

## Internationalization model

The provision of multilingual applications for different cultures is supported by **WebExpress**. In addition, the following text formatting is also adapted to the corresponding culture:

|Text formatting |Description
|---------------|-----------------
|Date formats   |Use of the calendar format of the selected culture.
|Time formats   |Support between 24 and 12 hour counting.
|Time zones     |Support for time zones when displaying times.
|Number formats |Support the different representation of decimal and thousands separators, as well as different currencies, weights and measurements.

The `InternationalizationManager` is a central component responsible for managing the translation of texts within the application. It reads the language files and provides the `I18N` function to access the translations. This following UML diagram offers an overview of the architecture of the `InternationalizationManager`:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║        ┌───────────────────┐                                                         ║
║        │ <<Interface>>     │                                                         ║
║        │ IComponentManager │                                                         ║
║        ├───────────────────┤                                                         ║
║        └─────────Δ─────────┘                                                         ║
║                  ¦                                                                   ║
║            ┌-----┘                                                                   ║
║            ¦                                                                         ║
║            ¦    ┌──────────────────────────────────────────────────────────┐         ║
║            ¦    │ <<Interface>>                                            │         ║
║            ¦    │ IComponentHub                                            │         ║
║            ¦    ├──────────────────────────────────────────────────────────┤ 1       ║
║            ¦    │ InternationalizationManager:IInternationalizationManager ├───┐     ║
║            ¦    │ …                                                        │   │     ║
║            ¦    └──────────────────────────────────────────────────────────┘   │     ║
║            ¦                                                                   │     ║
║            ¦                              ┌────────────────────────────────────┘     ║
║            ¦                              │                                          ║
║            ¦                              │                                          ║
║            ¦                              │                                          ║
║            ¦                            1 │                                          ║
║     ┌──────┴──────────────────────────────▼───────┐                                  ║
║     │ <<Interface>>                               │                                  ║
║     │ IInternationalizationManager                ├------------------------┐         ║
║     ├─────────────────────────────────────────────┤                        ¦         ║
║     │ I18N(Key,Args):String                       │                        ¦         ║
║     │ I18N(II18N,Key,Args):String                 │                        ¦         ║
║     │ I18N(IRequest,Key,Args):String              │                        ¦         ║
║     │ I18N(CultureInfo,Key,Args):String           │                        ¦         ║
║     │ I18N(CultureInfo,PluginId,Key,Args):String  │                        ¦         ║
║     └─────────────────────▲───────────────────────┘                        ¦         ║
║                           ¦                                                ¦         ║
║                           ¦                                                ¦         ║
║                           ¦ uses                                           ¦         ║
║             ┌─────────────┴────────────────┐                               ¦         ║
║             │ I18N                         │                               ¦         ║
║             ├──────────────────────────────┤                               ¦         ║
║             │ Translate(Key):String        │                               ¦         ║
║             │ Translate(Key, Args):String  │                               ¦         ║
║             └──────────────────────────────┘                               ¦         ║
║                                                                            ¦         ║
╚════════════════════════════════════════════════════════════════════════════¦═════════╝
                                                                             ¦
╔MyPlugin════════════════════════════════════════════════════════════════════¦═════════╗
║                                                                            ¦         ║
║                                    ############                       uses ¦         ║
║                                    # MyI18N   #◄---------------------------┘         ║
║                                    ############                                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

For the translation of texts, language translation files are used, which are stored in the packages under `Internationalization`:

```
   📁 Internationalization
   ├─📄 de
   └─📄 en
```

To add a new language, a new language file must be created in the Internationalization folder and registered in the project file:

```xml
<ItemGroup>
    <EmbeddedResource Include="Internationalization/de" />
    <EmbeddedResource Include="Internationalization/en" />
</ItemGroup>
```

The name of the language translation file must match the two-letter language code from ISO 639-1 (e.g. `de`, `en`). Each language translation file is structured as follows:

```properties
# Comment
key=text fragment

e.g.
# de
welcome.message=Willkommen '{0}' zu unserer Anwendung!
logout.button=Abmelden

# en
welcome.message=Welcome '{0}' to our application!
logout.button=Logout
```

When creating language files, it is important to pay attention to cultural differences in the translation of content, e.g. in forms of address.

The translation of a text is done with the help of the `InternationalizationManager`, which provides the `I18N` function. The term i18n is a numeronym for "internationalization", where the number 18 stands for the 18 letters between the first "i" and the last "n" in the word. The following examples demonstrate how to use the `I18N` function for translating text:

```csharp
// Culture, PluginId, Key
var text = I18N.Translate(culture, "<PluginId>", "logout.button"); 

// Culture, PluginId:key
var text = I18N.Translate(culture, "<PluginId>:logout.button"); 

// Request, PluginId:key, placeholders for dynamic content in texts
var user = "Max";
var text = I18N.Translate(request, "<PluginId>:welcome.message", user); 
```

The `I18N` function works as follows:
- Culture: Specifies the culture of the language (a `CultureInfo` object). Overloads that take an `IRequest` or `IRenderContext` derive the culture from the request.
- PluginId: Identifies the plugin for which the translation is registered. It is either passed as a separate argument or as a prefix of the key (`PluginId:key`).
- Key: The key that corresponds to the text fragment to be translated.

If a key is not found, the `I18N` function returns the key itself, exactly as it was passed (including a `PluginId:` prefix), so a missing translation never breaks the page. A custom fallback therefore compares the result against the key it passed:

```csharp
var key = "<PluginId>:non.existent.key";
var text = I18N.Translate(culture, key);
text = text == key ? "Translation not found" : text;
```

## Application model

Each plugin can provide one or more applications. To define an application, a class must be defined that implements the `IApplication` interface. The application's metadata is appended as attributes of the class. The following example illustrates the definition of an application:

```csharp
[Name("Application")]
[Description("example")]
[Icon("/assets/img/app.svg")]
[ContextPath("/app")]
[AssetPath("/app")]
public sealed class MyApplication : Application
{
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining applications:

|Attribute   |Type            |Multiplicity |Optional |Description
|------------|----------------|-------------|---------|------------
|Name        |String          |1            |Yes      |The name of the application. This can be a key to internationalization.
|Description |String          |1            |Yes      |The description of the application. This can be a key to internationalization.
|Icon        |String          |1            |Yes      |The icon that represents the application graphically. The path refers to an embedded asset; see the *Asset model* section on how the served route is resolved.
|AssetPath   |String          |1            |Yes      |The path where the assets are stored. This file path is mounted in the asset path of the web server.
|DataPath    |String          |1            |Yes      |The path where the data is stored. This file path is mounted in the data path of the web server.
|ContextPath |String          |1            |Yes      |The context path where the resources are stored. This path is mounted in the context path of the web server.
|Theme       |`ITheme`        |1            |Yes      |Generic attribute `[Theme<TTheme>]` declaring the application's default theme. Surfaced through `IApplicationContext.DefaultTheme` (resolved lazily via the active `ThemeManager`). The visual tree picks this theme first, falls back to the first registered theme when no `[Theme<>]` is declared, and can be overridden per request via `VisualTreeControl.UseTheme<TTheme>()`.

```csharp
[Name("MyApplication")]
[Theme<MyTheme>] // declares the default theme
public sealed class MyApplication : IApplication { … }
```

The methods implemented from the interface cover the life cycle of the application. When the plugin is loaded, all the applications it contains are instantiated. These remain in place until the plugin is unloaded. Meta information about the application is stored in the `ApplicationContext` and managed by the `ApplicationManager`. To better understand the organization and lifecycle of applications in relation to the `ApplicationManager`, refer to the UML diagram below:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                   ┌────────────────────────────────────────┐                         ║
║                   │ <<Interface>>                          │                         ║
║                   │ IComponentHub                          │                         ║
║                   ├────────────────────────────────────────┤ 1                       ║
║                   │ ApplicationManager:IApplicationManager ├───┐                     ║
║                   │ …                                      │   │                     ║
║                   └────────────────────────────────────────┘   │                     ║
║                                                                │                     ║
║                     ┌────────────────────┐                     │                     ║
║                     │ <<Interface>>      │                     │                     ║
║                     │ IComponentManager  │                     │                     ║
║                     ├────────────────────┤                     │                     ║
║                     └──────────Δ─────────┘                     │                     ║
║                                ¦                        ┌──────┘                     ║
║                      ┌---------┘                        │                            ║
║                      ¦                                1 │                            ║
║              ┌───────┴──────────────────────────────────▼────────┐                   ║
║              │ <<Interface>>                                     │                   ║
║           ┌--┤ IApplicationManager                               │                   ║
║           ¦  ├───────────────────────────────────────────────────┤                   ║
║           ¦  │ AddApplication:Event                              │                   ║
║           ¦  │ RemoveApplication:Event                           │                   ║
║           ¦  ├───────────────────────────────────────────────────┤ 1                 ║
║           ¦  │ Applications:IEnumerable<IApplicationContext>     ├───┐               ║
║           ¦  │ FailedApplications:                               │   │               ║
║           ¦  │   IEnumerable<ApplicationFailure>                 │   │               ║
║           ¦  ├───────────────────────────────────────────────────┤   │               ║
║           ¦  │ GetApplication(ApplicationId):IApplicationContext │   │               ║
║           ¦  │ GetApplication(Type):IApplicationContext          │   │               ║
║           ¦  └───────────────────────────────────────────────────┘   │               ║
║           ¦                                                          │               ║
║           ¦          ┌────────────────┐                              │               ║
║           ¦          │ <<Interface>>  │                              │               ║
║           ¦          │ IContext       │                              │               ║
║           ¦          ├────────────────┤                              │               ║
║           ¦          └───────Δ────────┘                              │               ║
║           ¦                  ¦                ┌──────────────────────┘               ║
║           ¦                  ¦              * │                                      ║
║           ¦           ┌──────┴────────────────▼──────┐                               ║
║           ¦           │ <<Interface>>                │                               ║
║           ¦           │ IApplicationContext          │                               ║
║           ¦           ├──────────────────────────────┤                               ║
║           ¦           │ PluginContext:IPluginContext │                               ║
║           ¦           │ ApplicationId:String         │                               ║
║           ¦           │ ApplicationName:String       │                               ║
║           ¦           │ Description:String           │                               ║
║           ¦           │ AssetPath:String             │                               ║
║           ¦           │ DataPath:String              │                               ║
║           ¦           │ ContextPath:IRoute           │                               ║
║           ¦           │ Icon:IRoute                  │                               ║
║           ¦           └──────────────────────────────┘                               ║
║           ¦                                                                          ║
║           ¦                   ┌────────────────┐                                     ║
║           ¦                   │ <<Interface>>  │                                     ║
║           ¦                   │ IComponent     │                                     ║
║           ¦                   ├────────────────┤                                     ║
║           ¦                   └───────Δ────────┘                                     ║
║           ¦                           ¦                                              ║
║           ¦                           ¦                                              ║
║           ¦                   ┌───────┴───────┐                                      ║
║           ¦                   │ <<Interface>> │                                      ║
║           ¦                   │ IApplication  │                                      ║
║           ¦                   ├───────────────┤                                      ║
║           ¦                   │ Run()         │                                      ║
║           ¦                   └───────Δ───────┘                                      ║
║           ¦                           ¦                                              ║
╚═══════════¦═══════════════════════════¦══════════════════════════════════════════════╝
            ¦                           ¦                               
╔MyPlugin═══¦═══════════════════════════¦══════════════════════════════════════════════╗
║           ¦                           ¦                                              ║
║           ¦ create            ┌───────┴───────┐                                      ║
║           └-------------------► MyApplication │                                      ║
║                               ├───────────────┤                                      ║
║                               │ Run()         │                                      ║
║                               └───────────────┘                                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

An application whose constructor throws is not registered: it has no `ApplicationContext`, no routes, and no health bindings, and the remaining applications of the plugin are registered regardless. So that the failure does not disappear with the log line, the `ApplicationManager` keeps it in `FailedApplications` as an `ApplicationFailure` with the application identifier, the declaring plugin, and the exception thrown by the constructor (unwrapped from the reflection call). The entry remains until the plugin is removed or registered again. While it exists, the framework checks of the health endpoint fail (see *Health model*).

## Endpoint model

Endpoints are (web) elements that can be accessed with a URI (Uniform Resource Identifier). When a plugin is loaded, all classes marked as endpoints are automatically determined from the assembly and included in a sitemap. For this purpose, the affected classes are provided with attributes. Endpoints are virtual and are implemented through specific derivations such as pages, resources, or REST APIs. Additionally, custom endpoints can also be defined. The following UML diagram illustrates the relationships and internal structure of the `EndpointManager` and the `Endpoint` it manages:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║      ┌───────────────────┐                                                           ║
║      │ <<Interface>>     │                                                           ║
║      │ IComponentManager │                                                           ║
║      ├───────────────────┤                                                           ║
║      └──Δ─────Δ──────Δ───┘                                                           ║
║         ¦     ¦      ¦                                                               ║
║  ┌----- ¦-----┘      └----------------------┐                                        ║
║  ¦      ¦                                   ¦                                        ║
║  ¦      ¦            ┌──────────────────────┴─────────────────────────┐              ║
║  ¦      ¦          * │ <<Interface>>                                  │              ║
║  ¦      ¦      ┌─────► ISitemapManager                                │              ║
║  ¦      ¦      │     ├────────────────────────────────────────────────┤ 1            ║
║  ¦      ¦      │     │ SiteMap:IEnumerable<IEndpointContext>          ├──────────┐   ║
║  ¦      ¦      │     ├────────────────────────────────────────────────┤          │   ║
║  ¦      ¦      │     │ Refresh()                                      ◄-----┐    │   ║
║  ¦      ¦      │     │ SearchResource(Uri,SearchContext):SearchResult │     ¦    │   ║
║  ¦      ¦      │     └────────────────────────────────────────────────┘     ¦    │   ║
║  ¦      ¦      │                                                            ¦    │   ║
║  ¦      ¦      │                                                            ¦    │   ║
║  ¦      ¦      │   ┌───────────────────────────────────┐                    ¦    │   ║
║  ¦      ¦      │   │ <<Interface>>                     │                    ¦    │   ║
║  ¦      ¦      │   │ IComponentHub                     │                    ¦    │   ║
║  ¦      ¦      │ 1 ├───────────────────────────────────┤                    ¦    │   ║
║  ¦      ¦      └───┤ SitemapManager:ISitemapManager    │ 1                  ¦    │   ║
║  ¦      ¦          │ ResourceManager:IResourceManager  ├───┐                ¦    │   ║
║  ¦      ¦          │ GetComponentManager(Id)           │   │                ¦    │   ║
║  ¦      ¦          │   :IComponentManager              │   │                ¦    │   ║
║  ¦      ¦          │ GetComponent<IComponentManager>() │   │                ¦    │   ║
║  ¦      ¦          │   :IComponentManager              │   │                ¦    │   ║
║  ¦      ¦          │ …                                 │   │                ¦    │   ║
║  ¦      ¦          └───────────────────────────────────┘   │                ¦    │   ║
║  ¦      ¦                                            ┌─────┘                ¦    │   ║
║  ¦      └-----------┐                                │                      ¦    │   ║
║  ¦                  ¦                              1 │                      ¦    │   ║
║  ¦         ┌────────┴────────────────────────────────▼────────┐             ¦    │   ║
║  ¦         │ <<Interface>>                                    │  Refresh    ¦    │   ║
║  ¦         │ IEndpointManager                                 ├-------------┘    │   ║
║  ¦         ├──────────────────────────────────────────────────┤                  │   ║
║  ¦         │ AddEndpoint:Event                                │                  │   ║
║  ¦         │ RemoveEndpoint:Event                             │                  │   ║
║  ¦       1 ├──────────────────────────────────────────────────┤                  │   ║
║  ¦    ┌────┤ Endpoints:IEnumerable<IEndpointContext>          │                  │   ║
║  ¦    │    ├──────────────────────────────────────────────────┤                  │   ║
║  ¦    │    │ Register<IEndpointContext>(EndpointRegistration) │◄----┐            │   ║
║  ¦    │    │ Remove<IEndpointContext>()                       │     ¦            │   ║
║  ¦    │    │ HandleRequest(IRequest,IEndpointContext):        │     ¦            │   ║
║  ¦    │    │   IResponse                                      │     ¦            │   ║
║  ¦    │    │ GetEndpoints(EndpointType,IApplicationContext):  │     ¦            │   ║
║  ¦    │    │   IEnumerable<IEndpointContext>                  │     ¦            │   ║
║  ¦    │    └──────────────────────────────────────────────────┘     ¦            │   ║
║  ¦    │                                                             ¦            │   ║
║  ¦    │                    ┌────────────────┐                       ¦            │   ║
║  ¦    │                    │ <<Interface>>  │                       ¦            │   ║
║  ¦    │                    │ IContext       │                       ¦            │   ║
║  ¦    │                    ├────────────────┤                       ¦            │   ║
║  ¦    │                    └────────────────┘                       ¦            │   ║
║  ¦    │                            Δ                                ¦            │   ║
║  ¦    │                            ¦                                ¦            │   ║
║  ¦    │                            ¦                                ¦            │   ║
║  ¦    │        ┌───────────────────┴────────────────────┐           ¦            │   ║
║  ¦    │      * │ <<Interface>>                          │ *         ¦            │   ║
║  ¦    └────────► IEndpointContext                       ◄────────────────────────┘   ║
║  ¦             ├────────────────────────────────────────┤           ¦                ║
║  ¦             │ EndpointId:String                      │           ¦                ║
║  ¦             │ PluginContext:IPluginContext           │           ¦                ║
║  ¦             │ ApplicationContext:IApplicationContext │           ¦                ║
║  ¦             │ Conditions:IEnumerable<ICondition>     │           ¦                ║
║  ¦             │ Policies:IEnumerable<IIdentityPolicy>  │           ¦                ║
║  ¦             │ Cache:Bool                             │           ¦                ║
║  ¦             │ Route:IRoute                           │           ¦                ║
║  ¦             └────────────────────────────────────────┘           ¦                ║
║  ¦                                                                  ¦                ║
╚══¦══════════════════════════════════════════════════════════════════¦════════════════╝
   └-------------------------------┐                                  ¦
╔MyPlugin══════════════════════════¦══════════════════════════════════¦════════════════╗
║                                  ¦                                  ¦                ║
║                     ┌────────────┴──────────────┐ Register          ¦                ║
║                     │ MyEndpointManager         ├-------------------┘                ║
║                     ├───────────────────────────┤                                    ║
║                     └───────────────────────────┘                                    ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Endpoints, such as pages or assets, can be uniquely addressed with the help of URIs. The following endpoint types are supported:

|Endpoint type |Description
|--------------|-------------------------
|Asset         |Files from the assembly.
|File          |Files from the file system.
|Page          |An HTML document.
|SettingPage   |An HTML document for setting purposes.
|RestAPI       |A RestAPI-Endpoint.

Parameters can be transferred to the endpoint to be executed in a URI or through form inputs. Furthermore, it is possible to store parameters in the session environment in order to make values available across endpoints. The parameters in the session are valid until the web server is restarted or the session is destroyed. The following parameters are supported:

|Origin       |Scope     |Description
|-------------|----------|-------------------------
|Query string |Parameter |Parameter from the URI, regardless of the HTTP method. Example: http://www.example.com?id=d9869404-6628-464b-8286-9685d4c4ff8b
|Request body |Parameter |Parameter from the content part of the request (e.g. POST, PUT, PATCH), parsed for form content types (url-encoded, multipart, text/plain).
|Path segment |URI       |Parameters that are part of the URI path. Example: http://www.example.com/d9869404-6628-464b-8286-9685d4c4ff8b/edit
|Session      |Session   |Parameters, which are stored in the session. 

### Asset model

**WebExpress** provides automatically generated endpoints, which are made available to the client application. Assets in this context are static resources such as JavaScript files, CSS files, icons, and other files necessary for the presentation and functionality of the application.

To include additional resources such as CSS files in the project, they can be embedded directly within the project configuration. An example of how to include asset files as an embedded resource is shown below:

```xml
<ItemGroup>
	<EmbeddedResource Include="Assets/**/*.*">
		<LogicalName>$(MSBuildProjectName).Assets.%(RecursiveDir)%(Filename)%(Extension)</LogicalName>
	</EmbeddedResource>
</ItemGroup>
```

Assets embedded in each plugin are converted into endpoints by the `AssetManager` and integrated into the application's sitemap. As a central component for managing static resources, the `AssetManager` collects and organizes embedded resources from plugins (such as `WebExpress.WebUI` and `WebExpress.WebApp`). When converting assets, if an asset comes from an external plugin, the `AssetManager` will attach the name of the plugin to the route (e.g. `/server/app/assets/<plugin>/x/y/z`) to ensure unique identification. However, if the asset comes from the plugin that hosts the application, the plugin's subdirectory will be omitted, resulting in a simplified route (e.g. `/server/app/assets/x/y/z`). This approach prevents naming conflicts and ensures consistent resource provisioning across the system.

An asset is registered once per application the plugin belongs to, so its route always begins with an application route - never with the server route alone. Two consequences are easy to overlook:

* The `Icon` of a plugin, an application or a theme records the path as it was declared, prefixed by the route the declaring manager knows at registration time. That value identifies the asset, but it is not necessarily the url the asset is served under. To obtain a reachable uri, look the asset up in the `AssetManager` instead of assembling the route a second time.
* The last part of an asset route depends on how the project embeds its resources. A `LogicalName` that keeps the directory separator yields `assets/img/logo.svg`, the default naming yields `assets/img.logo.svg`. The `EndpointId` of the asset flattens both to the same dotted form and is therefore the stable key for a lookup.

The following asset types are supported by the **WebExpress** system (the mapping lives in `ContentType`; any other extension is served as `Unknown`):

| Type   | Description
|--------|-----------------------
| .7z    | 7-Zip archive
| .avif  | AVIF image
| .bmp   | BMP image
| .css   | CSS stylesheet
| .csv   | CSV file
| .doc   | Microsoft Word
| .docx  | Microsoft Word
| .eot   | Embedded OpenType font
| .exe   | Executable
| .gif   | GIF image
| .gz    | Gzip archive
| .htm   | HTML file
| .html  | HTML file
| .ico   | Icon file
| .jpeg  | JPEG image
| .jpg   | JPEG image
| .js    | JavaScript file
| .json  | JSON file
| .map   | Source map (served as JSON)
| .mjs   | JavaScript module
| .mp3   | MP3 audio
| .mp4   | MP4 video
| .ogg   | Ogg audio/video
| .otf   | OpenType font
| .pdf   | PDF document
| .png   | PNG image
| .ppt   | Microsoft PowerPoint
| .pptx  | Microsoft PowerPoint
| .svg   | SVG image
| .tar   | Tar archive
| .ttf   | TrueType font
| .txt   | Text file
| .vtt   | WebVTT subtitles
| .wasm  | WebAssembly module
| .wav   | WAV audio
| .webm  | WebM video
| .webp  | WebP image
| .woff  | Web Open Font Format
| .woff2 | Web Open Font Format 2
| .xls   | Microsoft Excel
| .xlsx  | Microsoft Excel
| .xlx   | Microsoft Excel (legacy alias)
| .xml   | XML file
| .zip   | ZIP archive

All assets are placed under the "assets" path, which is located within the main directory of the application. This facilitates the organization and access to the necessary resources. It is important to note that the size of embedded resources increases the size of the plugin, which can lead to longer load times and higher memory consumption. Therefore, large files should not be delivered as embedded resources. Below is a UML diagram that highlights the architecture of the `AssetManager` and its management of `Assets`:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║     ┌───────────────────┐                                                            ║
║     │ <<Interface>>     │                                                            ║
║     │ IComponentManager │                                                            ║
║     ├───────────────────┤                                                            ║
║     └──Δ────────────Δ───┘                                                            ║
║        ¦            ¦                                                                ║
║        ¦            └-----------------------------┐                                  ║
║        ¦                                          ¦                                  ║
║        ¦                   ┌──────────────────────┴─────────────────────────┐        ║
║        ¦                 * │ <<Interface>>                                  │        ║
║        ¦             ┌─────► ISitemapManager                                │        ║
║        ¦             │     ├────────────────────────────────────────────────┤ 1      ║
║        ¦             │     │ SiteMap:IEnumerable<IEndpointContext>          ├──┐     ║
║        ¦             │     ├────────────────────────────────────────────────┤  │     ║
║        ¦             │     │ Refresh()                                      │  │     ║
║        ¦             │     │ SearchResource(Uri,SearchContext):SearchResult │  │     ║
║        ¦             │     └────────────────────────────────────────────────┘  │     ║
║        ¦             │                                                         │     ║
║        ¦             │                                                         │     ║
║        ¦             │   ┌────────────────────────────────┐                    │     ║
║        ¦             │   │ <<Interface>>                  │                    │     ║
║        ¦             │   │ IComponentHub                  │                    │     ║
║        ¦             │ 1 ├────────────────────────────────┤                    │     ║
║        └------┐      └───┤ SitemapManager:ISitemapManager │ 1                  │     ║
║               ¦          │ AssetManager:IAssetManager     ├───┐                │     ║
║               ¦          │ …                              │   │                │     ║
║               ¦          └────────────────────────────────┘   │                │     ║
║               ¦                                          ┌────┘                │     ║
║               ¦                                          │                     │     ║
║               ¦                                        1 │                     │     ║
║     ┌─────────┴──────────────────────────────────────────▼───────┐             │     ║
║     │ <<Interface>>                                              │             │     ║
║     │ IAssetManager                                              ├---------┐   │     ║
║     ├────────────────────────────────────────────────────────────┤         ¦   │     ║
║     │ AddAsset:Event                                             │         ¦   │     ║
║     │ RemoveAsset:Event                                          │         ¦   │     ║
║   1 ├────────────────────────────────────────────────────────────┤         ¦   │     ║
║  ┌──┤ Assets:IEnumerable<IAssetContext>                          │         ¦   │     ║
║  │  ├────────────────────────────────────────────────────────────┤         ¦   │     ║
║  │  │ GetAssets(IPluginContext):                                 │         ¦   │     ║
║  │  │   IEnumerable<IAssetContext>                               │         ¦   │     ║
║  │  │ GetAssets(IApplicationContext):                            │         ¦   │     ║
║  │  │   IEnumerable<IAssetContext>                               │         ¦   │     ║
║  │  │ GetAssetRoute(IApplicationContext,                         │         ¦   │     ║
║  │  │   IPluginContext,String):IRoute                            │         ¦   │     ║
║  │  └────────────────────────────────────────────────────────────┘         ¦   │     ║
║  │                                                                         ¦   │     ║
║  │                        ┌────────────────┐                               ¦   │     ║
║  │                        │ <<Interface>>  │                               ¦   │     ║
║  │                        │ IContext       │                               ¦   │     ║
║  │                        ├────────────────┤                               ¦   │     ║
║  │                        └───────Δ────────┘                               ¦   │     ║
║  │                                ¦                                        ¦   │     ║
║  │                                ¦                                        ¦   │     ║
║  │            ┌───────────────────┴────────────────────┐                   ¦   │     ║
║  │            │ <<Interface>>                          │                   ¦   │     ║
║  │            │ IEndpointContext                       │                   ¦   │     ║
║  │            ├────────────────────────────────────────┤                   ¦   │     ║
║  │            │ EndpointId:String                      │                   ¦   │     ║
║  │            │ PluginContext:IPluginContext           │                   ¦   │     ║
║  │            │ ApplicationContext:IApplicationContext │                   ¦   │     ║
║  │            │ Conditions:IEnumerable<ICondition>     │                   ¦   │     ║
║  │            │ Policies:IEnumerable<IIdentityPolicy>  │                   ¦   │     ║
║  │            │ Cache:Bool                             │                   ¦   │     ║
║  │            │ Route:IRoute                           │                   ¦   │     ║
║  │            └──────────────────Δ─────────────────────┘                   ¦   │     ║
║  │                               ¦                                         ¦   │     ║
║  │                               ¦                                         ¦   │     ║
║  │                       ┌───────┴───────┐                                 ¦   │     ║
║  │                     * │ <<Interface>> │ *                               ¦   │     ║
║  └───────────────────────► IAssetContext ◄─────────────────────────────────────┘     ║
║                          ├───────────────┤                                 ¦         ║
║                          └───────────────┘                                 ¦         ║
║                                                                            ¦         ║
╚════════════════════════════════════════════════════════════════════════════¦═════════╝
                                                                             ¦
╔MyPlugin════════════════════════════════════════════════════════════════════¦═════════╗
║                                                                            ¦         ║
║                                    ############                       uses ¦         ║
║                                    # MyAsset  #◄---------------------------┘         ║
║                                    ############                                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Resource model

Resources are typically assets that can come in various forms, such as images, videos, documents, or other files. They serve to provide and support content and functionalities within an application. Unlike assets, especially those provided by the "AssetManager" that reference static content, resources are used to provide dynamic assets. This distinction allows resources to enable greater flexibility and adaptability for applications. The example below demonstrates how to implement a resource:

```csharp
[Segment("E")]
[Policy<AuthenticatedAccessPolicy>]
public sealed class MyResource : IResource
{
    public IResponse Process(IRequest request)
    {
        …
    }
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining resources:

|Attribute       |Type              |Multiplicity |Optional |Description
|----------------|------------------|-------------|---------|----------------
|Segment         |String, String    |1            |Yes      |The path segment of the resource. The first argument is the path segment. The second argument is the display string.
|SegmentInt      |Parameter, String |1            |Yes      |A variable path segment of type `Int`.
|SegmentGuid     |Parameter, String |1            |Yes      |A variable path segment of type `Guid`.
|IncludeSubPaths |Bool              |1            |Yes      |Determines whether all resources below the specified path (including segment) are processed.
|Policy          |`IIdentityPolicy` |n            |Yes      |Grants authority to a policy.
|Condition       |`ICondition`      |n            |Yes      |Condition that must be met for the resource to be available.
|Cache           |-                 |1            |Yes      |Determines whether the resource is created once and reused each time it is called.

A cached resource is created on the first call and persists until the associated plugin is unloaded. Its constructor runs once at instantiation, while the `Process` method is called each time the resource is requested. For non-cached resources, a new instance is created each time they are called.

```
┌────────┐ ┌────────┐ ┌─────────┐ ┌─────────┐
│ Web    │ │ HTTP   │ │ Package │ │ Plugin  │
│ Client │ │ Server │ │ Manager │ │ Manager │              ┌──────────┐
└────┬───┘ └────┬───┘ └────┬────┘ └────┬────┘              │ MyPlugin │
     ¦          ¦          ¦           ¦                   │          │
    ┌┴┐        ┌┴┐        ┌┴┐ Register┌┴┐                  └────┬─────┘
    │ │        │ │        │ ├────────>│ │      Create Instance  ¦
    │ │        │ │        │ │         │ ├─────────────────────>┌┴┐
    │ │        │ │        │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │        Initialization│ │
    │ │        │ │        │ │         │ ├─────────────────────>│ │
    │ │        │ │        │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │                      └─┘
    │ │        │ │        │ │         │ │     ┌─────────┐
    │ │        │ │        │ │         │ │     │ App.    │
    │ │        │ │        │ │         │ │     │ Manager │               ┌───────┐
    │ │        │ │        │ │         │ │     └────┬────┘               │ MyApp │
    │ │        │ │        │ │         │ │          ¦                    │       │
    │ │        │ │        │ │         │ │AddPlugin┌┴┐                   └───┬───┘
    │ │        │ │        │ │         │ ├────────>│ │      Create Instance  ¦
    │ │        │ │        │ │         │ │         │ ├─────────────────────>┌┴┐
    │ │        │ │        │ │         │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │         │ │        Initialization│ │
    │ │        │ │        │ │         │ │         │ ├─────────────────────>│ │
    │ │        │ │        │ │         │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │<--------┤ │                      └─┘
    │ │        │ │        │ │         │ │         └─┘
    │ │        │ │        │ │         │ │
    │ │        │ │        │ │         │ │     ┌──────────┐        ┌──────────┐
    │ │        │ │        │ │         │ │     │ Endpoint │        │ Resource │
    │ │        │ │        │ │         │ │     │ Manager  │        │ Manager  │
    │ │        │ │        │ │         │ │     └────┬─────┘        └────┬─────┘
    │ │        │ │        │ │         │ │          ¦                   ¦
    │ │        │ │        │ │         │ │         ┌┴┐Register         ┌┴┐
    │ │        │ │        │ │         │ │         │ │<────────────────┤ │
    │ │        │ │        │ │         │ │         │ ├---------------->│ │
    │ │        │ │        │ │         │ │         │ │                 │ │
    │ │        │ │        │ │         │ │         │ │                 │ │
    │ │        │ │        │ │         │ │         │ │                 │ │
    │ │        │ │        │ │         │ │         │ │    ┌─────────┐  │ │
    │ │        │ │        │ │         │ │         │ │    │ Sitemap │  │ │
    │ │        │ │        │ │         │ │         │ │    │ Manager │  │ │
    │ │        │ │        │ │         │ │         │ │    └────┬────┘  │ │
    │ │        │ │        │ │         │ │         │ │         ¦       │ │
    │ │        │ │        │ │         │ │         │ │        ┌┴┐      │ │
    │ │        │ │        │ │         │ │AddPlugin│ │        │ │      │ │
    │ │        │ │        │ │         │ ├────────>│ │        │ │      │ │
    │ │        │ │        │ │         │ │         │ │ Refresh│ │      │ │
    │ │        │ │        │ │         │ │         │ ├───────>│ │      │ │
    │ │        │ │        │ │         │ │         │ │<-------┤ │      │ │
    │ │        │ │        │ │         │ │<--------┤ │        │ │      │ │
    │ │        │ │        │ │<--------┤ │         │ │        │ │      │ │
    │ │ Request│ │        │ │         │ │         │ │        │ │      │ │
    │ ├───────>│ │        │ │         │ │     Search Resource│ │      │ │
    │ │        │ ├──────────────────────────────────────────>│ │      │ │ ┌────────────┐
    │ │        │ │<------------------------------------------┤ │      │ │ │ MyResource │
    │ │        │ │        │ │         │ │  Process│ │        │ │      │ │ │            │
    │ │        │ ├───────────────────────────────>│ │          Process│ │ └─────┬──────┘
    │ │        │ │        │ │         │ │         │ ├────────────────>│Create Instance 
    │ │        │ │        │ │         │ │         │ │        │ │      │ ├─────>┌┴┐
    │ │        │ │        │ │         │ │         │ │        │ │      │ │<-----┤ │
    │ │        │ │        │ │         │ │         │ │        │ │      │ │      │ │
    │ │        │ │        │ │         │ │         │ │        │ │      │ Process│ │
    │ │        │ │        │ │         │ │         │ │        │ │      │ ├─────>│ │
    │ │        │ │        │ │         │ │         │ │        │ │      │ │<-----┤ │
    │ │        │ │        │ │         │ │         │ │<----------------┤ │      │ │
    │ │Response│ │<-------------------------------┤ │        │ │      │ │      │ │
    │ │<-------┤ │        │ │         │ │         │ │        │ │      │ │      │ │
    └─┘        └─┘        └─┘         └─┘         └─┘        └─┘      └─┘      └─┘
```

The `ResourceManager` manages all resources. However, these are only accessible through the `SitemapManager`. The interaction of the classes involved is illustrated in the following figure:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║     ┌───────────────────┐                                                            ║
║     │ <<Interface>>     │                                                            ║
║     │ IComponentManager │                                                            ║
║     ├───────────────────┤                                                            ║
║     └──Δ────────────Δ───┘                                                            ║
║        ¦            ¦                                                                ║
║        ¦            └-----------------------------┐                                  ║
║        ¦                                          ¦                                  ║
║        ¦                   ┌──────────────────────┴─────────────────────────┐        ║
║        ¦                 * │ <<Interface>>                                  │        ║
║        ¦             ┌─────► ISitemapManager                                │        ║
║        ¦             │     ├────────────────────────────────────────────────┤ 1      ║
║        ¦             │     │ SiteMap:IEnumerable<IEndpointContext>          ├──┐     ║
║        ¦             │     ├────────────────────────────────────────────────┤  │     ║
║        ¦             │     │ Refresh()                                      │  │     ║
║        ¦             │     │ SearchResource(Uri,SearchContext):SearchResult │  │     ║
║        ¦             │     └────────────────────────────────────────────────┘  │     ║
║        ¦             │                                                         │     ║
║        ¦             │                                                         │     ║
║        ¦             │   ┌──────────────────────────────────┐                  │     ║
║        ¦             │   │ <<Interface>>                    │                  │     ║
║        ¦             │   │ IComponentHub                    │                  │     ║
║        ¦             │ 1 ├──────────────────────────────────┤                  │     ║
║        └------┐      └───┤ SitemapManager:ISitemapManager   │ 1                │     ║
║               ¦          │ ResourceManager:IResourceManager ├───┐              │     ║
║               ¦          │ …                                │   │              │     ║
║               ¦          └──────────────────────────────────┘   │              │     ║
║               ¦                                          ┌──────┘              │     ║
║               ¦                                          │                     │     ║
║               ¦                                        1 │                     │     ║
║     ┌─────────┴──────────────────────────────────────────▼─────────┐           │     ║
║     │ <<Interface>>                                                │           │     ║
║     │ IResourceManager                                             ├-------┐   │     ║
║     ├──────────────────────────────────────────────────────────────┤       ¦   │     ║
║     │ AddResource:Event                                            │       ¦   │     ║
║     │ RemoveResource:Event                                         │       ¦   │     ║
║   1 ├──────────────────────────────────────────────────────────────┤       ¦   │     ║
║  ┌──┤ Resources:IEnumerable<IResourceContext>                      │       ¦   │     ║
║  │  ├──────────────────────────────────────────────────────────────┤       ¦   │     ║
║  │  │ GetResources(IApplicationContext,ResourceId):IResourceContext│       ¦   │     ║
║  │  └──────────────────────────────────────────────────────────────┘       ¦   │     ║
║  │                                                                         ¦   │     ║
║  │                        ┌────────────────┐                               ¦   │     ║
║  │                        │ <<Interface>>  │                               ¦   │     ║
║  │                        │ IContext       │                               ¦   │     ║
║  │                        ├────────────────┤                               ¦   │     ║
║  │                        └───────Δ────────┘                               ¦   │     ║
║  │                                ¦                                        ¦   │     ║
║  │                                ¦                                        ¦   │     ║
║  │            ┌───────────────────┴────────────────────┐                   ¦   │     ║
║  │            │ <<Interface>>                          │                   ¦   │     ║
║  │            │ IEndpointContext                       │                   ¦   │     ║
║  │            ├────────────────────────────────────────┤                   ¦   │     ║
║  │            │ EndpointId:String                      │                   ¦   │     ║
║  │            │ PluginContext:IPluginContext           │                   ¦   │     ║
║  │            │ ApplicationContext:IApplicationContext │                   ¦   │     ║
║  │            │ Conditions:IEnumerable<ICondition>     │                   ¦   │     ║
║  │            │ Policies:IEnumerable<IIdentityPolicy>  │                   ¦   │     ║
║  │            │ Cache:Bool                             │                   ¦   │     ║
║  │            │ Route:IRoute                           │                   ¦   │     ║
║  │            └──────────────────Δ─────────────────────┘                   ¦   │     ║
║  │                               ¦                                         ¦   │     ║
║  │                               ¦                                         ¦   │     ║
║  │                  ┌────────────┴───────────────┐                         ¦   │     ║
║  │                * │ <<Interface>>              │ *                       ¦   │     ║
║  └──────────────────► IResourceContext           ◄─────────────────────────────┘     ║
║                     ├────────────────────────────┤                         ¦         ║
║                     │                            │                         ¦         ║
║                     └────────────────────────────┘                         ¦         ║
║                                                                            ¦         ║
║                          ┌────────────────┐                                ¦         ║
║                          │ <<Interface>>  │                                ¦         ║
║                          │ IComponent     │                                ¦         ║
║                          ├────────────────┤                                ¦         ║
║                          └───────Δ────────┘                                ¦         ║
║                                  ¦                                         ¦         ║
║                                  ¦                                         ¦         ║
║                          ┌───────┴────────┐                                ¦         ║
║                          │ <<Interface>>  │                                ¦         ║
║                          │ IEndpoint      │                                ¦         ║
║                          ├────────────────┤                                ¦         ║
║                          └───────Δ────────┘                                ¦         ║
║                                  ¦                                         ¦         ║
║                                  ¦                                         ¦         ║
║                  ┌───────────────┴─────────────┐                           ¦         ║
║                  │ <<Interface>>               │                           ¦         ║
║                  │ IResource                   │                           ¦         ║
║                  ├─────────────────────────────┤                           ¦         ║
║                  │ Process(IRequest):IResponse │                           ¦         ║
║                  └───────────────Δ─────────────┘                           ¦         ║
║                                  ¦                                         ¦         ║
╚══════════════════════════════════¦═════════════════════════════════════════¦═════════╝
                                   ¦                                         ¦
╔MyPlugin══════════════════════════¦═════════════════════════════════════════¦═════════╗
║                                  ¦                                         ¦         ║
║                   ┌──────────────┴──────────────┐                   create ¦         ║
║                   │ MyResource                  ◄--------------------------┘         ║
║                   ├─────────────────────────────┤                                    ║
║                   │ Process(IRequest):IResponse │                                    ║
║                   └─────────────────────────────┘                                    ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Include model

The include model describes the dynamic integration of client-side resources, such as JavaScript and CSS, into the HTML header. In contrast to the `AssetManager`, which provides static content directly, the `IncludeManager` manages references to scripts and stylesheets. It ensures the correct loading order and handles the consistent registration and deregistration of includes when plugins are loaded or unloaded. The files themselves are delivered individually by the `AssetManager`; the `IncludeManager` only decides which of them a page references and in which order, so the technical file serving relies on the existing infrastructure. There is no bundling or minification step. The following example shows how to implement a JavaScript and a style sheet include:

```csharp
[Scope<IScopeGeneral>]
[Asset("myscript.js")]
[Asset("mycss.css")]
public sealed class MyInclude : IInclude
{
}
```

To better understand the metadata used in the code above, the following table presents the available attributes and their meanings:

|Attribute |Type              |Multiplicity |Optional |Description
|----------|------------------|-------------|---------|----------------
|Cache     |-                 |1            |Yes      |Specifies whether the include is created once and reused with each call.
|Scope     |`IScope`          |n            |Yes      |The scopes of the pages the files are included in.
|Asset     |String            |n            |No       |The file name or path of the JavaScript or style sheet asset, in loading order.

The following sequence diagram illustrates the lifecycle of include resources in interaction with the `IncludeManager`. It shows how JavaScript or CSS files are registered when a plugin is loaded.

```
┌────────┐ ┌────────┐ ┌─────────┐ ┌─────────┐
│ Web    │ │ HTTP   │ │ Package │ │ Plugin  │
│ Client │ │ Server │ │ Manager │ │ Manager │              ┌──────────┐
└────┬───┘ └────┬───┘ └────┬────┘ └────┬────┘              │ MyPlugin │
     ¦          ¦          ¦           ¦                   │          │
    ┌─┐        ┌─┐        ┌─┐ Register┌─┐                  └────┬─────┘
    │ │        │ │        │ ├────────>│ │      Create Instance  ¦
    │ │        │ │        │ │         │ ├─────────────────────>┌─┐
    │ │        │ │        │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │        Initialization│ │
    │ │        │ │        │ │         │ ├─────────────────────>│ │
    │ │        │ │        │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │                      └─┘
    │ │        │ │        │ │         │ │     ┌─────────┐
    │ │        │ │        │ │         │ │     │ App.    │
    │ │        │ │        │ │         │ │     │ Manager │               ┌───────┐
    │ │        │ │        │ │         │ │     └────┬────┘               │ MyApp │
    │ │        │ │        │ │         │ │          ¦                    │       │
    │ │        │ │        │ │         │ │AddPlugin┌─┐                   └───┬───┘
    │ │        │ │        │ │         │ ├────────>│ │      Create Instance  ¦
    │ │        │ │        │ │         │ │         │ ├─────────────────────>┌─┐
    │ │        │ │        │ │         │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │         │ │        Initialization│ │
    │ │        │ │        │ │         │ │         │ ├─────────────────────>│ │
    │ │        │ │        │ │         │ │         │ │<---------------------┤ │
    │ │        │ │        │ │         │ │<--------┤ │                      └─┘
    │ │        │ │        │ │         │ │         └─┘
    │ │        │ │        │ │         │ │
    │ │        │ │        │ │         │ │     ┌──────────┐        ┌─────────┐
    │ │        │ │        │ │         │ │     │ Endpoint │        │ Include │
    │ │        │ │        │ │         │ │     │ Manager  │        │ Manager │
    │ │        │ │        │ │         │ │     └────┬─────┘        └────┬────┘
    │ │        │ │        │ │         │ │          ¦                   ¦     ┌─────────┐
    │ │        │ │        │ │         │ │         ┌─┐                 ┌─┐    │ My      │
    │ │        │ │        │ │         │ │         │ │                 │ │    │ Include │
    │ │        │ │        │ │         │ │         │ │                 │ │    └────┬────┘
    │ │        │ │        │ │         │ │         │ │            Create Instance  ¦
    │ │        │ │        │ │         │ │         │ │                 │ ├───────>┌─┐
    │ │        │ │        │ │         │ │         │ │Register         │ │<-------└─┘
    │ │        │ │        │ │         │ │         │ │<────────────────┤ │
    │ │        │ │        │ │         │ │         │ ├---------------->│ │
    │ │        │ │        │ │         │ │         │ │    ┌─────────┐  │ │
    │ │        │ │        │ │         │ │         │ │    │ Sitemap │  │ │
    │ │        │ │        │ │         │ │         │ │    │ Manager │  │ │
    │ │        │ │        │ │         │ │         │ │    └────┬────┘  │ │
    │ │        │ │        │ │         │ │         │ │         ¦       │ │
    │ │        │ │        │ │         │ │         │ │        ┌─┐      │ │
    │ │        │ │        │ │         │ │AddPlugin│ │        │ │      │ │
    │ │        │ │        │ │         │ ├────────>│ │        │ │      │ │
    │ │        │ │        │ │         │ │         │ │ Refresh│ │      │ │
    │ │        │ │        │ │         │ │         │ ├───────>│ │      │ │
    │ │        │ │        │ │         │ │         │ │<-------┤ │      │ │
    │ │        │ │        │ │         │ │<--------┤ │        │ │      │ │
    │ │        │ │        │ │<--------┤ │         │ │        │ │      │ │
    └─┘        └─┘        └─┘         └─┘         └─┘        └─┘      └─┘
```

When a page is rendered, the visual tree asks the `IncludeManager` for the includes whose scopes match the page and writes a script or link element per file; the browser then fetches each file from its asset endpoint like any other asset.

The following class diagram illustrates the architecture of the `IncludeManager` for managing JavaScript and CSS includes. The `IncludeManager` is integrated as a central component in the `IComponentHub` and coordinates the dynamic integration of client-side resources. It does not serve any files itself: an `IIncludeContext` lists the files (`IncludeFile` with its `TypeInclude` and file name) and the scopes, and the visual tree turns them into script and link elements whose files are delivered by the asset endpoints.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║     ┌───────────────────┐                                                            ║
║     │ <<Interface>>     │                                                            ║
║     │ IComponentManager │                                                            ║
║     ├───────────────────┤                                                            ║
║     └──Δ────────────Δ───┘                                                            ║
║        ¦            ¦                                                                ║
║        ¦            └-----------------------------┐                                  ║
║        ¦                                          ¦                                  ║
║        ¦                   ┌──────────────────────┴─────────────────────────┐        ║
║        ¦                 * │ <<Interface>>                                  │        ║
║        ¦             ┌─────► ISitemapManager                                │        ║
║        ¦             │     ├────────────────────────────────────────────────┤ 1      ║
║        ¦             │     │ SiteMap:IEnumerable<IEndpointContext>          ├──┐     ║
║        ¦             │     │ Refresh()                                      │  │     ║
║        ¦             │     │ SearchResource(Uri,SearchContext):SearchResult │  │     ║
║        ¦             │     └────────────────────────────────────────────────┘  │     ║
║        ¦             │                                                         │     ║
║        ¦             │   ┌──────────────────────────────────┐                  │     ║
║        ¦             │   │ <<Interface>>                    │                  │     ║
║        ¦             │   │ IComponentHub                    │                  │     ║
║        ¦             │ 1 ├──────────────────────────────────┤                  │     ║
║        ¦             └───┤ SitemapManager:ISitemapManager   │ 1                │     ║
║        ¦                 │ IncludeManager:IIncludeManager   ├───┐              │     ║
║        ¦                 │ …                                │   │              │     ║
║        ¦                 └──────────────────────────────────┘   │              │     ║
║        ¦                                       ┌────────────────┘              │     ║
║        └-----------------┐                     │                               │     ║
║                          ¦                   1 │                               │     ║
║                ┌─────────┴─────────────────────▼────────┐                      │     ║
║                │ <<Interface>>                          │                      │     ║
║                │ IIncludeManager                        │                      │     ║
║                ├────────────────────────────────────────┤                      │     ║
║                │ AddInclude:Event                       │                      │     ║
║                │ RemoveInclude:Event                    │                      │     ║
║              1 ├────────────────────────────────────────┤                      │     ║
║  ┌─────────────┤ Includes:IEnumerable<IIncludeContext>  │                      │     ║
║  │             ├────────────────────────────────────────┤                      │     ║
║  │             │ GetIncludes(IApplicationContext):      │                      │     ║
║  │             │   IEnumerable<IIncludeContext>         │                      │     ║
║  │             │ GetIncludes(IApplicationContext,Type): │                      │     ║
║  │             │   IEnumerable<IIncludeContext>         │                      │     ║
║  │             └────────────────────────────────────────┘                      │     ║
║  │                                                                             │     ║
║  │                        ┌────────────────┐                                   │     ║
║  │                        │ <<Interface>>  │                                   │     ║
║  │                        │ IContext       │                                   │     ║
║  │                        ├────────────────┤                                   │     ║
║  │                        └───────Δ────────┘                                   │     ║
║  │                                ¦                                            │     ║
║  │            ┌───────────────────┴────────────────────┐                       │     ║
║  │          * │ <<Interface>>                          │ *                     │     ║
║  └────────────► IIncludeContext                        ◄───────────────────────┘     ║
║               ├────────────────────────────────────────┤                             ║
║               │ IncludeId:ComponentId                  │                             ║
║               │ PluginContext:IPluginContext           │                             ║
║               │ ApplicationContext:IApplicationContext │                             ║
║               │ Cache:Bool                             │ 1    * ┌──────────────────┐ ║
║               │ Files:IEnumerable<IncludeFile>         ├────────► IncludeFile      │ ║
║               │ Scopes:IEnumerable<Type>               │        ├──────────────────┤ ║
║               └────────────────────────────────────────┘        │ Type:TypeInclude │ ║
║                                                                 │ FileName:String  │ ║
║                         ┌────────────────┐                      └──────────────────┘ ║
║                         │ <<Interface>>  │                                           ║
║                         │ IComponent     │                                           ║
║                         ├────────────────┤                                           ║
║                         └───────Δ────────┘                                           ║
║                                 ¦                                                    ║
║                         ┌───────┴────────┐                                           ║
║                         │ <<Interface>>  │                                           ║
║                         │ IInclude       │                                           ║
║                         ├────────────────┤                                           ║
║                         └───────Δ────────┘                                           ║
║                                 ¦                                                    ║
╚═════════════════════════════════¦════════════════════════════════════════════════════╝
                                  ¦
╔MyPlugin═════════════════════════¦════════════════════════════════════════════════════╗
║                                 ¦                                                    ║
║                         ┌───────┴────────┐                                           ║
║                         │ MyInclude      │                                           ║
║                         ├────────────────┤                                           ║
║                         └────────────────┘                                           ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Page model

Pages are a fundamental component of web applications, serving as the primary interface through which users interact with the content and functionalities provided by the application. Pages can contain a variety of elements, including text, images, videos, forms, and interactive components, all designed to enhance the user experience. When a plugin is loaded, pages marked as page are automatically identified and included in the sitemap. This process ensures that all relevant pages are easily accessible and properly indexed. Pages are virtual constructs, implemented through specific derivations such as HTML documents, dynamic web pages, or single-page applications (SPAs). The following example demonstrates the implementation of a page:

```csharp
[Title("my page")]
[Scope<IScopeGeneral>]
[Policy<AuthenticatedAccessPolicy>]
public sealed class MyPage : IPage
{
    public void Process(IRenderContext renderContext, VisualTree visualTree)
    {
    }
}
```

To clearly illustrate the metadata described in the code above, the table below outlines the available attributes and their respective details for defining pages:

|Attribute       |Type              |Multiplicity |Optional |Description
|----------------|------------------|-------------|---------|----------------
|Title           |String            |1            |Yes      |The name of the page. This can be an internationalization key.
|Description     |String            |1            |Yes      |The description of the page. This can be a key to internationalization.
|WebIcon         |IIcon             |1            |Yes      |The icon that represents the page graphically.
|Segment         |String, String    |1            |Yes      |The path segment of the resource. The first argument is the path segment. The second argument is the display string.
|SegmentInt      |Parameter, String |1            |Yes      |A variable path segment of type `Int`.
|SegmentGuid     |Parameter, String |1            |Yes      |A variable path segment of type `Guid`.
|IncludeSubPaths |Bool              |1            |Yes      |Determines whether all resources below the specified path (including segment) are processed.
|Scope           |`IScope`          |n            |Yes      |The scope of the page.
|Policy          |`IIdentityPolicy` |n            |Yes      |Grants authority to a policy.
|Condition       |`ICondition`      |n            |Yes      |Condition that must be met for the resource to be available.
|Cache           |-                 |1            |Yes      |Determines whether the resource is created once and reused each time it is called.
|Domain          |`IDomain`         |n            |Yes      |Associates the page with one or more logical domains. Domains represent functional areas, modules or workspaces and can be used for routing, filtering or contextual grouping.

Web pages are resources that are rendered in an HTML tree before delivery. The visual tree, which `Process` receives next to the render context, is responsible for the display of the page. The following UML diagram illustrates the relationships and internal structure between `Page` and the `PageManager`.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║      ┌───────────────────┐                                                           ║
║      │ <<Interface>>     │                                                           ║
║      │ IComponentManager │                                                           ║
║      ├───────────────────┤                                                           ║
║      └──Δ─────────────Δ──┘                                                           ║
║         ¦             ¦                                                              ║
║         ¦             └------------------------┐                                     ║
║         ¦                                      ¦                                     ║
║         ¦               ┌──────────────────────┴─────────────────────────┐           ║
║         ¦             * │ <<Interface>>                                  │           ║
║         ¦         ┌─────► ISitemapManager                                │           ║
║         ¦         │     ├────────────────────────────────────────────────┤ 1         ║
║         ¦         │     │ SiteMap:IEnumerable<IEndpointContext>          ├──────┐    ║
║         ¦         │     ├────────────────────────────────────────────────┤      │    ║
║         ¦         │     │ Refresh()                                      │      │    ║
║         ¦         │     │ SearchResource(Uri,SearchContext):SearchResult │      │    ║
║         ¦         │     └────────────────────────────────────────────────┘      │    ║
║         ¦         │                                                             │    ║
║         ¦         └───────────────┐                                             │    ║
║         ¦                         │                                             │    ║
║         ¦                         │   ┌────────────────────────────────┐        │    ║
║         ¦                         │   │ <<Interface>>                  │        │    ║
║         ¦                         │   │ IComponentHub                  │        │    ║
║         ¦                         │ 1 ├────────────────────────────────┤        │    ║
║         ¦                         └───┤ SitemapManager:ISitemapManager │        │    ║
║         └------┐                  ┌───┤ PageManager:IPageManager       │        │    ║
║                ¦                  │ 1 │ …                              │        │    ║
║                ¦                  │   └────────────────────────────────┘        │    ║
║                ¦                  └──────────────────┐                          │    ║
║                ¦                                     │                          │    ║
║                ¦                                   1 │                          │    ║
║      ┌─────────┴─────────────────────────────────────▼──────┐                   │    ║
║      │ <<Interface>>                                        ├---------┐         │    ║
║      │ IPageManager                                         │         ¦         │    ║
║      ├──────────────────────────────────────────────────────┤         ¦         │    ║
║      │ AddPage:Event                                        │         ¦         │    ║
║      │ RemovePage:Event                                     │         ¦         │    ║
║    1 ├──────────────────────────────────────────────────────┤         ¦         │    ║
║   ┌──┤ Pages:IEnumerable<IPageContext>                      │         ¦         │    ║
║   │  ├──────────────────────────────────────────────────────┤         ¦         │    ║
║   │  │ GetPage(IApplicationContext,PageId):IPageContext     │         ¦         │    ║
║   │  └──────────────────────────────────────────────────────┘         ¦         │    ║
║   │                                                                   ¦         │    ║
║   │                        ┌────────────────┐                         ¦         │    ║
║   │                        │ <<Interface>>  │                         ¦         │    ║
║   │                        │ IContext       │                         ¦         │    ║
║   │                        ├────────────────┤                         ¦         │    ║
║   │                        └───────Δ────────┘                         ¦         │    ║
║   │                                ¦                                  ¦         │    ║
║   │                                ¦                                  ¦         │    ║
║   │            ┌───────────────────┴────────────────────┐             ¦         │    ║
║   │            │ <<Interface>>                          │             ¦         │    ║
║   │            │ IEndpointContext                       │             ¦         │    ║
║   │            ├────────────────────────────────────────┤             ¦         │    ║
║   │            │ EndpointId:String                      │             ¦         │    ║
║   │            │ PluginContext:IPluginContext           │             ¦         │    ║
║   │            │ ApplicationContext:IApplicationContext │             ¦         │    ║
║   │            │ Conditions:IEnumerable<ICondition>     │             ¦         │    ║
║   │            │ Policies:IEnumerable<IIdentityPolicy>  │             ¦         │    ║
║   │            │ Cache:Bool                             │             ¦         │    ║
║   │            │ Route:IRoute                           │             ¦         │    ║
║   │            └────────────────────Δ───────────────────┘             ¦         │    ║
║   │                                 ¦                                 ¦         │    ║
║   │                                 ¦                                 ¦         │    ║
║   │                  ┌──────────────┴─────────────┐                   ¦         │    ║
║   │                * │ <<Interface>>              │ *                 ¦         │    ║
║   └──────────────────► IPageContext               ◄─────────────────────────────┘    ║
║                      ├────────────────────────────┤                   ¦              ║
║                      │ PageIcon:IIcon             │                   ¦              ║
║                      │ PageTitle:String           │                   ¦              ║
║                      │ Scopes:IEnumerable<Type>   │                   ¦              ║
║                      └────────────────────────────┘                   ¦              ║
║                                                                       ¦              ║
║                            ┌────────────────┐                         ¦              ║
║                            │ <<Interface>>  │                         ¦              ║
║                            │ IComponent     │                         ¦              ║
║                            ├────────────────┤                         ¦              ║
║                            └───────Δ────────┘                         ¦              ║
║                                    ¦                                  ¦              ║
║                                    ¦                                  ¦              ║
║                            ┌───────┴────────┐                         ¦              ║
║                            │ <<Interface>>  │                         ¦              ║
║                            │ IEndpoint      │                         ¦              ║
║                            ├────────────────┤                         ¦              ║
║                            └───────Δ────────┘                         ¦              ║
║                                    ¦                                  ¦              ║
║                                    ¦   ┌─────────────┐                ¦              ║
║                  ┌─────────────────┴───│ TVisualTree │─┐              ¦              ║
║                  │ <<Interface>>       └─────────────┘ │              ¦              ║
║                  │ IPage                               │              ¦              ║
║                  ├─────────────────────────────────────┤              ¦              ║
║                  │ Process(IRenderContext,TVisualTree) │              ¦              ║
║                  └────────────────Δ────────────────────┘              ¦              ║
║                                   ¦                                   ¦              ║
╚═══════════════════════════════════¦═══════════════════════════════════¦══════════════╝
                                    ¦                                   ¦     
╔MyPlugin═══════════════════════════¦═══════════════════════════════════¦══════════════╗
║                                   ¦                                   ¦              ║
║               ┌───────────────────┴─────────────────┐          create ¦              ║
║               │ MyPage                              ◄-----------------┘              ║
║               ├─────────────────────────────────────┤                                ║
║               │ Process(IRenderContext,TVisualTree) │                                ║
║               └─────────────────────────────────────┘                                ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Rendering a page in **WebExpress** involves converting it into an HTML tree, which is then sent to the requesting client for viewing. 

 - `IRenderContext`: Provides all necessary information for the rendering process: the endpoint, the page context and the current request.
 - `IVisualTree`: Represents the HTML tree constructed during the rendering process. It can implement various derivatives of the VisualTree class to offer different templates. A template defines the structure and appearance of a page.

This ensures each page is correctly rendered and sent to the client. To better understand the composition and functionality of the `RenderContext`, refer to the UML diagram below for a comprehensive visualization:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║             ┌──────────────────────────┐                                             ║
║             │ <<Interface>>            │                                             ║
║             │ IRenderContext           │                                             ║
║             ├──────────────────────────┤                                             ║
║             │ Endpoint:IEndpoint       │                                             ║
║             │ PageContext:IPageContext │                                             ║
║             │ Request:IRequest         │          ┌──────────────────────────────┐   ║
║             └─────────────Δ────────────┘          │ <<Interface>>                │   ║
║                           ¦                       │ IVisualTreeContext           │   ║
║                           ¦                       ├──────────────────────────────┤   ║
║                           ¦                       │ Request:IRequest             │   ║
║ ┌─────────────────────────┴────────────────────┐  │ Uri:IUri                     │   ║
║ │ RenderContext                                │  │ RenderContext:IRenderContext │   ║
║ ├──────────────────────────────────────────────┤  ├──────────────────────────────┤   ║
║ │ Endpoint:IEndpoint                           │  └──────────────────────────────┘   ║
║ │ PageContext:IPageContext                     │                                     ║
║ │ Request:IRequest                             │                                     ║
║ ├──────────────────────────────────────────────┤                                     ║
║ │ RenderContext(Endpoint,PageContext,IRequest) │                                     ║
║ └─────────────────────────Δ────────────────────┘                                     ║
║                           │                                                          ║
║                           │             ┌──────────────────────────────────────┐     ║
║                           │             │ <<Interface>>                        │     ║
║                           │             │ IVisualTree                          │     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             │ Render(IVisualTreeContext):IHtmlNode │     ║
║                           │             └───────────────────Δ──────────────────┘     ║
║                           │                                 ¦                        ║
╚═══════════════════════════│═════════════════════════════════¦════════════════════════╝
                            │                                 ¦
╔WebExpress.WebUI═══════════│═════════════════════════════════¦════════════════════════╗
║                           │                                 ¦                        ║
║                           │             ┌───────────────────┴──────────────────┐     ║
║                           │             │ <<Interface>>                        │     ║
║                           │             │ IVisualTreeControl                   │     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             │ Title:string                         │     ║
║                           │             │ Favicons:List<Favicon>               │     ║
║                           │             │ Styles:List<string>                  │     ║
║                           │             │ HeaderScriptLinks:List<string>       │     ║
║                           │             │ …                                    │     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             │ Render(IVisualTreeContext):IHtmlNode │     ║
║                           │             └───────────────────Δ──────────────────┘     ║
║                           │                                 ¦                        ║
╚═══════════════════════════│═════════════════════════════════¦════════════════════════╝
                            │                                 ¦
╔WebExpress.WebApp══════════│═════════════════════════════════¦════════════════════════╗
║                           │                                 ¦                        ║
║                           │             ┌───────────────────┴──────────────────┐     ║
║                           │             │ <<Interface>>                        │     ║
║                           │             │ IVisualTreeWebApp                    │     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             │ Theme:IThemeWebApp                   │     ║
║                           │             │ …                                    │     ║
║                           │             ├──────────────────────────────────────┤     ║
║                           │             │ Render(IVisualTreeContext):IHtmlNode │     ║
║                           │             └───────────────────Δ──────────────────┘     ║
║                           │                                 ¦                        ║
╚═══════════════════════════│═════════════════════════════════¦════════════════════════╝ 
                            │                                 ¦
╔MyPlugin═══════════════════│═════════════════════════════════¦════════════════════════╗
║                           │                                 ¦                        ║
║  ┌────────────────────────┴───────────────────────┐         ¦                        ║
║  │ MyRenderContext                                │         ¦                        ║
║  ├────────────────────────────────────────────────┤         ¦                        ║
║  ├────────────────────────────────────────────────┤         ¦                        ║
║  │ MyRenderContext(Endpoint,PageContext,IRequest) │         ¦                        ║
║  └───────────────────────┬────────────────────────┘         ¦                        ║
║                          ¦                                  ¦                        ║
║                          ¦                                  ¦                        ║
║                          ¦     create   ┌───────────────────┴──────────────────┐     ║
║                          └--------------► MyVisualTree                         │     ║
║                                         ├──────────────────────────────────────┤     ║
║                                         │ Theme:IThemeWebApp                   │     ║
║                                         │ Title:string                         │     ║
║                                         │ Favicons:List<Favicon>               │     ║
║                                         │ Styles:List<string>                  │     ║
║                                         │ HeaderScriptLinks:List<string>       │     ║
║                                         │ …                                    │     ║
║                                         ├──────────────────────────────────────┤     ║
║                                         │ Render(IVisualTreeContext):IHtmlNode │     ║
║                                         └──────────────────────────────────────┘     ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

**WebExpress** supports the creation of `IVisualTree` instances through dependency injection. This approach allows dependencies to be automatically provided when an instance of a component is created. The following constructor parameters can be injected:

| Constructor Parameter | Description 
|-----------------------|-------------
| `IComponentHub`       | The central hub for managing all components. 
| `I<*>Manager`         | A specific manager from `IComponentHub` (e.g., `IResourceManager`).
| `IComponentId`        | The unique identifier of the component. 
| `IHttpServerContext`  | The context of the HTTP server.

By leveraging dependency injection, all required dependencies are automatically supplied when the component instance is created.

### Setting page model

Setting page templates are utilized to manage and configure web applications. Each settings page is required to implement the `ISettingPage` interface. The following UML diagram illustrates the relationships and structures:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║   ┌────────────────────────────────────────┐                                         ║
║   │ <<Interface>>                          │                                         ║
║   │ IComponentHub                          │                                         ║
║   ├────────────────────────────────────────┤ 1                                       ║
║   │ SettingPageManager:ISettingPageManager ├────────┐                                ║
║   │ …                                      │        │                                ║
║   └────────────────────────────────────────┘        │                                ║
║                                                     │                                ║
║   ┌────────────────────────────────────┐            │                                ║
║   │ <<Interface>>                      │            │                                ║
║   │ IComponentManager                  │            │                                ║
║   ├────────────────────────────────────┤            │                                ║
║   └──────────────────Δ─────────────────┘            │                                ║
║                      ¦                              │                                ║
║                 ┌----┘                              │                                ║
║                 ¦                                 1 │                                ║
║        ┌────────┴───────────────────────────────────▼────────────┐                   ║
║        │ <<Interface>>                                           │                   ║
║        │ ISettingPageManager                                     ├--------------┐    ║
║        ├─────────────────────────────────────────────────────────┤              ¦    ║
║        │ AddSettingPage:Event                                    │              ¦    ║
║        │ RemoveSettingPage:Event                                 │              ¦    ║
║        │ AddSettingCategory:Event                                │              ¦    ║
║        │ RemoveSettingCategory:Event                             │              ¦    ║
║        │ AddSettingGroup:Event                                   │              ¦    ║
║        │ RemoveSettingGroup:Event                                │              ¦    ║
║        ├─────────────────────────────────────────────────────────┤ 1            ¦    ║
║      1 │ SettingCategories:IEnumerable<ISettingCategoryContext>  ├───────┐      ¦    ║
║   ┌────┤ SettingGroups:IEnumerable<ISettingGroupContext>         │ 1     │      ¦    ║
║   │    │ SettingPages:IEnumerable<ISettingPageContext>           ├──┐    │      ¦    ║
║   │    ├─────────────────────────────────────────────────────────┤  │    │      ¦    ║
║   │    │ GetSettingPages(Type):                                  │  │    │      ¦    ║
║   │    │  IEnumerable<ISettingPageContext>                       │  │    │      ¦    ║
║   │    │ GetSettingPages(Type, IApplicationContext):             │  │    │      ¦    ║
║   │    │  IEnumerable<ISettingPageContext>                       │  │    │      ¦    ║
║   │    │ GetSettingPages(IApplicationContext,category):          │  │    │      ¦    ║
║   │    │  IEnumerable<ISettingPageContext>                       │  │    │      ¦    ║
║   │    │ GetSettingPages(IApplicationContext,                    │  │    │      ¦    ║
║   │    │  ISettingCategoryContext,                               │  │    │      ¦    ║
║   │    │  ISettingGroupContext):IEnumerable<ISettingPageContext> │  │    │      ¦    ║
║   │    │ GetFirstSettingPage(IApplicationContext,                │  │    │      ¦    ║
║   │    │  ISettingCategoryContext):ISettingPageContext           │  │    │      ¦    ║
║   │    │ GetCategories(IApplicationContext):                     │  │    │      ¦    ║
║   │    │  IEnumerable<ISettingCategoryContext>                   │  │    │      ¦    ║
║   │    │ GetGroups(IApplicationContext,ISettingCategoryContext): │  │    │      ¦    ║
║   │    │  IEnumerable<ISettingGroupContext>                      │  │    │      ¦    ║
║   │    └─────────────────────────────────────────────────────────┘  │    │      ¦    ║
║   │                                                                 │    │      ¦    ║
║   │                   ┌────────────────┐                            │    │      ¦    ║
║   │                   │ <<Interface>>  │                            │    │      ¦    ║
║   │                   │ IContext       │                            │    │      ¦    ║
║   │                   ├────────────────┤                            │    │      ¦    ║
║   │                   └───────Δ────────┘                            │    │      ¦    ║
║   │                           ¦                                     │    │      ¦    ║
║   │                           ¦                                     │    │      ¦    ║
║   │       ┌───────────────────┴────────────────────┐                │    │      ¦    ║
║   │       │ <<Interface>>                          │                │    │      ¦    ║
║   │       │ IEndpointContext                       │                │    │      ¦    ║
║   │       ├────────────────────────────────────────┤                │    │      ¦    ║
║   │       │ EndpointId:String                      │                │    │      ¦    ║
║   │       │ PluginContext:IPluginContext           │                │    │      ¦    ║
║   │       │ ApplicationContext:IApplicationContext │                │    │      ¦    ║
║   │       │ Conditions:IEnumerable<ICondition>     │                │    │      ¦    ║
║   │       │ Policies:IEnumerable<IIdentityPolicy>  │                │    │      ¦    ║
║   │       │ Cache:Bool                             │                │    │      ¦    ║
║   │       │ Route:IRoute                           │                │    │      ¦    ║
║   │       └───────────────────Δ────────────────────┘                │    │      ¦    ║
║   │                           ¦     ┌───────────────────────────────┘  * │      ¦    ║
║   │                           ¦     │               ┌────────────────────▼────┐ ¦    ║
║   │                       ┌---┘     │             1 │ <<Interface>>           │ ¦    ║
║   │                       ¦         │          ┌────► ISettingCategoryContext │ ¦    ║
║   │                       ¦       * │          │    ├─────────────────────────┤ ¦    ║
║   │      ┌────────────────┴─────────▼───────┐  │    │ Icon:PropertyIcon       │ ¦    ║
║   │      │ <<Interface>>                    │  │    │ Name:String             │ ¦    ║
║   │      │ ISettingPageContext              │  │    │ Description:String      │ ¦    ║
║   │      ├──────────────────────────────────┤  │    │ Section:SettingSection  │ ¦    ║
║   │      │ Hide:Bool                        │  │    └─────────────────────────┘ ¦    ║
║   │      │ PageIcon:IIcon                   │  │                                ¦    ║
║   │      │ PageTitle:String                 │ 1│                                ¦    ║
║   │      │ Category:ISettingCategoryContext ├──┘       ┌─────────────────┐      ¦    ║
║   │   ┌──┤ Group:ISettingGroupContext       │ 1      1 │ <<Enumeration>> │      ¦    ║
║   │   │  │ Section:SettingSection           ├──────────► SettingSection  │      ¦    ║
║   │   │  └──────────────────────────────────┘          ├─────────────────┤      ¦    ║
║   │   │                                                │ Preferences     │      ¦    ║
║ * │ 1 │                                                │ Primary         │      ¦    ║
║ ┌─▼───▼─────────────────────┐    ┌───────────────┐     │ Secondary       │      ¦    ║
║ │ <<Interface>>             │    │ <<Interface>> │     └─────────────────┘      ¦    ║
║ │ ISettingGroupContext      │    │ IComponent    │                              ¦    ║
║ ├───────────────────────────┤    ├───────────────┤                              ¦    ║
║ │ Icon:PropertyIcon         │    └───────Δ───────┘                              ¦    ║
║ │ Name:String               │            ¦                                      ¦    ║
║ │ Description:String        │            ¦                                      ¦    ║
║ │ Category:                 │    ┌───────┴───────┐                              ¦    ║
║ │   ISettingCategoryContext │    │ <<Interface>> │                              ¦    ║
║ │ Section:SettingSection    │    │ IEndpoint     │                              ¦    ║
║ └───────────────────────────┘    ├───────────────┤                              ¦    ║
║                                  └───────Δ───────┘                              ¦    ║
║                                          ¦                                      ¦    ║
║                                          ¦   ┌─────────────┐                    ¦    ║
║                        ┌─────────────────┴───│ TVisualTree │─┐                  ¦    ║
║                        │ <<Interface>>       └─────────────┘ │                  ¦    ║
║                        │ ISettingPage                        │                  ¦    ║
║                        ├─────────────────────────────────────┤                  ¦    ║
║                        │ Process(IRenderContext,TVisualTree) │                  ¦    ║
║                        └─────────────────Δ───────────────────┘                  ¦    ║
║                                          ¦                                      ¦    ║
╚══════════════════════════════════════════¦══════════════════════════════════════¦════╝
                                           ¦                                      ¦     
╔MyPlugin══════════════════════════════════¦══════════════════════════════════════¦════╗
║                                          ¦                                      ¦    ║
║                        ┌─────────────────┴───────────────────┐           create ¦    ║
║                        │ MySettingPage                       ◄------------------┘    ║
║                        ├─────────────────────────────────────┤                       ║
║                        │ Process(IRenderContext,TVisualTree) │                       ║
║                        └─────────────────────────────────────┘                       ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Setting categories serve the purpose of organizing settings at the highest level and help users navigate large settings interfaces efficiently. The example below demonstrates how a category can be defined in code:

```csharp
[WebIcon<IconInfoCircle>]
[Name("SettingCategory A")]
[Description("Description of category a.")]
[SettingSection(SettingSection.Primary)]
public sealed class MySettingCategory : ISettingCategory
{
}
```

The following attributes are available for a settings category, which organizes settings at the highest level:

|Attribute       |Type             |Multiplicity |Optional |Description
|----------------|-----------------|-------------|---------|--------------
|WebIcon         |IIcon            |1            |Yes      |An icon displayed alongside the category link.
|Name            |String           |1            |Yes      |Human-readable name or internationalization key for the category.
|Description     |String           |1            |Yes      |Human-readable description or internationalization key for the category.
|SettingSection  |SettingSection   |1            |Yes      |Specifies the section for displaying the entry.

Setting groups provide a way to structure settings within categories, offering a more granular organization. Below is an example of how a group can be defined in code:

```csharp
[WebIcon<IconInfoCircle>]
[Name("SettingGroup A")]
[Description("Description of group a.")]
[SettingCategory<MySettingCategory>]
[SettingSection(SettingSection.Primary)]
public sealed class MySettingGroup : ISettingGroup
{
}
```

The following attributes are available for a settings group, which structures settings within a category:

|Attribute       |Type             |Multiplicity |Optional |Description
|----------------|-----------------|-------------|---------|--------------
|WebIcon         |IIcon            |1            |Yes      |An icon displayed alongside the group link.
|Name            |String           |1            |Yes      |Human-readable name or internationalization key for the group.
|Description     |String           |1            |Yes      |Human-readable description or internationalization key for the group.
|SettingCategory |ISettingCategory |1            |Yes      |Each setting group can have a setting category. If no `SettingCategory` is specified, the settings group will not be associated with a category.
|SettingSection  |SettingSection   |1            |Yes      |Specifies the section for displaying the entry.

Setting pages define the individual interfaces where the settings are presented. These pages make use of categories and groups to provide an organized experience. Below is an example of how a settings page can be defined in code:

```csharp
[WebIcon<IconInfoCircle>]
[SettingGroup<MySettingGroup>]
[SettingSection(SettingSection.Primary)]
public sealed class MySettingPage : ISettingPage<VisualTree>
{
    public void Process(IRenderContext renderContext, VisualTree visualTree)
    {
    }
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining a settings page:

|Attribute      |Type             |Multiplicity |Optional |Description
|---------------|-----------------|-------------|---------|--------------
|Title          |String           |1            |Yes      |The title of the setting page. This can be a key to internationalization.
|Description    |String           |1            |Yes      |The description of the setting page. This can be a key to internationalization.
|WebIcon        |IIcon            |1            |Yes      |An icon to be displayed along with the link to the settings page.
|SettingGroup   |ISettingGroup    |1            |Yes      |Each setting page can have a setting group. If no `SettingGroup` is specified, the settings page will not be associated with a group.
|SettingSection |SettingSection   |1            |Yes      |Determines the section in which the entry is displayed in the setting sidebar.
|SettingHide    |-                |1            |Yes      |Hides the page from the settings navigation.
|Scope          |`IScope`         |n            |Yes      |The scope of the page.
|Domain         |`IDomain`        |n            |Yes      |Associates the page with one or more logical domains. Domains represent functional areas, modules or workspaces and can be used for routing, filtering or contextual grouping.

### RestAPI model

A REST API (Representational State Transfer Application Programming Interface) is an interface that allows resources to be accessed and manipulated via the HTTP protocol. REST APIs are designed to be simple and scalable by following the principles of REST, such as stateless communication, use of HTTP methods, and resource orientation. By using REST APIs, applications can exchange and integrate data between different systems, facilitating the development of distributed and modular applications.

The integration of REST APIs into **WebExpress** offers several advantages that make the application more dynamic and reactive:

- **Flexibility and scalability**: REST APIs make it possible to develop and scale different frontend and backend components independently of each other. This means that changes can be made to one component without affecting the others, making it easier to maintain and evolve the application.
- **Real-time data refresh**: By using REST APIs, data can be exchanged in real time between the client and the server. This allows **WebExpress** to respond instantly to user actions and dynamically update the interface without having to reload the entire page.
- **Interoperability**: REST APIs are platform-independent and can be used by various programming languages and frameworks. This makes it easier to integrate **WebExpress** with other systems and services, which expands the functionality and reach of the application.
- **Reusability**: The modular and standardized interfaces of REST APIs make it possible to reuse functions once developed in different parts of the application or even in other projects. This saves development time and resources.
- **Improved user experience**: By leveraging REST APIs, **WebExpress** can provide a more responsive and interactive user interface. Users can seamlessly navigate through the application and receive instant feedback on their actions, increasing user satisfaction and engagement.

REST APIs supply data to various components, whether the user interface, automation scripts or external web applications. They form the central communication layer between frontend, backend logic and other systems, ensuring a consistent and flexible data flow in modern web applications.

Within **WebExpress**, REST endpoints are abstracted through the `IRestApi` interface. Each REST resource inherits from `IEndpoint`, integrating it into the framework’s routing and security model. A REST API can represent any form of HTTP-based, stateless data exchange between client and server—ranging from search queries and specialized service resources to custom operations and complex integration scenarios.

One of the main uses of REST APIs is to implement CRUD (Create, Retrieve, Update, Delete) operations. These basic operations allow data to be created, retrieved, updated, and deleted, and form the backbone of many web applications. In **WebExpress**, CRUD operations are supported by a framework that provides HTML and REST API templates to enable a generic view and processing.

```
    ┌─────────┐         ┌─────────┐         ┌─────────┐         ┌─────────┐
    │ Web     │         │ HTTP    │         │ Resource│         │ REST-   │
    │ Client  │         │ Server  │         │ Rest    │         │ API     │
    └────┬────┘         └────┬────┘         └────┬────┘         └────┬────┘
         ¦                   ¦                   ¦                   ¦
        ┌┴┐     POST Request┌┴┐                 ┌┴┐                 ┌┴┐
  create│ ├────────────────>│ │          Process│ │                 │ │
        │ │                 │ ├────────────────>│ │           Create│ │
        │ │                 │ │                 │ ├────────────────>│ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │<----------------│ │
        │ │Response (201)   │ │<----------------│ │                 │ │
        │ │<----------------│ │                 │ │                 │ │
        └┬┘                 └┬┘                 └┬┘                 └┬┘
         ¦                   ¦                   ¦                   ¦ 
        ┌┴┐      GET Request┌┴┐                 ┌┴┐                 ┌┴┐
retrieve│ ├────────────────>│ │          Process│ │                 │ │
        │ │                 │ ├────────────────>│ │         Retrieve│ │
        │ │                 │ │                 │ ├────────────────>│ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │<----------------│ │
        │ │Response (200)   │ │<----------------│ │                 │ │
        │ │<----------------│ │                 │ │                 │ │
        └┬┘                 └┬┘                 └┬┘                 └┬┘
         ¦                   ¦                   ¦                   ¦ 
        ┌┴┐    PATCH Request┌┴┐                 ┌┴┐                 ┌┴┐
  update│ ├────────────────>│ │          Process│ │                 │ │
        │ │                 │ ├────────────────>│ │           Update│ │
        │ │                 │ │                 │ ├────────────────>│ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │<----------------│ │
        │ │Response (200)   │ │<----------------│ │                 │ │
        │ │<----------------│ │                 │ │                 │ │
        └┬┘                 └┬┘                 └┬┘                 └┬┘
         ¦                   ¦                   ¦                   ¦ 
        ┌┴┐   DELETE Request┌┴┐                 ┌┴┐                 ┌┴┐
  delete│ ├────────────────>│ │          Process│ │                 │ │
        │ │                 │ ├────────────────>│ │           Delete│ │
        │ │                 │ │                 │ ├────────────────>│ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │                 │ │
        │ │                 │ │                 │ │<----------------│ │
        │ │Response (200)   │ │<----------------│ │                 │ │
        │ │<----------------│ │                 │ │                 │ │
        └─┘                 └─┘                 └─┘                 └─┘           
```

CRUD operations are mapped by the REST API by the following operations (RFC 7231 and RFC 5789):

|CRUD operation   |REST API  |Description
|-----------------|----------|-----------------
|Create           |POST      |create record
|Retrieve (Read)  |GET       |read record(s)
|Update           |PUT/PATCH |update record
|Delete (Destroy) |DELETE    |delete record

The version of a REST API is not declared through an attribute; it is derived from the namespace of the endpoint class. A namespace segment of the form `_1_` or `V1` (e.g. `MyPlugin.WWW.Api._1_`) yields version `1` and surfaces as the `1` segment of the route after `api` (e.g. `/api/1/orders`); without such a segment, version `1` is assumed.

The following code selection contains an example class called `MyRestApi` that implements a REST API in **WebExpress** (`IRestApiCrud` is provided by `WebExpress.WebApp`):

```csharp
[Policy<SystemAccessPolicy>]
public sealed class MyRestApi : IRestApiCrud
{
    [Method(RequestMethod.POST)]
    public IResponse Create(IRequest request) {…}
    
    [Method(RequestMethod.GET)]
    public IResponse Retrieve(IRequest request) {…}
    
    [Method(RequestMethod.PUT)]
    [Method(RequestMethod.PATCH)]
    public IResponse Update(IRequest request) {…}
    
    [Method(RequestMethod.DELETE)]
    public IResponse Delete(IRequest request) {…}
}
```

This class uses various attributes to define the CRUD operations. Below are the descriptions of the attributes used in the rest api classes:

|Attribute       |Type              |Multiplicity |Optional |Description
|----------------|------------------|-------------|---------|----------------
|Segment         |String, String    |1            |Yes      |The path segment of the REST API. The first argument is the path segment. The second argument is the display string.
|SegmentInt      |Parameter, String |1            |Yes      |A variable path segment of type `Int`.
|SegmentGuid     |Parameter, String |1            |Yes      |A variable path segment of type `Guid`.
|IncludeSubPaths |Bool              |1            |Yes      |Determines whether all resources below the specified path (including segment) are processed.
|Policy          |`IIdentityPolicy` |n            |Yes      |Grants authority to a policy.
|Condition       |`ICondition`      |n            |Yes      |Condition that must be met for the resource to be available.
|Cache           |-                 |1            |Yes      |Determines whether the resource is created once and reused each time it is called.

The following diagram outlines how the class structure and interactions for the REST API are defined:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║   ┌────────────────────────────────────┐                                             ║
║   │ <<Interface>>                      │                                             ║
║   │ IComponentManager                  │                                             ║
║   ├────────────────────────────────────┤                                             ║
║   └─────Δ───────────────────────Δ──────┘                                             ║
║         ¦                       ¦                                                    ║
║         ¦                       └-----------------┐                                  ║
║         ¦                                         ¦                                  ║
║         ¦                * ┌──────────────────────┴───────────────────── ───┐        ║
║         ¦                  │ <<Interface>>                                  │        ║
║         ¦            ┌─────► ISitemapManager                                │        ║
║         ¦            │     ├────────────────────────────────────────────────┤ 1      ║
║         ¦            │     │ SiteMap:IEnumerable<IEndpointContext>          ├──┐     ║
║         ¦            │     ├────────────────────────────────────────────────┤  │     ║
║         ¦            │     │ Refresh()                                      │  │     ║
║         ¦            │     │ SearchResource(Uri,SearchContext):SearchResult │  │     ║
║         ¦            │     └────────────────────────────────────────────────┘  │     ║
║         ¦            │                                                         │     ║
║         ¦            └───────────────┐                                         │     ║
║         ¦                            │                                         │     ║
║         ¦                            │   ┌────────────────────────────────┐    │     ║
║         ¦                            │   │ <<Interface>>                  │    │     ║
║         ¦                            │   │ IComponentHub                  │    │     ║
║         ¦                            │ 1 ├────────────────────────────────┤    │     ║
║         ¦                            └───┤ SitemapManager:ISitemapManager │    │     ║
║         └--------------┐             ┌───┤ RestApiManager:IRestApiManager │    │     ║
║                        ¦             │ 1 │ …                              │    │     ║
║                        ¦             │   └────────────────────────────────┘    │     ║
║                        ¦             └────┐                                    │     ║
║                        ¦                  │                                    │     ║
║                        ¦                1 │                                    │     ║
║              ┌─────────┴──────────────────▼────────────────┐                   │     ║
║              │ <<Interface>>                               │                   │     ║
║              │ IRestApiManager                             ├--------------┐    │     ║
║              ├─────────────────────────────────────────────┤              ¦    │     ║
║              │ AddRestApi:Event                            │              ¦    │     ║
║              │ RemoveRestApi:Event                         │              ¦    │     ║
║            1 ├─────────────────────────────────────────────┤              ¦    │     ║
║   ┌──────────┤ RestApis:IEnumerable<IRestApiContext>       │              ¦    │     ║
║   │          ├─────────────────────────────────────────────┤              ¦    │     ║
║   │          │ GetRestApi(IApplicationContext,RestApiId):  │              ¦    │     ║
║   │          │   IRestApiContext                           │              ¦    │     ║
║   │          └─────────────────────────────────────────────┘              ¦    │     ║
║   │                                                                       ¦    │     ║
║   │                        ┌────────────────┐                             ¦    │     ║
║   │                        │ <<Interface>>  │                             ¦    │     ║
║   │                        │ IContext       │                             ¦    │     ║
║   │                        ├────────────────┤                             ¦    │     ║
║   │                        └───────Δ────────┘                             ¦    │     ║
║   │                                ¦                                      ¦    │     ║
║   │                                ¦                                      ¦    │     ║
║   │            ┌───────────────────┴────────────────────┐                 ¦    │     ║
║   │            │ <<Interface>>                          │                 ¦    │     ║
║   │            │ IEndpointContext                       │                 ¦    │     ║
║   │            ├────────────────────────────────────────┤                 ¦    │     ║
║   │            │ EndpointId:String                      │                 ¦    │     ║
║   │            │ PluginContext:IPluginContext           │                 ¦    │     ║
║   │            │ ApplicationContext:IApplicationContext │                 ¦    │     ║
║   │            │ Conditions:IEnumerable<ICondition>     │                 ¦    │     ║
║   │            │ Policies:IEnumerable<IIdentityPolicy>  │                 ¦    │     ║
║   │            │ Cache:Bool                             │                 ¦    │     ║
║   │            │ Route:IRoute                           │                 ¦    │     ║
║   │            └───────────────────Δ────────────────────┘                 ¦    │     ║
║   │                                ¦                                      ¦    │     ║
║   │                                ¦                                      ¦    │     ║
║   │             * ┌────────────────┴───────────────────┐                  ¦    │     ║
║   └───────────────► <<Interface>>                      │ *                ¦    │     ║
║                   │ IRestApiContext                    ◄───────────────────────┘     ║
║                   ├────────────────────────────────────┤                  ¦          ║
║                   │ Methods:                           │ 1                ¦          ║
║                   │   IEnumerable<RequestMethod>       ├─────┐            ¦          ║
║                   │ Version:UInt                       │     │            ¦          ║
║                   └────────────────────────────────────┘     │            ¦          ║
║                                                              │            ¦          ║
║                            ┌───────────────┐                 │            ¦          ║
║                            │ <<Interface>> │               * │            ¦          ║
║                            │ IComponent    │        ┌────────▼─────────┐  ¦          ║
║                            ├───────────────┤        │ <<Enumeration>>  │  ¦          ║
║                            └───────Δ───────┘        │ RequestMethod    │  ¦          ║
║                                    ¦                ├──────────────────┤  ¦          ║
║                                    ¦                │ POST             │  ¦          ║
║                            ┌───────┴───────┐        │ GET              │  ¦          ║
║                            │ <<Interface>> │        │ PATCH            │  ¦          ║
║                            │ IEndpoint     │        │ PUT              │  ¦          ║
║                            ├───────────────┤        │ DELETE           │  ¦          ║
║                            └───────Δ───────┘        └──────────────────┘  ¦          ║
║                                    ¦                                      ¦          ║
║                                    ¦                                      ¦          ║
║                            ┌───────┴───────┐                              ¦          ║
║                            │ <<Interface>> │                              ¦          ║
║                            │ IRestApi      │                              ¦          ║
║                            ├───────────────┤                              ¦          ║
║                            └───────Δ───────┘                              ¦          ║
║                                    ¦                                      ¦          ║
╚════════════════════════════════════¦══════════════════════════════════════¦══════════╝
                                     ¦                                      ¦
╔WebExpress.WebApp═══════════════════¦══════════════════════════════════════¦══════════╗
║                                    ¦                                      ¦          ║
║                    ┌───────────────┴──────────────┐                       ¦          ║
║                    │ <<Interface>>                │                       ¦          ║
║                    │ IRestApiCrud                 │                       ¦          ║
║                    ├──────────────────────────────┤                       ¦          ║
║                    │ Create(IRequest):IResponse   │                       ¦          ║
║                    │ Retrieve(IRequest):IResponse │                       ¦          ║
║                    │ Update(IRequest):IResponse   │                       ¦          ║
║                    │ Delete(IRequest):IResponse   │                       ¦          ║
║                    └───────────────Δ──────────────┘                       ¦          ║
║                                    ¦                                      ¦          ║
╚════════════════════════════════════¦══════════════════════════════════════¦══════════╝
                                     ¦                                      ¦
╔MyPlugin════════════════════════════¦══════════════════════════════════════¦══════════╗
║                                    ¦                                      ¦          ║
║                    ┌───────────────┴──────────────┐                create ¦          ║
║                    │ MyRestApi                    ◄-----------------------┘          ║
║                    ├──────────────────────────────┤                                  ║
║                    │ Create(IRequest):IResponse   │                                  ║
║                    │ Retrieve(IRequest):IResponse │                                  ║
║                    │ Update(IRequest):IResponse   │                                  ║
║                    │ Delete(IRequest):IResponse   │                                  ║
║                    └──────────────────────────────┘                                  ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

In **WebExpress**, the CRUD REST APIs work closely with the `RestForm` control from `WebExpress.WebApp` to provide a fully data‑driven user interface. UI display controls (such as the table control) serve as examples of how records can be presented in a structured format, retrieved through the Table REST API’s `Retrieve` method. They send GET requests to the assigned REST resource and support features such as pagination, sorting, and filtering. Whenever the underlying data changes through POST, PATCH, or DELETE operations, the table can automatically refresh to reflect the current state. 

The `RestForm` component provides a generic form that is directly connected to the CRUD REST API. It automatically detects whether the form is in creation or editing mode and sends POST, PUT, or PATCH requests accordingly. Optionally, a delete function can be integrated, which triggers a DELETE request. The fields of the `RestForm` are dynamically bound to the properties of the REST model, eliminating the need for manual mapping.

By combining UI display controls and `RestForm`, a complete CRUD workflow emerges. These display controls present all existing records, while the `RestForm` enables their creation, modification, and deletion. The REST API serves as the central interface between the user interface and the data model. Changes to the dataset become visible immediately without requiring a page reload. This tight integration between the REST API and the UI components makes **WebExpress** particularly reactive, modular, and easy to maintain. Developers can create complex, interactive applications with minimal effort, based on standardized HTTP operations while still offering a high level of usability.


```
┌─────────┐                ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│ Web     │                │ HTTP    │     │ Page    │     │ Form    │     │ Table   │
│ Client  │                │ Server  │     │         │     │ Page    │     │ API     │
└────┬────┘                └────┬────┘     └────┬────┘     └────┬────┘     └────┬────┘
     ¦                          ¦               ¦               ¦               ¦
    ┌┴┐                        ┌┴┐             ┌┴┐             ┌┴┐             ┌┴┐
    │ │             GET Request│ │             │ │             │ │             │ │
    │ ├───────────────────────>│ │      Process│ │             │ │             │ │
    │ │                        │ ├────────────>│ │             │ │             │ │
    │ │                        │ │HTML         │ │             │ │             │ │
    │ │Response (200)          │ │<------------│ │             │ │             │ │
    │ │<-----------------------│ │             │ │             │ │             │ │
    │ │                        │ │             │ │             │ │             │ │
    │ │  ┌─────────┐           │ │             │ │             │ │             │ │
    │ │  │ Table   │           │ │             │ │             │ │             │ │
    │ │  │ Control │           │ │             │ │             │ │             │ │
    │ │  └────┬────┘           │ │             │ │             │ │             │ │
    │ │Create ¦                │ │             │ │             │ │             │ │
    │ ├─────>┌┴┐       Retrieve│ │             │ │             │ │             │ │
    │ │      │ ├──────────────>│ │             │ │             │ │     Retrieve│ │
    │ │      │ │               │ ├────────────────────────────────────────────>│ │
    │ │      │ │               │ │JSON         │ │             │ │             │ │
    │ │      │ │Response (200) │ │<--------------------------------------------│ │
    │ │  Edit│ │<--------------│ │             │ │             │ │             │ │
    │ │   ┌──┤ │               │ │             │ │             │ │             └─┘
    │ │   └─>│ │    GET Request│ │             │ │             │ │
    │ ├───────────────────────>│ │             │ │      Process│ │
    │ │      │ │               │ ├────────────────────────────>│ │
    │ │      │ │               │ │HTML         │ │             │ │
    │ │Response (200)          │ │<----------------------------│ │
    │ │<-----------------------│ │             │ │             │ │ 
    │ │      │ │               │ │             │ │             │ │ 
    │ │      │ │  ┌─────────┐  │ │             │ │             │ │         ┌─────────┐
    │ │      │ │  │ RestForm│  │ │             │ │             │ │         │ CRUD    │
    │ │Show  │ │  │ Control │  │ │             │ │             │ │         │ API     │
    │ │Modal │ │  └────┬────┘  │ │             │ │             │ │         └────┬────┘
    │ ├──┐   │ │       ¦       │ │             │ │             │ │              ¦
    │ │<─┘   │ │Create┌┴┐      │ │             │ │             │ │             ┌┴┐
    │ ├──────────────>│Retrieve│ │             │ │             │ │             │ │
    │ │      │ │      │ ├─────>│ │             │ │             │ │     Retrieve│ │
    │ │      │ │      │ │      │ ├────────────────────────────────────────────>│ │
    │ │      │ │      │ │      │ │JSON         │ │             │ │             │ │
    │ │      │ │      │ │      │ │<--------------------------------------------│ │
    │ │      │ │      │ │<-----│ │             │ │             │ │             │ │
    │ │      │ │      │ │Response (200)        │ │             │ │             │ │
    │ │      │ │      │ │      │ │             │ │             │ │             │ │
    │ │      │ │      │ │Update│ │             │ │             │ │             │ │
    │ │      │ │      │ ├─────>│ │             │ │             │ │       Update│ │
    │ │      │ │      │ │      │ ├────────────────────────────────────────────>│ │
    │ │      │ │      │ │      │ │             │ │             │ │             │ │
    │ │      │ │      │ │      │ │<--------------------------------------------│ │
    │ │      │ Destroy│ │<-----│ │             │ │             │ │             │ │
    │ ├──────────────>│ │Response (204)        │ │             │ │             │ │
    │ │      │ │      └X┘      │ │             │ │             │ │             │ │
    │ │      │ │               │ │             │ │             │ │             │ │
    └─┘      └─┘               └─┘             └─┘             └─┘             └─┘
```

## WebSocket model

WebExpress supports WebSocket connections as an additional communication channel alongside traditional HTTP request/response endpoints. WebSocket endpoints are registered as specialized endpoint contexts (`ISocketContext`) within the sitemap/endpoint management system and are delegated by the HttpServer to the appropriate handler when a request arrives. WebSocket endpoints are implemented as components (`ISocket`), analogous to page or REST API endpoints, and are managed through a socket manager (`ISocketManager`). The sitemap contains a route for each socket endpoint, allowing incoming URIs to be mapped to the appropriate socket context using the familiar sitemap lookup mechanism.

The following illustration depicts the basic architecture of the WebSocket model. Multiple clients can simultaneously establish persistent connections to the server. These connections are recognized by the `HttpServer` and routed through the sitemap to the appropriate socket endpoints.

```
╔══════════════════════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║      ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐        ║
║      │ Client 1 │   │ Client 2 │   │ Client 3 │   │ Client … │   │ Client n │        ║
║      └────▲─────┘   └────▲─────┘   └────▲─────┘   └────▲─────┘   └────▲─────┘        ║
║           │              │              │              │              │              ║
║           │              │              │              │              │              ║
║           └──────────────┴──────────────┼──────────────┴──────────────┘              ║
║                                         │                                            ║
║                                         │                                            ║
║                                   ┌─────▼──────┐                                     ║
║                                   │ WebExpress │                                     ║
║                                   └────────────┘                                     ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Every WebSocket connection follows the typical flow of WebSocket communication. A client first sends a connection request to a server, which forwards it to a responsible management component. There, a new socket instance is created. Afterwards, the WebSocket handshake takes place, during which the server confirms the protocol switch with “101 Switching Protocols”. Once the handshake is complete, the socket instance receives incoming messages through the management layer and can likewise send its own messages back to the client via the same path.

```
   ┌─────────┐         ┌─────────┐         ┌─────────┐         ┌─────────┐
   │ Web     │         │ HTTP    │         │ Socket  │         │ My-     │
   │ Client  │         │ Server  │         │ Manager │         │ Socket  │
   └────┬────┘         └────┬────┘         └────┬────┘         └────┬────┘
        ¦                   ¦                   ¦                   ¦
       ┌┴┐       Ws Request┌┴┐                 ┌┴┐                 ┌┴┐
 create│ ├────────────────>│ │ HandleConnection│ │                 │ │
       │ │                 │ ├────────────────>│ │           Create│ │
       │ │                 │ │                 │ ├────────────────>│ │
       │ │                 │ │                 │ │                 │ │
       │ │Handshake (101)  │ │                 │ │<----------------│ │
       │ │<------------------------------------│ │                 │ │
       │ │                 │ │                 │ │      OnConnected│ │
       │ │                 │ │                 │ ├────────────────>│ │
       │ │                 │ │                 │ │                 │ │
       │ │                 │ │                 │ │<----------------│ │
       │ │                 │ │<----------------│ │                 │ │
       └┬┘                 └┬┘                 └┬┘                 └┬┘
        ¦                   ¦                   ¦                   ¦ 
       ┌┴┐                 ┌┴┐                 ┌┴┐          receive┌┴┐
receive│ ├────────────────────────────────────────────────────────>│ │
       │ │                 │ │                 │ │                 │ │
       │ │                 │ │                 │ │                 │ │
       │ │<--------------------------------------------------------│ │
       └┬┘                 └┬┘                 └┬┘                 └┬┘
        ¦                   ¦                   ¦                   ¦ 
       ┌┴┐send             ┌┴┐                 ┌┴┐                 ┌┴┐
   send│ │<────────────────────────────────────────────────────────┤ │
       │ │                 │ │                 │ │                 │ │
       │ │                 │ │                 │ │                 │ │
       │ │-------------------------------------------------------->│ │
       └─┘                 └─┘                 └─┘                 └─┘
```

An established WebSocket connection is represented at runtime by a dedicated socket endpoint, which acts as the concrete communication interface through which all WebSocket messages are received and transmitted. For clarity regarding how such an endpoint is configured, the following table summarizes the available metadata attributes and their respective roles in defining these resources:

|Attribute      |Type                   |Multiplicity |Optional |Description
|---------------|-----------------------|-------------|---------|------------- 
|Policy         |`IIdentityPolicy`      |n            |Yes      |Grants authority to a policy.
|Condition      |`ICondition`           |n            |Yes      |Condition that must be met for the resource to be available. 
|MessageType    |`SocketMessageType`    |1            |Yes      |Defines the message type (`Text` or `Binary`). 
|SubProtocol    |String                 |1            |Yes      |Specifies the sub‑protocol that the socket must use. 
|MaxMessageSize |ULong                  |1            |Yes      |Sets the maximum allowed message size for incoming messages.

The example implements the `ISocket` interface in the `MySocket` class, demonstrating how to accept a WebSocket connection, receive and send messages, and handle connection closure and errors:

```csharp
[MessageType(SocketMessageType.Text)]
[SubProtocol("chat")]
[MaxMessageSize(1024)]
[Policy<PublicAccessPolicy>]
public sealed class MySocket : ISocket
{
    /// <summary>
    /// Invoked after the websocket handshake has been accepted.
    /// </summary>
    public async Task OnConnectedAsync(ISocketConnection webSocket)
    {
        ...
    }
}
```

The UML diagram illustrates the class structure and interactions for web socket endpoints in **WebExpress**, including the `ComponentHub`, `SitemapManager`, `SocketManager`, and `ISocketContext`, as well as the delegation of the upgrade process, connection lifecycle, and message handling to concrete ISocket handlers.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║   ┌────────────────────────────────────┐                                             ║
║   │ <<Interface>>                      │                                             ║
║   │ IComponentManager                  │                                             ║
║   ├────────────────────────────────────┤                                             ║
║   └─────Δ───────────────────────Δ──────┘                                             ║
║         ¦                       ¦                                                    ║
║         ¦                       └-----------------┐                                  ║
║         ¦                                         ¦                                  ║
║         ¦                * ┌──────────────────────┴─────────────────────────┐        ║
║         ¦                  │ <<Interface>>                                  │        ║
║         ¦            ┌─────► ISitemapManager                                │        ║
║         ¦            │     ├────────────────────────────────────────────────┤ 1      ║
║         ¦            │     │ SiteMap:IEnumerable<IEndpointContext>          ├──┐     ║
║         ¦            │     ├──────────────────────────────────────────v─────┤  │     ║
║         ¦            │     │ Refresh()                                      │  │     ║
║         ¦            │     │ SearchResource(Uri,SearchContext):SearchResult │  │     ║
║         ¦            │     └────────────────────────────────────────────────┘  │     ║
║         ¦            │                                                         │     ║
║         ¦            └───────────────┐                                         │     ║
║         ¦                            │                                         │     ║
║         ¦                            │   ┌────────────────────────────────┐    │     ║
║         ¦                            │   │ <<Interface>>                  │    │     ║
║         ¦                            │   │ IComponentHub                  │    │     ║
║         ¦                            │ 1 ├────────────────────────────────┤    │     ║
║         ¦                            └───┤ SitemapManager:ISitemapManager │    │     ║
║         └--------------┐             ┌───┤ SocketManager:ISocketManager   │    │     ║
║                        ¦             │ 1 │ …                              │    │     ║
║                        ¦             │   └────────────────────────────────┘    │     ║
║                        ¦             └────┐                                    │     ║
║                        ¦                1 │                                    │     ║
║              ┌─────────┴──────────────────▼────────────────┐                   │     ║
║              │ <<Interface>>                               │                   │     ║
║              │ ISocketManager                              ├--------------┐    │     ║
║              ├─────────────────────────────────────────────┤              ¦    │     ║
║              │ AddSocket:Event                             │              ¦    │     ║
║              │ RemoveSocket:Event                          │              ¦    │     ║
║            1 ├─────────────────────────────────────────────┤              ¦    │     ║
║   ┌──────────┤ Sockets:IEnumerable<ISocketContext>         │              ¦    │     ║
║   │          ├─────────────────────────────────────────────┤              ¦    │     ║
║   │          │ GetSockets(IPluginContext):                 │              ¦    │     ║
║   │          │   IEnumerable<ISocketContext>               │              ¦    │     ║
║   │          │ GetSocket(IApplicationContext,socketId):    │              ¦    │     ║
║   │          │   ISocketContext                            │              ¦    │     ║
║   │          └─────────────────────────────────────────────┘              ¦    │     ║
║   │                                                                       ¦    │     ║
║   │                         ┌───────────────┐                             ¦    │     ║
║   │                         │ <<Interface>> │                             ¦    │     ║
║   │                         │ IContext      │                             ¦    │     ║
║   │                         ├───────────────┤                             ¦    │     ║
║   │                         └───────Δ───────┘                             ¦    │     ║
║   │                                 ¦                                     ¦    │     ║
║   │                                 ¦                                     ¦    │     ║
║   │             ┌───────────────────┴────────────────────┐                ¦    │     ║
║   │             │ <<Interface>>                          │                ¦    │     ║
║   │             │ IEndpointContext                       │                ¦    │     ║
║   │             ├────────────────────────────────────────┤                ¦    │     ║
║   │             │ EndpointId:String                      │                ¦    │     ║
║   │             │ PluginContext:IPluginContext           │                ¦    │     ║
║   │             │ ApplicationContext:IApplicationContext │                ¦    │     ║
║   │             │ Conditions:IEnumerable<ICondition>     │                ¦    │     ║
║   │             │ Policies:IEnumerable<IIdentityPolicy>  │                ¦    │     ║
║   │             │ Cache:Bool                             │                ¦    │     ║
║   │             │ Route:IRoute                           │                ¦    │     ║
║   │             └───────────────────Δ────────────────────┘                ¦    │     ║
║   │                                 ¦                                     ¦    │     ║
║   │                                 ¦                                     ¦    │     ║
║   │                   ┌─────────────┴───────────────┐                     ¦    │     ║
║   │                 * │ <<Interface>>               │ *                   ¦    │     ║
║   └───────────────────► ISocketContext              ◄──────────────────────────┘     ║
║                       ├─────────────────────────────┤                     ¦          ║
║                       │ SupportedSubProtocol:string │                     ¦          ║
║                       │ MaxMessageSize:ULong?       │                     ¦          ║
║                       │ RequiresAuthentication:bool │                     └----┐     ║
║                       └─────────────────────────────┘                          ¦     ║
║                                                                                ¦     ║
║                                                ┌───────────────────────────┐   ¦     ║
║                                                │ <<Interface>>             │   ¦     ║
║                            ┌───────────────┐   │ ISocketConnection         │   ¦     ║
║                            │ <<Interface>> │   ├───────────────────────────┤   ¦     ║
║                            │ IComponent    │   │ TextMessageReceived:      │   ¦     ║
║                            ├───────────────┤   │   Event                   │   ¦     ║
║                            └───────Δ───────┘   │ BinaryMessageReceived:    │   ¦     ║
║                                    ¦           │   Event                   │   ¦     ║
║                                    ¦           ├───────────────────────────┤   ¦     ║
║                            ┌───────┴───────┐   │ SendTextAsync(String,     │   ¦     ║
║                            │ <<Interface>> │   │   CancellationToken):Task │   ¦     ║
║                            │ IEndpoint     │   │ SendBinaryAsync(Byte[],   │   ¦     ║
║                            ├───────────────┤   │   CancellationToken):Task │   ¦     ║
║                            └───────Δ───────┘   │ CloseAsync(String,        │   ¦     ║
║                                    ¦           │   CancellationToken):Task │   ¦     ║
║                                    ¦           └───────────────────────────┘   ¦     ║
║                  ┌─────────────────┴───────────────┐                           ¦     ║
║                  │ <<Interface>>                   │                           ¦     ║
║                  │ ISocket                         │                           ¦     ║
║                  ├─────────────────────────────────┤                           ¦     ║
║                  │ OnConnectedAsync(               │                           ¦     ║
║                  │   ISocketConnection):Task       │                           ¦     ║
║                  └─────────────────Δ───────────────┘                           ¦     ║
║                                    ¦                                           ¦     ║
╚════════════════════════════════════¦═══════════════════════════════════════════¦═════╝
                                     ¦                                           ¦
╔MyPlugin════════════════════════════¦═══════════════════════════════════════════¦═════╗
║                                    ¦                                           ¦     ║
║                  ┌─────────────────┴───────────────┐                    create ¦     ║
║                  │ MySocket                        ◄---------------------------┘     ║
║                  ├─────────────────────────────────┤                                 ║
║                  │ OnConnectedAsync(               │                                 ║
║                  │   ISocketConnection):Task       │                                 ║
║                  └─────────────────────────────────┘                                 ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Because WebSocket connections are long-lived and stateful, the number of concurrently connected clients has a direct impact on resource consumption. In typical deployment scenarios, a single **WebExpress** instance can maintain several thousand simultaneous WebSocket connections. Each active WebSocket endpoint instance consumes memory for connection metadata, protocol buffers, and message queues. Under realistic workloads, this results in an estimated baseline footprint of approximately 20–60 KB per connection, depending on message frequency, enabled subprotocols, and application level state. CPU load scales primarily with message throughput rather than connection count, as idle connections impose minimal overhead due to the event driven processing model. To support high-traffic scenarios, **WebExpress** relies on asynchronous message handling within the ISocket implementation and efficient dispatching through the `ISocketManager`. This design avoids thread-per-connection models and enables the system to scale horizontally by running multiple application instances behind a load balancer; the [Cluster model](#cluster-model) describes how a message reaches clients connected to another instance. Backpressure handling is essential for preventing overload when clients produce messages faster than the server can process them. **WebExpress** enforces configurable message size limits and can reject or close connections that exceed throughput or buffer constraints. For applications with high message rates, batching, throttling, or protocol level compression may be applied to reduce CPU and network overhead.

## Sitemap model

In a sitemap, all endpoints are listed with their route path. When a web client calls a resource, the associated endpoint is determined from the sitemap and returned to the caller.

The basic concept of the sitemap is based on mapping the physical file structure of the assembly directly as a routing hierarchy. Each folder corresponds to a segment of the route path, with the entire directory structure being converted into a namespace hierarchy during compilation. For example, a path such as `WWW/Blog/Post` becomes the namespace `WWW.Blog.Post`, which serves as the foundation for deriving the route path. Within these namespaces, the contained classes (such as `Index.cs`, `Add.cs`, or `Edit.cs`) define the specific endpoints of the corresponding segment. In this process, `Index.cs` functions as the default endpoint, meaning that this filename is not explicitly included in the URI. Thus, a class like `WWW.Blog.Post.Index.cs` results in the route `/blog/post`.

It is important to note that the algorithm removes a leading namespace segment that matches one of the well-known web-root prefixes (case-insensitive), so the route starts at the content hierarchy. The following table shows the recognized prefixes and their conversion:

|Prefix   |Full Class Name                 |Resulting Route
|---------|--------------------------------|------------------
|WWW      |`WWW.Blog.Post.Index`           |`/blog/post`
|Web      |`Web.Products.List`             |`/products/list`
|WebPage  |`WebPage.About`                 |`/about`
|WebPages |`WebPages.Contact`              |`/contact`
|Page     |`Page.Homepage.Index`           |`/homepage`
|Pages    |`Pages.Products.Index`          |`/products`
|Website  |`Website.Blog.Post.Index`       |`/blog/post`

In addition, the algorithm eliminates the class name suffix `Page` from the route to generate standardized route paths. If a class name ends with this suffix, only the essential part is used to form the path:

|Suffix     |Full Class Name                 |Resulting Route
|-----------|--------------------------------|------------------
|Page       |`WWW.Products.ListPage`         |`/products/list`

When converting endpoints into routes, the system checks whether an endpoint originates from the plugin that hosts the current application. If so, the plugin’s subdirectory is omitted, resulting in a simplified route (e.g., `/server/app/x/y/z`). In contrast, endpoints from external plugins retain the plugin’s name in the route (e.g., `/server/app/<plugin>/x/y/z`) to clearly indicate their source.

Variable segments are a key feature in designing dynamic and user-friendly URLs. Unlike `?query` parameters, they enable a clearer structure by treating specific parts of a URL as placeholders, which are replaced with actual values at runtime. This approach greatly enhances the readability and aesthetics of URLs. For instance, a URL like `/blog/post/42` appears far more professional and intuitive than `/blog?post=42`. This structured format improves user experience while also benefiting search engines, as "clean URLs" contribute to better search engine optimization (SEO).

**WebExpress** takes this functionality even further by supporting specific data types such as int (integers) and GUIDs (Globally Unique Identifiers) for dynamic segments. This ensures seamless handling of both numeric identifiers (e.g., `/products/details/314`) and globally unique values (e.g., `/blog/post/{guid}`), making it ideal for applications that depend on precise resource identification. The integration of attributes like `SegmentInt` and `SegmentGuid` in **WebExpress** helps define these dynamic URL segments explicitly, enabling clear routing and robust processing.

In addition to improving aesthetics and functionality, variable segments also offer hierarchical structures that facilitate user-friendly navigation. Users can easily shorten URLs logically to access higher-level sections, such as navigating from `/blog/post/42` to `/blog/post` or `/blog`. This hierarchical design promotes a clean REST-API architecture, emphasizing resource-oriented routes like `/user/123/orders` over traditional queries such as `/orders?user=123`.

The `Index` classes in **WebExpress** can be equipped with type-defining attributes such as `SegmentInt` or `SegmentGuid` to define dynamic segments. These type attributes specify what kind of dynamic values the URL segments can contain, such as integers (int) or globally unique identifiers (GUID). This ensures that the corresponding values are properly processed and validated during routing. To illustrate the concept of `Index` classes and how they can be equipped with type-defining attributes to manage dynamic URL segments, consider the following example. It demonstrates how a specific parameter, such as a blog post ID, can be handled through a custom `BlogPostParameter` class, while the `Index` class represents the dynamic segment in the routing hierarchy:

```csharp
public class BlogPostParameter : Parameter
{
    public BlogPostParameter(int value)
        : base("postid", value, ParameterScope.Url)
    {
    }
}

[SegmentInt<BlogPostParameter>]
public sealed class Index : IPage
{
    public void Process(IRenderContext renderContext, VisualTree visualTree)
    {
    }
}
```

The following table describes the attributes used in the `Index`:

|Attribute       |Type       |Multiplicity |Optional |Description
|----------------|-----------|-------------|---------|----------------
|SegmentInt      |Parameter  |1            |Yes      |A variable path segment of type `Int`.
|SegmentGuid     |Parameter  |1            |Yes      |A variable path segment of type `Guid`.
|Title           |String     |1            |Yes      |The title of the path segment. This can be a key to internationalization.
|Description     |String     |1            |Yes      |The description of the path segment. This can be a key to internationalization.
|WebIcon         |IIcon      |1            |Yes      |The icon that represents the path segment graphically.

A segment that stands for a place in a hierarchy, such as a wiki page or an org unit, is one segment of the address, but the visitor expects every ancestor in the breadcrumb, each a link of its own. Such a segment implements `IUriPathSegmentTrail` (a segment attribute's `ToPathSegment` returns it, and its `Copy` returns its own type): `GetTrail(renderContext)` returns the `UriTrailCrumb`s it contributes. A crumb has a text (or an internationalization key), an icon, an address, the `Hidden` flag and an optional `Menu` of further crumbs, for instance the siblings of the page. `ControlBreadcrumb` renders these crumbs in place of the single one the segment would give and draws a crumb with a menu with a dropdown beside its link; the segment arrives bound, so `Value` holds the value of the current request.

The `Index` class is decorated with the `SegmentInt<BlogPostParameter>` attribute; the parameter class defines the name of the placeholder (`postid`). During routing, a reflection-based mechanism examines the namespace hierarchy and the set attributes to determine where a dynamic value is expected. The mechanism then extracts the corresponding value from the URL and passes it on to the appropriate endpoint.

When the application starts, the sitemap uses reflection to traverse all relevant classes that represent endpoints (all those that implement the `IEndpoint` interface) and automatically builds a routing tree from them. Below is an example of a typical website structure implemented with **WebExpress**:

```
   <> MyPlugin.csproj
   ├─...
   └─📁 WWW                  (web root)
     ├─📁 Blog               (blog section)
     │ ├─📄 Index.cs         (blog overview)
     │ └─📁 Post             (blog post section)
     │   ├─📁 PostId         (blog post id section)
     │   │ ├─📄 Edit.cs      (editing a blog post, e.g. /blog/post/42/edit)
     │   │ └─📄 Index.cs     (post with definition of the postId, e.g., /blog/post/42)
     │   ├─📄 Add.cs         (adding a new blog post, e.g. /blog/post/add)
     │   └─📄 Index.cs       (redirecting to the blog overview, e.g. /blog/post)
     ├─📁 Products           (products section)
     │ ├─📁 Details          (product details section)
     │ │ └─📄 Index.cs       (product details, e.g., /products/details/314)
     │ ├─📄 Index.cs         (products overview)
     │ └─📄 List.cs          (product listing)
     ├─📄 About.cs           (about us)
     ├─📄 Contact.cs         (contact page)
     └─📄 Index.cs           (homepage)
```

The insertion into the sitemap is done by sorting the number of route segments in ascending order. Only one endpoint can be assigned per sitemap node. In a competing situation (e.g. variable segments), the first endpoint is used. All other endpoints are not processed. This is indicated in the log by a warning message. 

Finding a resource starts at the root of the sitemap tree and follows the path of the URI. If no resource can be found, a `404` error page is returned.

## Response model

Web queries can be answered with different status responses (see RFC 9110). If successful, a status code of `200` is returned with the invoked resource. In the `StatusPageManager`, generally valid status pages for the various status codes can be stored. When returning a response that differs from `200`, the stored status page is used. 

Status pages are primarily used from the plugin in which the associated application is implemented. Status pages implement the `IStatusPage` interface. The example below demonstrates how to create a custom status page:

```csharp
[StatusCode(500)]
public sealed class MyStatusPage : IStatusPage<VisualTree>
{
    public void Process(IRenderContext renderContext, VisualTree visualTree)
    {
    }
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining status codes:

|Attribute  |Type   |Multiplicity |Optional |Description
|-----------|-------|-------------|---------|-------------
|Title       |String |1            |Yes      |The name of the page. This can be an internationalization key.
|Description |String |1            |Yes      |The description of the status. This can be an internationalization key.
|StatusCode  |int    |1            |No       |The status code (see RFC 9110, section 15).
|Icon        |String |1            |Yes      |The icon that represents the status code graphically.
|Default     |-      |1            |Yes      |Makes the page the server-wide fallback for its status code, replacing the one registered first.

When creating a response that differs from status `200`, the corresponding status page is determined from the StatusPageManager and an instance is created. To do this, the following order is used to determine the status page:

- The status page the application of the called resource registered for the status code.
- The server-wide fallback for the status code: the first status page registered for it by any application, or the one marked `[Default]`.
- A plain built-in response (`ResponseNotFound`, `ResponseInternalServerError`, …) when no status page exists for the code.

To better understand the architecture of the `StatusPageManager` and the `StatusPage` it oversees, refer to the UML diagram below:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║            ┌──────────────────────────────────────┐                                  ║
║            │ <<Interface>>                        │                                  ║
║            │ IComponentHub                        │                                  ║
║            ├──────────────────────────────────────┤ 1                                ║
║            │ StatusPageManager:IStatusPageManager ├──┐                               ║
║            │ …                                    │  │                               ║
║            └──────────────────────────────────────┘  │                               ║
║                                                      │                               ║
║             ┌───────────────────┐                    │                               ║
║             │ <<Interface>>     │                    │                               ║
║             │ IComponentManager │                    │                               ║
║             ├───────────────────┤                    │                               ║
║             └─────────Δ─────────┘                    │                               ║
║                       ¦                              │                               ║
║                       ¦                            1 │                               ║
║                ┌──────┴──────────────────────────────▼───────┐                       ║
║                │ <<Interface>>                               │                       ║
║                │ IStatusPageManager                          ├---------┐             ║
║                ├─────────────────────────────────────────────┤         ¦             ║
║                │ AddStatusPage:Event                         │         ¦             ║
║                │ RemoveStatusPage:Event                      │         ¦             ║
║              1 ├─────────────────────────────────────────────┤         ¦             ║
║            ┌───┤ StatusPages:IEnumerable<IStatusPageContext> │         ¦             ║
║            │   ├─────────────────────────────────────────────┤         ¦             ║
║            │   │ CreateStatusResponse(Message,Status,        │         ¦             ║
║            │   │   ApplicationContext,IRequest):IResponse    │         ¦             ║
║            │   └─────────────────────────────────────────────┘         ¦             ║
║            │                                                           ¦             ║
║            └────────────┐                                              ¦             ║
║                         │                 ┌────────────────┐           ¦             ║
║                         │                 │ <<Interface>>  │           ¦             ║
║                         │                 │ IContext       │           ¦             ║
║                         │                 ├────────────────┤           ¦             ║
║                         │                 └───────Δ────────┘           ¦             ║
║                         │                         ¦                    ¦             ║
║                       * │                         ¦                    ¦             ║
║                  ┌──────▼─────────────────────────┴───────┐            ¦             ║
║                  │ <<Interface>>                          │            ¦             ║
║                  │ IStatusPageContext                     │            ¦             ║
║                  ├────────────────────────────────────────┤            ¦             ║
║                  │ PluginContext:IPluginContext           │            ¦             ║
║                  │ ApplicationContext:IApplicationContext │            ¦             ║
║                  │ StatusId:String                        │            ¦             ║
║                  │ StatusCode:Int                         │            ¦             ║
║                  │ StatusTitle:String                     │            ¦             ║
║                  │ StatusIcon:IRoute                      │            ¦             ║
║                  └────────────────────────────────────────┘            ¦             ║
║                                                                        ¦             ║
║                               ┌────────────────┐                       ¦             ║
║                               │ <<Interface>>  │                       ¦             ║
║                               │ IComponent     │                       ¦             ║
║                               ├────────────────┤                       ¦             ║
║                               └───────Δ────────┘                       ¦             ║
║                                       ¦                                ¦             ║
║                                       ¦  ┌─────────────┐               ¦             ║
║                    ┌──────────────────┴──│ TVisualTree │─┐             ¦             ║
║                    │ <<Interface>>       └─────────────┘ │             ¦             ║
║                    │ IStatusPage                         │             ¦             ║
║                    ├─────────────────────────────────────┤             ¦             ║
║                    │ Process(IRenderContext,TVisualTree) │             ¦             ║
║                    └──────────────────Δ──────────────────┘             ¦             ║
║                                       ¦                                ¦             ║
╚═══════════════════════════════════════¦════════════════════════════════¦═════════════╝
                                        ¦                                ¦
╔MyPlugin═══════════════════════════════¦════════════════════════════════¦═════════════╗
║                                       ¦                                ¦             ║
║                    ┌──────────────────┴──────────────────┐     create  ¦             ║
║                    │ MyStatusPage                        ◄-------------┘             ║
║                    ├─────────────────────────────────────┤                           ║
║                    │ Process(IRenderContext,TVisualTree) │                           ║
║                    └─────────────────────────────────────┘                           ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

If no status page exists for the status code at all, **WebExpress** delivers its plain built-in response.

## Fragment model

Fragments are components that can be integrated into pages to extend functionalities. Fragments can come from different sources (plugins). When a resource is loaded, the fragments stored in the sections are determined, instantiated and integrated into the resource. A section is a named area within a page (e.g. `Property.Primary`). The following UML diagram illustrates the relationships and internal structure of the `FragmentManager` and its associated fragments:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║         ┌──────────────────────────────────┐                                         ║
║         │ <<Interface>>                    │                                         ║
║         │ IComponentHub                    │                                         ║
║         ├──────────────────────────────────┤ 1                                       ║
║         │ FragmentManager:IFragmentManager ├─────┐                                   ║
║         │ …                                │     │                                   ║
║         └──────────────────────────────────┘     │                                   ║
║                                                  │                                   ║
║              ┌───────────────────┐               │                                   ║
║              │ <<Interface>>     │               │                                   ║
║              │ IComponentManager │               │                                   ║
║              ├───────────────────┤               │                                   ║
║              └────────Δ──────────┘               │                                   ║
║                       ¦                          │                                   ║
║                       ¦                        1 │                                   ║
║             ┌─────────┴──────────────────────────▼────────┐                          ║
║             │ <<Interface>>                               │                          ║
║             │ IFragmentManager                            ├----------------┐         ║
║             ├─────────────────────────────────────────────┤                ¦         ║
║             │ AddFragment:Event                           │                ¦         ║
║             │ RemoveFragment:Event                        │                ¦         ║
║             ├─────────────────────────────────────────────┤ 1              ¦         ║
║             │ Fragments:IEnumerable<IFragmentContext>     ├─────────┐      ¦         ║
║             ├─────────────────────────────────────────────┤         │      ¦         ║
║             │ GetFragment<TFragment>(IApplicationContext) │         │      ¦         ║
║             │   :IEnumerable<IFragmentContext>            │         │      ¦         ║
║             │ GetFragments<TFragment,TSection>            │         │      ¦         ║
║             │   (IApplicationContext,Scopes)              │         │      ¦         ║
║             │   :IEnumerable<IFragmentContext>            │         │      ¦         ║
║             └─────────────────────────────────────────────┘         │      ¦         ║
║                                                                     │      ¦         ║
║                            ┌────────────────┐                       │      ¦         ║
║                            │ <<Interface>>  │                       │      ¦         ║
║                            │ IContext       │                       │      ¦         ║
║                            ├────────────────┤                       │      ¦         ║
║                            └───────Δ────────┘                       │      ¦         ║
║                                    ¦                                │      ¦         ║
║                                    ¦                                │      ¦         ║
║               ┌────────────────────┴───────────────────┐            │      ¦         ║
║               │ <<Interface>>                          │ *          │      ¦         ║
║               │ IFragmentContext                       ◄────────────┘      ¦         ║
║               ├────────────────────────────────────────┤                   ¦         ║
║               │ PluginContext:IPluginContext           │                   ¦         ║
║               │ ApplicationContext:IApplicationContext │                   ¦         ║
║               │ Conditions:IEnumerable<ICondition>     │                   ¦         ║
║               │ Policies:IEnumerable<IIdentityPolicy>  │                   ¦         ║
║               │ Cache:Bool                             │                   ¦         ║
║               └────────────────────────────────────────┘                   ¦         ║
║                                                                            ¦         ║
║                              ┌────────────────┐                            ¦         ║
║                              │ TRenderContext,│                            ¦         ║
║  ┌───────────────────────────┤ TVisualTree    ├─┐                          ¦         ║
║  │ <<Interface>>             └────────────────┘ │                          ¦         ║
║  │ IWebUIElement                                │                          ¦         ║
║  ├──────────────────────────────────────────────┤     ┌────────────────┐   ¦         ║
║  │ Id:String                                    │     │ <<Interface>>  │   ¦         ║
║  ├──────────────────────────────────────────────┤     │ IComponent     │   ¦         ║
║  │ Render(TRenderContext,TVisualTree):IHtmlNode │     ├────────────────┤   ¦         ║
║  └──────────────────────Δ───────────────────────┘     └───────Δ────────┘   ¦         ║
║                         ¦                                     ¦            ¦         ║
║                         └----------┬--------------------------┘            ¦         ║
║                                    ¦    ┌────────────────┐                 ¦         ║
║                                    ¦    │ TRenderContext,│                 ¦         ║
║             ┌──────────────────────┴────┤ TVisualTree    ├─┐               ¦         ║
║             │ <<Interface>>             └────────────────┘ │               ¦         ║
║             │ IFragment                                    │               ¦         ║
║             ├──────────────────────────────────────────────┤               ¦         ║
║             └──────────────────────Δ───────────────────────┘               ¦         ║
║                                    ¦                                       ¦         ║
╚════════════════════════════════════¦═══════════════════════════════════════¦═════════╝
                                     ¦                                       ¦
╔MyPlugin════════════════════════════¦═══════════════════════════════════════¦═════════╗
║                                    ¦                                       ¦         ║
║             ┌──────────────────────┴────────────────────────┐       create ¦         ║
║             │ MyFragment                                    ◄--------------┘         ║
║             ├───────────────────────────────────────────────┤                        ║
║             │ Render(TRenderContext,TVisualTree):IHtmlNode  │                        ║
║             └───────────────────────────────────────────────┘                        ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Fragments are modular components that derive from the `IFragment` interface and are identified and configured through attributes. These attributes help define their behavior, scope, and access permissions. The example below demonstrates how to define a fragment with specific attributes:

```csharp
[Order(0)]
[Section<MySection>]
[Scope<IScopeGeneral>]
[Permission<MyIdentityPermission>()]
public sealed class MyFragment : IFragment
{
    public string Id => "myfragment";

    public IHtmlNode Render(IRenderContext renderContext, IVisualTree visualTree)
    {
        …
    }
}
```

`IFragment` is the short form of `IFragment<IRenderContext, IVisualTree>`; WebUI's fragment controls bind the generic form to their own render context and visual tree. A section is a marker class implementing `ISection`.

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining fragments:

|Attribute     |Type         |Multiplicity |Optional |Description
|--------------|-------------|-------------|---------|-----------------
|Section       |`ISection`   |n            |No       |The section of the Web page where the fragment is rendered.
|Scope         |`IScope`     |n            |Yes      |The scope in which the fragment is valid. If no value is specified, the scope `IScope` is set as the default.
|Order         |Int          |1            |Yes      |The order within the section. If no value is specified, the order "0" is set as the default.
|Permission    |`Permission` |n            |Yes      |Grants access to the fragment.       
|Condition     |`ICondition` |n            |Yes      |Condition that must be met for the fragment to be available.
|Cache         |Bool         |1            |Yes      |Determines whether the fragment is created once and reused each time it is called. This attribute is active only if the associated page also has the cache attribute. 

## Health model

Health components provide the availability of critical application dependencies for the global `/health` endpoint. While `WebCore` monitors the host lifecycle and general component registration, the applications themselves contribute specific checks. These include checks for databases, message queues, external services, or background workers, which are implemented via the `IHealth` interface. The `HealthManager` automatically discovers these components through plugin and application events and handles their registration. The following UML diagram illustrates the structure of the manager, its application bindings, and the structure of a health component:


```
╔WebExpress.WebCore════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║         ┌──────────────────────────────────┐                                         ║
║         │ <<Interface>>                    │                                         ║
║         │ IComponentHub                    │                                         ║
║         ├──────────────────────────────────┤ 1                                       ║
║         │ HealthManager:IHealthManager     ├─────┐                                   ║
║         │ …                                │     │                                   ║
║         └──────────────────────────────────┘     │                                   ║
║                                                  │                                   ║
║              ┌───────────────────┐               │                                   ║
║              │ <<Interface>>     │               │                                   ║
║              │ IComponentManager │               │                                   ║
║              ├───────────────────┤               │                                   ║
║              └────────Δ──────────┘               │                                   ║
║                       ¦                        1 │                                   ║
║             ┌─────────┴──────────────────────────▼────────┐                          ║
║             │ <<Interface>>                               │                          ║
║             │ IHealthManager                              ├----------------┐         ║
║             ├─────────────────────────────────────────────┤                ¦         ║
║             │ AddHealth:Event                             │                ¦         ║
║             │ RemoveHealth:Event                          │                ¦         ║
║             ├─────────────────────────────────────────────┤ 1              ¦         ║
║             │ HealthChecks:IEnumerable<IHealthContext>    ├─────────┐      ¦         ║
║             ├─────────────────────────────────────────────┤         │      ¦         ║
║             │ GetHealthChecks(IApplicationContext)        │         │      ¦         ║
║             │   :IEnumerable<IHealthContext>              │         │      ¦         ║
║             │ CheckAsync(CancellationToken):Task<bool>    │         │      ¦         ║
║             │ CheckLiveness():bool                        │         │      ¦         ║
║             └─────────────────────────────────────────────┘         │      ¦         ║
║                                                                     │      ¦         ║
║                            ┌────────────────┐                       │      ¦         ║
║                            │ <<Interface>>  │                       │      ¦         ║
║                            │ IContext       │                       │      ¦         ║
║                            ├────────────────┤                       │      ¦         ║
║                            └───────Δ────────┘                       │      ¦         ║
║                                    ¦                                │      ¦         ║
║               ┌────────────────────┴───────────────────┐            │      ¦         ║
║               │ <<Interface>>                          │ *          │      ¦         ║
║               │ IHealthContext                         ◄────────────┘      ¦         ║
║               ├────────────────────────────────────────┤                   ¦         ║
║               │ PluginContext:IPluginContext           │                   ¦         ║
║               │ ApplicationContext:IApplicationContext │                   ¦         ║
║               │ HealthId:IComponentId                  │                   ¦         ║
║               │ Timeout:TimeSpan                       │                   ¦         ║
║               └────────────────────────────────────────┘                   ¦         ║
║                                                                            ¦         ║
║                            ┌────────────────┐                              ¦         ║
║                            │ <<Interface>>  │                              ¦         ║
║                            │ IComponent     │                              ¦         ║
║                            ├────────────────┤                              ¦         ║
║                            └───────Δ────────┘                              ¦         ║
║                                    ¦                                       ¦         ║
║             ┌──────────────────────┴────────────────────────┐              ¦         ║
║             │ <<Interface>>                                 │              ¦         ║
║             │ IHealth                                       │              ¦         ║
║             ├───────────────────────────────────────────────┤              ¦         ║
║             │ CheckAsync(CancellationToken)                 │              ¦         ║
║             │   :Task<HealthCheckResult>                    │              ¦         ║
║             └──────────────────────Δ────────────────────────┘              ¦         ║
║                                    ¦                                       ¦         ║
╚════════════════════════════════════¦═══════════════════════════════════════¦═════════╝
                                     ¦                                       ¦
╔MyPlugin════════════════════════════¦═══════════════════════════════════════¦═════════╗
║                                    ¦                                       ¦         ║
║             ┌──────────────────────┴────────────────────────┐       create ¦         ║
║             │ MyDatabaseHealth                              ◄--------------┘         ║
║             ├───────────────────────────────────────────────┤                        ║
║             │ CheckAsync(CancellationToken)                 │                        ║
║             │   :Task<HealthCheckResult>                    │                        ║
║             └───────────────────────────────────────────────┘                        ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Health components are defined as `public sealed` classes that implement the `IHealth` interface. A plugin provides its classes to its own applications as well as to those applications associated with it through its `Application` attributes. The manager registers each class exactly once per plugin and application. This also applies to applications that are added after the plugin has been loaded. The following example demonstrates how to check a configured database using a connection and a minimal test query:

```csharp
using Microsoft.Extensions.Configuration;
using System.Data.Common;
using System.Threading;
using System.Threading.Tasks;
using WebExpress.WebCore.WebAttribute;
using WebExpress.WebCore.WebHealth;

/// <summary>
/// Includes required database access in the application's health decision.
/// </summary>
[HealthTimeout(3000)]
public sealed class MyDatabaseHealth : IHealth
{
    private readonly IConfiguration _settings;

    /// <summary>
    /// Uses the contributing plugin's configuration without exposing credentials in probe responses.
    /// </summary>
    /// <param name="healthContext">The binding supplying the plugin and application configuration context.</param>
    private MyDatabaseHealth(IHealthContext healthContext)
    {
        _settings = healthContext.PluginContext.Settings.GetSection("Database");
    }

    /// <summary>
    /// Verifies a database round trip within the health component's cancellation budget.
    /// </summary>
    /// <param name="cancellationToken">The cancellation token limiting the dependency operation.</param>
    /// <returns>A successful result when the configured database accepts the query.</returns>
    public async Task<HealthCheckResult> CheckAsync(CancellationToken cancellationToken)
    {
        var factory = DbProviderFactories.GetFactory(_settings["Provider"]);
        await using var connection = factory.CreateConnection();
        connection.ConnectionString = _settings["ConnectionString"];
        await connection.OpenAsync(cancellationToken);
        await using var command = connection.CreateCommand();
        command.CommandText = "SELECT 1";
        command.CommandTimeout = 2;
        await command.ExecuteScalarAsync(cancellationToken);

        return HealthCheckResult.Healthy();
    }
}
```

The database example reads `Database:Provider` and `Database:ConnectionString` from the configuration of the contributing plugin. The provider requires registration with `DbProviderFactories` during plugin initialization. The test query assumes that the database supports `SELECT 1`. If necessary, the equivalent read operation of the respective provider must be used. An exception or a return value of `HealthCheckResult.Unhealthy("diagnostic context")` sets the overall health status to failed, and the technical details are recorded exclusively in the server logs.

The health attribute configures the execution budget of the respective application binding. The following table describes the available component metadata:

|Attribute     |Type         |Multiplicity |Optional |Description
|--------------|-------------|-------------|---------|-----------------
|HealthTimeout |Int          |1            |Yes      |The positive execution budget in milliseconds. The default is 5000. A value of zero or less makes the component unhealthy.

### Health component lifecycle

The manager exposes discovered bindings through `HealthChecks` and `GetHealthChecks(IApplicationContext)`, and reports binding changes through `AddHealth` and `RemoveHealth`. Each `IHealthContext` contains the contributing plugin, associated application, diagnostic component identifier, and execution timeout. Consumers can obtain the manager through constructor injection or `IComponentHub.HealthManager`.

Component activation is deferred until the first probe and uses the standard `ComponentActivator` mechanism. Constructors can receive `IHealthContext`, `IApplicationContext`, `IComponentHub`, `IHttpServerContext`, `IComponentId`, and registered component managers. A successfully created instance is reused for its application binding. Constructor failures remain registered as unhealthy checks and are retried by later probes.

Component execution runs different bindings concurrently and waits for every result. Each check must perform a small, read-only operation, honor its cancellation token, and return unhealthy while a required dependency is still initializing. Missing tasks or results, unsuccessful results, exceptions, invalid timeout metadata, and exceeded budgets fail health. Completed results are not cached, so a later probe can observe recovery. Applications must supply checks for every dependency required to serve traffic; dependencies without a health component cannot affect the aggregate result.

Concurrent probes share an unfinished invocation of the same binding. A timeout bounds each caller's wait even if component construction or synchronous application code blocks. Further probes cannot start overlapping invocations until that operation completes. A disconnected caller stops waiting without cancelling work shared with another caller. Code that ignores cooperative cancellation cannot be forcibly terminated by the manager.

Component removal follows application and plugin ownership. Removing an application detaches all of its health bindings, and unloading a contributing plugin also removes bindings for applications owned by other plugins. Components may implement `IDisposable`; disposal occurs after any active invocation finishes.

### Global health endpoint

The endpoint is available at `/health` and `/health/` on every configured HTTP or HTTPS listener without authentication. The liveness variant `/health/live` (and `/health/live/`) evaluates only the framework checks and never invokes an application health component, so an outage of a dependency the process does not own cannot restart it. These paths are reserved by WebCore and are independent of `ContextPath`, application routes, and the public `ExternalUri`. Query parameters neither select checks nor enable diagnostic output. Health processing does not redirect to login pages or issue authentication or session cookies.

The framework checks require completed HTTP server startup, an initialized component registry, and every declared application. An application whose constructor throws is not registered and therefore leaves no health bindings behind; the `ApplicationManager` records it in `FailedApplications` (identifier, plugin, and exception), and the framework checks fail for as long as the declaring plugin is loaded. The server log names the application and the exception on every probe. Startup becomes healthy after listener startup and all `Started` handlers complete. Beginning `HttpServer.Stop()` clears the running state before requests are drained. Framework state is evaluated again after dependency checks complete, so shutdown during a probe prevents a successful response.

The successful response uses HTTP `200 OK` only when all framework and application checks pass. A host without application health components can report success when its framework checks pass. A `GET /health` response has the following body:

```json
{"status":"healthy"}
```

The failure response uses HTTP `503 Service Unavailable` with the following fixed summary. Application identifiers, component names, connection details, exception messages, and stack traces are excluded from the response:

```json
{"status":"unhealthy","message":"One or more critical components are unavailable."}
```

The HTTP contract sets `Content-Type: application/json; charset=utf-8` and `Cache-Control: no-store`. A `HEAD` request evaluates the same checks and returns the same status without a body. Other methods return `405 Method Not Allowed` and `Allow: GET, HEAD` without invoking checks. Failed request parsing also produces a fixed unhealthy response for the reserved health path.

The server log provides diagnostic context for operators investigating `503` responses. Failed application checks record the application identifier, component identifier, and failure description. Exceptions include their technical context. Health components must not repair dependencies, mutate business data, or recursively invoke `/health`.

### Docker health checks

The Dockerfile example below probes aggregate health every thirty seconds. The image must contain `curl` and a shell, and the URL must match the container's configured listener. With the default five-second component budget, the command permits seven seconds for the request and Docker permits eight seconds for the command. Increase these values when a component uses a longer budget.

```dockerfile
HEALTHCHECK --interval=30s --timeout=8s --start-period=30s --retries=3 \
  CMD curl --fail --silent --show-error --max-time 7 http://127.0.0.1:8080/health || exit 1
```

Docker records health from the command's exit code. Health state alone does not restart a standalone Docker container. The interval, timeout, startup allowance, and retry count are deployment decisions described in the [Docker HEALTHCHECK reference](https://docs.docker.com/reference/dockerfile/#healthcheck).

### Kubernetes probes

The container specification below uses the aggregate endpoint for startup and readiness, and the liveness variant for liveness. Replace the image and port with the deployment's values and configure WebExpress to listen on the container interface at that port.

```yaml
containers:
  - name: webexpress
    image: your-registry/your-webexpress-app:your-version
    ports:
      - name: http
        containerPort: 8080
    startupProbe:
      httpGet:
        path: /health
        port: http
      periodSeconds: 5
      timeoutSeconds: 7
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /health
        port: http
      periodSeconds: 10
      timeoutSeconds: 7
      failureThreshold: 1
    livenessProbe:
      httpGet:
        path: /health/live
        port: http
      periodSeconds: 30
      timeoutSeconds: 7
      failureThreshold: 3
```

The startup probe delays readiness and liveness probing until startup succeeds. Readiness failures remove the instance from normal Service traffic, while repeated liveness failures cause a container restart. These behaviors follow the [Kubernetes probe configuration](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).

A shared database outage fails `/health` and takes every instance out of the Service, but leaves `/health/live` healthy, so it restarts nothing that a restart could not fix. `/health/live` fails for a host stuck in startup or shutdown, a component manager that failed to initialize, and a declared application that could not be created. Applications whose own dependencies are cured by a restart - a database file on the pod's volume, for example - can point liveness at `/health` instead. Probe timeouts must exceed the longest component budget plus transport overhead, and startup allowances must cover the actual initialization duration.

### Graceful shutdown

A container platform stops an instance by sending `SIGTERM` and kills it once its grace period has expired. **WebExpress** turns `SIGTERM`, `SIGINT`, `SIGQUIT` (on Linux and macOS) and Ctrl+C (on every platform) into the same orderly termination, which runs in three steps:

1. **Delay.** With `ShutdownDelaySeconds` above zero, the server keeps answering for that many seconds while `/health` already reports `503` and `/health/live` still `200`, so a load balancer that is still routing to the instance has time to notice the failed readiness probe.
2. **Drain.** The server stops admitting requests and background work. With `Shutdown` set to `graceful` it waits up to `ShutdownTimeoutSeconds` for admitted requests and admitted background operations to finish; with `immediate` (the default) it skips the wait. A drain that runs out of budget is logged as a warning.
3. **Release.** Listeners, certificates and the remaining server resources are disposed.

Background work of an application takes part in the drain only when it is admitted through the server lifetime, which `IHttpServerContext.Lifetime` exposes:

```csharp
var lifetime = httpServerContext.Lifetime;

// false once shutdown has started; the work is then not run at all
var admitted = lifetime.TryRun(async stopping =>
{
    while (!stopping.IsCancellationRequested)
    {
        await ImportNextBatchAsync(stopping);
    }
});
```

`Lifetime.Stopping` signals producers and long-running loops to finish; an operation already committing data may complete without observing it. Work that ignores the token is not killed by the server, but it can outlast the drain budget and is then cut off by the platform.

The container's grace period must cover the delay, the drain budget and the cleanup, for example `terminationGracePeriodSeconds: 50` for a delay of 10 and a budget of 30 seconds (see the [Kubernetes example](#kubernetes) of the cluster model). The settings are described in the [configuration guide](config.md#container-termination--shutdown); in a container they are usually set as environment variables such as `WEBEXPRESS_WebExpress__Shutdown=graceful`. To verify the behavior, stop a running instance with `docker stop` or by deleting its pod while a slow request is in flight: the request completes, and the log shows no deadline warning.

## Metrics model

Metrics make the operating state of a host measurable over time. While the health endpoint answers a yes-or-no question for orchestration, the global `/metrics` endpoint publishes figures such as response times, error rates, memory use, logins, active users, database accesses or LDAP requests in the Prometheus text format. Monitoring systems such as Prometheus collect them periodically, Grafana visualizes trends over long periods, and alert rules report rising error rates, resource bottlenecks or unusual load peaks early. `WebCore` records the framework figures itself; applications contribute their own through the `MetricsManager` in the namespace `WebExpress.WebCore.WebMetrics`, analogous to the health model.

```
╔WebExpress.WebCore════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║   ┌──────────────────────────────────────────────────────────────┐                   ║
║   │ <<Interface>>                                                │                   ║
║   │ IMetricsManager                                              │                   ║
║   ├──────────────────────────────────────────────────────────────┤                   ║
║   │ AddMetric:Event                                              │                   ║
║   │ RemoveMetric:Event                                           │                   ║
║   ├──────────────────────────────────────────────────────────────┤                   ║
║   │ Metrics:IEnumerable<IMetricContext>                          │                   ║
║   │ Instruments:IEnumerable<MetricInstrument>                    │                   ║
║   ├──────────────────────────────────────────────────────────────┤                   ║
║   │ GetMetrics(IApplicationContext):IEnumerable<IMetricContext>  │                   ║
║   │ CreateCounter(name, help, labelNames):MetricCounter          │                   ║
║   │ CreateGauge(name, help, labelNames):MetricGauge              │                   ║
║   │ CreateHistogram(name, help, buckets, labelNames)             │                   ║
║   │   :MetricHistogram                                           │                   ║
║   │ CollectAsync(CancellationToken)                              │                   ║
║   │   :Task<IReadOnlyList<MetricFamily>>                         │                   ║
║   └──────────────────────────────────────────────────────────────┘                   ║
║                                                                                      ║
║   ┌──────────────────────────────────────────────────────────────┐                   ║
║   │ <<Interface>>                                                │                   ║
║   │ IMetric                                                      │                   ║
║   ├──────────────────────────────────────────────────────────────┤                   ║
║   │ CollectAsync(IMetricCollector, CancellationToken):Task       │                   ║
║   └──────────────────────────────────────────────────────────────┘                   ║
║                                                                                      ║
║   ┌──────────────────────────────────────────────────────────────┐                   ║
║   │ <<Interface>>                                                │                   ║
║   │ IMetricCollector                                             │                   ║
║   ├──────────────────────────────────────────────────────────────┤                   ║
║   │ Counter(name, help, value, labels)                           │                   ║
║   │ Gauge(name, help, value, labels)                             │                   ║
║   │ Add(MetricInstrument)                                        │                   ║
║   └──────────────────────────────────────────────────────────────┘                   ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Applications contribute metrics in two complementary ways:

- **Instruments** record a value where it occurs. `MetricCounter` counts events such as LDAP queries or failed imports, `MetricGauge` tracks a value that rises and falls such as queued jobs, and `MetricHistogram` records a distribution such as query durations in buckets, from which Prometheus computes percentiles across all instances. Instruments are thread-safe and cheap to update on request threads.
- **Metric components** implement `IMetric` and report values at scrape time, such as the size of a connection pool or the counters a client library keeps itself. Like health components, they are discovered as `public sealed` classes and bound once per plugin and application.

An instrument created through `CreateCounter`, `CreateGauge` or `CreateHistogram` is registered with the manager and exported on every scrape. The methods return the existing instrument for a name that is already declared, so independent parts of an application can record into the same series without sharing a reference; a declaration with another type, other labels or other buckets is refused with an `InvalidOperationException`. The framework's own instruments are part of this registry, which lets an application with a login form of its own count into `webexpress_identity_logins_total`:

```csharp
var logins = WebEx.ComponentHub.MetricsManager.CreateCounter
(
    "webexpress_identity_logins_total", "Login attempts by result.", "result"
);

logins.Increment("failure");
```

A metric component receives the same constructor injection as a health component and reports its values through the collector. The collector adds the label `application` with the identifier of the bound application, so the same component in several applications yields distinct series. The following example reports LDAP requests counted by an instrument and the open connections of a pool read at scrape time:

```csharp
/// <summary>
/// Makes LDAP load and latency visible per application.
/// </summary>
[MetricTimeout(1000)]
public sealed class MyLdapMetrics : IMetric
{
    /// <summary>
    /// Counts requests where they happen; the LDAP client of the application records into it.
    /// </summary>
    public static MetricCounter Requests { get; } = new("ldap_requests_total", "LDAP requests by result.", "result");

    /// <summary>
    /// Records request durations so that slow directory servers show up as a percentile.
    /// </summary>
    public static MetricHistogram Duration { get; } = new("ldap_request_duration_seconds", "LDAP request duration.", null);

    /// <summary>
    /// Reports the instruments and the pool state on every scrape.
    /// </summary>
    /// <param name="collector">The collector receiving the values.</param>
    /// <param name="cancellationToken">The token that expires when the collection exceeds its budget.</param>
    /// <returns>A task that completes once all values have been reported.</returns>
    public Task CollectAsync(IMetricCollector collector, CancellationToken cancellationToken)
    {
        collector.Add(Requests);
        collector.Add(Duration);
        collector.Gauge("ldap_pool_connections", "Open LDAP connections.", MyLdapPool.OpenConnections);

        return Task.CompletedTask;
    }
}
```

The LDAP client of the application records `MyLdapMetrics.Requests.Increment("success")` and `MyLdapMetrics.Duration.Observe(elapsed.TotalSeconds)` around each request. Instruments held in static members are shared by every application the plugin serves; an instrument that must be told apart per application belongs in an instance member of the component.

Every distinct label value creates a series of its own. Labels must therefore only carry values from a small, bounded set - a result, a status class, a server name - and never user names, identifiers, paths or query texts. Metric names follow the Prometheus conventions: lowercase words separated by underscores, a unit suffix such as `_seconds` or `_bytes`, and `_total` for counters.

The metric attribute configures the execution budget of the respective application binding. The following table describes the available component metadata:

|Attribute     |Type         |Multiplicity |Optional |Description
|--------------|-------------|-------------|---------|-----------------
|MetricTimeout |Int          |1            |Yes      |The positive execution budget in milliseconds. The default is 2000. A value of zero or less makes the component fail on every scrape.

### Metric component lifecycle

The manager exposes discovered bindings through `Metrics` and `GetMetrics(IApplicationContext)`, and reports binding changes through `AddMetric` and `RemoveMetric`. Each `IMetricContext` contains the contributing plugin, associated application, component identifier, and execution timeout. Consumers obtain the manager through constructor injection or `IComponentHub.MetricsManager`.

Component activation is deferred until the first scrape. A successfully created instance is reused for its application binding; constructor failures are retried by later scrapes. All bindings are collected concurrently. A component that throws, exceeds its budget, reports an invalid name, uses the reserved label `application`, reports a series twice, or reports a name with a type that contradicts an earlier one loses all of its values for that scrape - the remaining sources are unaffected. The outcome of each binding is published as `webexpress_metric_collector_up{application, collector}` with the value `1` or `0`, and the cause is recorded in the server log. Concurrent scrapes share an unfinished collection, so several Prometheus replicas do not multiply the work.

A collection must only read state the application already keeps. A value that is expensive to determine - a `COUNT(*)` over a large table, for example - belongs in a job whose last result the component reports. Component removal follows application and plugin ownership, as with health components; components may implement `IDisposable`.

### Framework metrics

`WebCore` publishes the following series without any application code. Process and runtime series use the names of the official Prometheus client libraries, so existing dashboards and alert rules apply unchanged.

|Metric                                     |Type      |Description
|-------------------------------------------|----------|-----------------
|`webexpress_info{version}`                 |Gauge     |Always `1`; the label carries the framework version.
|`webexpress_http_requests_total{method,code}` |Counter |Handled requests by method and status code. Health and metrics requests are excluded.
|`webexpress_http_request_duration_seconds` |Histogram |Time from receiving a request until its response is ready to be sent.
|`webexpress_http_requests_in_flight`       |Gauge     |Requests currently being processed, excluding open WebSocket connections.
|`webexpress_identity_logins_total{result}` |Counter   |Login attempts by `success`, `failure` and `throttled`.
|`webexpress_identity_logouts_total`        |Counter   |Explicit sign-outs.
|`webexpress_identity_active_users`         |Gauge     |Distinct identities with an authenticated request within the active user window (default five minutes).
|`webexpress_sessions`                      |Gauge     |Sessions held by the server, including idle ones not yet cleaned up.
|`webexpress_plugins`, `webexpress_applications`, `webexpress_applications_failed` |Gauge |Loaded plugins, registered applications and declared applications whose creation failed.
|`webexpress_metric_collector_up{application,collector}` |Gauge |Whether a metric component reported its values in the last scrape.
|`process_cpu_seconds_total`                |Counter   |CPU time of the process.
|`process_resident_memory_bytes`, `process_virtual_memory_bytes`, `process_private_memory_bytes` |Gauge |Memory of the process as accounted by the operating system.
|`process_open_handles`, `process_num_threads`, `process_start_time_seconds` |Gauge |Handles, threads and start time of the process.
|`dotnet_total_memory_bytes`, `dotnet_gc_heap_size_bytes` |Gauge |Managed heap.
|`dotnet_collection_count_total{generation}`, `dotnet_gc_pause_seconds_total` |Counter |Garbage collections and the time paused for them.
|`dotnet_threadpool_threads`, `dotnet_threadpool_queue_length`, `dotnet_threadpool_completed_items_total` |Gauge, Counter |Thread pool saturation.

A labelled series appears once the first value has been recorded for it.

### Global metrics endpoint

Once enabled, the endpoint is available at `/metrics` and `/metrics/` on every configured listener, independent of `ContextPath` and application routes. It neither creates sessions nor issues cookies, and its requests are not counted as traffic. A `GET` request returns `200 OK` with `Content-Type: text/plain; version=0.0.4; charset=utf-8` and `Cache-Control: no-store`; a `HEAD` request returns the same status without a body; other methods return `405 Method Not Allowed` with `Allow: GET, HEAD`. While the host stops or the manager is unavailable, the endpoint returns `503 Service Unavailable` without details.

The `Metrics` block of the server settings controls the endpoint (see the [configuration guide](config.md#monitoring--metrics)). Unlike `/health`, the endpoint is switched off by default: the series name no user, but they reveal load, login failures and the framework version, so a deployment publishes them only by setting `Enabled: true`. Until then the path is left to normal application routing and the framework metrics are still recorded, but not served. A deployment that exposes the listener beyond the cluster also sets `BearerToken`, after which every request without `Authorization: Bearer <token>` receives `401 Unauthorized`.

### Prometheus and Kubernetes

The scrape configuration below reads the token from a file, for example a mounted Kubernetes secret:

```yaml
scrape_configs:
  - job_name: webexpress
    metrics_path: /metrics
    authorization:
      type: Bearer
      credentials_file: /etc/prometheus/secrets/webexpress-metrics-token
    static_configs:
      - targets: ["webexpress:8080"]
```

With the Prometheus Operator, a `ServiceMonitor` selects the Service of the application and refers to the secret holding the token, which the application receives as the environment variable `WEBEXPRESS_WebExpress__Metrics__BearerToken`; the endpoint itself is switched on with `WEBEXPRESS_WebExpress__Metrics__Enabled=true`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: webexpress
spec:
  selector:
    matchLabels:
      app: webexpress
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
      authorization:
        type: Bearer
        credentials:
          name: webexpress-metrics
          key: token
```

The following alert rules illustrate typical use: a share of server errors above five percent, a 95th percentile response time above one second, and a metric component that keeps failing.

```yaml
groups:
  - name: webexpress
    rules:
      - alert: WebExpressHighErrorRate
        expr: |
          sum by (instance) (rate(webexpress_http_requests_total{code=~"5.."}[5m]))
            / sum by (instance) (rate(webexpress_http_requests_total[5m])) > 0.05
        for: 10m
      - alert: WebExpressSlowResponses
        expr: |
          histogram_quantile(0.95, sum by (instance, le) (rate(webexpress_http_request_duration_seconds_bucket[5m]))) > 1
        for: 10m
      - alert: WebExpressMetricCollectorDown
        expr: webexpress_metric_collector_up == 0
        for: 15m
```

## Web icons

The framework ships its own icon set. Every icon is a stroke drawing on a 21×21 grid, stored as an individual SVG file and applied to an `<i>` element as a CSS mask, so it takes the surrounding text colour through `currentColor` and scales with the font size. No third-party icon font is involved.

There is deliberately no `IconManager` component. An icon is not a registered resource that has to be looked up at runtime — it is a name, and the mapping from that name to a drawing is expressed in three places that have to agree:

|Part           |Location                                |Example
|---------------|----------------------------------------|-------------------------------------------------------
|The drawing    |`Assets/icons/<name>.svg`               |`Assets/icons/anchor.svg`
|The mask rule  |`Assets/css/webexpress.webui.icon.css`  |`.wx-icon-light-anchor { mask-image: url("../icons/anchor.svg") }`
|The C# class   |`WebIcon/Icon<Name>.cs`                 |`public class IconAnchor : Icon { public override string Symbol => "anchor"; }`

That shared name is the **symbolic name**: the file name of the drawing without its extension, lowercase and hyphen-separated (`anchor`, `calendar-day`, `user-pen`).

### The icon class

An icon class contributes nothing but its symbolic name. The base class turns that into the class pair the browser needs, so no icon carries a hard-coded CSS class of its own:

```csharp
public class IconAnchor : Icon
{
    public override string Symbol => "anchor";
}

// new IconAnchor().Class  ->  "wx-icon-light wx-icon-light-anchor"
```

The first class carries the mask geometry and the sizing, the second selects the drawing. Keeping the class name out of the icon is what allows a drawing to be replaced, or the whole set to be swapped, without touching any caller.

`ImageIcon` covers the other case: an icon that is a picture rather than a drawn glyph. It implements the same `IIcon` interface, returns no symbol and renders an `<img>`, so an image can stand in for a drawn icon anywhere an `IIcon` is accepted.

### Using an icon

Controls take a `Func<IRenderControlContext, IIcon>`:

```csharp
new ControlButton() { Icon = _ => new IconFloppyDisk(), Text = _ => "Save" };
```

Pages, setting categories and fragments declare theirs through an attribute:

```csharp
[WebIcon<IconGear>]
public sealed class SettingsPage : IPage { }
```

On the client, controls resolve through the inherited helper rather than writing class names, and anything that builds a whole element goes through the factory:

```javascript
icon.className = this._iconClass("anchor");          // -> "wx-icon-light wx-icon-light-anchor"
webexpress.webui.Icon.create("anchor");              // -> <i class="wx-icon-light …">
webexpress.webui.Icon.create("/assets/img/a.png");   // -> <img class="wx-icon-img" …>
```

Assigning a bare name (`element.className = "anchor"`) is the failure mode to watch for: it yields an element no rule matches, so it renders as empty space rather than as an error.

### Adding an icon

1. Draw it against the contract in `Assets/icons/README.md`: a 21×21 canvas, `viewBox="0 0 21 21"`, strokes only, no fills, rounded caps and joins, no metadata or editor attributes.
2. Name it after the subject rather than its use — `floppy-disk`, not `save` — and drop it into `Assets/icons/`.
3. Add the mask rule to `Assets/css/webexpress.webui.icon.css`.
4. Add the class under `WebIcon/`.

Steps 3 and 4 are what make the drawing reachable. A file without a rule renders nothing at all, and a drawing without a class cannot be used from C#.

### Reskinning through a theme

Because an icon is selected by class and drawn by a mask, a **theme can repoint that class at a different drawing**. Every control that already asks for the class follows, without knowing the theme exists:

```css
.wx-icon-light-home {
    -webkit-mask-image: url("../icons/monkeyisland/home.svg");
    mask-image: url("../icons/monkeyisland/home.svg");
}
```

```csharp
[ThemeStyle("assets/css/monkeyisland.icon.css")]
public sealed class MonkeyIslandTheme : IThemeWebApp { }
```

## Controls

Controls are units of the web page that are translated into HTML source code by rendering. A Web page consists of nested controls. This UML diagram provides a representation of the relationships and structure of controls:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                               ┌────────────────┐                     ║
║                                               │ TRenderContext,│                     ║
║                   ┌───────────────────────────┤ TVisualTree    ├─┐                   ║
║                   │ <<Interface>>             └────────────────┘ │                   ║
║                   │ IWebUIElement                                │                   ║
║                   ├──────────────────────────────────────────────┤                   ║
║                   │ Id:String                                    │                   ║
║                   ├──────────────────────────────────────────────┤                   ║
║                   │ Render(TRenderContext,TVisualTree):IHtmlNode │                   ║
║                   └──────────────────────Δ───────────────────────┘                   ║
║                                          ¦                                           ║
╚══════════════════════════════════════════¦═══════════════════════════════════════════╝
                                           ¦
╔WebExpress.WebUI══════════════════════════¦═══════════════════════════════════════════╗
║                                          ¦                                           ║
║            ┌─────────────────────────────┴──────────────────────────────┐            ║
║            │ <<Interface>>                                              │            ║
║            │ IControl                                                   │            ║
║            ├────────────────────────────────────────────────────────────┤            ║
║            ├────────────────────────────────────────────────────────────┤            ║
║            │ Render(IRenderControlContext,IVisualTreeControl):IHtmlNode │            ║
║            └─────────────────────────────Δ──────────────────────────────┘            ║
║                                          ¦                                           ║
║                                          ¦                                           ║
║            ┌─────────────────────────────┴──────────────────────────────┐            ║
║            │ Control                                                    │            ║
║            ├────────────────────────────────────────────────────────────┤            ║
║            │ Id:String                                                  │            ║
║            │ Classes:IEnumerable<String>                                │            ║
║            │ Styles:IEnumerable<String>                                 │            ║
║            │ HorizontalAlignment:TypeHorizontalAlignment                │            ║
║            │ TextColor:PropertyColorText                                │            ║
║            │ BackgroundColor:PropertyColorBackground                    │            ║
║            │ BorderColor:PropertyColorBorder                            │            ║
║            │ Padding:PropertySpacingPadding                             │            ║
║            │ Margin:PropertySpacingMargin                               │            ║
║            │ Border:PropertyBorder                                      │            ║
║            │ GridColumn:PropertyGrid                                    │            ║
║            │ Width:TypeWidth                                            │            ║
║            │ Height:TypeHeight                                          │            ║
║            │ FlexGrow:TypeFlexGrow                                      │            ║
║            │ Display:TypeDisplay                                        │            ║
║            │ Role:String                                                │            ║
║            │ Enable:Bool                                                │            ║
║            ├────────────────────────────────────────────────────────────┤            ║
║            │ Render(IRenderControlContext,IVisualTreeControl):IHtmlNode │            ║
║            └─────────────────────────────Δ──────────────────────────────┘            ║
║                                          │                                           ║
╚══════════════════════════════════════════│═══════════════════════════════════════════╝
                                           │
╔MyPlugin══════════════════════════════════│═══════════════════════════════════════════╗
║                                          │                                           ║
║            ┌─────────────────────────────┴──────────────────────────────┐            ║
║            │ MyControl                                                  │            ║
║            ├────────────────────────────────────────────────────────────┤            ║
║            │ Render(IRenderControlContext,IVisualTreeControl):IHtmlNode │            ║
║            └────────────────────────────────────────────────────────────┘            ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

A control provides the following properties. Apart from `Id`, `Classes` and `Styles`, every property is a `Func<IRenderControlContext, T>` of the type shown, so its value is decided per request when the control is rendered (e.g. `TextColor = _ => new PropertyColorText(TypeColorText.Danger)`):

|Property            |Type                    |Description
|--------------------|------------------------|-----------------
|Id                  |String                  |The id of the element; set through the constructor.
|Classes             |IEnumerable<String>     |CSS classes applied to the element.
|Styles              |IEnumerable<String>     |Inline styles applied to the element.
|HorizontalAlignment |TypeHorizontalAlignment |Horizontal alignment of the element.
|TextColor           |PropertyColorText       |Text color of the element.
|BackgroundColor     |PropertyColorBackground |Background color of the element.
|BorderColor         |PropertyColorBorder     |Border color of the element.
|Padding             |PropertySpacingPadding  |Padding around the element.
|Margin              |PropertySpacingMargin   |Margin around the element.
|Border              |PropertyBorder          |Border properties of the element.
|GridColumn          |PropertyGrid            |Grid column properties of the element.
|Width               |TypeWidth               |Width of the element.
|Height              |TypeHeight              |Height of the element.
|FlexGrow            |TypeFlexGrow            |How much the element grows inside a flex container.
|Display             |TypeDisplay             |The CSS display type of the element.
|Role                |String                  |Role attribute for accessibility.
|Enable              |Bool                    |Indicates if the element is enabled.

### Form

A form in HTML is an interactive element that allows users to enter data and send it to the **WebExpress** server. Forms consist of various input elements such as text boxes, checkboxes, radio buttons, drop-down menus, and buttons. These form elements are organized into tabs and groups for better structure and usability. By grouping related elements together and using tabs to separate different sections, users can navigate and complete the form more efficiently. The following UML diagram illustrates the relationships and internal structure, serving as a schema for form designs:

```
╔WebExpress.WebUI══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                      ┌──────────┐                                    ║
║                                      │ IControl │                                    ║
║                                      ├──────────┤                                    ║
║                                      │ …        │                                    ║
║                                      └────Δ─────┘                                    ║
║                                           ¦                                          ║
║                                      ┌────┴────┐                                     ║
║                                      │ Control │                                     ║
║                                      ├─────────┤                                     ║
║                                      │ …       │                                     ║
║                                      └────Δ────┘                                     ║
║                                           │                                          ║
║           ┌───────────────────────────────┴────────────────────────────────┐         ║
║           │ ControlForm                                                    │         ║
║           ├────────────────────────────────────────────────────────────────┤         ║
║           │ Name:String                                                    │         ║
║           ├────────────────────────────────────────────────────────────────┤         ║
║           │ Initialize(Action<ControlFormEventFormInitialize>)             │         ║
║           │ Validate(Action<ControlFormEventFormValidate>)                 │         ║
║           │ Process(Action<ControlFormEventFormProcess>)                   │         ║
║           │ Add(IControlFormItem[]):IControlForm                           │         ║
║           │ Render(IRenderControlFormContext,IVisualTreeControl):IHtmlNode │         ║
║           └───────────────────────────────┬────────────────────────────────┘         ║
║                                         1 │                                          ║
║                                           │                                          ║
║                                         * │                                          ║
║           ┌───────────────────────────────▼────────────────────────────────┐         ║
║           │ <<Interface>>                                                  │         ║
║           │ IControlFormItem                                               │         ║
║           ├────────────────────────────────────────────────────────────────┤         ║
║           │ Name:String                                                    │         ║
║           ├────────────────────────────────────────────────────────────────┤         ║
║           │ Initialize(IRenderControlFormContext)                          │         ║
║           └───Δ───────────────────────────Δ────────────────────────────Δ───┘         ║
║               ¦                           ¦                            ¦             ║
║  ┌────────────┴────────────┐ ┌────────────┴────────────┐ ┌─────────────┴────────────┐║
║  │ <<Abstract>>            │ │ ControlFormItemGroup-   │ │ ControlFormItemInput     │║
║  │ ControlFormItemGroup    │ │   TabView               │ │   <TValue>               │║
║  ├─────────────────────────┤ ├─────────────────────────┤ ├──────────────────────────┤║
║  │ Add(IControlFormItem[]) │ │ Add(IControlFormItem[]) │ │ Label, Help, Icon        │║
║  └────────────Δ────────────┘ └─────────────────────────┘ │ Disabled, Required       │║
║               │                                          │ Tag, Bind                │║
║               │                                          ├──────────────────────────┤║
║               │                                          │ Initialize(Action<…>)    │║
║               │                                          │ Validate(Action<…>)      │║
║               │                                          │ Process(Action<…>)       │║
║               │                                          └──────────────────────────┘║
║               │                                                                      ║
║  ┌────────────┴────────────────────┐                                                 ║
║  │ ControlFormItemGroupVertical,   │                                                 ║
║  │ …Horizontal, …Mix,              │                                                 ║
║  │ …ColumnVertical,                │                                                 ║
║  │ …ColumnHorizontal, …ColumnMix,  │                                                 ║
║  │ …Tab                            │                                                 ║
║  └─────────────────────────────────┘                                                 ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

A form takes user input and forwards it to the web server for processing:

```
  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
  │ Web     │ │ HTTP    │ │ MyPage  │ │ Form    │ │ FormTab │ │FormGroup│ │ FormItem│
  │ Client  │ │ Server  │ │         │ │         │ │         │ │         │ │         │
  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘
       ¦           ¦           ¦           ¦           ¦           ¦           ¦
      ┌┴┐  Request┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐
  init│ ├────────>│ │  Process│ │         │ │         │ │         │ │         │ │
      │ │         │ ├────────>│ │         │ │         │ │         │ │         │ │
      │ │         │ │       ┌─┤ │         │ │         │ │         │ │         │ │
      │ │         │ │ Render│ │ │         │ │         │ │         │ │         │ │
      │ │         │ │       └>│ │   Render│ │         │ │         │ │         │ │
      │ │         │ │         │ ├────────>│ │         │ │         │ │         │ │
      │ │         │ │         │ │         │ Initialize│ Initialize│ Initialize│ │
      │ │         │ │         │ │         │ ├────────>│ ├────────>│ ├────────>│ │
      │ │         │ │         │ │         │ │<--------│ │<--------│ │<--------│ │
      │ │         │ │         │ │       ┌─┤ │         │ │         │ │         │ │
      │ │         │ │         Initialize│ │ │         │ │         │ │         │ │
      │ │         │ │         │ │       └>│ │         │ │         │ │         │ │
      │ │         │ │         │ │         │ │   Render│ │   Render│ │   Render│ │
      │ │         │ │         │ │         │ ├────────>│ ├────────>│ ├────────>│ │
      │ │         │ │         │ │         │ │<--------│ │<--------│ │<--------│ │
      │ │         │ │         │ │<--------│ │         │ │         │ │         │ │
      │ │Response │ │<--------│ │         │ │         │ │         │ │         │ │
      │ │<--------│ │         │ │         │ │         │ │         │ │         │ │
      └┬┘         └┬┘         └┬┘         └┬┘         └┬┘         └┬┘         └┬┘
       ¦           ¦           ¦           ¦           ¦           ¦           ¦
      ┌┴┐  Request┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐         ┌┴┐
submit│ ├────────>│ │  Process│ │         │ │         │ │         │ │         │ │
      │ │         │ ├────────>│ │         │ │         │ │         │ │         │ │
      │ │         │ │       ┌─┤ │         │ │         │ │         │ │         │ │
      │ │         │ │ Render│ │ │         │ │         │ │         │ │         │ │
      │ │         │ │       └>│ │   Render│ │         │ │         │ │         │ │
      │ │         │ │         │ ├────────>│ │         │ │         │ │         │ │
      │ │         │ │         │ │         │ │ Validate│ │ Validate│ │ Validate│ │
      │ │         │ │         │ │         │ ├────────>│ ├────────>│ ├────────>│ │
      │ │         │ │         │ │         │ │<--------│ │<--------│ │<--------│ │
      │ │         │ │         │ │       ┌─┤ │         │ │         │ │         │ │
      │ │         │ │         │ Validate│ │ │         │ │         │ │         │ │
      │ │         │ │         │ │       └>│ │         │ │         │ │         │ │
      │ │         │ │         │ │         │ │  Process│ │  Process│ │  Process│ │
      │ │         │ │         │ │         │ ├────────>│ ├────────>│ ├────────>│ │
      │ │         │ │         │ │         │ │<--------│ │<--------│ │<--------│ │
      │ │         │ │         │ │       ┌─┤ │         │ │         │ │         │ │
      │ │         │ │         │ │Process│ │ │         │ │         │ │         │ │
      │ │         │ │         │ │       └>│ │         │ │         │ │         │ │
      │ │         │ │         │ │         │ │   Render│ │   Render│ │   Render│ │
      │ │         │ │         │ │         │ ├────────>│ ├────────>│ ├────────>│ │
      │ │         │ │         │ │         │ │<--------│ │<--------│ │<--------│ │
      │ │         │ │         │ │<--------│ │         │ │         │ │         │ │
      │ │Response │ │<--------│ │         │ │         │ │         │ │         │ │
      │ │<--------│ │         │ │         │ │         │ │         │ │         │ │
      └─┘         └─┘         └─┘         └─┘         └─┘         └─┘         └─┘
```

Form classes and associated form controls are available for entering data, ensuring a consistent and user-friendly experience. The user interface of the form is structured as follows to ensure a variable display of the controls:

```
╔Form═════════════════════════════════════════════════════════════════════╗
║ ┌Header───────────────────────────────────────────────────────────────┐ ║
║ │┌Preference Header──────────────────────────────────────────────────┐│ ║
║ ││ An optional header that displays custom content.                  ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Primary Header─────────────────────────────────────────────────────┐│ ║
║ ││ A clear and concise title that describes the purpose of the form. ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Secondary Header───────────────────────────────────────────────────┐│ ║
║ ││ An additional header for further information or subtitles.        ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║─────────────────────────────────────────────────────────────────────────║
║ ┌Notifications────────────────────────────────────────────────────────┐ ║
║ │ A section for notifications or alerts.                              │ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║ ┌PreContent───────────────────────────────────────────────────────────┐ ║
║ │┌Preference PreItem─────────────────────────────────────────────────┐│ ║
║ ││ An optional item for user-defined preferences.                    ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Primary PreItem────────────────────────────────────────────────────┐│ ║
║ ││ A main item displayed before the primary inputs.                  ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Secondary PreItem──────────────────────────────────────────────────┐│ ║
║ ││ An additional item for further information.                       ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║ ┌Tabs─────────────────────────────────────────────────────────────────┐ ║
║ │┌Preference Tab──┐┌Primary Tab──┐┌─Secondary Tab──┐                  │ ║
║ ││  Tab Name      ││ Tab Name    ││ Tab Name       │                  │ ║
║ ││                └┴─────────────┴┴────────────────┴─────────────────┐│ ║
║ ││ Tabs for different categories or sections.                        ││ ║
║ ││ ┌Preference Group───────────────────────────────────────────────┐ ││ ║
║ ││ │ A preferred section for grouped input elements.               │ ││ ║
║ ││ │Label 1:                                                       │ ││ ║
║ ││ │┌─────────────────────────────────────────────────────────────┐│ ││ ║
║ ││ ││ Item 1                                                      ││ ││ ║
║ ││ │└─────────────────────────────────────────────────────────────┘│ ││ ║
║ ││ │ Help 1                                                        │ ││ ║
║ ││ └───────────────────────────────────────────────────────────────┘ ││ ║
║ ││ ┌Primary Group──────────────────────────────────────────────────┐ ││ ║
║ ││ │ A main section for grouped input elements.                    │ ││ ║
║ ││ │Label 1:                                                       │ ││ ║
║ ││ │┌─────────────────────────────────────────────────────────────┐│ ││ ║
║ ││ ││ Item 1                                                      ││ ││ ║
║ ││ │└─────────────────────────────────────────────────────────────┘│ ││ ║
║ ││ │ Help 1                                                        │ ││ ║
║ ││ └───────────────────────────────────────────────────────────────┘ ││ ║
║ ││ ┌Secondary Group────────────────────────────────────────────────┐ ││ ║
║ ││ │ An additional section for grouped input elements.             │ ││ ║
║ ││ │Label 1:                                                       │ ││ ║
║ ││ │┌─────────────────────────────────────────────────────────────┐│ ││ ║
║ ││ ││ Item 1                                                      ││ ││ ║
║ ││ │└─────────────────────────────────────────────────────────────┘│ ││ ║
║ ││ │ Help 1                                                        │ ││ ║
║ ││ └───────────────────────────────────────────────────────────────┘ ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║ ┌PostItems────────────────────────────────────────────────────────────┐ ║
║ │┌Preference PostItem────────────────────────────────────────────────┐│ ║
║ ││ An optional item for user-defined preferences.                    ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Primary PostItem───────────────────────────────────────────────────┐│ ║
║ ││ A main item displayed after the primary inputs.                   ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Secondary PostItem─────────────────────────────────────────────────┐│ ║
║ ││ An additional item for further information.                       ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║─────────────────────────────────────────────────────────────────────────║
║ ┌Buttons──────────────────────────────────────────────────────────────┐ ║
║ │ A section for buttons with a prominently visible button             │ ║
║ │ to submit or cancel the form.                                       │ ║
║ │┌Preference Button┐┌Primary Button───────────────┐┌Secondary Button─┐│ ║
║ ││                 ││                  ┌─────────┐││      ┌─────────┐││ ║
║ ││                 ││                  │ Submit  │││      │ Cancel  │││ ║
║ ││                 ││                  └─────────┘││      └─────────┘││ ║
║ │└─────────────────┘└─────────────────────────────┘└─────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
║ ┌Footer───────────────────────────────────────────────────────────────┐ ║
║ │┌Preference Footer──────────────────────────────────────────────────┐│ ║
║ ││ An optional footer for user-defined preferences.                  ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Primary Footer─────────────────────────────────────────────────────┐│ ║
║ ││ A main footer for important information.                          ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ │┌Secondary Footer───────────────────────────────────────────────────┐│ ║
║ ││ An additional footer for further information.                     ││ ║
║ │└───────────────────────────────────────────────────────────────────┘│ ║
║ └─────────────────────────────────────────────────────────────────────┘ ║
╚═════════════════════════════════════════════════════════════════════════╝
```

The alignment of the form elements can be controlled with the help of the different form layouts:

- `Default`: A form in which the elements are arranged in several rows.
```
╔Form══════════════════════════════════╗
║ ┌Notifications─────────────────────┐ ║
║ └──────────────────────────────────┘ ║
║ ┌Items─────────────────────────────┐ ║
║ │                                  │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║──────────────────────────────────────║
║ ┌────────┐                ┌────────┐ ║
║ │ Submit │                │ Cancel │ ║
║ └────────┘                └────────┘ ║
╚══════════════════════════════════════╝
```
- `Inline`: A form whose elements are arranged in one row.
```
╔Inline form═══════════════════════════╗
║ ┌Items──────────────────┐ ┌────────┐ ║
║ │                       │ │ Submit │ ║
║ └───────────────────────┘ └────────┘ ║
╚══════════════════════════════════════╝
```

### Form controls

Each form can hold multiple form controls. There are two different types of form controls:

- Controls with an informational or decorative character
- Controls for selecting or entering data

The arrangement of the form contents can be controlled by the `ControlFormItemGroup` classes:

- `ControlFormItemGroupVertical`:
```
╔Items════════════════════════════════════════════════════════════╗
║ Label 1:                                                        ║
║  ┌────────────────────────────────────────────────────────────┐ ║
║  │ Item 1                                                     │ ║
║  └────────────────────────────────────────────────────────────┘ ║
║   Help 1                                                        ║
║                                                                 ║
║ Label 2:                                                        ║
║  ┌────────────────────────────────────────────────────────────┐ ║
║  │ Item 2                                                     │ ║
║  └────────────────────────────────────────────────────────────┘ ║
║   Help 2                                                        ║
╚═════════════════════════════════════════════════════════════════╝
```
- `ControlFormItemGroupHorizontal`:
```
╔Items════════════════════════════════════════════════════════════╗
║          ┌─────────────────────────────────────────────┐        ║
║ Label 1: │ Item 1                                      │ Help 1 ║
║          └─────────────────────────────────────────────┘        ║
║          ┌─────────────────────────────────────────────┐        ║
║ Label 2: │ Item 2                                      │ Help 2 ║
║          └─────────────────────────────────────────────┘        ║
╚═════════════════════════════════════════════════════════════════╝
```
- `ControlFormItemGroupMix`:
```
╔Items════════════════════════════════════════════════════════════╗
║          ┌────────────────────────────────────────────────────┐ ║
║ Label 1: │ Item 1                                             │ ║
║          └────────────────────────────────────────────────────┘ ║
║           Help 1                                                ║
║                                                                 ║
║          ┌────────────────────────────────────────────────────┐ ║
║ Label 2: │ Item 2                                             │ ║
║          └────────────────────────────────────────────────────┘ ║
║           Help 2                                                ║
╚═════════════════════════════════════════════════════════════════╝
```
- `ControlFormItemGroupColumnVertical`:
```
╔Items════════════════════════════════════════════════════════════╗
║ Label 1:                        Label 2:                        ║
║  ┌────────────────────────────┐  ┌────────────────────────────┐ ║
║  │ Item 1                     │  │ Item 2                     │ ║
║  └────────────────────────────┘  └────────────────────────────┘ ║
║   Help 1                          Help 2                        ║
╚═════════════════════════════════════════════════════════════════╝
```
- `ControlFormItemGroupColumnHorizontal`:
```
╔Items════════════════════════════════════════════════════════════╗
║          ┌────────────┐                   ┌────────────┐        ║
║ Label 1: │ Item 1     │ Help 1   Label 2: │ Item 2     │ Help 2 ║
║          └────────────┘                   └────────────┘        ║
╚═════════════════════════════════════════════════════════════════╝
```
- `ControlFormItemGroupColumnMix`:
```
╔Items════════════════════════════════════════════════════════════╗
║          ┌────────────────────┐          ┌────────────────────┐ ║
║ Label 1: │ Item 1             │ Label 2: │ Item 2             │ ║
║          └────────────────────┘          └────────────────────┘ ║
║           Help 1                          Help 2                ║
╚═════════════════════════════════════════════════════════════════╝
```

## Markdown model

Text that is kept as plain text - a description field, an imported document, a README - is written in Markdown and rendered on the server. The model lives in `WebExpress.WebUI.WebMarkdown`: a parser turns the text into a tree of elements (`MarkdownDocument`), and renderers turn that tree into HTML, back into Markdown or into a PDF. Every consumer works on the same tree, so `ControlText` (`Format = TypeFormatText.Markdown`), `ControlContent` (`Format = TypeFormatContent.Markdown`) and the PDF renderer show one document the same way, and a value the WYSIWYG editor wrote can be brought into the format by reading its HTML into the same tree.

```
╔WebExpress.WebUI══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║  ┌──────────────────────────────┐   ┌─────────────────────────────────┐              ║
║  │ MarkdownParser               │   │ MarkdownRendererHtmlToMarkdown  │              ║
║  ├──────────────────────────────┤   ├─────────────────────────────────┤              ║
║  │ Parse(String)                │   │ ConvertHtmlToMarkdown(String)   │              ║
║  └──────┬───────────────┬───────┘   │ ConvertToDocument(IHtmlNode[])  │              ║
║         ¦ internal      ¦ create    └──────────────┬──────────────────┘              ║
║  ┌──────▼─────────────┐ ¦                          ¦ create                          ║
║  │ MarkdownTokenizer  │ ¦                          ¦                                 ║
║  │ MarkdownTokenStream│ ¦                          ¦                                 ║
║  └────────────────────┘ ¦                          ¦                                 ║
║  ┌──────────────────────▼──────────────────────────▼──────┐1  * ┌──────────────────┐ ║
║  │ MarkdownDocument                                       ├────►│ <<interface>>    │ ║
║  ├────────────────────────────────────────────────────────┤     │ IMarkdownElement │ ║
║  │ Elements:IEnumerable<IMarkdownElement>                 │     ├──────────────────┤ ║
║  ├────────────────────────────────────────────────────────┤     │ PlainText:String │ ║
║  │ Add(IMarkdownElement[]):MarkdownDocument               │     └─────────Δ────────┘ ║
║  │ GetPlainText():String                                  │               ¦          ║
║  └───────────┬────────────────┬─────────────────┬─────────┘     ┌─────────┴────────┐ ║
║              ¦ extension      ¦ extension       ¦ extension     │ MarkdownBlock-   │ ║
║  ┌───────────▼──────────┐ ┌───▼──────────────┐ ┌▼─────────────┐ │   Element        │ ║
║  │ MarkdownRendererHtml │ │ MarkdownRenderer-│ │ PdfRenderer- │ │ MarkdownInline-  │ ║
║  ├──────────────────────┤ │   Markdown       │ │   Markdown   │ │   Element        │ ║
║  │ ConvertToHtml(       │ ├──────────────────┤ ├──────────────┤ └──────────────────┘ ║
║  │   IRenderControl-    │ │ ConvertTo-       │ │ ConvertToPdf │                      ║
║  │   Context, Int?)     │ │   Markdown()     │ │   ()         │                      ║
║  └──────────────────────┘ └──────────────────┘ └──────────────┘                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

The tree is built from two kinds of nodes. A `MarkdownBlockElement` occupies its own vertical space - a heading, a paragraph, a list, a table - and holds either inline elements or further blocks; a `MarkdownInlineElement` is a run of text inside a block and can nest (a bold run inside a link text inside an italic run). Every node offers `PlainText`, which is what the search index and the accessible names are built from.

```csharp
var document = MarkdownParser.Parse(record.Description);

// as markup for a page; the headings continue the outline of the section the text sits in
var html = document.ConvertToHtml(renderContext, headingLevel: 3);

// normalized back to Markdown, for example after the tree was changed in code
var markdown = document.ConvertToMarkdown();
```

### Syntax

The parser reads the text line by line and decides on the first token of a line which block begins; a line that starts no other block continues the current paragraph. Indentation is counted in steps of two spaces or one tab.

|Notation                                   |Element                              |Notes
|-------------------------------------------|-------------------------------------|---------------------------------------------------------------
|`#` to `######`                            |`MarkdownBlockElementHeader`         |`Level` 1-6.
|`---`, `***`, `___`, `~~~` (three or more) |`MarkdownBlockElementHorizontalRule` |The line must contain nothing else.
|`> `                                       |`MarkdownBlockElementQuote`          |The content is parsed as blocks again, so a quote can hold a list.
|`>? `, `>! `, `>!! `, `>* `                |`MarkdownBlockElementCallout`        |`CalloutType` Hint, Warning, Danger, Success.
|` ``` ` *language* ... ` ``` `             |`MarkdownBlockElementCode`           |`Language` and `Content` verbatim. Without a closing marker the line stays text.
|`- `, `* `, `+ `                           |`MarkdownBlockElementList`           |Unordered. Indented items form a nested list in `Child`.
|`1. `, `a. `, `A. `, `i. `, `I. `          |`MarkdownBlockElementList`           |Ordered; `MarkdownListType` and the start number come from the first marker.
|Two leading spaces or a tab                |`MarkdownBlockElementIndent`         |Outside of a list.
|`\|` at the start of a line                |`MarkdownBlockElementTable`          |See below.
|`{{% name key="value" %}}` ... `{{% /name %}}`|`MarkdownBlockElementPlugin`      |`Name`, `Parameters`, the enclosed blocks as `Content`.
|Any other line                             |`MarkdownBlockElementParagraph`      |Consecutive lines form one paragraph.

|Notation                        |Element                                                 |Notes
|--------------------------------|--------------------------------------------------------|----------------------------------------------
|`*text*`                        |`MarkdownInlineElementItalic`                           |
|`**text**`                      |`MarkdownInlineElementBold`                             |`***text***` is bold and italic.
|`_text_`                        |`MarkdownInlineElementUnderline`                        |Underline, not italic. `__` adds bold, `___` bold and italic.
|`~text~`, `~~text~~`            |`MarkdownInlineElementStrikethrough`                    |`~~~text~~~` adds bold.
|`==text==`                      |`MarkdownInlineElementMarked`                           |
|`` `code` ``                    |`MarkdownInlineElementCode`                             |
|`[text](url)`                   |`MarkdownInlineElementLink`                             |
|`![alt](url)`                   |`MarkdownInlineElementImage`                            |
|`https://…`, `mailto:…`, …      |`MarkdownInlineElementUrl`                              |`http`, `https`, `ftp`, `ftps`, `ldap`, `ldaps`, `file`, `mailto`.
|`[ ]`, `[x]`                    |`MarkdownInlineElementCheckbox`                         |Rendered as a disabled check box named by the text after it.
|`[^1]`                          |`MarkdownInlineElementFootnote`                         |
|`<tag>…</tag>`                  |`MarkdownInlineElementHtml`                             |Passed to the HTML output unescaped.
|`{{name key="value"}}`          |`MarkdownInlineElementPlugin`                           |
|Anything else                   |`MarkdownInlineElementPlainText`                        |

An unmatched marker - a single `*` without its partner - stays in the text as it was written.

Plugins are placeholders for content the text cannot carry itself. An add-on gives a plugin its look by a sealed class with a `Name` attribute: an `IMarkdownPlugin` for the page, registered by `MarkdownPluginManager`. Without one, the HTML renderer writes a `div` with the classes `wx-plugin wx-plugin-inline` or `wx-plugin wx-plugin-block`, the name in `data-plugin` and every parameter as `data-plugin-{key}`, for a script on the page to fill in; the PDF renderer keeps only the enclosed content of a block plugin.

Inline HTML is handed to the HTML output as it stands. Markdown from a source that is not trusted - a field any user can write - therefore goes through the same review as any other markup taken from it.

### Tables

```
| Item     | Count | State   |
|:---------|------:|:-------:|
| Screws   |   120 | ok      |
| Washers  |     8 | low,    |>>
|          |       | reorder |
|----------|-------|---------|
| Total    |   128 |         |
```

A table is a run of lines that start with `|`. The first delimiter row separates the header from the body, a second one separates the body from the footer (`Columns`, `Rows` and `Footers`). Without any delimiter row every line is a body row.

- **Alignment** is declared per column in the first delimiter row: `:---` left, `---:` right, `:---:` centered, `---` the default (left). The parser hands it to every cell of the column - header, body and footer - as `MarkdownBlockElementTableCell.Align`, so a renderer can read it from the cell it is drawing.
- **A delimiter cell** is two or more hyphens, or hyphens with a colon on one or both sides; blanks around it are allowed. A lone `-` does not qualify, because tables commonly use it for "not available", and a body row of such cells must stay a row.
- **The closing pipe** is optional and ends the last cell; what follows it is no cell. A cell that is left empty on purpose (`| a | |`) is kept.
- **A pipe inside a cell** is written `\|`. As in GitHub Flavored Markdown this also holds inside a code span in a cell (`` `a\|b` `` shows `a|b`); outside of tables `\|` is a literal pipe as well, while a code span keeps its text verbatim.
- **A continued row** ends in `>>`, after or instead of the closing pipe. The next line belongs to the same row: its cells are joined to the cells above column by column, separated by a blank, so `low,` and `reorder` become the one cell `low, reorder`. A row can be continued over any number of lines; a marker on the last line of the table is ignored. Lines of the header and of the footer are always joined this way, without a marker.
- **Ragged rows** are padded with empty cells to the widest line of the table, so every row has as many cells as there are columns.
- **Cell content** is trimmed and read as inline elements only - a cell is one line of text, so `#12`, `- open` or `1. first` stay text instead of becoming a heading or a list. `MarkdownBlockElementTableCell.Content` holds them in one `MarkdownBlockElementParagraph`, not the inline elements themselves; an empty cell has no content. A renderer converts cells with its block converter, otherwise the text is lost.

`MarkdownRendererMarkdown` writes the alignment back into the delimiter row, the footer after a second delimiter row and every row on a single line with its formatting and its pipes escaped, so a table survives a round trip, while continued rows come back joined. This also holds for a table that `MarkdownRendererHtmlToMarkdown` read from the editor, whose cells hold the inline elements directly.

The HTML renderer builds a `ControlTable`. The alignment of a column reaches it as `ControlTableColumn.Align`, which aligns the header, every cell and the footer of the column, and the footer becomes the footer of the table (`ControlTable.AddFooter`), which stays below the rows and is neither sorted nor selected with them. A cell of plain text becomes a `ControlTableCell`; a cell with formatting - emphasis, links, code, a check box - becomes a `ControlTableCellMarkup`, which keeps the markup on one line and is still sorted by its text. A header with formatting becomes the `TitleContent` of its column and is shown as such; the column is then named by the text of that content wherever a plain name is needed - the column chooser, the accessible name - so a link in a header is named by its text, not by its address.

### Renderers

|Renderer                          |Direction                                 |Notes
|----------------------------------|------------------------------------------|----------------------------------------------------------------
|`MarkdownRendererHtml`            |`MarkdownDocument` → `IHtmlNode`          |Used by `ControlText` and `ControlContent`. `headingLevel` lets the headings of an embedded document continue the outline of the page (`aria-level`) while keeping their look.
|`MarkdownRendererMarkdown`        |`MarkdownDocument` → Markdown             |Normalizes the notation: lists with `-`/`1.`, tables with leading and closing pipes.
|`MarkdownRendererHtmlToMarkdown`  |HTML → `MarkdownDocument` or Markdown     |For values the WYSIWYG editor wrote (`EditorContent.ConvertToMarkdown`). Takes the first row as the header of a table that has none, because Markdown has no notation for a table without one.
|`PdfRendererMarkdown`             |`MarkdownDocument` → `PdfDocument`        |See the PDF model.

The tree can also be built in code, which is how a renderer is tested without depending on the parser:

```csharp
var document = new MarkdownDocument()
    .Add(new MarkdownBlockElementHeader(1, [new MarkdownInlineElementPlainText("Inventory")]))
    .Add(new MarkdownBlockElementTable()
        .AddColumn(new MarkdownBlockElementTableCell(MarkdownCellAlign.Left, [new MarkdownInlineElementPlainText("Item")]))
        .AddColumn(new MarkdownBlockElementTableCell(MarkdownCellAlign.Right, [new MarkdownInlineElementPlainText("Count")]))
        .AddRow([
            new MarkdownBlockElementTableCell(MarkdownCellAlign.Left, [new MarkdownInlineElementPlainText("Screws")]),
            new MarkdownBlockElementTableCell(MarkdownCellAlign.Right, [new MarkdownInlineElementPlainText("120")])
        ]));
```

## PDF model

Stored text - a Markdown document or the value the WYSIWYG editor writes, which `ControlContent` shows as its reading view - can be turned into a PDF file on the server. The renderer lives in `WebExpress.WebUI.WebPdf` and is built the same way as `WebMarkdown`: a document model, renderers that fill it from a source format, and a writer that produces the output. It runs entirely in-process, without a browser, a headless print service or a third-party library, so a file can be produced wherever the server runs - in a REST endpoint, a job, a notification or a mail handler.

The model is a flow of blocks, not a set of positioned shapes. Nothing is placed on a page until the document is written, so page size, margins, font and running texts can be changed after the content has been converted, and the same model can be set on A4 as well as on Letter.

```
╔WebExpress.WebUI══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║  ┌──────────────────────────────┐   ┌──────────────────────────────┐                 ║
║  │ PdfRendererMarkdown          │   │ EditorContent (WebEditor)    │                 ║
║  ├──────────────────────────────┤   ├──────────────────────────────┤                 ║
║  │ ConvertToPdf(MarkdownDoc.)   │   │ ReadDocument(String)         │                 ║
║  │ ConvertMarkdownToPdf(String) │   │ ConvertToMarkdown(String)    │                 ║
║  └──────────────┬───────────────┘   │ ConvertToPdf(String)         │                 ║
║                 ¦                   └───────────────────────┬──────┘                 ║
║                 ¦                                           ¦ scaffolding removed    ║
║                 ¦  ┌──────────────────────────────┐         ¦ by the reading view    ║
║                 ¦  │ PdfRendererHtml              │◄--------┘ rules                  ║
║                 ¦  ├──────────────────────────────┤                                  ║
║                 ¦  │ ConvertToPdf(IHtmlNode[])    │                                  ║
║                 ¦  │ ConvertHtmlToPdf(String)     │                                  ║
║                 ¦  └──────────────┬───────────────┘                                  ║
║                 ¦ create          ¦ create                                           ║
║  ┌──────────────▼─────────────────▼───────────────┐1   * ┌─────────────────────────┐ ║
║  │ PdfDocument                                    ├─────►│ <<abstract>>            │ ║
║  ├────────────────────────────────────────────────┤      │ PdfBlockElement         │ ║
║  │ Title, Author, Subject, Keywords, Language     │      ├─────────────────────────┤ ║
║  │ CreationDate:DateTimeOffset?                   │      │ PlainText:String        │ ║
║  │ PageSize:PdfPageSize                           │      └────────────Δ────────────┘ ║
║  │ Margin:PdfMargin                               │                   ¦              ║
║  │ FontFamily:PdfFontFamily                       │  Heading, Paragraph, Code, Rule, ║
║  │ FontSize:Float                                 │  Image, PageBreak, List, Table,  ║
║  │ Header, Footer:String                          │  Quote, Callout, ListItem,       ║
║  │ Outline, Compress:Bool                         │  TableCell (PdfBlockElement...)  ║
║  │ ImageResolver:Func<String, Byte[]>             │                                  ║
║  ├────────────────────────────────────────────────┤      ┌─────────────────────────┐ ║
║  │ Add(PdfBlockElement[]):PdfDocument             │      │ <<abstract>>            │ ║
║  │ Save(Stream)                                   │      │ PdfInlineElement        │ ║
║  │ ToArray():Byte[]                               │      └────────────Δ────────────┘ ║
║  └───────────────────────┬────────────────────────┘                   ¦              ║
║                          ¦ internal                    Text(Text, PdfTextStyle),     ║
║  ┌───────────────────────▼────────────────────────┐    LineBreak, Checkbox           ║
║  │ PdfLayout ──► PdfWriter (PdfFont, PdfImage)    │                                  ║
║  └────────────────────────────────────────────────┘                                  ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Producing a file

A file is made from the stored value, never from the control that shows it, so an export, a job or a mail handler needs no control, page or render context. The caller picks the entry point by the format the value is stored in:

- a value the WYSIWYG editor wrote goes through `EditorContent.ConvertToPdf` (`WebExpress.WebUI.WebEditor`). It removes the editing scaffolding - add-on frames, column resizers, instruction texts, the guard paragraphs around non-editable blocks - by the same rules the reading view applies on the client, and hands the plain document to `PdfRendererHtml`. Both sides are held together by the shared fixture `Data/editor-content.fixture.json`.
- a Markdown value goes through `PdfRendererMarkdown.ConvertMarkdownToPdf`, on the `MarkdownParser` that also backs `ControlText`.

The PDF renderers themselves know nothing about the editor or the web layer; `EditorContent` depends on them, not the other way round. A REST endpoint that answers with the file looks like this:

```csharp
[Segment("article-pdf")]
public sealed class ArticlePdf : IRestApi
{
    [Method(RequestMethod.GET)]
    public IResponse Retrieve(IRequest request)
    {
        var article = Articles.Find(request.GetParameter("id")?.Value);
        var document = EditorContent.ConvertToPdf(article.Description);

        document.Title = article.Title;
        document.Language = "de-DE";
        document.Footer = "Seite {page} von {pages}";
        document.ImageResolver = source => Attachments.Load(article, source);

        var response = new ResponseOK { Content = document.ToArray() }
            .AddHeaderContentType("application/pdf");

        // inline opens the browser's viewer, attachment downloads the file
        response.Header.ContentDisposition = $"inline; filename=\"{article.Id}.pdf\"";

        return response;
    }
}
```

An empty value yields an empty document. A placeholder, as `ControlContent` shows one, is a decision of the page, so an export that wants one adds it itself.

The renderers are also usable on their own:

|Renderer              |Input                                                |Notes
|----------------------|-----------------------------------------------------|----------------------------------------------------------------
|`PdfRendererMarkdown` |`MarkdownDocument` or a Markdown string              |Counterpart of `MarkdownRendererHtml` on the same AST. Formatting inside table cells is kept; raw HTML in the text is formatted through `PdfRendererHtml`; plugins contribute their content only.
|`PdfRendererHtml`     |`IEnumerable<IHtmlNode>` or HTML                     |Reads the inline `style` attribute (colors, font size and family, weight, alignment, indentation, widths) and a few well known classes (`wx-editor-row`/`wx-editor-region`, `alert-*`, `wx-callout-*`, `table-striped`). There is no style sheet. Scripts, styles, forms and embedded content are dropped. It does not remove editor scaffolding; use `EditorContent.ConvertToPdf` for anything the editor wrote.

### Building a document by hand

The model can be filled directly, for a report that is not stored text. Every container holds blocks, so a list item or a table cell can carry several paragraphs, a nested list or another table:

```csharp
var document = new PdfDocument { Title = "Inventory", PageSize = PdfPageSize.A4.Landscape(), Footer = "Page {page} of {pages}" }
    .Add(new PdfBlockElementHeading(1, "Inventory"))
    .Add(new PdfBlockElementParagraph()
        .Add(new PdfInlineElementText("Counted on "), new PdfInlineElementText("1 October", new PdfTextStyle { Bold = true })))
    .Add(new PdfBlockElementTable { Striped = true }
        .Add(new PdfBlockElementTableRow([new PdfBlockElementTableCell("Item"), new PdfBlockElementTableCell("Count") { Align = PdfTextAlign.Right }]) { Header = true })
        .Add(items.Select(i => new PdfBlockElementTableRow([new PdfBlockElementTableCell(i.Name), new PdfBlockElementTableCell(i.Count.ToString()) { Align = PdfTextAlign.Right }]))));

File.WriteAllBytes("inventory.pdf", document.ToArray());
```

A `PdfTextStyle` is immutable and derived rather than changed (`style with { Italic = true }`), because the renderers build it while descending through nested markup: an emphasis inside a link inside a colored span adds to what its parents set and must not leak into the text that follows.

### Elements

|Element                    |Content          |Behaviour
|---------------------------|-----------------|------------------------------------------------------------------------------
|`PdfBlockElementHeading`   |Inline           |Levels 1-6, bold and larger; levels 1 and 2 are underlined. Becomes a bookmark. Kept on the page of what follows it: two lines of text, or a whole picture.
|`PdfBlockElementParagraph` |Inline           |Broken into lines at spaces and across pages line by line. `Align` (left, center, right, justify; null inherits from the container), `Indent`, `Background`.
|`PdfBlockElementCode`      |Text             |Monospaced on a shaded background; whitespace is kept, too long lines are wrapped at the last fitting character.
|`PdfBlockElementQuote`     |Blocks           |Indented, muted, with a bar along the left edge on every page it spans.
|`PdfBlockElementCallout`   |Blocks           |Tinted box with an accent bar; `Hint`, `Warning`, `Danger`, `Success`.
|`PdfBlockElementList`      |`ListItem`s      |`Bullet` (shape changes with depth), `Numeric`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`, `None`; `Start`. A nested list is a block of its item.
|`PdfBlockElementTable`     |Rows of cells    |See below.
|`PdfBlockElementImage`     |Picture          |JPEG (embedded as is) and PNG (transparency kept as a soft mask); scaled into the content width; `Width`, `Height`, `Align`. Replaced by its alternative text when it cannot be read.
|`PdfBlockElementRule`      |-                |A horizontal line.
|`PdfBlockElementPageBreak` |-                |Starts a new page, unless the current one is still empty.
|`PdfInlineElementText`     |Text and style   |Bold, italic, underline, strikethrough, superscript, subscript, font family, relative size, color, background, link.
|`PdfInlineElementLineBreak`|-                |A forced line break.
|`PdfInlineElementCheckbox` |State            |The drawn box of a task item.

Tables size their columns the way a browser does with automatic layout: every column gets at least its longest word and the remaining width is shared by how much text a column would like to put on one line. `SetColumnWidths` fixes the widths instead - as proportions when every column has one, which is how the editor stores a resized table, or as lengths in points next to open columns (width zero), which then share what is left, as a `<col>` without a width does. Header rows at the top of a table are set bold on a shaded background and repeated on every page the table continues on. A row is moved to the next page as a whole when it fits on one; a row taller than a page is split, every cell continuing on the next page. A table with `Bordered = false` draws nothing of its own and serves as a column layout - the form the regions of an editor row are rendered in.

### Layout and file format

Writing a document runs two internal steps. `PdfLayout` sets the blocks on pages in a single pass from top to bottom. A container that draws behind its content - a code block, a callout, a table row - paints its background once its end is known, one segment per page it spans, into a background layer at the position it started at, so an outer box never covers the box of something nested in it. Table rows are measured before they are placed by running the same layout on an endless page. `PdfWriter` then writes the file: the catalog, the page tree, a content stream per page (compressed with FlateDecode unless `Compress` is off), the fonts, the images, the bookmarks, the link annotations and the cross-reference table.

|Aspect        |Behaviour
|--------------|-------------------------------------------------------------------------------------------
|Fonts         |The standard fonts Helvetica, Times and Courier in four faces each, built into every reader and therefore not embedded. Line breaking uses their metrics.
|Character set |WinAnsi (Windows-1252): the western European languages including umlauts, `€`, typographic quotes and dashes. A few characters outside of it have a stand-in (`→` becomes `->`); every other character is written as `?`. Document properties and bookmarks are written in UTF-16 and are not limited.
|Links         |Only absolute `http`, `https`, `mailto` and `ftp` addresses become clickable; a relative path has no meaning in a file read away from the site, and a script address must not be followed.
|Bookmarks     |One per heading, nested by level; `Outline = false` switches them off.
|Running texts |`Header` and `Footer` are centered in the top and bottom margin; `{page}` and `{pages}` are replaced.
|Determinism   |With a fixed `CreationDate` the output is identical byte for byte, which keeps generated files diffable and cacheable.

### Pictures and security

The document is generated on the server, and the text it is generated from is written by users. A renderer that followed every address a text names would let any author make the server issue requests on their behalf - to internal services, to the cloud metadata endpoint, to the file system. The PDF renderer therefore never fetches anything by itself. A picture is taken from `PdfBlockElementImage.Data`, from a `data:` address (which is what the editor stores for a pasted picture), or from `PdfDocument.ImageResolver`, a function the application provides and in which it decides which addresses are trustworthy - an asset of the application, an attachment of the record being printed. Without a resolver, any other picture is shown as its alternative text.

```csharp
document.ImageResolver = source =>
{
    // answer only paths of this site that name an attachment of the record
    return source.StartsWith("/api/1/attachments/") && !source.Contains("..")
        ? attachments.Read(record, source["/api/1/attachments/".Length..])
        : null;
};
```

The tutorial demonstrates the whole chain on the `Content` control page: the buttons in the *PDF* section call a REST endpoint (`WWW/Api/_1_/ContentPdf.cs`) that renders the rich text value, the same value as Markdown, and a showcase covering every element - long enough to show page breaks, the repeated table header, the footer and the bookmarks - and opens the file in the viewer of the browser.

## Session model

A session establishes a state-based connection between the client and WebExpress using the otherwise stateless HTTP(S) protocol. The session is assigned to a cookie and is personalized. The cookie consists of a guid. Further data is not stored in the cookie, but on the server side in the `session` object. The following UML diagram illustrates the relationships and structure involved:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                ┌────────────────────────────────┐                                    ║
║                │ <<Interface>>                  │                                    ║
║                │ IComponentHub                  │                                    ║
║                ├────────────────────────────────┤ 1                                  ║
║                │ SessionManager:ISessionManager ├──────┐                             ║
║                │ …                              │      │                             ║
║                └────────────────────────────────┘      │                             ║             
║                                                        │                             ║
║           ┌────────────────────────────────────┐       │                             ║
║           │ <<Interface>>                      │       │                             ║
║           │ IComponentManager                  │       │                             ║
║           ├────────────────────────────────────┤       │                             ║
║           └────────────────Δ───────────────────┘       │                             ║
║                            ¦                           │                             ║
║                            ¦                         1 │                             ║
║                      ┌─────┴───────────────────────────▼────┐                        ║
║                      │ SessionManager                       │                        ║
║                      ├──────────────────────────────────────┤ 1                      ║
║                      │ Sessions:IEnumerable<Session>        ├────┐                   ║
║                      ├──────────────────────────────────────┤    │                   ║
║                      │ GetSession(IRequest):Session         │    │                   ║
║                      │ Remove(Session)                      │    │                   ║
║                      └──────────────────────────────────────┘    │                   ║
║                                                                  │                   ║
║                                         ┌────────────────────────┘                   ║
║                                       * │                                            ║
║                  ┌──────────────────────▼─────────────────────────┐                  ║
║                  │ Session                                        │                  ║
║                  ├────────────────────────────────────────────────┤                  ║
║                  │ Id:Guid                                        │                  ║
║                  │ Created:DateTime                               │                  ║
║                  │ Updated:DateTime                               │ 1                ║
║                  │ Properties:IEnumerable<ISessionProperty>       ├────┐             ║
║                  ├────────────────────────────────────────────────┤    │             ║
║                  │ GetProperty<T>():T                             │    │             ║
║                  │ GetOrCreateProperty<T>(Object[]):T             │    │             ║
║                  │ SetProperty(ISessionProperty)                  │    │             ║
║                  │ RemoveProperty<T>()                            │    │             ║
║                  └────────────────────────────────────────────────┘    │             ║
║                                                                        │             ║
║                                       ┌────────────────────────────────┘             ║
║                                     * │                                              ║
║                              ┌────────▼─────────┐                                    ║
║                              │ <<Interface>>    │                                    ║
║                              │ ISessionProperty │                                    ║
║                              ├──────────────────┤                                    ║
║                              └────────Δ─────────┘                                    ║
║                                       ¦                                              ║
╚═══════════════════════════════════════¦══════════════════════════════════════════════╝
                                        ¦
╔MyPlugin═══════════════════════════════¦══════════════════════════════════════════════╗
║                                       ¦                                              ║
║                             ┌─────────┴─────────┐                                    ║
║                             │ MySessionProperty │                                    ║
║                             ├───────────────────┤                                    ║
║                             └───────────────────┘                                    ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

The session manager delivers the currently used session based on the cookie stored in the request. The session, in turn, stores instances of the `ISessionProperty` interface in which the information (e.g. parameters) is stored. 

When several instances serve one deployment, sessions are kept in the cluster store, so the next request may land on any instance (see [Cluster model](#cluster-model)). Session properties must then be serializable with `System.Text.Json`.

## Event model

Events are notifications from the **WebExpress** API or web applications that can be subscribed to and evaluated. To explore the organization, refer to the UML diagram illustrating the structural relationships:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                         ┌────────────────────────────┐               ║
║                                         │ <<Interface>>              │               ║
║                                         │ IComponentHub              │               ║
║                                       1 ├────────────────────────────┤               ║
║                                   ┌─────┤ EventManager:IEventManager │               ║
║                                   │     │ …                          │               ║
║                                   │     └────────────────────────────┘               ║
║                                   │                                                  ║
║                                   │                 ┌────────────────┐               ║
║                                   │                 │ <<Interface>>  │               ║
║                                   │                 │ IContext       │               ║
║                                   │                 ├────────────────┤               ║
║                                   │                 └───────Δ────────┘               ║
║                                   │                         ¦                        ║
║                                   │                         ¦                        ║
║                                   │     ┌───────────────────┴────────────────────┐   ║
║                                   │     │ <<Interface>>                          │   ║
║       ┌───────────────────┐       │     │ IEventHandlerContext                   │   ║
║       │ <<Interface>>     │       │     ├────────────────────────────────────────┤   ║
║       │ IComponentManager │       │     │ PluginContext:IPluginContext           │   ║
║       ├───────────────────┤       │     │ ApplicationContext:IApplicationContext │   ║
║       └────────Δ──────────┘       │     │ EventID:String                         │   ║
║                ¦                  │     │ EventHandlerId:String                  │   ║
║                ¦                  │     └───────────────────▲────────────────────┘   ║
║                ¦                * │                       * │                        ║
║   ┌────────────┴──────────────────▼─────────────────┐       │                        ║
║   │ <<Interface>>                                   │       │                        ║
║   │ IEventManager                                   ├---┐   │                        ║
║   ├─────────────────────────────────────────────────┤   ¦   │                        ║
║   │ AddEvent:Event                                  │   ¦   │                        ║
║   │ RemoveEvent:Event                               │   ¦   │                        ║
║   ├─────────────────────────────────────────────────┤ 1 ¦   │                        ║
║   │ EventHandlers:IEnumerable<IEventHandlerContext> ├───────┘                        ║
║   ├─────────────────────────────────────────────────┤   ¦                            ║
║   │ GetEventHandlers<IEvent>(IApplicationContext):  │   ¦                            ║
║   │   IEnumerable<IEventHandlerContext>             │   ¦                            ║
║   │ RaiseEvent<IEvent>(IApplicationContext)         │   ¦                            ║
║   └─────────────────────────────────────────────────┘   ¦                            ║
║                                                         ¦                            ║
║                 ┌────────────────┐                      ¦                            ║
║                 │ <<Interface>>  │                      ¦                            ║
║                 │ IComponent     │                      ¦                            ║
║                 ├────────────────┤                      ¦                            ║
║                 └───────Δ────────┘                      ¦                            ║
║                         ¦                               ¦                            ║
║                         ¦  ┌────────────────┐           ¦                            ║
║       ┌─────────────────┴──│ TEventArgument │─┐         ¦                            ║
║       │ <<Interface>>      └────────────────┘ │         ¦                            ║
║       │ IEventHandler                         │         ¦                            ║
║       ├───────────────────────────────────────┤         ¦                            ║
║       │ Process(Sender,TEventArgument)        │         ¦                            ║
║       └─────────────────Δ─────────────────────┘         ¦                            ║
║                         ¦                               ¦                            ║
╚═════════════════════════¦═══════════════════════════════¦════════════════════════════╝
                          ¦                               ¦               
╔MyPlugin═════════════════¦═══════════════════════════════¦════════════════════════════╗
║                         ¦                               ¦                            ║
║        ┌────────────────┴───────────────┐        create ¦                            ║
║        │ MyEventHandler                 ◄---------------┘                            ║
║        ├────────────────────────────────┤                                            ║
║        │ Process(Sender,TEventArgument) │                                            ║
║        └────────────────────────────────┘                                            ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

An event handler is created by defining a class that implements the `IEventHandler` interface. This allows the system to respond to specific events and execute custom logic when those events are triggered. The example below demonstrates how to create a simple event handler:

```csharp
[Event<MyEvent>] 
public sealed class MyEventHandler : IEventHandler
{
    public void Process(object sender, IEventArgument eventArgument)
    {
    }
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining events:

|Attribute   |Type           |Multiplicity |Optional |Description
|------------|---------------|-------------|---------|------------
|Event       |`IEvent`       |1            |No       |The event at which you want to listen.

## Job model

Jobs are tasks that are executed in a time-controlled and repetitive manner. When a plugin is loaded, all jobs it contains are determined by the `JobManager` and instantiated and started at the specified execution time. The UML diagram below serves to illustrate the relationships and underlying structure:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                         ┌────────────────────────┐                   ║
║                                         │ <<Interface>>          │                   ║
║                                         │ IComponentHub          │                   ║
║                                       1 ├────────────────────────┤                   ║
║      ┌──────────────────────────┐    ┌──┤ JobManager:IJobManager │                   ║
║      │ <<Interface>>            │    │  │ …                      │                   ║
║      │ IComponentManager        │    │  └────────────────────────┘                   ║
║      ├──────────────────────────┤    │                                               ║
║      └────────────Δ─────────────┘    │                                               ║
║                   ¦                  │                                               ║
║                   ¦                1 │                                               ║
║            ┌──────┴──────────────────▼─────┐                                         ║
║            │ <<Interface>>                 │ create                                  ║
║            │ IJobManager                   ├-------------------------------------┐   ║
║            ├───────────────────────────────┤                                     ¦   ║
║            │ AddJob:Event                  │                                     ¦   ║
║            │ RemoveJob:Event               │                                     ¦   ║
║            ├───────────────────────────────┤ 1                                   ¦   ║
║          1 │ Jobs:IEnumerable<JobContext>  ├───────┐                             ¦   ║
║         ┌──┤ Clock:Clock                   │       │                             ¦   ║
║         │  ├───────────────────────────────┤       │                             ¦   ║
║         │  │ GetJob(IApplicationContext,   │       │                             ¦   ║
║         │  │   JobType):IJobContext        │       │                             ¦   ║
║         │  └───────────────────────────────┘       │                             ¦   ║
║         │                                          │                             ¦   ║
║         │                   ┌───────────────┐      │                             ¦   ║
║         │                   │ <<Interface>> │      │                             ¦   ║
║         │                   │ IContext      │      │                             ¦   ║
║         │                   ├───────────────┤      │                             ¦   ║
║         │                   └───────Δ───────┘      │                             ¦   ║
║         │                           ¦              │                             ¦   ║
║         │                           ¦            * │                             ¦   ║
║         │       ┌───────────────────┴──────────────▼─────┐                       ¦   ║
║         │       │ <<Interface>>                          │                       ¦   ║
║         │       │ IJobContext                            │                       ¦   ║
║         │       ├────────────────────────────────────────┤                       ¦   ║
║         │       │ PluginContext:IPluginContext           │                       ¦   ║
║         │       │ ApplicationContext:IApplicationContext │                       ¦   ║
║         │       │ JobId:String                           │                       ¦   ║
║         │       │ JobName:String                         │                       ¦   ║
║         │     1 │ Description:String                     │                       ¦   ║
║         │    ┌──┤ Cron:Cron                              │                       ¦   ║
║         │    │  └────────────────────────────────────────┘                       ¦   ║
║         │    │                                                                   ¦   ║
║         │    │ 1 ┌──────────────────────────────────────┐                        ¦   ║
║         │    └───► Cron                                 │                        ¦   ║
║         │        ├──────────────────────────────────────┤                        ¦   ║
║         │        │ HttpServerContext:IHttpServerContext │                        ¦   ║
║         │        │ Minute:IEnumerable<Int>              │                        ¦   ║
║         │        │ Hour:IEnumerable<Int>                │                        ¦   ║
║         │        │ Day:IEnumerable<Int>                 │                        ¦   ║
║         │        │ Month:IEnumerable<Int>               │                        ¦   ║
║         │        │ Weekday:IEnumerable<Int>             │                        ¦   ║
║         │        ├──────────────────────────────────────┤                        ¦   ║
║         │        │ Matching(Clock):Bool                 │                        ¦   ║
║         │        └──────────────────────────────────────┘    ┌───────────────┐   ¦   ║
║         │                                                    │ <<Interface>> │   ¦   ║
║         │ 1 ┌──────────────────────────────────┐             │ IComponent    │   ¦   ║
║         └───► Clock                            │             ├───────────────┤   ¦   ║
║             ├──────────────────────────────────┤             └───────Δ───────┘   ¦   ║
║             │ Minute:Int                       │                     ¦           ¦   ║
║             │ Hour:Int                         │                     ¦           ¦   ║
║             │ Day:Int                          │             ┌───────┴───────┐   ¦   ║
║             │ Month:Int                        │             │ <<Interface>> │   ¦   ║
║             │ Weekday:Int                      │             │ IJob          │   ¦   ║
║             ├──────────────────────────────────┤             ├───────────────┤   ¦   ║
║             │ Synchronize():IEnumerable<Clock> │             │ Process()     │   ¦   ║
║             │ Equals(Object):Bool              │             │ Dispose()     │   ¦   ║
║             └──────────────────────────────────┘             └──────Δ────────┘   ¦   ║
║                                                                     ¦            ¦   ║
╚═════════════════════════════════════════════════════════════════════¦════════════¦═══╝
                                  ┌-----------------------------------┘            ¦
╔MyPlugin═════════════════════════¦════════════════════════════════════════════════¦═══╗
║                                 ¦                                                ¦   ║
║                ┌────────────────┴──────────────┐                                 ¦   ║
║                │ MyJob                         ◄---------------------------------┘   ║
║                ├───────────────────────────────┤                                     ║
║                │ Process()                     │                                     ║
║                └───────────────────────────────┘                                     ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

A job is created by a class that inherits from `Job`. The example below demonstrates how to define a job that starts at 0:30 a.m. on the first day of each month:

```csharp
[Job("30", "0", "1", "*", "*")] 
[Name("myplugin:job.myjob.name")]
[Description("myplugin:job.myjob.description")]
public sealed class MyJob : Job
{
    public override void Process()
    {
        base.Process();
    }
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining jobs:

|Attribute   |Type      |Multiplicity |Optional |Description
|------------|----------|-------------|---------|------------
|Job         |String    |1            |No       |Time information about when the job should be executed. The parameters have the following meanings: Minute (0 - 59), Hour (0 - 23), Day of the month (1 - 31), Month (1 - 12), Weekday (0 - 6) for (Sunday - Saturday). The parameters can consist of single values, comma-separated lists (1, 3, 6, 9, ...), range (from-to) or * for all.
|Name        |String    |1            |Yes      |The name of the job. This can be a key to internationalization.
|Description |String    |1            |Yes      |The description of the job, stating what it does. This can be a key to internationalization.
|JobScope    |JobScope  |1            |Yes      |Where the job runs when several instances form a cluster: `Cluster` (default) runs each due time once on whichever instance claims it, `Node` runs it on every instance. See [Cluster model](#cluster-model).

A job runs unattended, so the only trace it leaves is what it writes to the log. `Name` and `Description` are what a surface that lists the schedules can show instead of the class name; without them only `JobId` identifies the job.

## Task model

Tasks are another form of concurrent code execution. In contrast to jobs, tasks are executed ad-hoc (e.g. an export task that was triggered by the user). The result may not be available until a later date. However, the web application can still be fully used. If the result is available, information is usually provided (e.g. by means of a notification). The following UML diagram illustrates the relationships and structure involved:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                            ┌──────────────────────────┐                              ║
║                            │ <<Interface>>            │                              ║
║                            │ IComponentHub            │                              ║
║                            ├──────────────────────────┤ 1                            ║
║                            │ TaskManager:ITaskManager ├───┐                          ║
║                            │ …                        │   │                          ║
║                            └──────────────────────────┘   │                          ║
║                                                           │                          ║
║              ┌───────────────────┐                        │                          ║
║              │ <<Interface>>     │                        │                          ║
║              │ IComponentManager │                        │                          ║
║              ├───────────────────┤                        │                          ║
║              └────────Δ──────────┘                        │                          ║
║                       ¦                                   │                          ║
║                       ¦                                 1 │                          ║
║              ┌────────┴───────────────────────────────────▼───────┐                  ║
║              │ <<Interface>>                                      │                  ║
║              │ ITaskManager                                       │                  ║
║              ├────────────────────────────────────────────────────┤                  ║
║              │ AddTask:Event                                      │                  ║
║              │ RemoveTask:Event                                   │                  ║
║            1 ├────────────────────────────────────────────────────┤                  ║
║       ┌──────┤ ActiveTasks:IEnumerable<ITask>                     │                  ║
║       │      ├────────────────────────────────────────────────────┤                  ║
║       │      │ CreateTask(Id):ITask                               │                  ║
║       │      │ CreateTask(Id,Arguments):ITask                     │                  ║
║       │      │ CreateTask(Id,EventHandler,Arguments):ITask        │                  ║
║       │      │ CreateTask<ITask>(Id,EventHandler,Arguments):ITask ├-------┐          ║
║       │      │ RemoveTask(ITask)                                  │       ¦          ║
║       │      │ GetTask(Id):ITask                                  │       ¦          ║
║       │      │ ContainsTask(Id):Bool                              │       ¦          ║
║       │      └────────────────────────────────────────────────────┘       ¦          ║
║       │                                                                   ¦          ║
║       │               ┌───────────────────────────────┐                   ¦          ║
║       │             * │ <<Interface>>                 │                   ¦          ║
║       └───────────────► ITask                         │                   ¦          ║
║                       ├───────────────────────────────┤                   ¦          ║
║                       │ Start:Event                   │                   ¦          ║
║                       │ Finish:Event                  │                   ¦          ║
║                       ├───────────────────────────────┤                   ¦          ║
║                       │ Id:String                     │                   ¦          ║
║              ┌────────┤ State:TaskState               │                   ¦          ║
║              │        │ Progress:Int                  │                   ¦          ║
║              │        │ Message:String                │                   ¦          ║
║              │        │ Arguments:IEnumerable<Object> │                   ¦          ║
║              │        ├───────────────────────────────┤                   ¦          ║
║              │        │ Process()                     │                   ¦          ║
║              │        │ Cancel()                      │                   ¦          ║
║              │        └──────────────Δ────────────────┘                   ¦          ║
║            1 │                       ¦                                    ¦          ║
║     ┌────────▼────────┐              ¦                                    ¦          ║
║     │ <<Enumeration>> │              ¦                                    ¦          ║
║     │ TaskState       │              ¦                                    ¦          ║
║     ├─────────────────┤              ¦                                    ¦          ║
║     │ Created         │              ¦                                    ¦          ║
║     │ Run             │              ¦                                    ¦          ║
║     │ Canceled        │              ¦                                    ¦          ║
║     │ Finish          │              ¦                                    ¦          ║
║     └─────────────────┘              ¦                                    ¦          ║
║                                      ¦                                    ¦          ║
╚══════════════════════════════════════¦════════════════════════════════════¦══════════╝
                                       ¦                                    ¦
╔MyPlugin══════════════════════════════¦════════════════════════════════════¦══════════╗
║                                      ¦                                    ¦          ║
║                       ┌──────────────┴────────────────┐            create ¦          ║
║                       │ MyTask                        ◄-------------------┘          ║
║                       ├───────────────────────────────┤                              ║
║                       │ Start:Event                   │                              ║
║                       │ Finish:Event                  │                              ║
║                       ├───────────────────────────────┤                              ║
║                       │ Id:String                     │                              ║
║                       │ State:TaskState               │                              ║
║                       │ Progress:Int                  │                              ║
║                       │ Message:String                │                              ║
║                       │ Arguments:IEnumerable<Object> │                              ║
║                       ├───────────────────────────────┤                              ║
║                       │ Process()                     │                              ║
║                       │ Cancel()                      │                              ║
║                       └───────────────────────────────┘                              ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Tasks are created dynamically through the `TaskManager` (`CreateTask`), which instantiates and starts them. The tasks can take the following states:

```
╔══════════╗           ╔═══════════╗
║ Created  ║           ║ Canceled  ║
╚══════════╝           ╚═════▲═════╝
     │                       │
     │                       │
     │       ┌───────┐       │ 
     └───────►  Run  ├───────┘
             └───┬───┘
                 │
                 │
                 │
           ╔═════▼════╗ 
           ║  Finish  ║
           ╚══════════╝
```


## Notification model

Notifications are messages that are displayed to users as pop-up windows. The notifications are globally (visible to all) or linked to a session (visible to current users). The notifications are displayed in the upper right corner and are retained when a page is changed. Notifications are closed by the user or at the end of the display period. A notification that is visible to several users is removed for all of them as soon as one of them closes it; a closed session notification is removed from the session, so it does not return with the next page or reconnect. To better understand the relationships and structure, refer to the UML diagram below:

```
╔WebExpress.WebUI══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║  ┌──────────────────────────────────────────┐                                        ║
║  │ <<Interface>>                            │                                        ║
║  │ IComponentHub                            │                                        ║
║  ├──────────────────────────────────────────┤ 1                                      ║
║  │ NotificationManager:INotificationManager ├────────────────────────┐               ║
║  │ …                                        │                        │               ║
║  └──────────────────────────────────────────┘                        │               ║
║                                                                      │               ║
║  ┌────────────────────────────────────┐                              │               ║
║  │ <<Interface>>                      │                              │               ║
║  │ IComponentManager                  │                              │               ║
║  ├────────────────────────────────────┤                              │               ║
║  │                                    │                              │               ║
║  └─────────────Δ──────────────────────┘                              │               ║
║                ¦                                                     │               ║
║                ¦                                                   1 │               ║
║  ┌─────────────┴─────────────────────────────────────────────────────▼────────┐      ║
║  │ <<Interface>>                                                              │      ║
║  │ INotificationManager                                                       │      ║
║  ├────────────────────────────────────────────────────────────────────────────┤      ║
║  │ CreateNotification:Event                                                   │      ║
║  │ DispatchNotification:Event                                                 │      ║
║  │ DestroyNotification:Event                                                  │      ║
║  ├────────────────────────────────────────────────────────────────────────────┤ 1    ║
║  │ GlobalNotifications:IEnumerable<INotification>                             ├────┐ ║
║  ├────────────────────────────────────────────────────────────────────────────┤    │ ║
║  │ AddNotification(Message,Durability,Heading,Icon,TypeNotification)          │    │ ║
║  │   :INotification                                                           │    │ ║
║  │ AddNotification(IRequest,Message,Durability,Heading,Icon,TypeNotification) │    │ ║
║  │   :INotification                                                           │    │ ║
║  │ GetNotifications(IRequest):IEnumerable<INotification>                      │    │ ║
║  │ RemoveNotifications(IApplicationContext)                                   │    │ ║
║  │ RemoveNotifications(IRequest)                                              │    │ ║
║  │ RemoveNotifications(Id,Session)                                            │    │ ║
║  └────────────────────────────────────────────────────────────────────────────┘    │ ║
║                                                                                    │ ║
║                                                                           ┌────────┘ ║
║                                                                         * │          ║
║                                               ┌───────────────────────────▼───────┐  ║
║                                               │ <<Interface>>                     │  ║
║                                               │ INotification                     │  ║
║                                               ├───────────────────────────────────┤  ║
║                                               │ Id:Guid                           │  ║
║                                               │ Heading:String                    │  ║
║                                               │ Message:String                    │  ║
║                                               │ Durability:Int                    │  ║
║                                               │ Icon:String                       │  ║
║                                               │ HeadingIcon:String                │  ║
║            ┌──────────────────┐               │ Created:DateTime                  │  ║
║            │ <<Enumeration>>  │ 1           1 │ Progress:Int                      │  ║
║            │ TypeNotification ◄───────────────┤ TypeNotification:TypeNotification │  ║
║            ├──────────────────┤               └───────────────────────────────────┘  ║
║            │ Default          │                                                      ║
║            │ Primary          │                                                      ║
║            │ Secondary        │                                                      ║
║            │ Success          │                                                      ║
║            │ Info             │                                                      ║
║            │ Warning          │                                                      ║
║            │ Danger           │                                                      ║
║            │ Dark             │                                                      ║
║            │ Light            │                                                      ║
║            │ White            │                                                      ║
║            │ Transparent      │                                                      ║
║            └──────────────────┘                                                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

The `NotificationManager` is the central class for notifications. The `AddNotification` method is used to create notifications. The following properties can be assigned to notifications:

|Property   |Optional |Description
|-----------|---------|-----------------
|Id         |No       |Is assigned internally. A change is not possible.
|Heading    |Yes      |The heading, or null if you don't want it to be displayed.
|Message    |No       |The body of the message.
|Durability |Yes      |The display time in milliseconds. If the number is less than 0, the notification remains active until it is closed by the user.
|Progress   |Yes      |Instead of the display duration, a progress value from 0 to 100 can be specified. A value less than zero means that no progress is calculated.
|Icon       |Yes      |A URI of a picture shown beside the message, usually of who or what caused the notification.
|HeadingIcon|Yes      |An icon drawn in front of the heading: a symbolic name of the icon set (for example `triangle-exclamation`) or a css class string. It marks the kind of the notification at a glance; the popup action takes it as `data-wx-{primary|secondary}-heading-icon`.
|Type       |Yes      |Is the notification type. The following values are supported: Default, Primary, Secondary, Success, Info, Warning, Danger, Dark, Light, White, Transparent

Here is an example to illustrate how the `NotificationManager` functions. Notifications can be added with specific properties such as heading, message, icon, and duration. The following snippet demonstrates how to create a simple welcome notification:

```csharp
// Welcome notification
notificationManager.AddNotification
(
    applicationContext,
    message: I18N.Translate("inventoryexpress:app.notification.welcome.description"),
    heading: I18N.Translate("inventoryexpress:app.notification.welcome.label"),
    icon: applicationContext.Icon?.ToString(),
    durability: 30000
);
```

Popup notifications are delivered to the clients over the message queue (see the *MessageQueue model* below): the `PopupNotificationHandler` of the `MessageQueueManager` pushes new notifications through the WebSocket connection and replays the still-open ones when a client reconnects, for example after a page change.


## MessageQueue model

The `MessageQueueManager` is the central component responsible for receiving and forwarding messages within the `WebExpress.WebApp` application layer. Data exchange takes place over a bidirectional `WebSocket` connection provided by a dedicated socket endpoint. This approach enables direct, event-driven communication between client and server without the overhead of traditional HTTP requests.

Any object within **WebExpress** can register with the message queue to receive messages or send its own. Registration is performed through a standardized interface, allowing both client-side and server-side components to participate in message exchange. The message queue manages all connected listeners, distributes incoming messages to the registered recipients, and forwards outgoing messages through the existing WebSocket connection. This makes it possible to reliably implement features such as real-time notifications, chat messages, status updates, or cross-system commands.

To support selective and context‑aware communication, the `MessageQueueManager` maintains an internal registry of all active WebSocket sessions. Each session contains the active WebSocket instance, a unique session identifier and a metadata dictionary with contextual information provided by the client. Typical metadata entries include the current route of the client, the tenant context, the active language or additional application‑specific values. The registry acts as a compact in‑memory database and allows the server to identify exactly which clients match a given context and should receive a specific message. This enables precise routing instead of global broadcasting and ensures that server‑initiated messages reach only the intended clients.

**WebExpress** uses a structured and type‑safe addressing model to determine which clients receive a message. Addressing is performed through clearly defined address objects that describe the selection criteria for a client session. The `MessageQueueManager` evaluates these address objects centrally and determines whether a session qualifies as a valid recipient. Predefined address types cover common scenarios and can be extended at any time without modifying the core logic. This model ensures that server‑side components can target specific clients with precision and consistency.

All address types implement a shared interface:

```csharp
public interface IAddress
{
    bool Matches(IClientSession session);

    // describes the recipients to the other instances of a cluster; null keeps the message local
    AddressDescriptor Describe() => null;
}
```

Example: Addressing by URI

```csharp
public sealed class UriAddress : IAddress
{
    public string Uri { get; }

    public UriAddress(string uri)
    {
        Uri = uri;
    }

    public bool Matches(IClientSession session)
    {
        return Uri.Equals(session.Uri);
    }
}
```

This structure allows the creation of additional address types such as tenant‑based routing, user‑based routing or combined conditions. The addressing model remains consistent and predictable across all implementations and ensures that server‑side messages reach exactly the clients that match the defined criteria.

Based on the addressing model, the `MessageQueueManager` provides a type‑safe method for sending messages from the server to selected clients:

```csharp
Task<IMessageQueueManager> SendAsync(IAddress address, IMessage message, CancellationToken cancellationToken = default);
```

The following overview illustrates how these components interact within the **WebExpress** architecture and how the `MessageQueueManager` integrates into the overall system structure.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                  ┌───────────────────┐                                               ║
║                  │ <<Interface>>     │                                               ║
║                  │ IComponentManager │                                               ║
║                  ├───────────────────┤                                               ║
║                  └─────────Δ─────────┘                                               ║
║                            ¦                                                         ║
╚════════════════════════════¦═════════════════════════════════════════════════════════╝
                             ¦
╔WebExpress.WebApp═══════════¦═════════════════════════════════════════════════════════╗
║                            ¦                                                         ║
║         ┌──────────────────┴────────────────────┐    ┌─────────────────────────┐     ║
║         │ <<Interface>>                         │    │ <<Interface>>           │     ║
║         │ IMessageQueueManager                  │    │ IMessage                │     ║
║         ├───────────────────────────────────────┤    ├─────────────────────────┤     ║
║         │ Register(Guid,IMessageQueueSocket)    │    │ Type:String             │     ║
║         │   IMessageQueueManager                │    │ MessageId:String        │     ║
║         │ Register(String,Action<IMessage>)     │    │ ApplicationId:String    │     ║
║         │   IMessageQueueManager                │    │ SocketId:String         │     ║
║         │ Unregister(Guid):                     │    │ ConnectionId:String     │     ║
║         │   IMessageQueueManager                │    │ Sender:String           │     ║
║         │ Unregister(String,Action<IMessage>):  │    │ Timestamp:DateTime      │     ║
║         │   IMessageQueueManager                │    │ Meta:IDictionary<String,│     ║
║         │ SendAsync(IAddress,IMessage,          │    │   String>               │     ║
║         │   CancellationToken):                 │    └─────────────────────────┘     ║
║         │   Task<IMessageQueueManager>          │                                    ║
║         └───────────────────────────────────────┘                                    ║
║                                                                                      ║
║              ┌──────────────────────────────┐                                        ║
║              │ <<Interface>>                │                                        ║
║              │ IAddress                     │                                        ║
║              ├──────────────────────────────┤                                        ║
║              │ Matches(IClientSession):bool │                                        ║
║              └─────────────Δ────────────────┘                                        ║
║                            ¦                                                         ║
║                            ¦                                                         ║
║              ┌─────────────┴────────────────┐                                        ║
║              │ AddressDomain                │                                        ║
║              ├──────────────────────────────┤                                        ║
║              │ Matches(IClientSession):bool │                                        ║
║              └──────────────────────────────┘                                        ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Message structure

The `IMessage` interface is the standardized message container used by **WebExpress** to transport all real‑time communication through the `MessageQueueManager`. It defines a uniform structure for every message exchanged between client and server, independent of its purpose or origin. By carrying consistent metadata, the message enables reliable routing, type‑safe processing and predictable behavior across all WebSocket‑based features.

Each message consists of shared metadata and message-specific data. The metadata describes how the message should be interpreted and routed: the semantic message type, a unique message identifier, the addressed application, socket and connection, the sender, a timestamp and an extensible metadata dictionary. These fields allow the `MessageQueueManager` to classify the message, apply the appropriate addressing rules and forward it to the correct recipients. The message-specific data is contributed by the concrete message class (e.g. `DataChangedMessage`, notification, progress or chat messages), whose additional properties are serialized alongside the metadata as camelCase JSON.

A typical message (a data change notification) has the following wire structure:

```json
{
  "type": "webexpress.webapp.data.changed",
  "messageId": "9f2c4a1e5b6d4d0f8a7b3c2d1e0f9a8b",
  "applicationId": "myapp",
  "sender": "DataChangedNotifier",
  "timestamp": "2026-01-16T07:00:00Z",
  "meta": {},
  "domain": "myplugin.model.incident",
  "operation": "updated",
  "itemId": "42"
}
```

### Description of the example scenario

A client establishes a persistent connection to the WebExpress server through a WebSocket endpoint. After the handshake is completed, the session is recorded in the internal registry of the `MessageQueueManager`. This session contains the active WebSocket instance as well as metadata such as the current route, the user context, or other application‑specific values.

When the server creates a notification, for example a status message or an indication of a running operation, the message is passed to the `MessageQueueManager` as a structured message object. The addressing process is performed using an appropriate address object that defines which sessions should receive the message. Since the client is actively connected and matches the selection criteria, the message is delivered to the client through the existing WebSocket connection.

On the client side, the message is displayed in the notification area of the user interface. The notification remains visible until the user closes it manually or until the server sends a completion message, for example when a task reaches 100 percent. As long as neither of these conditions occurs, the notification is considered open.

If the user navigates to another page, the existing WebSocket connection is closed and a new connection is established. The `MessageQueueManager` registers the new session as a separate entry in the registry and receives the metadata that describes the client’s current context. Since the original notification is still marked as open on the server, it is sent again when the new session is created. The mechanism is the same as before: the message is distributed through the addressing model to all sessions that match the criteria, including the newly established connection.

The client displays the notification again, regardless of the fact that the previous session has already been closed. Only when the user closes the notification window or the server marks the notification as completed is it removed from the server‑side state. From that point on, it is no longer delivered during subsequent page changes.

```
┌────────┐               ┌────────┐               ┌─────────┐           ┌──────────────┐
│ Web    │               │ Web    │               │ Message │           │ Notification │
│ Client │               │ Socket │               │ Queue   │           │ Manager      │
│        │               │        │               │ Manager │           │              │
└────┬───┘               └────┬───┘               └────┬────┘           └───────┬──────┘
     ¦                        ¦                        ¦                        ¦
    ┌┴┐     WebSocket Connect┌┴┐                      ┌┴┐                      ┌┴┐
    │ ├─────────────────────>│ │      Register Session│ │                      │ │
    │ │                      │ ├─────────────────────>│ │                      │ │
    │ │                      │ │                      │ │ Dispatch Notification│ │
    │ │                      │ │Notification          │ │<─────────────────────┤ │
    │ │Notification          │ │<─────────────────────┤ │                      │ │
    │ │<─────────────────────┤ │                      │ │                      │ │
    │ │                      │ │                      │ │                      │ │
------------ User navigates (User does NOT close notification; still active) -----------
    │ │                      │ │                      │ │                      │ │
    │ │       WebSocket Close│ │                      │ │                      │ │
    │ ├─────────────────────>│ │    Unregister Session│ │                      │ │
    │ │                      │ ├─────────────────────>│ │                      │ │
    │ │ New WebSocket Connect│ │                      │ │                      │ │
    │ ├─────────────────────>│ │      Register Session│ │                      │ │
    │ │                      │ ├─────────────────────>│Check active notifications│
    │ │                      │ │                      │ ├─────────────────────>│ │
    │ │                      │ │                      │ │                      │ │
    │ │                      │ │                      │ │ Dispatch Notification│ │
    │ │                      │ │Notification          │ │<─────────────────────┤ │
    │ │Notification          │ │<─────────────────────┤ │                      │ │
    │ │<─────────────────────┤ │                      │ │                      │ │
    │ │                      │ │                      │ │                      │ │
------------------ User closes notification OR server marks it resolved ----------------

    │ │    Close Notification│ │                      │ │                      │ │
    │ ├─────────────────────>│ │          Update state│ │                      │ │
    │ │                      │ ├─────────────────────>│ │Mark notification done│ │
    │ │                      │ │                      │ ├─────────────────────>│ │
    │ │                      │ │                      │ │                      │ │
    └─┘                      └─┘                      └─┘                      └─┘
```

### Data change notifications

The message queue also carries the live data update channel of the View, State and Service architecture (see [Live Data Updates over the Message Queue](view-state-service.md#live-data-updates-over-the-message-queue)). When server side data of a logical domain changes — through the CRUD REST endpoints or through application code that calls `DataChangedNotifier` — the server sends a `webexpress.webapp.data.changed` message to every session that subscribed the domain. The message names the domain (the lower case full name of the changed `IDomain` type), the operation (`created`, `updated` or `deleted`) and optionally the id of the changed item; it deliberately carries no data, because the clients re-query through their declared services, which keeps the REST endpoint the single source of the data and its authorization.

A session acquires its domains from two sources. The connect url carries the domains the page declared at render time through the `[Domain<TDomain>]` page attribute. In addition, a client extends its session at runtime with an inbound `webexpress.webapp.data.subscribe` message listing further domains — this is how a ViewState subscribes the domains its services derive from their endpoints after the page has rendered. The socket merges both sets, and the `AddressDomain` address selects the matching sessions when a change is announced. On the client, the subscribing ViewState re-queries the resources of the changed domain, so all subscribing controls re-render with the fresh data, including changes made by other users. The refreshed controls briefly play the `wx-data-changed` flash animation, so the user sees that the content changed because of an outside action.

### Delivery across instances

When several instances serve one deployment, `SendAsync` also forwards the message to the other instances, which deliver it to their own matching clients. The built-in addresses describe their recipients as an `AddressDescriptor` for this purpose; a custom `IAddress` that does not implement `Describe()` reaches the local clients only. Chat history and the last state of every task are kept in the cluster store, so a client replays them whichever instance it connects to (see [Cluster model](#cluster-model)).

## Index model

The index model provides a reverse index to enable fast and efficient searching. A reverse index can significantly speed up access to the data. However, creating and storing a reverse index requires additional storage space and processing time, and the storage requirement can become significant with large amounts of data. Therefore, it is important to weigh the pros and cons to achieve the best possible performance. The full-text search in **WebExpress** supports the following search options:

- Word search
- Wildcard search
- Phrase search (exact word sequence)
- Proximity search
- Fuzzy search

```
╔IndexManager══════════════════════════════════════════╗
║   ┌──────────┐                                       ║
║   │ WebIndex │                                       ║
║   └────┬─────┘                                       ║
║      1 │                                             ║
║        │            ┌IndexDocumentStore---------┐    ║
║      * │            ¦                           ¦    ║
║ ┌──────▼────────┐ 1 ¦ * ┌──────┐                ¦    ║
║ │ IndexDocument ├───────► Item │                ¦    ║
║ └──────┬────────┘   ¦   └──────┘                ¦    ║
║      1 │            └---------------------------┘    ║
║        │                                             ║
║      * │                                             ║
║  ┌─────▼──────┐                                      ║
║  │ IndexField │                                      ║
║  └─────┬──────┘                                      ║
║      1 │                                             ║
║ ┌------│--------IndexReverse┐                        ║
║ ¦    * │                    ¦                        ║
║ ¦  ┌───▼──┐                 ¦                        ║
║ ¦  │ Term │                 ¦                        ║
║ ¦  └───┬──┘                 ¦                        ║
║ ¦    1 │                    ¦                        ║
║ ¦      │                    ¦                        ║
║ ¦    * │                    ¦                        ║
║ ¦ ┌────▼────┐               ¦                        ║
║ ¦ │ Posting │               ¦                        ║
║ ¦ └────┬────┘               ¦                        ║
║ ¦    1 │                    ¦                        ║
║ ¦      │                    ¦                        ║
║ ¦    * │                    ¦                        ║
║ ¦ ┌────▼─────┐              ¦                        ║
║ ¦ │ Position │              ¦                        ║
║ ¦ └──────────┘              ¦                        ║
║ └---------------------------┘                        ║
╚══════════════════════════════════════════════════════╝
```

To create a reverse index, the data type to be indexed must be registered in the `IndexManager`. This ensures that the system is aware of the data type and can properly index it. The example below demonstrates how to implement a data type that adheres to the `IIndexItem` interface and register it:

```csharp
// DataType must implement the IIndexItem interface.
public class DataType : IIndexItem
{
    [IndexIgnore]
    public Guid Id { get; set; }
    public string Text { get; set; }
}

var indexManager = WebEx.ComponentHub.GetComponentManager<IIndexManager>();
indexManager.Create<DataType>(CultureInfo.GetCultureInfo("en"));
```

The reverse index is built by using the `ReIndex` method for all objects or `Insert` for a single object. The following example demonstrates how to use the `ReIndex` method to rebuild the index for a collection of records:

```csharp
var records = new []
{
    new DataType(){ Id = Guid.NewGuid(), Text = "lorem ipsum" },
    new DataType(){ Id = Guid.NewGuid(), Text = "lorem scelerisque ornare" }
};

indexManager.ReIndex(records);
```

To access the reverse index, WQL (see below) is used. The example below demonstrates how to execute a WQL query via the `IndexManager` to find entries matching specific criteria:

```csharp
var res = indexManager.Retrieve<DataType>("Text ~ \"lorem\"");
```

When several instances serve one deployment, each keeps its own copy of the index, and single-item changes made through the `IndexManager` are replayed on the other copies. A bulk `ReIndex` is not replayed, so the application re-indexes each copy from its primary data store at start (see [Cluster model](#cluster-model)).

### WQL

The WebExpress Query Language (WQL) is a query language that filters and sorts a given amount of data from the reverse index. A statement of the query language is usually sent from the client to the server, which collects, filters and sorts the data in the reverse index and sends it back to the client. Example of a WQL:

```
Name ~ "WebExpress" and Create < now(-3d) orderby Create desc take 5
```

The example returns the first five elements of the dataset that contain the value **WebExpress** in the Name attribute and that were created three days ago (Create attribute) or earlier. The result is sorted in descending order by creation date.

For detailed information about `WebIndex`, see [concept](https://github.com/webexpress-framework/WebExpress.WebIndex/blob/main/docs/concept.md).

## Identity model

A large number of web applications are subject to requirements for access protection, integrity and confidentiality. These requirements can be met through identity and access management (IAM). In identity management, identities are managed. In access management, on the other hand, authorized entities are enabled to use a service (application). **WebExpress** supports the following identity management features:

- Provisioning: Provides **WebExpress** with the basic requirements for the entities to carry out their activities. Deprovisioning is the opposite path, in which the prerequisites are withdrawn (e.g. when leaving).
- Authentication: Handles the identification process of the entities.
- Authorization: Granting permission for a specific entity to use a specific service.

The provisioning service provides **WebExpress** with the basic requirements for the operation of the identities. This is realized with the help of a user account. The following illustration outlines the lifecycle of a user account. A user account can be in one of two states, `Active` and `Deactivated`. If the events `Create`, `Update`, `Disable`, `Enable` or `Delete` occur, the user account changes its state.

```
╔═══════╗                  ╔═══════════╗
║  New  ║      Update      ║  Deleted  ║
╚═══════╝       ┌──┐       ╚══▲═════▲══╝
    │           │  │          │     │
    │ Created   │  │  Delete  │     │
    │       ┌───▼──┴───┐      │     │
    └───────►  Active  ├──────┘     │
            └───┬─▲────┘            │
                │ │                 │
        Disable │ │ Enable          │
                │ │                 │
         ┌──────▼─┴──────┐  Delete  │
         │  Deactivated  ├──────────┘
         └───────────────┘
```

- **Create:** This event creates a new user account for an entity. As a rule, each entity should have exactly one user account. 
- **Update:** The update event is triggered in the event of changes (e.g. marriage or relocation). The changes are forwarded to the appropriate user accounts.
- **Disable:** This event disables the user account. However, allocated resources are retained and can no longer be used.
- **Enable:** A deactivated user account can be transferred to the activated state with the help of this event.
- **Delete:** This event is used for deprovisioning and deletes the user account of an entity.

**WebExpress** supports two methods of identity management:

- On-premises identity management: Each application has its own user management. The effort of setting up the necessary infrastructure is particularly low here, as identity management is carried out directly by the application. Each application has its own identity domain, which is disadvantageous from a unified identity management perspective.
- Shared identity management: If the identities are outsourced to a central service and retrieved by the applications, there is shared identity management. Shared identity management allows you to reduce the number of identity domains. 

Entities (e.g., people, technical systems, services) possess one or more identities, which distinguish them from other entities. An identity is used for identification and consists of a collection of attributes (e.g., name, password) that individualize the entity. Identities can be grouped based on shared characteristics. Each group can be assigned one or more policies, which define the permissions granted to the group or its members. These policies determine what actions are allowed on specific resources. The following UML diagram illustrates the concept of identity and its relationships to groups, policies, and permissions:

```
  O   1   *  ┌────────────┐ *    * ┌─────────┐ *    * ┌──────────┐ *    * ┌────────────┐
 /░\ ────────►  Identity  ├────────►  Group  ├────────►  Policy  ├────────► Permission │
 /‾\         └─────┬──────┘        └─────────┘        └──────────┘        └────────────┘
Entity           1 │
                   │
                 * │
             ┌─────▼──────┐
             │ Attribute  │
             └────────────┘
```

Identities and groups must be loaded from a persistent data source, which may be provided by the application itself or retrieved from an external identity management system (e.g., LDAP). Policies and identity-related resources are defined and enforced by the application, typically through static configuration or hardcoded logic. The UML diagram below highlights the key relationships and structural elements:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                                                    ┌───────────────────────────────┐ ║
║                                                    │ <<Interface>>                 │ ║
║         ┌──────────────────────────────────┐       │ IIdentityProvider             │ ║
║         │ <<Interface>>                    │       ├───────────────────────────────┤ ║
║         │ IComponentHub                    │       ├───────────────────────────────┤ ║
║         ├──────────────────────────────────┤ 1     │ GetIdentities:                │ ║
║         │ IdentityManager:IIdentityManager ├────┐  │   IEnumerable<IIdentity>      │ ║
║         │ …                                │    │  │ GetGroups:                    │ ║
║         └──────────────────────────────────┘    │  │   IEnumerable<IIdentityGroup> │ ║
║                                                 │  │ CreateForbiddenResponse(      │ ║
║                                                 │  │   IRequest,IPageContext,      │ ║
║                         ┌───────────────────┐   │  │   IIdentity):IResponse        │ ║
║                         │ <<Interface>>     │   │  │ CreateAuthenticationPrompt(   │ ║
║                         │ IComponentManager │   │  │   IRequest,IPageContext,      │ ║
║                         ├───────────────────┤   │  │   IIdentity):IResponse        │ ║
║                         └────────Δ──────────┘   │  └─────────────────────────▲─────┘ ║
║                                  ¦              │                          * │       ║
║                                  ¦            1 │                            │       ║
║          ┌───────────────────────┴──────────────▼───────────────────────┐ 1  │       ║
║          │ <<Interface>>                                                ├────┘       ║
║ ┌--------┤ IIdentityManager                                             │            ║
║ ¦        ├──────────────────────────────────────────────────────────────┤            ║
║ ¦        │ Policies:IEnumerable<IIdentityPolicyContext>                 │            ║
║ ¦        │ Permissions:IEnumerable<IIdentityPermissionContext>          │            ║
║ ¦        ├──────────────────────────────────────────────────────────────┤            ║
║ ¦        │ CreateAuthenticationPrompt(IRequest,IPageContext,IIdentity): │            ║
║ ¦        │   IdentityTokenPair                                          │            ║
║ ¦        │ CreateForbiddenResponse(IRequest,IPageContext,IIdentity):    │            ║
║ ¦        │   IResponse                                                  │            ║
║ ¦        │ Login(IIdentity,IRequest):IdentityTokenPair                  │            ║
║ ¦        │ Logout(IRequest)                                             │            ║
║ ¦        │ Refresh(IRequest):IdentityTokenPair                          │            ║
║ ¦        │ CreatePersonalAccessToken(IIdentity,IApplicationContext,     │            ║
║ ¦        │   TimeSpan,IEnumerable<String>):IdentityTokenPair            │            ║
║ ¦        │ RevokePersonalAccessToken(String,IApplicationContext):Bool   │            ║
║ ¦        │ ApplyAuthenticationCookies(IRequest,IResponse)               │            ║
║ ¦        │ GetCurrentIdentity(IRequest):IIdentity                       │            ║
║ ¦        │ CheckAccess(IIdentity,IEndpointContext):Bool                 │            ║
║ ¦        │ CheckAccess(IIdentity,IIdentityPolicy):Bool                  │            ║
║ ¦        │ CheckAccess<TPermission>(IApplicationContext):Bool           │            ║
║ ¦        └────────┬────────────────────┬───────────┬─────────────┬──────┘            ║
║ ¦               1 │                  1 │         1 │           1 │                   ║
║ ¦                 │                    │           │             └─────┐             ║
║ ¦                 │                    │           │                   │             ║
║ ¦               * │                    │           └─────┐             │             ║
║ ¦  ┌──────────────▼────────────────┐   │                 │             │             ║
║ ¦  │ <<Interface>>                 │   │                 │             │             ║
║ ¦  │ IIdentity                     │   │                 │             │             ║
║ ¦  ├───────────────────────────────┤   │                 │             │             ║
║ ¦  │ Id:Guid                       │   │                 │             │             ║
║ ¦  │ Name:String                   │   │                 │             │             ║
║ ¦  │ Email:String                  │   │                 │             │             ║
║ ¦  │ PasswordHash:String           │   │                 │             │             ║
║ ¦  │ Groups:                       │   │                 │             │             ║
║ ¦  │   IEnumerable<IIdentityGroup> │   │                 │             │             ║
║ ¦  ├───────────────────────────────┤   │                 │             │             ║
║ ¦  │                               │   │                 │             │             ║
║ ¦  │                               │   │                 │             │             ║
║ ¦  └───────────────────────────────┘   │                 │             │             ║
║ ¦              Δ                       │                 │             │             ║
║ ¦              ¦                     * │                 │             │             ║
║ ¦              ¦    ┌──────────────────▼─────────────┐   │             │             ║
║ ¦              ¦    │ <<Interface>>                  │   │             │             ║
║ ¦              ¦    │ IIdentityGroup                 │   │             │             ║
║ ¦              ¦    ├────────────────────────────────┤   │             │             ║
║ ¦              ¦    │ Id:Guid                        │   │             │             ║
║ ¦              ¦    │ Name:String                    │   │             │             ║
║ ¦              ¦    │ Policies:                      │   │             │             ║
║ ¦              ¦    │   IEnumerable<IIdentityPolicy> │   │             │             ║
║ ¦              ¦    ├────────────────────────────────┤   │             │             ║
║ ¦              ¦    └────Δ───────────────────────────┘   │             │             ║
║ ¦              ¦         ¦                               │             │             ║
║ ¦              ¦         ¦                             * │             │             ║
║ ¦              ¦         ¦    ┌──────────────────────────▼─────────┐   │             ║
║ ¦              ¦         ¦    │ <<Interface>>                      │   │             ║
║ ¦              ¦         ¦    │ IIdentityPolicy                    │   │             ║
║ ¦              ¦         ¦    ├────────────────────────────────────┤   │             ║
║ ¦              ¦         ¦    │ Id:String                          │   │             ║
║ ¦              ¦         ¦    │ Name:String                        │   │             ║
║ ¦              ¦         ¦    │ Description:String                 │   │             ║
║ ¦              ¦         ¦    │ Permissions:                       │   │             ║
║ ¦              ¦         ¦    │   IEnumerable<IIdentityPermission> │   │             ║
║ ¦              ¦         ¦    ├────────────────────────────────────┤   │             ║
║ ¦              ¦         ¦    └─────────────────Δ──────────────────┘   │             ║
║ ¦              ¦         ¦                      ¦                    * │             ║
║ ¦              ¦         ¦                      ¦          ┌───────────▼─────────┐   ║
║ ¦              ¦         ¦                      ¦          │ <<Interface>>       │   ║
║ ¦              ¦         ¦                      ¦          │ IIdentityPermission │   ║
║ ¦              ¦         ¦                      ¦          ├─────────────────────┤   ║
║ ¦              ¦         ¦                      ¦          │ Id:String           │   ║
║ ¦              ¦         ¦                      ¦          │ Name:String         │   ║
║ ¦              ¦         ¦                      ¦          │ Description:String  │   ║
║ ¦              ¦         ¦                      ¦          ├─────────────────────┤   ║
║ ¦              ¦         └-------------┐        ¦          └─────────Δ───────────┘   ║
║ ¦              ¦                       ¦        ¦                    ¦               ║
╚═¦══════════════¦═══════════════════════¦════════¦════════════════════¦═══════════════╝
  ¦              ¦                       ¦        ¦                    ¦
╔MyPlugin════════¦═══════════════════════¦════════¦════════════════════¦═══════════════╗
║ ¦              ¦                       ¦        ¦                    ¦               ║
║ ¦  ┌───────────┴───────────────────┐   ¦        ¦                    └-┐             ║
║ ¦  │ MyIdentity                    │   ¦        ¦                      ¦             ║
║ ¦  ├───────────────────────────────┤   ¦        └------------┐         ¦             ║
║ ¦  │ Id:Guid                       │   ¦                     ¦         ¦             ║
║ ¦  │ Name:String                   │   ¦                     ¦         ¦             ║
║ ¦  │ Email:String                  │   ¦                     ¦         ¦             ║
║ ¦  │ PasswordHash:String           │1  ¦                     ¦         ¦             ║
║ ¦  │ Groups:                       ├───¦─────┐               ¦         ¦             ║
║ ¦  │   IEnumerable<IIdentityGroup> │   ¦     │               ¦         ¦             ║
║ ¦  ├───────────────────────────────┤   ¦     │               ¦         ¦             ║
║ ¦  │                               │   ¦     │               ¦         ¦             ║
║ ¦  │                               │   ¦     │               ¦         ¦             ║
║ ¦  └───────────────────────────────┘   ¦     │               ¦         ¦             ║
║ ¦                                      ¦     │               ¦         ¦             ║
║ ¦                                    * ¦   * │               ¦         ¦             ║
║ ¦                   ┌──────────────────┴─────▼───────┐       ¦         ¦             ║
║ ¦                   │ MyIdentityGroup                │       ¦         ¦             ║
║ ¦                   ├────────────────────────────────┤       ¦         ¦             ║
║ ¦                   │ Id:Guid                        │       ¦         ¦             ║
║ ¦                   │ Name:String                    │1      ¦         ¦             ║
║ ¦                   │ Policies:                      ├──┐    ¦         ¦             ║
║ ¦                   │   IEnumerable<IIdentityPolicy> │  │    ¦         ¦             ║
║ ¦                   ├────────────────────────────────┤  │    ¦         ¦             ║
║ ¦                   └────────────────────────────────┘  │    ¦         ¦             ║
║ ¦                                                       │    ¦         ¦             ║
║ ¦                                                     * │    ¦         ¦             ║
║ ¦                 create  ┌─────────────────────────────▼────┴─┐       ¦             ║
║ ├------------------------►│ MyIdentityPolicy                   │       ¦             ║
║ ¦                         ├────────────────────────────────────┤       ¦             ║
║ ¦                         │ Id:String                          │       ¦             ║
║ ¦                         │ Name:String                        │       ¦             ║
║ ¦                         │ Description:String                 │1      ¦             ║
║ ¦                         │ Permissions:                       ├──┐    ¦             ║
║ ¦                         │   IEnumerable<IIdentityPermission> │  │    ¦             ║
║ ¦                         ├────────────────────────────────────┤  │    ¦             ║
║ ¦                         └────────────────────────────────────┘  │    ¦             ║
║ ¦                                                                 │    ¦             ║
║ ¦                                                               * │    ¦             ║
║ ¦                                             create       ┌──────▼────┴──────────┐  ║
║ └----------------------------------------------------------► MyIdentityPermission │  ║
║                                                            ├──────────────────────┤  ║
║                                                            │ Id:String            │  ║
║                                                            │ Name:String          │  ║
║                                                            │ Description:String   │  ║
║                                                            ├──────────────────────┤  ║
║                                                            └──────────────────────┘  ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

`IIdentityPolicy` and `IIdentityPermission` are marker interfaces: the id, name, description and the policy-permission relations shown in the diagram are declared through the `[Name]`, `[Description]`, `[Permission<>]` and `[Policy<>]` attributes on the definition classes and are surfaced at runtime through `IIdentityPolicyContext` and `IIdentityPermissionContext`.

**WebExpress** provides the following default groups:

|Group |Description
|------|------------------
|All   | All identities are members of the group.

**WebExpress** provides the following policies:

|Policy                    |Description
|--------------------------|----------------------
|PublicAccessPolicy        |Grants access to public resources without authentication.
|AuthenticatedAccessPolicy |Grants general access to authenticated users.
|SystemAccessPolicy        |Allows system-level operations like installing, updating, and maintaining the application.

In addition to the predefined standard policies, custom policies can also be created by defining them in dedicated classes. The example below demonstrates how to define a custom policy using the `IIdentityPolicy` interface and associate it with a specific permission:

```csharp
[Name("myPolicy")]
[Permission<MyIdentityPermission>()]
public sealed class MyIdentityPolicy : IIdentityPolicy
{
}
```

The policy definition classes have the following attributes:

|Attribute   |Type                  |Multiplicity |Optional |Description
|------------|----------------------|-------------|---------|-------------
|Name        |String                |1            |No       |The human-readable name of the policy or an internationalization key.
|Description |String                |1            |Yes      |The description of the policy. This can be a key to internationalization.
|Permission  |`IIdentityPermission` |n            |Yes      |Inherits the characteristics of the specified permission.

Permissions define specific rights or access controls that are allocated to one or more policies within an application. The example below demonstrates how to define a permission using the `IIdentityPermission` interface and assign it to a policy:

```csharp
[Name("Write content")]
[Policy<MyIdentityPolicy>()]
public sealed class MyIdentityPermission : IIdentityPermission
{
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details for defining permissions:

|Attribute   |Type              |Multiplicity |Optional |Description
|------------|------------------|-------------|---------|-------------
|Name        |String            |1            |No       |The human-readable name of the permission or an internationalization key.
|Description |String            |1            |Yes      |The description of the permission. This can be a key to internationalization.
|Policy      |`IIdentityPolicy` |n            |Yes      |Inherits the characteristics of the specified policy.

In the case of an authorization check (can an endpoint (e.g. a page) be accessed by an identity), it must be checked whether there is at least one transition (identity -> group -> policy -> permission). This is done by the function `CheckAccess(IIdentity, IEndpointContext): Bool` of the `IdentityManager`. A return value of `true` means that access can be made.

```
╔═══════════════════════════════════════════╗
║ Determine requested endpoint or component ║
╚═══════════════════════════════════════════╝
                     │ 
  ┌──────────────────┴──────────────────────────┐
  │      Authorization required?                │
  │                                         Yes │
  │                            ┌────────────────▼───────────────┐ Yes
  │                            │ Determine the current identity ◄───────────────┐
  │                            └────────────────┬───────────────┘               │
  │                                             │                               │
  │                          ┌──────────────────┴──────────────────────┐        │
  │                          │   Is current identity authenticated?    │        │
  │                      Yes │                                         │        │
  │ ┌────────────────────────▼─────────────────────────┐               │        │
  │ │ Determine Identity/Group/Policy/Permission paths │               │        │
  │ └─────────────────────────┬────────────────────────┘               │        │
  │                           │                                        │        │
  │                 ┌─────────┴─────────────────────────────────┐      │        │
  │                 │  Is there at least one path?              │      │        │
  │                 │                                        No │      │ No     │
  └──────────┐      │                     ┌─────────────────┬───▼──────▼───┐    │
             │      │                     │                 │    Type?     │    │
             │      │                     │            page │              │    │
             │      │                     │         ┌───────▼──────┐       │    │
             │      │                     │         │ Login dialog │       │    │
             │      │                     │         └───────┬──────┘       │    │
             │      │                     │                 │              │    │
             │      │                     │      ┌──────────┴──────────────│────┘
             │      │                     │      │  Login successful?      │
          No │      │ Yes        endpoint │   No │                         │ component
         ╔═══▼══════▼═══╗           ╔═════▼══════▼═════╗           ╔═══════▼════════╗
         ║ Grant access ║           ║ Status page 401  ║           ║ Hide component ║
         ╚══════════════╝           ╚══════════════════╝           ╚════════════════╝
```

## Authentication

WebCore authenticates requests using signed tokens rather than a user object in an in-memory session. Every source supplies `IIdentity`; `IdentityManager.Login` captures its subject, name, email, roles, policies, and effective permissions and issues the same `IdentityTokenPair`. Password hashes are never serialized. Application sessions remain available for optional application state and are created only when needed.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                            ┌──────────────────────────────┐                          ║
║                            │ <<Interface>>                │                          ║
║                            │ IComponentHub                │                          ║
║                            ├──────────────────────────────┤   ┌───────────────────┐  ║
║                            │ IdentityProviderManager:     │   │ <<Interface>>     │  ║
║                            │   IIdentityProviderManager   │   │ IComponentManager │  ║
║                            │ IdentityTokenStoreManager:   │   ├───────────────────┤  ║
║                            │   IIdentityTokenStoreManager │   └────────Δ───────Δ──┘  ║
║                            │ …                            │            ¦       ¦     ║
║                            └───────────────┬──────────────┘            ¦       ¦     ║
║                                            │ 1                         ¦       └---┐ ║
║                                            │                           ¦           ¦ ║
║  ┌──────────────────────────┐      ┌───────▼───────────────────────────┴─────┐     ¦ ║
║  │ IdentityManager          │      │ <<Interface>>                           │     ¦ ║
║  ├──────────────────────────┤      │ IIdentityProvider                       │     ¦ ║
║  │ Issue(IIdentity,String): │      ├─────────────────────────────────────────┤     ¦ ║
║  │  IdentityTokenPair       │      │ GetIdentities():IEnumerable<IIdentity>  │     ¦ ║
║  │ ValidateAccessToken(...) │      │ GetGroups():IEnumerable<IIdentityGroup> │     ¦ ║
║  │ ValidatePersonalAccess   │      │ CreateAuthenticationPrompt(IRequest,    │     ¦ ║
║  │  Token(...)              │      │  IPageContext,IIdentity):IResponse      │     ¦ ║
║  │ Refresh(...)             │      │ CreateForbiddenResponse(IRequest,       │     ¦ ║
║  │ CreatePersonalAccess     │      │  IPageContext,IIdentity):IResponse      │     ¦ ║
║  │  Token(...):String       │      └────────────────△────────────────────────┘     ¦ ║
║  │ RevokePersonalAccess     │          ┌------------┴-----------┐                  ¦ ║
║  │  Token(...):Bool         │          ¦                        ¦                  ¦ ║
║  │ RevokeGrant(...)         │  ┌───────┴───────────┐ ┌──────────┴────────────────┐ ¦ ║
║  │ ProtectChallenge(...)    │  │ LocalIdentity     │ │ OpenIdConnectIdentity     │ ¦ ║
║  │ ValidateChallenge(...)   │  │  Provider         │ │  Provider                 │ ¦ ║
║  │ ConsumeChallenge(...)    │  ├───────────────────┤ ├───────────────────────────┤ ¦ ║
║  │ RevokeRefreshGrant(...)  │  ├───────────────────┤ │ ProviderId:String         │ ¦ ║
║  │ IsAuthentication         │  │                   │ │                           │ ¦ ║
║  │  Configured(...):Bool    │  │                   │ │                           │ ¦ ║
║  └──────────┬───────────────┘  │ Authenticate(...) │ ├───────────────────────────┤ ¦ ║
║             │1                 │  :IIdentity       │ │ CreateChallengeAsync(...) │ ¦ ║
║             │                  │ GetIdentities()   │ │ AuthenticateCallbackAsync │ ¦ ║
║  ┌──────────▼───────────────┐  │  (abstract)       │ │  (...):Task<IIdentity>    │ ¦ ║
║  │ <<Interface>>            │  │ GetGroups()       │ │ MapIdentity(JsonWebToken) │ ¦ ║
║  │ IIdentityTokenStore      │  └───────────────────┘ │  :IIdentity (virtual)     │ ¦ ║
║  ├──────────────────────────┤                        │ ReadRoles(JsonWebToken)   │ ¦ ║
║  │ TryConsume(...):Bool     │                        │  :IEnumerable<String>     │ ¦ ║
║  │ Revoke(...)              │                        │  (virtual)                │ ¦ ║
║  │ IsRevoked(...):Bool      │                        └────────────▲──────────────┘ ¦ ║
║  └─▲──────────△─────────────┘                                     ¦                ¦ ║
║  * │          ¦                                                   ¦                ¦ ║
║    │   ┌------┴-----------┐                                       ¦                ¦ ║
║    │   ¦                  ¦                                       ¦                ¦ ║
║    │   ¦     ┌────────────┴───────────┐         ┌----------------------------------┘ ║
║    │   ¦     │ FileIdentityTokenStore │         ¦                 ¦                  ║
║    │   ¦     ├────────────────────────┤         ¦                 └--------------┐   ║
║    │   ¦     │ ClusterIdentity-       │         ¦                                ¦   ║
║    │   ¦     │   TokenStore           │         ¦                                ¦   ║
║    │   ¦     └────────────────────────┘         ¦                                ¦   ║
║    │   ¦               ┌────────────────────────┴─────────────────────────────┐  ¦   ║
║    │   ¦               │ <<Interface>>                                        │  ¦   ║
║    │   ¦               │ IIdentityTokenStoreManager : IComponentManager       │  ¦   ║
║    │   ¦               ├──────────────────────────────────────────────────────┤  ¦   ║
║    └───────────────────┤ Stores:IEnumerable<IIdentityTokenStore>              │  ¦   ║
║        ¦               ├──────────────────────────────────────────────────────┤  ¦   ║
║        ¦               │ GetStore(IApplicationContext):IIdentityTokenStore    │  ¦   ║
║        ¦               │ Register(IIdentityTokenStore,IApplicationContext)    │  ¦   ║
║        ¦               │ Unregister(IIdentityTokenStore,IApplicationContext): │  ¦   ║
║        ¦               │   Bool                                               │  ¦   ║
║        ¦               └──────────────────────────────────────────────────────┘  ¦   ║
║        ¦                                                                         ¦   ║
║        ¦     ┌───────────────────────────────┐                                   ¦   ║
║        ¦     │ IdentityTokenPair             │                                   ¦   ║
║        ¦     ├───────────────────────────────┤                                   ¦   ║
║        ¦     │ AccessToken:String            │                                   ¦   ║
║        ¦     │ RefreshToken:String           │                                   ¦   ║
║        ¦     │ AccessTokenExpiresAt:         │              ┌--------------------┘   ║
║        ¦     │  DateTimeOffset               │              ¦                        ║
║        ¦     │ RefreshTokenExpiresAt:        │              ¦                        ║
║        ¦     │  DateTimeOffset               │              ¦                        ║
║        ¦     └───────────────────────────────┘              ¦                        ║
║        ¦                                                    ¦                        ║
╚════════¦════════════════════════════════════════════════════¦════════════════════════╝
         ¦                                                    ¦
╔MyPlugin¦════════════════════════════════════════════════════¦════════════════════════╗
║        ¦                                                    ¦                        ║
║        └-------┐                           ┌────────────────┴────────────────┐       ║
║                ¦                           │ MyOpenIdConnectIdentityProvider │       ║
║     ┌──────────┴───────────┐               ├─────────────────────────────────┤       ║
║     │ MyIdentityTokenStore │               ├─────────────────────────────────┤       ║
║     ├──────────────────────┤               │ MapIdentity(...)                │       ║
║     └──────────────────────┘               │ ReadRoles(...)                  │       ║
║                                            └─────────────────────────────────┘       ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Deployment configuration

The `Authentication` section defines the deployment's trust boundary: the token issuer and audience, the shared signing key, transport requirements, the durable token-store location, and the credential lifetimes enforced for every application on this host. Configure this section through the existing configuration system (see also the [configuration guide](config.md#signing-in--authentication)):

```json
{
  "WebExpress": {
    "Authentication": {
      "Issuer": "https://app.example.org",
      "Audience": "webexpress-production",
      "SigningKey": "<base64-encoded random key containing at least 32 bytes>",
      "RequireHttps": true,
      "TokenStorePath": "/data/shared/authentication",
      "ApplicationId": "example.application",
      "AccessTokenLifetime": "00:05:00",
      "RefreshTokenLifetime": "7.00:00:00",
      "MaximumPersonalAccessTokenLifetime": "90.00:00:00"
    }
  }
}
```

Supply the production signing key through deployment secrets, never source control. Every replica needs the same issuer, audience, key, and durable token store: the directory `TokenStorePath`, or - when it is left unset - a shared cluster store (see [Cluster model](#cluster-model)). Missing configuration disables authentication endpoints; there is no generated per-process signing key. Key replacement invalidates outstanding tokens. Internal JWTs use HS256, explicit token types, application-specific audiences, expiration, and unique identifiers. A deployment's signing key must not be reused by another service. Browser authentication endpoints require HTTPS by default as observed by WebCore.

The configuration must be available to the executable host, including when login is implemented through WebApp's `RestApiSession`. A missing `WebExpress:Authentication` section causes central token issuance to reject login with `Configure WebExpress:Authentication before signing in.` Place deployment configuration in the host's active settings directory or provide environment variables such as `WEBEXPRESS_WebExpress__Authentication__SigningKey`. A configuration file in a plugin's source directory does not configure the running host unless it is deployed to that settings directory.

Components that depend on sign-in - a health check, a setup page - ask `IIdentityManager.IsAuthenticationConfigured(applicationContext)` instead of restating these rules. It returns `true` only when the section yields a signing authority (issuer and audience set, a Base64 signing key of at least 256 bits, valid lifetimes) and the application has a token store: a registered or discovered one, the default file store under `TokenStorePath`, or - without that path - the default store in a shared cluster store. A missing section returns `false`; a section that exists but is unusable also returns `false` rather than throwing, and the reason is written to the server log without the key. Resolving the default store creates its directory, as the first sign-in would, so a directory that cannot be created surfaces as an exception. The authentication endpoints use the same question and answer `503` with `authentication_not_configured` when it returns `false`.

```csharp
[HealthTimeout(1000)]
public sealed class MyAuthenticationHealth : IHealth
{
    private readonly IHealthContext _healthContext;
    private readonly IComponentHub _componentHub;

    private MyAuthenticationHealth(IHealthContext healthContext, IComponentHub componentHub)
    {
        _healthContext = healthContext;
        _componentHub = componentHub;
    }

    public Task<HealthCheckResult> CheckAsync(CancellationToken cancellationToken)
    {
        return Task.FromResult(_componentHub.IdentityManager.IsAuthenticationConfigured(_healthContext.ApplicationContext)
            ? HealthCheckResult.Healthy()
            : HealthCheckResult.Unhealthy("WebExpress:Authentication cannot issue sign-in tokens."));
    }
}
```

The development host ships an `Authentication` section in `WebExpress.Develop/src/WebExpress.Develop.App/settings/webexpress.settings.json` with a public development signing key and `RequireHttps: false`. These initial values can be shared through Git and allow the hosted WebUI tutorial to log in at `http://localhost/webui` without a certificate. Rebuild and restart `WebExpress.Develop.App` after changing its settings. Before production use, replace the public key with a private random key, set `RequireHttps: true`, and configure valid HTTPS, deployment-specific issuer and audience values, and durable shared token storage. This host runs multiple applications, so root authentication endpoints require an explicit application selector unless a default `ApplicationId` is configured.

Applications listed together under `ApplicationGroups` (a name mapped to application ids) accept each other's access, refresh and personal tokens: a token keeps the audience of the application it was issued in, and validation in a member accepts the audiences of the whole group. The browser keeps a single access cookie per host, so without a group a sign-in to one application would replace the sign-in to another. Challenges of the external sign-in stay bound to their own application. Renewed tokens keep the audience of the application the sign-in was issued for, so a renewal in a member of two overlapping groups does not widen the trust of the sign-in. A refresh token is still renewed once, in whichever member asks first, which requires the members to share one token store; the default store is shared.

An access token is a signed snapshot that stays valid until it expires. What the application knows better, such as an account that was disabled or a grant that was withdrawn, is checked by an `IIdentityValidator`: `GetCurrentIdentity` and the refresh ask every validator of the request's application, and a single refusal turns the request anonymous (a refused refresh also removes the cookies). A plugin's public sealed validator is discovered for every application the plugin serves and constructed once per application with any of the component hub, server context, application context and plugin context; `IIdentityManager.RegisterValidator` adds one by hand. The `IdentityValidationContext` carries the identity, the request, the token kind (`access` or `pat`), the login grant that all tokens of one sign-in share, and the issue time. A validator runs on every authenticated request, so it answers from memory; one that throws refuses. `ConditionLogin` and `ConditionLogout` rest on `GetCurrentIdentity` and therefore on both.

```csharp
public sealed class ActiveAccountValidator : IIdentityValidator
{
    public bool Validate(IdentityValidationContext context)
    {
        return Accounts.IsActive(context.Identity.Id) && !Grants.IsRevoked(context.Grant);
    }
}
```

Access-token validation is stateless. Refresh replay protection, OIDC challenge consumption, and PAT revocation use `IIdentityTokenStore`, resolved per application through `IIdentityTokenStoreManager`. `IdentityManager` holds no store instance of its own; each store lookup passes through `IComponentHub.IdentityTokenStoreManager.GetStore(applicationContext)`, which returns exactly one store for the given application. Applications requiring a store other than the default — a `FileIdentityTokenStore` under `TokenStorePath`, otherwise a `ClusterIdentityTokenStore` once the cluster store is shared — for example a distributed cache or database-backed store, supply it through `IdentityTokenStoreManager.Register(store, applicationContext)`; `Unregister` removes a specific binding again. The manager's `Stores` property exposes the complete set of currently bound stores across all applications, primarily for diagnostics and administration; it must not be used to select the store for a particular request. Plugin or application removal automatically deregisters and disposes the associated store. The default `FileIdentityTokenStore` stores hashed token identifiers and their expiration times, without passwords, raw tokens, or identity records. Its shared filesystem must support atomic exclusive file creation across nodes. Preserve it across restarts; restrict write access to the server. Markers may be removed after their recorded Unix expiration plus the deployment's maximum clock drift. Keep server clocks synchronized. An unavailable store must fail the affected operation.

### HTTP interface

The root endpoints are handled before application sitemap routing. Select the application with `?application=<ApplicationId>` or the configured default. JSON requests use `Content-Type: application/json`. Every POST/DELETE also requires `X-WebExpress-Auth: 1`; browser Origin headers must match the request origin. Use the frontend's `ServiceRegistry` to call these endpoints with credentials and the required header. Authentication responses carry `Cache-Control: no-store`.

Local authentication uses `POST /api/auth/login` with a JSON object containing `username` and `password`. A successful directory verification produces the common protected token cookies. The endpoint does not accept passwords in query parameters.

Credential renewal uses `POST /api/auth/refresh` with the refresh cookie and no credentials in the body. A renewal that is refused (an unknown, expired, revoked or reused refresh credential) expires all authentication cookies, so a browser does not keep asking. `POST /api/auth/logout` revokes renewal using the current access cookie, including a signed but expired one. `DELETE /api/auth/refresh` revokes the grant directly through the refresh cookie. Both logout operations expire the access and refresh cookies.

Pages renew on their own: `webexpress.webui.session.js` (part of every WebUI page) reads the renewal hint, renews the grant shortly before the access deadline (a minute ahead, halfway for shorter lifetimes), again when a sleeping tab becomes visible, and on a page that was rendered after the deadline - an idle tab or a restarted server showed the visitor as anonymous, so that page reloads once after the renewal. A refresh credential is single-use and a second use ends the grant, so tabs renew one at a time under a Web Lock and a waiting tab uses the renewal of the one before. An unreachable server is retried every 30 seconds.

External authentication starts at `GET /api/auth/authorize` with the `application` and `provider` query parameters. The endpoint redirects the browser to the selected plugin provider. `GET /api/auth/callback` receives the registered selectors, authorization code, and state, then issues local token cookies only after the external identity has been verified.

Personal credential creation uses `POST /api/auth/pat` from an authenticated browser. A request such as `{"lifetimeSeconds":3600,"permissions":["Example.ReadPermission"]}` returns the newly created credential once in the `token` property. `DELETE /api/auth/pat` accepts `{"token":"..."}` and revokes that credential only when it belongs to the current browser identity.

Login, refresh, and callback responses contain `authenticated` and `expiresAt`, never access or refresh token strings. Authentication failures use a generic 401; malformed requests use 400, origin/header failures 403, method errors 405, local login throttling 429, and unavailable external services 503. `POST /api/auth/login` permits ten attempts per minute per observed client IP (behind a proxy, list it in `Security:TrustedProxies` so the client address is honoured). The attempts are counted in the application's token store, which every instance shares, so the limit holds for the deployment as a whole; each attempt is reserved before the password is checked, so parallel requests cannot pass it either. The per-account lockout of WebApp's `RestApiSession` login is a separate mechanism, which counts failed attempts in the cluster store (see [Shared state](#shared-state)).

The access cookie is `__Host-wx-access`, scoped to `/`. The refresh cookie is `__Secure-wx-refresh`, scoped to `/api/auth/refresh`. Both are Secure, HttpOnly, host-only, and SameSite=Lax. The browser retains the access cookie until the refresh grant expires so logout can still identify an expired grant. This does **not** extend its signed access lifetime: expired access tokens cannot authenticate. One browser cookie pair represents one selected application on a host.

The renewal hint `__Host-wx-auth-renew` (`wx-auth-renew` over development HTTP) is the one authentication cookie a script can read. Its value is `<applicationId>:<access deadline in Unix seconds>` - no credential - and it shares the lifetime of the refresh cookie, so a page rendered after the access deadline still knows that a grant exists.

The development override `RequireHttps: false` uses the separate cookie names `wx-access` and `wx-refresh` without the Secure attribute. HttpOnly, SameSite=Lax, refresh path restrictions, signatures, expiration, and browser-origin checks remain enforced. Production mode does not accept these development cookie names. HTTP exposes credentials and tokens on the network, so this override and any publicly shared development key must be replaced before production use. The generic OpenID Connect provider retains its HTTPS requirements for external authorities and callback URLs.

Refresh rotation is single-use and preserves the original absolute grant deadline. Reusing a consumed refresh token revokes the grant, including its successor. Clients must serialize refresh requests, including across tabs; a lost refresh response or replay requires a new login. A refresh token is rejected in the access-cookie and Bearer channels. Logout prevents renewal immediately; existing access tokens remain valid until their short expiry. Roles and permissions are snapshots for the grant's lifetime; directory changes take effect after a new login. Immediate access-token revocation would require an additional online check and is not part of this model.

### Local identity providers

Derive a plugin provider from `LocalIdentityProvider` and implement `GetIdentities` against the application's user directory. The default verifier accepts ASP.NET Core Identity `PasswordHasher<IIdentity>` hashes (salted PBKDF2). Existing stores using a different password format must migrate their hashes or implement `Authenticate` against their own credential-verification service. Never issue a token before that verification succeeds. `GetGroups` supplies existing policy-bearing groups; effective permissions are captured by `IdentityManager` at login.

`IdentityProviderManager` discovers public, concrete `IIdentityProvider` classes in loaded plugins, once per application and provider type. Constructors may receive `IComponentHub`, `IHttpServerContext`, `IApplicationContext`, and `IPluginContext`. Classes with other required dependencies are registered explicitly using `ComponentHub.IdentityProviderManager.Register(provider, application)`. Plugin/application removal deregisters its providers and disposes owned resources. Do not also manually register an automatically discovered provider.

`IdentityTokenStoreManager` binds exactly one `IIdentityTokenStore` per application, in contrast to `IdentityProviderManager`, which permits several concurrent providers per application. `ComponentHub.IdentityTokenStoreManager.GetStore(applicationContext)` returns the store bound to that application. Without a binding it falls back to one default store shared by all applications: a `FileIdentityTokenStore` when `TokenStorePath` is set, otherwise a `ClusterIdentityTokenStore`, which keeps the markers in the cluster store as soon as every instance shares it, so a cluster needs no token directory of its own for its authentication. It hashes every credential identifier before storing it, uses the atomic add of the cluster store for the single redemption of a refresh token, and refuses a store that only its own process sees. An application that requires alternative durable storage — for example, a distributed cache or database-backed store such as `MyIdentityTokenStore` in a plugin — replaces the default binding through `Register(store, applicationContext)`; registering a second store for the same application replaces the previous binding rather than adding a second one. `Unregister` removes an explicit binding again, after which `GetStore` falls back to the default. A public, concrete `IIdentityTokenStore` class in a plugin is also discovered automatically and bound to the plugin's applications, provided its constructor only needs `IComponentHub`, `IHttpServerContext`, `IApplicationContext`, and `IPluginContext`; discovery never overrides an existing binding, so plugin load order cannot move an application's markers. Without a binding, without `TokenStorePath` and without a shared cluster store, `GetStore` returns null: access tokens still validate, but refresh, PAT validation, challenge consumption, and revocation fail. Plugin or application removal unregisters and disposes the bound store automatically. Do not also register an automatically discovered store manually.

### External provider extensions

The external authentication boundary uses the authorization code flow. The callback receives a code, and the shared OpenID Connect pipeline exchanges it at the configured authority using PKCE S256. A signed callback cookie binds state, nonce, verifier, provider, and application to the initiating browser. Each challenge expires after five minutes and can be consumed only once across server instances.

The extension contract is the abstract `OpenIdConnectIdentityProvider` class. A future plugin derives its provider from this class and supplies `OpenIdConnectSettings` through its constructor. The plugin can override `ReadRoles` to translate provider-specific role claims and `MapIdentity` to normalize additional identity information after cryptographic validation. WebCore contains no Keycloak provider. A Keycloak integration belongs in a separate plugin and is outside this implementation.

The provider configuration pins an exact HTTPS authority, client ID, optional confidential-client secret, and registered redirect URI. The redirect URI includes the application and provider selectors, for example `https://app.example.org/api/auth/callback?application=example.application&provider=external`. Discovery, signing-key retrieval, and code exchange use HTTPS. Accepted ID tokens require a valid asymmetric signature, the configured issuer and client audience, a valid lifetime, the expected nonce, and an authorized-party claim consistent with the client.

The authorization mapping is explicit. The default `ReadRoles` implementation reads a `roles` array from the verified ID token. A plugin may translate another claim layout into those role labels. `RolePermissions` maps labels to full local permission class names, and `RolePolicies` maps labels to full local policy class names. An unmapped role grants no local rights. The issuer and external subject jointly determine the stable internal identity identifier.

The lifecycle integration uses the existing plugin discovery contract. A public concrete provider with an injectable constructor is registered automatically for each associated application. Its constructor can read configuration from `IPluginContext.Settings`. A configured provider with additional dependencies can instead be registered through `IdentityProviderManager.Register`. Plugin and application removal also remove their provider bindings.

### Personal access tokens

Technical clients send `Authorization: Bearer <PAT>`. PATs are application-bound, expire at their explicit deadline, and are never refreshed. Requested permissions must be a subset of the owner's effective permissions. Roles and policy claims are omitted to prevent policy-based privilege escalation. PATs satisfy the framework's authenticated-access policy; permission-protected operations use `CheckAccess` with their specific permission type. Endpoints requiring additional role policies do not implicitly grant access to PATs. PAT creation/revocation HTTP endpoints require a browser identity, and revocation requires ownership.

An explicit invalid Authorization header never falls back to a browser cookie. Access and refresh tokens are not accepted as PATs. Persist PATs in a secret store; after expiry or revocation the owner must explicitly create a replacement.

## Certificate management

**WebExpress** manages X.509 certificates for production HTTPS through the central `CertificateManager`. The service loads configured material, validates its suitability for TLS server authentication and resolves it by alias or hostname. Applications and hosting components use `ICertificateManager` instead of accessing certificate files. The host owns one manager and exposes the same instance through `IHttpServerContext.CertificateManager` and `IComponentHub.CertificateManager`.

Development environments should use HTTP, while production deployments should use HTTPS exclusively. The shipped development configuration remains HTTP only and requires no PFX file or trusted development certificate. Certificate deployment belongs in the production server configuration.

The certificate model is centered around `CertificateManager`, which implements `ICertificateManager` and retrieves certificate material through `ICertificateStore`. The built-in `FileCertificateStore` provides local PFX support. `CertificateMaterial` carries the leaf and supplied chain for HTTPS consumers, while `CertificateInfo` provides metadata for diagnostics without exposing credentials or private keys.

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║              ┌────────────────────────────────────────┐                              ║
║              │ <<Interface>>                          │                              ║
║              │ IComponentHub                          │                              ║
║              ├────────────────────────────────────────┤                              ║
║              │ CertificateManager:ICertificateManager │                              ║
║              └───────────────────┬────────────────────┘                              ║
║                                  │                                                   ║
║                                  │                                                   ║
║    ┌─────────────────────────────▼─────────────────────────────┐                     ║
║    │ <<Interface>>                                             │                     ║
║    │ ICertificateManager:IDisposable                           │                     ║
║    ├───────────────────────────────────────────────────────────┤                     ║
║    │ RegisterStore(ICertificateStore)                          │                     ║
║    │ Load(HttpServerSettings)                                  │                     ║
║    │ Resolve(String):CertificateMaterial                       │                     ║
║    │ Resolve(EndpointSettings):CertificateMaterial             │                     ║
║    │ GetCertificates():IReadOnlyList<CertificateInfo>          │                     ║
║    └─────────────────────────────┬─────────────────────────────┘                     ║
║                                  │ *                                                 ║
║                                  │                                                   ║
║    ┌─────────────────────────────▼─────────────────────────────┐                     ║
║    │ <<Interface>>                                             │                     ║
║    │ ICertificateStore                                         │                     ║
║    ├───────────────────────────────────────────────────────────┤                     ║
║    │ Name:String                                               │                     ║
║    │ Load(reference, password):CertificateMaterial             │                     ║
║    └─────────────────────────────△─────────────────────────────┘                     ║
║                                  ¦                                                   ║
║                 ┌----------------┴-----------------------------┐                     ║
║                 ¦                                              ¦                     ║
║    ┌────────────┴─────────────┐                                ¦                     ║
║    │ FileCertificateStore     │                                ¦                     ║
║    ├──────────────────────────┤                                ¦                     ║
║    │ Name = "file"            │                                ¦                     ║
║    │ local PFX material       │                                ¦                     ║
║    └──────────────────────────┘                                ¦                     ║
║                                                                ¦                     ║
║                                                                ¦                     ║
╚════════════════════════════════════════════════════════════════¦═════════════════════╝
                                                                 ¦
╔MyPlugin════════════════════════════════════════════════════════¦═════════════════════╗
║                                                                ¦                     ║
║                                              ┌─────────────────┴─────────────────┐   ║
║                                              │ MyCertificateStore                │   ║
║                                              ├───────────────────────────────────┤   ║
║                                              │ module-owned provider             │   ║
║                                              └───────────────────────────────────┘   ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Certificate access

Applications access certificates through the shared manager exposed by the component hub. `Resolve(string)` accepts a configured alias or concrete hostname with case-insensitive lookup. DNS names are normalized, including international names and trailing dots; IP addresses use their normalized representation. `Resolve(EndpointSettings)` also checks a concrete endpoint hostname against the certificate's subject alternative names. Unknown mappings throw `KeyNotFoundException`, and unusable material throws `InvalidOperationException`.

```csharp
using WebExpress.WebCore;
using WebExpress.WebCore.WebCertificate;

ICertificateManager manager = WebEx.ComponentHub.CertificateManager;
CertificateMaterial material = manager.Resolve("public-site");
var metadata = manager.GetCertificates();
```

The host owns the manager instance and disposes it after all HTTPS listeners have stopped. A consumer borrows `CertificateMaterial` and must not dispose or modify its leaf certificate or chain. An explicit inventory reload retains earlier material until manager disposal because an existing listener may still hold it. This release requires a server restart to apply changed certificates to listeners.

### Certificate configuration

The `Certificates` block (`Directory`, `WarningThresholdDays`, `Items`) and the certificate fields of `Endpoints` (`PfxFile`, `Password`, `CertificateAlias`) are described in the [configuration guide](config.md#production-certificates--certificates), and the [installation guide](installation_guide.md#https-for-production) walks through a deployment. For code, the relevant rules are: `Load(HttpServerSettings)` reads exactly these settings; an endpoint resolves its certificate by alias first, then by its inline PFX, then by its concrete hostname; a wildcard listener has no hostname and therefore needs an alias or inline PFX; and every alias and host mapping must identify exactly one certificate. Each listener uses one fixed certificate in this release, so distinct certificates require separate listening addresses or ports; hostname mappings establish the basis for future SNI selection.

### Validation and status

During startup validation, the manager verifies validity dates, private key availability, basic constraints, TLS server authentication EKUs, digital signature key usage, and SAN coverage for configured hostnames. A CA certificate cannot serve as the leaf. Supplied intermediate certificates are handed to Kestrel with the leaf; client trust and revocation checks remain outside these local suitability checks. If an HTTPS endpoint cannot resolve usable material, startup fails before opening any listener.

For diagnostics, `GetCertificates()` returns immutable `CertificateInfo` snapshots containing alias, hostnames, store, subject, issuer, thumbprint, UTC validity dates and combined `CertificateStatus` flags. Current validity is evaluated on every metadata read and resolution. The following flags describe whether material can be used:

|Status              |Meaning                                                            |Usable for HTTPS
|--------------------|-------------------------------------------------------------------|----------------
|`Valid`             |The local suitability checks passed.                               |Yes.
|`ExpiringSoon`      |The remaining lifetime reached a configured warning threshold.     |Yes, unless combined with a failure flag.
|`Expired`           |The validity period has ended.                                     |No.
|`NotYetValid`       |The validity period has not started.                               |No.
|`MissingPrivateKey` |The leaf has no private key.                                       |No.
|`InvalidUsage`      |The leaf or its usage extensions are unsuitable for server TLS.    |No.
|`HostNameMismatch`  |A configured hostname is not covered by subject alternative names. |No.
|`LoadFailed`        |The configured material could not be loaded.                       |No.

When no warning thresholds are configured, the manager uses default values of 30, 14, and 7 days before expiration. A nonnegative array replaces the defaults, and an empty array disables expiry warnings. Loading logs the nearest applicable threshold with the alias and UTC expiry time. Loading failures remain visible as inventory entries, while passwords and raw provider exceptions are excluded from logs. Periodic monitoring is not implemented in this version.

WebApp provides certificate diagnostics under **Settings > System > Certificates** for identities granted `SystemAccessPolicy`. The page reads the same manager metadata, displays summary counts and translated status labels, and prioritizes unusable and soon-expiring entries. It provides an overview and diagnostics; deployment changes remain in server configuration. Page refresh updates metadata without reading certificate files or replacing listener certificates.

### Certificate provider extensions

Custom certificate sources are integrated by implementing `ICertificateStore` in a separate module and registering the provider before calling `Load(HttpServerSettings)`. Configuration selects the provider by its case-insensitive name, with `file` reserved for the built-in store. The module retains ownership of the store. Each successful `Load(reference, password)` transfers newly owned `CertificateMaterial` to the manager; the provider must clean up its material on failure and must not return certificates already owned by another entry.

For inventory replacement, `Load(HttpServerSettings)` validates the complete configuration before publishing the new inventory. Configuration errors preserve the previous inventory. Individual provider failures publish diagnostic failure entries. Provider registration, loading and resolution are serialized by the manager. Providers must supply private keys that work with the host platform; the file store uses temporary key containers on Windows and `EphemeralKeySet` on other platforms.

The provider abstraction allows future extensions such as ACME acquisition, automated renewals, DNS and HTTP challenges, Azure Key Vault integration, or other certificate sources. Applications continue using `ICertificateManager`. The Core currently provides no ACME implementation, challenge processor, file watcher, periodic monitor, automatic listener replacement or SNI selector.

## Email model

The `EmailManager` centralizes validation, profile selection, MIME snapshot creation, duplicate protection, and diagnostic policy for outgoing email delivery. `ComponentHub.EmailManager` exposes `IEmailManager`, includes the implementation in `Managers`, and makes the interface available through the existing component constructor injection. The manager is created after `ClusterManager` and before plugins register their provider extensions.

The email model separates application content from deployment configuration. Messages define the content to be delivered, while profiles define how delivery is performed. The following diagram shows ownership and the dependencies used by a submission:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║                            ┌────────────────────────────┐                            ║
║                            │ <<Interface>>              │                            ║
║                            │ IComponentHub              │                            ║
║                            ├────────────────────────────┤                            ║
║                            │ EmailManager:IEmailManager │                            ║
║                            └──────────────┬─────────────┘                            ║
║                                           │                                          ║
║                                           │                                          ║
║         ┌─────────────────────────────────▼─────────────────────────────────┐        ║
║         │ <<Interface>>                                                     │        ║
║         │ IEmailManager:IComponentManager                                   │        ║
║         ├───────────────────────────────────────────────────────────────────┤        ║
║         │ GetStatus():EmailStatus                                           │        ║
║         │ RegisterProvider(IEmailProvider)                                  │        ║
║         │ UnregisterProvider(IEmailProvider):Boolean                        │        ║
║         │ SendAsync(applicationId, message, profile):Task<EmailSendResult>  │        ║
║         └─────────────┬─────────────────────────────────────────┬───────────┘        ║
║                       │ *                                       │ uses               ║
║                       │                                         │                    ║
║  ┌────────────────────▼─────────────────┐  ┌────────────────────▼──────────────────┐ ║
║  │ <<Interface>>                        │  │ <<Interface>>                         │ ║
║  │ IEmailProvider                       │  │ IEmailMessage                         │ ║
║  ├──────────────────────────────────────┤  ├───────────────────────────────────────┤ ║
║  │ Name:String                          │  │ DeliveryId, From, To, Cc, Bcc         │ ║
║  │ SendAsync(MailMessage, profile):Task │  │ ReplyTo, Subject, TextBody            │ ║
║  └────────────────────△─────────────────┘  │ HtmlBody, Attachments                 │ ║
║                       ¦                    └────────────────────┬──────────────────┘ ║
║               ┌-------┴--------------------┐                    │ contains           ║
║               ¦                            ¦                    │                    ║
║ ┌─────────────┴─────────────┐              ¦           ┌────────▼─────────┐          ║
║ │ SmtpEmailProvider         │              ¦           │ <<Interface>>    │          ║
║ ├───────────────────────────┤              ¦           │ IEmailAttachment │          ║
║ │ Name = "smtp"             │              ¦           ├──────────────────┤          ║
║ │ .NET SMTP delivery        │              ¦           │ FileName         │          ║
║ └───────────────────────────┘              ¦           │ ContentType      │          ║
║                                            ¦           │ Content:byte[]   │          ║
║                                            ¦           └──────────────────┘          ║
╚════════════════════════════════════════════¦═════════════════════════════════════════╝
                                             ¦
╔MyPlugin════════════════════════════════════¦═════════════════════════════════════════╗
║                                            ¦                                         ║
║                         ┌──────────────────┴──────────────────┐                      ║
║                         │ MyEmailProvider                     │                      ║
║                         ├─────────────────────────────────────┤                      ║
║                         │ module-owned provider               │                      ║
║                         └─────────────────────────────────────┘                      ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

Email configuration is bound through `HttpServerSettings.Email`, which uses `EmailSettings` and stores profile definitions in the `Profiles` collection. The manager reads `WebExpress:Email` once at construction and reserves the provider name `smtp`. Profile names and provider names are case insensitive. The settings keys are listed in the [configuration guide](config.md#sending-mail--email).

The primary delivery API is exposed through `SendAsync(string applicationId, EmailMessage message, string profile, CancellationToken cancellationToken)`, which returns `Task<EmailSendResult>`. The application namespace should come from `IApplicationContext.ApplicationId.ToString()`. The message's `DeliveryId` identifies one logical business delivery within that namespace, independently of the selected profile. Its random default is suitable for a new one-off delivery; replica coordination requires the application to persist and reuse the same identifier.

For administrative inspection, `GetStatus()` returns an `EmailStatus` snapshot with the active policy, cluster store sharing and credential-free `EmailProfileInfo` entries. The snapshot uses the settings bound at manager construction and current provider registrations, so subsequent configuration edits do not appear effective before restart. WebApp exposes these diagnostics under **Settings > System > Email** with `IScopeAdmin` and `SystemAccessPolicy`. `ConditionEmailEnabled` checks the running manager for both route resolution and settings navigation. With an omitted or disabled email block, the navigation entry is hidden and direct route resolution fails. The page performs no network operations and never exposes usernames, passwords or arbitrary provider options.

The manager validates all submissions before delivery and rejects missing senders, missing recipients, malformed mailbox addresses, unsafe headers, missing message bodies, invalid attachment names, and excessive attachment sizes. Message recipients and attachment bytes are copied into an owned `MailMessage` before asynchronous processing begins. Applications retain ownership of their source data. Text and HTML supplied together become alternative MIME parts, and attachments form the containing multipart message. The built-in SMTP provider uses Bcc addresses in the envelope while omitting them from delivered headers.

Message submission follows a deterministic workflow. The manager resolves the provider, validates the selected profile, creates a MIME snapshot, and requests execution through `ServerLifetime.TryRun`. The worker obtains the current cluster store, atomically claims the delivery with `TryAdd`, invokes the provider once, logs the outcome and completes the caller's task. Resource disposal happens after the provider task finishes, including cancellation and exceptions. Shutdown stops admission and waits for admitted work within the host's configured drain budget.

`EmailProfileSettings` defines the provider-specific configuration, including `Provider`, `Host`, `Port`, `Security`, authentication settings, and optional custom parameters. Each call receives a private copy so a custom provider cannot modify the configuration used by subsequent submissions. The built-in `SmtpEmailProvider` creates one isolated SMTP connection per operation using .NET sockets and TLS streams and therefore supports concurrent callers without sharing protocol state. `StartTls` and `SslOnConnect` require TLS with normal certificate validation. `None` supports a deliberately selected development relay and cannot be combined with configured SMTP credentials. The implementation does not perform automatic TLS downgrade or transport retries. SMTP authentication supports the advertised PLAIN and LOGIN mechanisms over TLS. MIME serialization uses UTF-8 headers, base64 bodies and attachments, and extended filename parameters without additional packages.

Custom delivery providers are integrated by implementing `IEmailProvider` and registering the implementation through `componentHub.EmailManager.RegisterProvider(provider)`. A profile selects the provider through its `Provider` name and can pass provider-specific string settings in `Options`. Duplicate registration, including replacement of `smtp`, is rejected. The following example adapts an application-owned delivery client without moving manager policy into the plugin:

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using System.Net.Mail;
using WebExpress.WebCore.WebEmail;
using WebExpress.WebCore.WebSetting;

/// <summary>
/// Adapts an external mail service while retaining framework delivery policy.
/// </summary>
public sealed class ProviderEmailAdapter : IEmailProvider
{
    private readonly Func<MailMessage, EmailProfileSettings, CancellationToken, Task> _submit;

    /// <summary>
    /// Gets the name selected by deployment profiles.
    /// </summary>
    public string Name => "external";

    /// <summary>
    /// Connects the adapter to an application-owned provider client.
    /// </summary>
    /// <param name="submit">The concurrent, cancellation-aware provider submission.</param>
    public ProviderEmailAdapter(Func<MailMessage, EmailProfileSettings, CancellationToken, Task> submit)
    {
        _submit = submit ?? throw new ArgumentNullException(nameof(submit));
    }

    /// <summary>
    /// Completes only when the external service confirms acceptance.
    /// </summary>
    /// <param name="message">The manager-owned MIME snapshot.</param>
    /// <param name="profile">The private configuration for this submission.</param>
    /// <param name="cancellationToken">The combined caller cancellation and delivery deadline.</param>
    /// <returns>The provider acceptance task.</returns>
    public Task SendAsync(MailMessage message, EmailProfileSettings profile, CancellationToken cancellationToken)
    {
        return _submit(message, profile, cancellationToken);
    }
}
```

Provider instances remain owned by the hosting plugin throughout their lifetime. Call `UnregisterProvider(provider)` on unload to remove the exact instance from future submissions. Already admitted calls retain that provider reference and must finish before the plugin disposes its resources. Providers must be safe for concurrent calls, honor cancellation, preserve envelope-only Bcc recipients without emitting their header, and avoid internal retries. They must not retain or dispose the manager-owned MIME snapshot. A provider that ignores cancellation can exceed the configured deadline and the host drain budget.

Cluster-wide duplicate protection uses a SHA-256 hash of the serialized application identifier and delivery identifier pair as the claim key. The `email-attempt` scope stores a single marker with the configured retention period and no recipient addresses, bodies or credentials. The store is resolved at submission time so a plugin can install a shared store before sending begins. A deployment with cluster peers but an unshared store rejects delivery instead of silently offering only local duplicate protection.

Delivery results distinguish between provider acceptance and duplicate detection. `Accepted` indicates successful provider acceptance, while `AlreadyAttempted` indicates that a claim already exists. Claims remain after success, provider failure, timeout, cancellation and process interruption because an SMTP server may have accepted content before its acknowledgement was lost. A crash between claiming and submission can suppress an unsent message. Claims expire after `DeduplicationHours`, and the same identifier may then be attempted again. The default memory store loses claims on restart; a shared persistent store retains them. Clock synchronization and a retention window longer than the business retry window are deployment requirements. This direct submission model is not a durable queue and does not guarantee exactly-once delivery or automatic crash recovery.

Applications that require reliable delivery tracking should store the business event and delivery identifier in durable application storage before calling the manager. Reconcile unknown acceptance with the provider before deliberately submitting under a new identifier. Durable outbox scheduling and recovery remain application responsibilities. This separation prevents the shared cluster store from becoming an unbounded repository of mail bodies, attachments and recipient data.

Error classification is exposed through `EmailException.Error`, which distinguishes `Disabled`, `Configuration`, `InvalidMessage`, `StoreUnavailable`, `DeliveryFailed`, `Timeout`, and `Stopping`. Caller cancellation remains `OperationCanceledException`, and misuse of a disposed manager remains `ObjectDisposedException`. Provider exceptions are retained as inner diagnostic causes but not copied into the public error message or central log. The central logger emits fixed event names, an opaque correlation hash, a stable category and the cause type. SMTP partial acceptance can accompany an exception, so applications must not infer that every recipient failed or retry the complete recipient set automatically.

## Cluster model

A **WebExpress** server can run as several identical instances behind one load balancer - several containers of one Docker Compose service, or the replicas of one Kubernetes deployment. Without further configuration every instance keeps its state to itself, which is only correct while there is exactly one instance. The cluster model makes the instances share what they must share, so that a request may land on any instance and an instance may be added, replaced or removed at any time.

The `ClusterManager` in the namespace `WebExpress.WebCore.WebCluster` is the single place that knows whether the server runs alone or as one of many. It is built from the `WebExpress:Cluster` settings and hands two services to every subsystem: the `IClusterStore`, which holds the state all instances must agree on, and the `IClusterTransport`, which carries live messages to the other instances. Subsystems ask the manager instead of reading settings themselves, so a plugin can replace the store or the transport for all of them at once. Without the settings block, the manager provides an in-process store and no transport - exactly the behavior of a single instance. The following UML diagram illustrates the structure of the manager and its two services:

```
╔WebExpress.WebCore════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║         ┌──────────────────────────────────┐                                         ║
║         │ <<Interface>>                    │                                         ║
║         │ IComponentHub                    │                                         ║
║         ├──────────────────────────────────┤ 1                                       ║
║         │ ClusterManager:IClusterManager   ├─────┐                                   ║
║         │ …                                │     │                                   ║
║         └──────────────────────────────────┘     │                                   ║
║                                                  │                                   ║
║              ┌───────────────────┐               │                                   ║
║              │ <<Interface>>     │               │                                   ║
║              │ IComponentManager │               │                                   ║
║              ├───────────────────┤               │                                   ║
║              └────────Δ──────────┘               │                                   ║
║                       ¦                          │                                   ║
║                       ¦                        1 │                                   ║
║             ┌─────────┴──────────────────────────▼────────┐                          ║
║             │ <<Interface>>                               │                          ║
║             │ IClusterManager                             │                          ║
║             ├─────────────────────────────────────────────┤                          ║
║             │ NodeId:String                               │                          ║
║             │ IsClustered:Bool                            │                          ║
║             │ Transport:IClusterTransport                 ├──────────────────────┐   ║
║             │ Store:IClusterStore                         ├──────┐               │   ║
║             │ ClockSkew:IReadOnlyDictionary               │      │               │   ║
║             ├─────────────────────────────────────────────┤      │               │   ║
║             │ UseStore(IClusterStore)                     │      │               │   ║
║             │ UseTransport(IClusterTransport)             │      │               │   ║
║             │ PublishAsync(Topic, Payload):Task           │      │               │   ║
║             │ Subscribe(Topic, Handler):IDisposable       │      │               │   ║
║             │ Lock(Name, Lifetime, Timeout):IDisposable   │      │               │   ║
║             └─────────────────────────────────────────────┘      │               │   ║
║                                                                1 │               │   ║
║                                                       ┌──────────▼────────────┐  │   ║
║                                                       │ <<Interface>>         │  │   ║
║                                                       │ IClusterStore         │  │   ║
║                                                       ├───────────────────────┤  │   ║
║                                                       │ IsShared:Bool         │  │   ║
║                                                       ├───────────────────────┤  │   ║
║                                                       │ Get(Scope, Key)       │  │   ║
║                                                       │ Set(Scope, Key, …)    │  │   ║
║                                                       │ TryAdd(Scope, Key, …) │  │   ║
║                                                       │ Remove(Scope, Key)    │  │   ║
║                                                       │ List(Scope)           │  │   ║
║                                                       │ Count(Scope)          │  │   ║
║                                                       └──────────Δ────────────┘  │   ║
║                                                                  ¦               │   ║
║                                        ┌─────────────────────────┤               │   ║
║                             ┌──────────┴──────────┐   ┌──────────┴──────────┐    │   ║
║                             │ MemoryClusterStore  │   │ FileClusterStore    │    │   ║
║                             └─────────────────────┘   └─────────────────────┘    │   ║
║                                                                                  │   ║
║                                                                                1 │   ║
║                                                          ┌───────────────────────▼─┐ ║
║                                                          │ <<Interface>>           │ ║
║                                                          │ IClusterTransport       │ ║
║                                                          ├─────────────────────────┤ ║
║                                                          │ Received:Event          │ ║
║                                                          ├─────────────────────────┤ ║
║                                                          │ SendAsync(Topic, …)     │ ║
║                                                          └─────────────Δ───────────┘ ║
║                                                                        ¦             ║
║                                                            ┌───────────┴───────────┐ ║
║                                                            │ HttpClusterTransport  │ ║
║                                                            └───────────────────────┘ ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

The `IClusterStore` groups its entries in scopes, and every entry expires on its own, because every user of the store holds state with a natural lifetime. An expired entry behaves exactly like an absent one. `TryAdd` creates an entry only when none exists - atomically across every instance - which is what lets exactly one instance claim a job run or a lock. `IsShared` tells the subsystems whether other instances see the entries; while it is false, every subsystem keeps its fast in-process path. WebCore provides two stores:

- `MemoryClusterStore` keeps the entries in the process. It is the store of a single instance.
- `FileClusterStore` keeps every entry as a file in a directory all instances mount. A file is written next to its target and then renamed into place, so a reader on another instance sees either the old or the new content. The file system must support atomic renames and renames that refuse to replace an existing file; local disks, NFS, SMB and the usual ReadWriteMany volumes do.

The `IClusterTransport` sends a message to every other instance. Delivery is best effort: an instance that is starting, stopping or unreachable misses the message. Anything that must not get lost therefore belongs in the store or in the application's primary database, while the transport is reserved for what a client must learn about right away. `HttpClusterTransport` posts the messages to the endpoint `/_cluster/bus` of the other instances. Every message is signed with the shared cluster secret and carries its own time and id, so a forged message fails the signature and a captured one is refused once it is older than 60 seconds or was already seen. The endpoint answers before any routing, so neither an application route nor the session handling sees these requests. With `Cluster:Listen` the endpoint moves to a listener of its own, which answers nothing but the bus, while the public endpoints no longer know the path; a load balancer or ingress that forwards only the public port can then never reach it.

Every message carries the time it was sent by the clock of its sender. The `ClusterManager` measures from it how far the clock of every other instance runs ahead or behind (`ClockSkew`), reports a difference of more than five seconds in the log at most every ten minutes, and publishes it as the metric `webexpress_cluster_clock_skew_seconds{peer}`. An http message that arrives outside its 60-second acceptance window is refused and reported the same way, since it almost always means a clock went astray.

### Shared state

The following table lists the places that kept a single instance from being replicated and how each behaves once the cluster is configured.

|Subsystem                                       |Single instance                                                                                  |In a cluster
|------------------------------------------------|-------------------------------------------------------------------------------------------------|------------
|Sessions (`SessionManager`)                     |In memory.                                                                                       |In the cluster store. Every instance resolves the same session; the idle deadline is renewed at most once a minute, so page views do not turn into writes. Concurrent changes of one session on different instances are merged.
|Scheduled jobs (`JobManager`)                   |Every job runs on its instance.                                                                  |Every due run is claimed atomically; exactly one instance runs it. Jobs marked `[JobScope(JobScope.Node)]` run on every instance.
|Email submissions (`EmailManager`)              |Delivery claims remain in memory unless a persistent store is configured.                        |A shared atomic claim suppresses repeat attempts for the same application and delivery identifier during the retention window. See [Email model](#email-model).
|Live messages (`MessageQueueManager`)           |Popups, data changes, task progress and chat reach the clients of the instance that raised them. |Forwarded to every other instance, which delivers them to its own matching clients.
|Global notifications (`NotificationManager`)    |In memory.                                                                                       |In the cluster store.
|Session notifications                           |Part of the session.                                                                             |Travel with the session.
|Chat history (`ChatChannelStore`)               |In memory.                                                                                       |In the cluster store, trimmed to the channel capacity.
|Task progress replay (`ProgressTaskDispatcher`) |Tasks of the instance the client connected to.                                                   |The last state of every task is kept in the cluster store and replayed on (re)connect.
|Login lockout (`RestApiSession`)                |Counted per instance.                                                                            |Counted in the cluster store, so an attacker does not get the allowance once per instance.
|Packages (`PackageManager`)                     |Extracted into the package directory.                                                            |Extracted into a directory of the instance itself; the catalog is replaced atomically under a cluster lock and every change is adopted by the other instances at once.
|Reverse index (`IndexManager`)                  |Index files in the data directory, opened exclusively.                                           |Every instance keeps its own copy; single-item changes are replayed on the other copies.
|Authentication tokens                           |Stateless, signed with `Authentication:SigningKey`.                                              |Unchanged; the signing key must be shared. Replay and revocation markers go to `Authentication:TokenStorePath` or, when it is unset, to the cluster store.
|Log file, `/metrics`                            |Per instance.                                                                                    |Per instance by design: in a container the console is the log, and Prometheus scrapes every instance.

### Configuration

All of the following settings go inside the `"WebExpress"` block. Every key can also be set as an environment variable, e.g. `WEBEXPRESS_WebExpress__Cluster__StatePath`, `WEBEXPRESS_WebExpress__Cluster__Peers__0` and `WEBEXPRESS_WebExpress__Cluster__Secret`. Keep the secret - like `Authentication:SigningKey` - in a secret store, never in an image.

```json
"Cluster": {
  "NodeId": "",
  "StatePath": "/var/lib/webexpress/state",
  "Peers": [ "dns://webexpress-peers:8080" ],
  "Secret": "base64-encoded-32-random-bytes"
},
"ShutdownDelaySeconds": 10,
"Shutdown": "graceful",
"ShutdownTimeoutSeconds": 30
```

|Key                    |Description
|-----------------------|------------
|`Cluster:NodeId`       |The name of the instance. Defaults to the host name, which Docker and Kubernetes set to the container or pod name.
|`Cluster:StatePath`    |The directory every instance mounts. It holds sessions, job claims, global notifications, chat history, task states, login lockouts and locks. Unset, the state stays in memory.
|`Cluster:Peers`        |The other instances live messages are forwarded to. An entry is a base uri (`http://10.0.0.5:8080/`) or a dns name listing every instance: `dns://name:port` for http, `dnss://name:port` for https. Dns answers are refreshed every ten seconds, so scaled instances show up on their own. Unset, messages stay on their instance.
|`Cluster:Secret`       |At least 256 random bits, Base64 encoded, e.g. from `openssl rand -base64 32`. Required as soon as `Peers` is set; the server refuses to start without it.
|`Cluster:Listen`       |An additional listener reserved for the bus, e.g. `http://0.0.0.0:8081/`. It needs a fixed port no public endpoint uses; peers must then address that port. Unset, the bus shares the public listener and relies on its signature.
|`ShutdownDelaySeconds` |Seconds the server keeps serving after the termination signal while `/health` already answers 503 and `/health/live` still 200. A load balancer stops routing to an instance only once its readiness probe failed or the orchestrator removed it from the endpoints, which happens concurrently with the signal. Set it to a little more than the readiness probe period. Default `0`, at most `3600`.

All instances must additionally share the authentication settings (`Issuer`, `Audience`, `SigningKey`, and either the directory `TokenStorePath` or a shared cluster store, which then holds the markers), the `PackagePath` when packages are installed at runtime, and the application's own primary data store. The clocks of the instances should be synchronized (NTP). Job claims are keyed by the scheduled minute and tolerate any difference below their one-hour lifetime, but http messages between instances are only accepted within 60 seconds of their creation, and stored deadlines - sessions, locks, notifications - move by the difference. The metric `webexpress_cluster_clock_skew_seconds` makes a drift visible before it matters; alert on it above a few seconds.

### Kubernetes

A headless service lists every ready pod in dns and serves as the peer list. The shared volume must be ReadWriteMany. The `emptyDir` at `/tmp` receives the package extraction and the index copy of each pod, which also keeps them working with a read-only root file system.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webexpress-peers
spec:
  clusterIP: None
  publishNotReadyAddresses: false
  selector: { app: webexpress }
  ports: [ { name: cluster, port: 8081 } ]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webexpress
spec:
  replicas: 3
  selector: { matchLabels: { app: webexpress } }
  template:
    metadata: { labels: { app: webexpress } }
    spec:
      terminationGracePeriodSeconds: 50   # ShutdownDelaySeconds + ShutdownTimeoutSeconds + cleanup
      containers:
        - name: webexpress
          image: your-registry/your-webexpress-app:your-version
          ports: [ { name: http, containerPort: 8080 } ]
          env:
            - { name: WEBEXPRESS_WebExpress__Endpoints__0__Uri, value: "http://0.0.0.0:8080/" }
            - { name: WEBEXPRESS_WebExpress__Cluster__StatePath, value: /var/lib/webexpress/state }
            - { name: WEBEXPRESS_WebExpress__Cluster__Listen, value: "http://0.0.0.0:8081/" }
            - { name: WEBEXPRESS_WebExpress__Cluster__Peers__0, value: "dns://webexpress-peers:8081" }
            - { name: WEBEXPRESS_WebExpress__PackagePath, value: /var/lib/webexpress/packages }
            - { name: WEBEXPRESS_WebExpress__ShutdownDelaySeconds, value: "10" }
            - { name: WEBEXPRESS_WebExpress__Shutdown, value: graceful }
            - name: WEBEXPRESS_WebExpress__Cluster__Secret
              valueFrom: { secretKeyRef: { name: webexpress, key: cluster-secret } }
            - name: WEBEXPRESS_WebExpress__Authentication__SigningKey
              valueFrom: { secretKeyRef: { name: webexpress, key: signing-key } }
          readinessProbe: { httpGet: { path: /health, port: http }, periodSeconds: 5 }
          livenessProbe: { httpGet: { path: /health/live, port: http }, periodSeconds: 10 }
          volumeMounts:
            - { name: shared, mountPath: /var/lib/webexpress }
            - { name: tmp, mountPath: /tmp }
      volumes:
        - name: shared
          persistentVolumeClaim: { claimName: webexpress-shared }
        - name: tmp
          emptyDir: {}
```

The bus listens on port 8081, which only the headless service names; the regular service and the ingress forward port 8080 alone, where `/_cluster/bus` does not exist. A network policy restricting port 8081 to the pods of the deployment closes it to everything else in the cluster as well.

With `TokenStorePath` left unset, the replay and revocation markers of the authentication go to the shared state directory as well.

### Docker Compose

The service name resolves to every replica of the service, so it serves as the peer list.

```yaml
services:
  webexpress:
    image: your-registry/your-webexpress-app:your-version
    deploy: { replicas: 3 }
    environment:
      WEBEXPRESS_WebExpress__Endpoints__0__Uri: "http://0.0.0.0:8080/"
      WEBEXPRESS_WebExpress__Cluster__StatePath: /state
      WEBEXPRESS_WebExpress__Cluster__Peers__0: "dns://webexpress:8080"
      WEBEXPRESS_WebExpress__Cluster__Secret: ${CLUSTER_SECRET}
      WEBEXPRESS_WebExpress__Authentication__SigningKey: ${SIGNING_KEY}
      WEBEXPRESS_WebExpress__ShutdownDelaySeconds: "5"
    volumes: [ "state:/state" ]
    stop_grace_period: 45s
volumes:
  state: {}
```

### Subsystems in a cluster

**Sessions.** A session is serialized to the store once the request that used it is answered, and only when its properties changed or its idle deadline is due for renewal. Property types are stored by name and only recreated when they implement `ISessionProperty`, so a stored name cannot steer the deserializer towards an arbitrary type. A type unknown on the reading instance - a plugin not deployed there - is dropped while the session survives. Session properties must therefore be serializable with `System.Text.Json` (public properties, or `[JsonInclude]`); a property that is not stays on its instance, and the log names its type once. Two requests of one session may run at the same time on different instances - two tabs, a page and its background calls. Before writing, a request takes a short lock on its session, reads what another instance may have written meanwhile and merges both changes three-way against the state it started from: what only one side changed is taken from that side, objects are merged member by member and arrays as sets, so two notifications added at once both survive. Only where both sides changed the same value differently does the later write win. An id the cluster never issued is never adopted, as on a single instance.

**Jobs.** `[JobScope(JobScope.Cluster)]` is the default: most jobs act on shared data and would repeat their effect on every instance. Mark a job `[JobScope(JobScope.Node)]` when it maintains something of the instance itself, such as an in-memory cache or a local file.

**Live messages.** The built-in addresses (`AddressApplication`, `AddressSession`, `AddressDomain` and the collaborative broadcast) describe themselves as an `AddressDescriptor`, which the other instances evaluate against their own clients. A custom `IAddress` reaches other instances by implementing `Describe()`; without it, the message stays on its instance.

**Packages.** Immutable images - the packages baked into the image, one image per release - are the simplest way to run a cluster. Installing packages at runtime works as well, provided `PackagePath` is shared: every change runs under a cluster lock, the catalog is replaced atomically, and the other instances follow at once, or with their next periodic scan if they missed the announcement. Each instance extracts into a directory below the system temp directory, so no instance overwrites assemblies another one has loaded. A settings file shipped with a package is deployed only when the settings directory is writable; a read-only config map is left alone.

**Reverse index.** Each instance keeps its own copy below the system temp directory, and inserts, updates, deletes and clears are replayed on the other copies. A bulk `ReIndex` is not replayed - each instance rebuilds its copy from the primary store on its own. In a cluster the index must therefore be a projection of a primary data store that the application re-indexes from at start; using the index as the only persistence, as a single instance may, does not scale out.

### Store and transport extensions

Shared directory and http are built in. A plugin can supply another store (a database, a key-value server) or transport (a message broker) by implementing `IClusterStore` and `IClusterTransport`. The plugin swaps them in its constructor, which runs when the plugin is registered - before packages are extracted and before the first request is served:

```csharp
public sealed class DatabaseClusterPlugin : IPlugin
{
    private DatabaseClusterPlugin(IComponentHub componentHub)
    {
        var cluster = componentHub.ClusterManager;

        cluster.UseStore(new DatabaseClusterStore("Host=db;Database=webexpress"));   // TryAdd: INSERT … ON CONFLICT DO NOTHING
        cluster.UseTransport(new BrokerClusterTransport("amqp://broker", cluster.NodeId));
    }

    public void Run()
    {
    }

    public void Dispose()
    {
    }
}
```

`IClusterStore.TryAdd` must be atomic across all instances, since job claims and locks rely on it, and an expired entry must behave like an absent one. `IClusterTransport.SendAsync` must not deliver a message back to its sender.

# WebApp template

The `WebExpress.WebApp.dll` package provides a template for creating business applications.

## WebApp page

The template determines the layout of a page. The page is divided into a header, a side area, the page content, and a footer. The individual sections (areas) can be accessed via the class properties. Furthermore, components can bind to these areas and display their contents.

```
╔WebAppPage════════════════════════════════════════════════════════════════════════════╗
║┌Header──────────────────────────────────────────────────────────────────────────────┐║
║│ Icon AppTitle     Link ▼  Link ▼  Link ▼     Create ▼     Search    ?         ⚙ ▼ │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌ToastNotification───────────────────────────────────────────────────────────────────┐║
║│ Notifications                                            ┌PopupNotification─────┐ ×│║
║└──────────────────────────────────────────────────────────│ ┌Notification──────┐ │──┘║
║┌Breadcrumb────────────────────────────────────────────────│ │ Icon Title      ×│ │──┐║
║│ / Site / ...                                             │ │      Description │ │  │║
║└──────────────────────────────────────────────────────────│ └──────────────────┘ │──┘║
║┌Prologue──────────────────────────────────────────────────│ ┌Notification──────┐ │──┐║
║│                                                          │ │ Icon Title      ×│ │  │║
║└──────────────────────────────────────────────────────────│ │      Description │ │──┘║
║┌Sidebar──────────────┐ ┌SearchOptions─────────────────────│ └──────────────────┘ │──┐║
║│                     │░│                                  │ ┌Notification──────┐ │ ×│║
║│                     │░└──────────────────────────────────│ │ Icon Title      ×│ │──┘║
║│                     │░┌Content───────────────────────────│ │      Description │ │──┐║
║│                     │░│                                  │ └──────────────────┘ │  │║
║│                     │░│                                  └──────────────────────┘  │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │<│                                                            │║
║│                     │<│                                                            │║
║│                     │<│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║└─────────────────────┘ └────────────────────────────────────────────────────────────┘║
║┌Footer──────────────────────────────────────────────────────────────────────────────┐║
║│                                                                                    │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Header

The business application header contains buttons and submenus to navigate the application at the top level. The `ApplicationNavigator` refers to other (**WebExpress**) applications. The `AppTitle` contains the name of the application. This comes from the name attribute of the application (see [Application model](#application-model)). The AppNavigation links point to key features of the application. The `QuickCreate` button provides functionality for creating records. In the search field, search queries can be passed to the application. The `Help` button groups the application's help links. The `Notification` button collects all notifications from the application. In the `Avatar` button, the functions of the user account are provided. The `Setting` button contains the functions for configuring the application.

```
                         AppNavigationPreferences
                                 │
                                 │  AppNavigationPrimary
                                 │          │
                                 │          │   AppNavigationSecondary
                                 │          │           │
╔Header══════════════════════════│══════════│═══════════│════════════════════════════:
║┌AppNavigator┐┌AppTitle────┐┌───V──────────V───────────V──────┐┌QuickCreate┐┌Search─:
║│ Icon       ││ WebExpress ││ Link ▼     Link ▼      Link ▼   ││ Create ▼  ││       :
║└──┬─────────┘└────────────┘└─────────────────────────────────┘└──────────┬┘└───────:
╚═┌─┴──────────┐════════════════════════════════════════════════┌──────────┴─┐═══════:
  │ $AppTitle  │                        QuickCreatePreferences →│ Link       │
  ├────────────┤                                                ├────────────┤
  │ Link       │← AppNavigatorPreferences   QuickCreatePrimary →│ Link       │
  ├────────────┤                                                ├────────────┤
  │ Link       │← AppNavigatorPrimary     QuickCreateSecondary →│ Link       │
  ├────────────┤                                                └────────────┘
  │ Link       │← AppNavigatorSecondary
  └────────────┘
                        ┌──────────────┐
                        │ Notification │
                        ├──────────────┤
                        │ Link         │← Notification-
                        ├──────────────┤  Preferences
                        │ Link         │← Notification-
                        ├──────────────┤  Primary
                        │ Link         │← Notification-
                        └─┬────────────┘  Secondary
        :═════════════════│══════════════════════════════════════╗
        :────────┐┌Help─┐┌Notification────────┐┌Avatar────┐┌────┐║
        :        ││  ?  ││                    ││          ││  ▼ │║
        :────────┘└───┬─┘└────────────────────┘└┬─────────┘└──┬─┘║
        :═══════┌─────┴┐══════════════════════┌─┴─────────┐═┌─┴────────┐
                │ Help │                      │ $UserName │ │ Settings │
                ├──────┤                      ├───────────┤ ├──────────┤    
         Help- →│ Link │  ProfilePreferences →│ Link      │ │ Link     │← Settings-
  Preferences   ├──────┤                      ├───────────┤ ├──────────┤  Preferences
         Help- →│ Link │      ProfilePrimary →│ Link      │ │ Link     │← Settings-
      Primary   ├──────┤                      ├───────────┤ ├──────────┤  Primary
         Help- →│ Link │    ProfileSecondary →│ Link      │ │ Link     │← Settings- 
     Secondary  └──────┘                      └───────────┘ └──────────┘  Secondary
```

### Sidebar

The left side area of the application is responsible for the navigation of a thematically related area/function. Links to sub-functions or data sets can be created and displayed here.

```
╔Sidebar══════════════╗
║┌Header─────────────┐║
║│ Icon Link         │║
║└───────────────────┘║
║┌Preferences────────┐║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║└───────────────────┘║
║┌Primary────────────┐║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║└───────────────────┘║
║┌Secondary──────────┐║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║│                   │║
║└───────────────────┘║
╚═════════════════════╝
```

### Content

The content area is used to display records (for example, as a table or list) or to display and edit a record.

```
╔Content═══════════════════════════════════════════════════════════════════════╗
║┌Toolbar─────────────────────────────────────────────────────────────────────┐║
║│                                                                            │║
║└────────────────────────────────────────────────────────────────────────────┘║
║┌Main─────────────────────────────────────────────────────┐┌Property─────────┐║
║│┌Headline───────────────────────────────────────────────┐││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║│└───────────────────────────────────────────────────────┘││                 │║
║│┌Preferences────────────────────────────────────────────┐││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║│└───────────────────────────────────────────────────────┘││                 │║
║│┌Primary────────────────────────────────────────────────┐││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║│└───────────────────────────────────────────────────────┘││                 │║
║│┌Secondary──────────────────────────────────────────────┐││                 │║
║││                                                       │││                 │║
║││                                                       │││                 │║
║│└───────────────────────────────────────────────────────┘││                 │║
║└─────────────────────────────────────────────────────────┘└─────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════╝
```

### Toolbar

The toolbar contains links or buttons with data-independent functions (e.g. switching between lists and table view).

```
╔Toolbar══════════════════════════════════════════════════════════════════╗
║┌Preferences──┐┌Primary────────────────────┐┌Secondary─────────────┐┌───┐║
║│ Link ▼      ││  Link ▼       Link ▼      ││  Link ▼              ││ … │← More
║└─────────────┘└───────────────────────────┘└──────────────────────┘└─┬─┘║
╚═════════════════════════════════════════════════════════════════════┌┴───────────┐
                                                                      │ Options    │
                                                                      ├────────────┤
                                                     MorePreferences →│ Link       │
                                                                      ├────────────┤
                                                         MorePrimary →│ Link       │
                                                                      ├────────────┤
                                                       MoreSecondary →│ Link       │
                                                                      └────────────┘
```


### Headline

The headline displays the title of the displayed data. The title bar also has data-dependent functions and a display of metadata (e.g. creation date, creator).

```
╔Headline═════════════════════════════════════════════════════════════════╗
║┌Prologue┐┌Title─────────┐┌Preference───┐┌Primary──────┐┌Secondary─┐┌───┐║
║│        ││ $Headline    ││             ││             ││          ││ … │← More
║└────────┘└──────────────┘└─────────────┘└─────────────┘└──────────┘└─┬─┘║
║┌Metadata────────────────────────────────────────────────────────────┌┴───────────┐
║│                                                                    │ Options    │
║└────────────────────────────────────────────────────────────────────├────────────┤
╚═══════════════════════════════════════════════════ MorePreferences →│ Link       │
                                                                      ├────────────┤
                                                         MorePrimary →│ Link       │
                                                                      ├────────────┤
                                                       MoreSecondary →│ Link       │
                                                                      └────────────┘
```
### Property

The properties pane is used to display metadata and properties of the displayed data (for example, attachments). 

```
╔Property═══════════╗
║┌Preferences──────┐║
║│                 │║
║│                 │║
║└─────────────────┘║
║┌Primary──────────┐║
║│                 │║
║│                 │║
║│                 │║
║│                 │║
║│                 │║
║│                 │║
║│                 │║
║│                 │║
║└─────────────────┘║
║┌Secondary────────┐║
║│                 │║
║│                 │║
║└─────────────────┘║
╚═══════════════════╝
```

### Notifications

There are three ways to display notifications in web applications. The first way is to display notifications in the `Notification` section of the header. Above all, personalized notifications are displayed here (e.g. new comments on subscribed content). The second way is to display notifications in an area below the header. This is intended for application-wide notifications (e.g. scheduled maintenance windows).

```
╔ToastNotification══════════════════════════════════════════════════════════════╗
║┌Notification─────────────────────────────────────────────────────────────────┐║
║│ Icon Title                                                                 ×│║
║│      Description                                                            │║
║└─────────────────────────────────────────────────────────────────────────────┘║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

The third option is to display notifications in a pop-up dialog. This is intended for the display of results (e.g. successful saving).

```
╔PopupNotification═══════════╗
║┌Notification──────────────┐║
║│ [!] Title               ×│║
║│ Icon Description         │║
║└──────────────────────────┘║
║┌Notification──────────────┐║
║│ [!] Title               ×│║
║│ Icon Description         │║
║└──────────────────────────┘║
║┌Notification──────────────┐║
║│ [!] Title               ×│║
║│ Icon Description         │║
║└──────────────────────────┘║
╚════════════════════════════╝
```

`[!]` is the optional heading icon (`HeadingIcon`), `Icon` the optional picture beside the description.

### SearchOptions

The search options provide a dialog for filtering records.

```
╔SearchOptions═════════════════════════════════════════════════════════════════╗
║                                                                            × ║
║┌Preferences─────────────────────────────────────────────────────────────────┐║
║│                                                                            │║
║└────────────────────────────────────────────────────────────────────────────┘║
║┌Primary─────────────────────────────────────────────────────────────────────┐║
║│                                                                            │║
║└────────────────────────────────────────────────────────────────────────────┘║
║┌Secondary───────────────────────────────────────────────────────────────────┐║
║│                                                                            │║
║└────────────────────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════╝
```

### Footer

The footer is located at the bottom of the web application and usually contains information about the copyright, imprint and version.

```
╔Footer════════════════════════════════════════════════════════════════════════╗
║┌Preferences───┐┌Primary───────────────────────────────────────┐┌Secondary───┐║
║│              ││                                              ││            │║
║└──────────────┘└──────────────────────────────────────────────┘└────────────┘║
╚══════════════════════════════════════════════════════════════════════════════╝
```

## Login Page

The login page is used to authenticate users. 

```
╔WebAppPageLogin═══════════════════════════════════════════════════════════════════════╗
║┌Header──────────────────────────────────────────────────────────────────────────────┐║
║│ Icon AppTitle                                                                      │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌ToastNotification───────────────────────────────────────────────────────────────────┐║
║│ Notifications                                                                     ×│║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌Content─────────────────────────────────────────────────────────────────────────────┐║
║│                                                                                    │║
║│                                                                                    │║
║│                                                                                    │║
║│           ┌LoginForm───────────────────────────────────────────────────┐           │║
║│           │ ┌Header──────────────────────────────────────────────────┐ │           │║
║│           │ │ Sign in to start your session                          │ │           │║
║│           │ └────────────────────────────────────────────────────────┘ │           │║
║│           │ ┌────────────────────────────────────────────────────────┐ │           │║
║│           │ │ Login:                                                 │ │           │║
║│           │ │ ┌────────────────────────────────────────────────────┐ │ │           │║
║│           │ │ │                                                    │ │ │           │║
║│           │ │ └────────────────────────────────────────────────────┘ │ │           │║
║│           │ │ Password:                                              │ │           │║
║│           │ │ ┌────────────────────────────────────────────────────┐ │ │           │║
║│           │ │ │ *********                                          │ │ │           │║
║│           │ │ └────────────────────────────────────────────────────┘ │ │           │║
║│           │ │ ┌───┐                                                  │ │           │║
║│           │ │ │ X │ Remember me                                      │ │           │║
║│           │ │ └───┘                                                  │ │           │║
║│           │ └────────────────────────────────────────────────────────┘ │           │║
║│           │                                                ┌─────────┐ │           │║
║│           │                                                │ Sign in │ │           │║
║│           │                                                └─────────┘ │           │║
║│           └────────────────────────────────────────────────────────────┘           │║
║│                                                                                    │║
║│                                                                                    │║
║│                                                                                    │║
║│                                                                                    │║
║│                                                                                    │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

## Status page

The status pages are displayed in case of errors. This can have different causes. For example, if a requested page was not found.

```
╔WebAppPageStatus══════════════════════════════════════════════════════════════════════╗
║┌Header──────────────────────────────────────────────────────────────────────────────┐║
║│ Icon AppTitle                                                                      │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌ToastNotification───────────────────────────────────────────────────────────────────┐║
║│ Notifications                                                                     ×│║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌Sidebar────────────┐┌Content────────────────────────────────────────────────────────┐║
║│                   ││                                                               │║
║│  ┌StatusCode───┐  ││  ┌StatusTitle──────────────────────────────────────────────┐  │║
║│  │     404     │  ││  │ Oops! Page not found.                                   │  │║
║│  └─────────────┘  ││  └─────────────────────────────────────────────────────────┘  │║
║│                   ││  ┌StatusMessage────────────────────────────────────────────┐  │║
║│  ┌StatusIcon───┐  ││  │ We could not find the page you were looking for.        │  │║
║│  │     /\      │  ││  │ Meanwhile, you may return to dashboard or try using     │  │║
║│  │    /  \     │  ││  │ the search form.                                        │  │║
║│  │   / ▓  \    │  ││  │                                                         │  │║
║│  │  /  o   \   │  ││  │                                                         │  │║
║│  │ /________\  │  ││  │                                                         │  │║
║│  └─────────────┘  ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  │                                                         │  │║
║│                   ││  └─────────────────────────────────────────────────────────┘  │║
║│                   ││                                                               │║
║│                   │└───────────────────────────────────────────────────────────────┘║
║│                   │┌Footer─────────────────────────────────────────────────────────┐║
║│                   ││                                                               │║
║└───────────────────┘└───────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

## Setting page

The template is specially adapted to the settings pages. In particular, the side navigation pane and a tab element are automatically populated from the meta information.

```
╔WebAppPageSetting═════════════════════════════════════════════════════════════════════╗
║┌Header──────────────────────────────────────────────────────────────────────────────┐║
║│ Icon AppTitle     Link ▼  Link ▼  Link ▼      Create ▼      Search   ?         ⚙ ▼ │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
║┌ToastNotification───────────────────────────────────────────────────────────────────┐║
║│ Notifications                                            ┌PopupNotification─────┐ ×│║
║└──────────────────────────────────────────────────────────│ ┌Notification──────┐ │──┘║
║┌Breadcrumb────────────────────────────────────────────────│ │ Icon Title      ×│ │──┐║
║│ Settings: / Site / ...                                   │ │      Description │ │  │║
║└──────────────────────────────────────────────────────────│ └──────────────────┘ │──┘║
║┌Prologue──────────────────────────────────────────────────│ ┌Notification──────┐ │──┐║
║│                                                          │ │ Icon Title      ×│ │  │║
║└──────────────────────────────────────────────────────────│ │      Description │ │──┘║
║┌SettingTab────────────────────────────────────────────────│ └──────────────────┘ │──┐║
║│ SettingCategory A  SettingCategory B  SettingCategory C  │ ┌Notification──────┐ │  │║
║└──────────────────────────────────────────────────────────│ │ Icon Title      ×│ │──┘║
║┌SettingSidebar───────┐ ┌SearchOptions─────────────────────│ │      Description │ │──┐║
║│                     │░│                                  │ └──────────────────┘ │ ×│║
║│ SettingGroup A      │░└──────────────────────────────────└──────────────────────┘──┘║
║│   Link              │░┌Content─────────────────────────────────────────────────────┐║
║│   Link              │░│                                                            │║
║│   Link              │░│                                                            │║
║│ SettingGroup B      │░│                                                            │║
║│   Link              │░│                                                            │║
║│   Link              │░│                                                            │║
║│ SettingGroup C      │<│                                                            │║
║│   Link              │<│                                                            │║
║│                     │<│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║│                     │░│                                                            │║
║└─────────────────────┘ └────────────────────────────────────────────────────────────┘║
║┌Footer──────────────────────────────────────────────────────────────────────────────┐║
║│                                                                                    │║
║└────────────────────────────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### Setting tab

The contents of the `SettingTab` are fed from the `SettingCategory` attributes of the settings pages. For each defined category, a tab element is created and linked to the first element. The `SettingTab` is not displayed if no category or only one category has been defined.

```
╔SettingTab═════════════════════════════════════════════════════════════════════╗
║┌Preferences─────────┐┌Primary────────────┐┌Secondary─────────────────────────┐║
║│ SettingCategory A  ││ SettingCategory B ││SettingCategory C                 │║
║└────────────────────┘└───────────────────┘└──────────────────────────────────┘║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

### Setting sidebar

The settings sidebar groups the different settings thematically. The groups are determined from the `SettingGroup` attributes of the settings pages.

```
╔SettingSidebar═════╗
║┌Preferences──────┐║
║│ SettingGroup A  │║
║│  ┌Preferences─┐ │║
║│  │ Link       │ │║
║│  │ Link       │ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║│  ┌Primary─────┐ │║
║│  │ Link       │ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║│  ┌Secondary───┐ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║└─────────────────┘║
║┌Primary──────────┐║
║│ SettingGroup B  │║
║│  ┌Preferences─┐ │║
║│  │ Link       │ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║│  ┌Primary─────┐ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║│  ┌Secondary───┐ │║
║│  └────────────┘ │║
║└─────────────────┘║
║┌Secondary────────┐║
║│ SettingGroup C  │║
║│  ┌Preferences─┐ │║
║│  └────────────┘ │║
║│  ┌Primary─────┐ │║
║│  │ Link       │ │║
║│  └────────────┘ │║
║│  ┌Secondary───┐ │║
║│  └────────────┘ │║
║└─────────────────┘║
╚═══════════════════╝
```

## Theme model

`WebExpress.WebApp` offers a ready-made layout (e.g. color scheme, fonts, font sizes). This can be adapted to individual needs. The management of the themes is taken over by the `ThemeManager`. An individual theme can be assigned to each application. The configuration of the themes can be done via definition classes or via a settings dialog, which is provided by `WebExpress.WebApp`. The UML diagram below serves to illustrate the relationships and underlying structure:

```
╔WebExpress.Core═══════════════════════════════════════════════════════════════════════╗
║                                                                                      ║
║   ┌────────────────────────────┐                                                     ║
║   │ <<Interface>>              │                   ┌───────────────┐                 ║
║   │ IComponentHub              │                   │ <<Interface>> │                 ║
║   ├────────────────────────────┤ 1                 │ IContext      │                 ║
║   │ ThemeManager:IThemeManager ├───┐               ├───────────────┤                 ║
║   │ …                          │   │               └───────Δ───────┘                 ║
║   └────────────────────────────┘   │                       ¦                         ║
║                                    │                       ¦                         ║
║   ┌───────────────────┐            │    ┌──────────────────┴─────────────────────┐   ║
║   │ <<Interface>>     │            │    │ <<Interface>>                          │   ║
║   │ IComponentManager │            │    │ IThemeContext                          │   ║
║   ├───────────────────┤            │    ├────────────────────────────────────────┤   ║
║   └─────────Δ─────────┘            │    │ PluginContext:IPluginContext           │   ║
║             ¦                      │    │ ApplicationContext:IApplicationContext │   ║
║             ¦                      │    │ Image:IRoute                           │   ║
║             ¦                      │    │ Name:String                            │   ║
║             ¦                      │    │ Description:String                     │   ║
║             ¦                      │    │ ThemeMode:ThemeMode                    │   ║
║             ¦                      │    │ ThemeStyle:IRoute                      │   ║
║             ¦                      │    └──────────────────▲───────────┬─────────┘   ║
║             ¦                      │                     * │         1 │             ║
║             ¦                    1 │                       │           │             ║
║       ┌─────┴──────────────────────▼────────────┐          │           │             ║
║       │ <<Interface>>                           │          │         1 │             ║
║   ┌---┤ IThemeManager                           │          │   ┌───────▼─────────┐   ║
║   ¦   ├─────────────────────────────────────────┤          │   │ <<Enumeration>> │   ║
║   ¦   │ AddTheme:Event                          │          │   │ ThemeMode       │   ║
║   ¦   │ RemoveTheme:Event                       │          │   ├─────────────────┤   ║
║   ¦   ├─────────────────────────────────────────┤ 1        │   │ Light           │   ║
║   ¦   │ Themes:IEnumerable<IThemeContext>       ├──────────┘   │ Dark            │   ║
║   ¦   ├─────────────────────────────────────────┤              └─────────────────┘   ║
║   ¦   │ GetThemes(IApplicationContext,Type):    │                                    ║
║   ¦   │   IEnumerable<IThemeContext>            │ 1                                  ║
║   ¦   │ GetTheme(IThemeContext):ITheme          ├────────────────────┐               ║
║   ¦   └──────────▲──────────────────────────────┘                    │               ║
║   ¦              ¦                                                   │               ║
║   ¦              ¦                     ┌───────────────┐             │               ║
║   ¦              ¦                     │ <<Interface>> │             │               ║
║   ¦              ¦                     │ IComponent    │             │               ║
║   ¦              ¦                     ├───────────────┤             │               ║
║   ¦              ¦                     └───────Δ───────┘             │               ║
║   ¦              ¦                             ¦                     │               ║
║   ¦              ¦                             ¦                     │               ║
║   ¦              ¦                     ┌───────┴───────┐             │               ║
║   ¦              ¦                     │ <<Interface>> │             │               ║
║   ¦              ¦                     │ ITheme        │             │               ║
║   ¦              ¦                     ├───────────────┤             │               ║
║   ¦              ¦                     └───────Δ───────┘             │               ║
║   ¦              ¦                             ¦                     │               ║
╚═══¦══════════════¦═════════════════════════════¦═════════════════════│═══════════════╝
    ¦              ¦                             ¦                     │ 
╔WebExpress.WebApp═¦═════════════════════════════¦═════════════════════│═══════════════╗
║   ¦              ¦                             ¦                     │               ║
║   ¦              ¦                             ¦                     │               ║
║   ¦  ┌───────────┴────────────────────┐        ¦                     │               ║
║   ¦  │ <<Utility>>                    │        ¦                     │               ║
║   ¦  │ ThemeManagerExtensions         │        ¦                     │               ║
║   ¦  ├────────────────────────────────┤        ¦                     │               ║
║   ¦  │ GetWebAppTheme(IThemeContext): │        ¦                     │               ║
║   ¦  │   IThemeWebApp                 │        ¦                     │               ║
║   ¦  └────────────────────────────────┘        ¦                     │               ║
║   ¦                                            ¦                     │               ║
║   ¦                                    ┌───────┴───────┐             │               ║
║   ¦                                    │ <<Interface>> │             │               ║
║   ¦                                    │ IThemeWebApp  │             │               ║
║   ¦                                    ├───────────────┤             │               ║
║   ¦                                    ├───────────────┤             │               ║
║   ¦                                    └───────Δ───────┘             │               ║
║   ¦                                            ¦                     │               ║
║   ¦                                            ¦                     │               ║
║   ¦                                     ┌──────┴──────┐              │               ║
║   ¦                                     │ ThemeWebApp │              │               ║
║   ¦                                     ├─────────────┤              │               ║
║   ¦                                     ├─────────────┤              │               ║
║   ¦                                     └──────Δ──────┘              │               ║
║   ¦                                            │                     │               ║
╚═══¦════════════════════════════════════════════│═════════════════════│═══════════════╝
    ¦                                            │                     │ 
╔MyPlugin════════════════════════════════════════│═════════════════════│═══════════════╗
║   ¦                                            │                     │               ║
║   ¦ create                                ┌────┴────┐ 1              │               ║
║   └---------------------------------------► MyTheme ◄────────────────┘               ║
║                                           ├─────────┤                                ║
║                                           ├─────────┤                                ║
║                                           └─────────┘                                ║
║                                                                                      ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

A theme is defined in a class that implements the `ITheme` interface, allowing it to be seamlessly associated with an application. A theme encompasses not only a color scheme to define properties for various UI elements, such as backgrounds, and text, but also additional attributes that contribute to a cohesive visual and functional design.

The theme may include:

- **Typography:** Font styles, sizes, and weights used across the application.
- **Iconography:** Sets of icons or visual elements tailored to the theme.
- **Spacing and layout:** Definitions for padding, margins, and element alignment to ensure consistent spacing across components.
- **Animations and transitions:** Custom animations or transition effects that enhance the user experience while aligning with the theme's aesthetic.
- **Custom Components:** Predefined styles or templates for frequently used UI components like buttons, input fields, or modals.

Which theme a page uses is decided by the priority list in the next section: an explicit `UseTheme<TTheme>()` first, then the theme the application declares with `[Theme<TTheme>]`, and only without either the first theme registered for the application.

The example below demonstrates how a theme can define not only color properties but also additional elements like typography and animations to create a consistent and rich user experience within the application.

```csharp
[Name("MyTheme")]
[Description("example")]
[Image("/assets/img/mytheme.png")]
[ThemeMode(ThemeMode.Dark)]
[ThemeStyle("/assets/css/mytheme.css")]
public sealed class MyTheme : IThemeWebApp
{
    public static PropertyColorBackground HeaderBackground => 
        new(TypeColorBackground.Dark);
    public static PropertyColorText HeaderTitle => 
        new(TypeColorText.Light);
    public static PropertyColorText HeaderNavigationLink => 
        new(TypeColorText.Light);
    …
}
```

To provide clarity about the metadata specified in the code above, the following table presents the available attributes and their corresponding details:

|Attribute   |Type            |Multiplicity |Optional |Description
|------------|----------------|-------------|---------|---------------------
|Name        |String          |1            |Yes      |The name of the theme that can be displayed in the interface. This can be a key to internationalization.
|Description |String          |1            |Yes      |The description of the theme. This can be a key to internationalization.
|Image       |String          |1            |Yes      |Link to an image that visually represents the theme.
|ThemeMode   |ThemeMode       |1            |Yes      |Indicates the theme mode (e.g., Light or Dark).
|ThemeStyle  |String          |1            |Yes      |Link to a theme CSS style sheet (e.g., material, flat, or skeuomorphic).

### Picking a default per application and overriding it

Each application can declare which theme it ships with via the generic
`[Theme<TTheme>]` attribute on the application class. The application
context surfaces the resolved theme through `IApplicationContext.DefaultTheme`
(lazy lookup against the `ThemeManager`). `VisualTreeControl` picks that
theme automatically; subclasses (e.g. `VisualTreeWebApp`) can override it
on a per-request basis using the generic `UseTheme<TTheme>()` API.

```csharp
// Declare the default
[Theme<MyTheme>]
public sealed class MyApplication : IApplication { … }

// Switch to a user-supplied theme on a specific page
public class MyPage : Page<VisualTreeWebApp>
{
    public override void Process(IRenderContext renderContext, VisualTreeWebApp visualTree)
    {
        // user preference, A/B test, tenant skin, …
        if (preferDark)
        {
            visualTree.UseTheme<MyDarkTheme>();
        }
    }
}
```

The visual tree's theme-selection priority is:

1. The theme passed via `UseTheme<TTheme>()` (typically called from the
   page's `Process` override based on whatever the application stored).
2. The application's declared default (`[Theme<TTheme>]`).
3. The first theme registered for the application (legacy fallback).
4. `null` (no active theme).

The framework does NOT consult cookies, sessions, or identities - persistence
is owned by the application.

### Letting users pick a theme at runtime

Drop a `ControlDataSelectionTheme` onto any page, derive
`RestApiTheme` to plug into the application's own storage, and call
`UseTheme<>()` from the page's `Process` override:

```csharp
// 1. derive RestApiTheme and route its persistence hooks to your store:
[Title("Theme Selector")]
public sealed class ThemeApi : RestApiTheme
{
    protected override string GetActiveThemeId(IQueryContext c, IRequest r)
        => MyStore.Get(r);

    protected override void PersistSelection(string v, IQueryContext c, IRequest r)
        => MyStore.Set(r, v);
}

// 2. wire the selector to it - the control is a standalone dropdown
//    (derives from ControlDropdown), no surrounding form is required:
new ControlDataSelectionTheme("themeSelector")
    .DataService<ThemeApi>();

// 3. tell the visual tree which theme to use - the framework does not
//    consult your store on its own:
public override void Process(IRenderContext ctx, VisualTreeWebApp visualTree)
{
    if (MyStore.Get(ctx.Request) == typeof(LightModeTheme).FullName?.ToLower())
        visualTree.UseTheme<LightModeTheme>();
    base.Process(ctx, visualTree);
}
```

The control is a thin C# wrapper around `webexpress.webapp.DropdownThemeCtrl`
(itself an extension of `webexpress.webui.DropdownCtrl`); see the
JavaScript guide for the REST data contract.

# Example

The classic 'Hello World' application serves as a fundamental starting point for understanding how the essential instructions and components come together to form a complete and functional application. The example below demonstrates the minimal setup required to implement an application using plugins, pages, and controls:

```csharp
using WebExpress.WebCore.WebAttribute;
using WebExpress.WebCore.WebApplication;
using WebExpress.WebCore.WebPlugin;
using WebExpress.WebCore.WebPage;
using WebExpress.WebUI.WebControl;
using WebExpress.WebUI.WebPage;

namespace Sample
{
    [Application<MyApplication>()]
    public sealed class MyPlugin : IPlugin
    {
        public void Run() {}

        public void Dispose() {}
    }

    public sealed class MyApplication : IApplication
    {
        public void Run() {}

        public void Dispose() {}
    }

    public sealed class Index : IPage<VisualTreeControl>
    {
        public void Process(IRenderContext renderContext, VisualTreeControl visualTree)
        {
            var control = new ControlText(){Text = _ => "Hello World!"};

            visualTree.AddContent(control);
        }
    }
}
```

---

**Last updated**: 2026-10-28
