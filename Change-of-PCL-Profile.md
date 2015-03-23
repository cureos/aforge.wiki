As of commit [a81e229](https://github.com/cureos/aforge/commit/a81e22978465ed6a3a0de76238935b7cf07b73ac) on March 18, 2015, *Portable AForge* uses Portable Class Library Profile 111, which means that the following targets are supported from now on:

* .NET Framework 4.5 (net45) and later
* Windows 8 (netcore45) and later
* Windows Phone 8.1 (wpa81) and later
* Xamarin Android (MonoAndroid1)
* Xamarin iOS Classic API (MonoTouch1)
* Xamarin iOS Unified API (Xamarin.iOS10)

Windows Phone 8 Silverlight support has been deprecated to facilitate continued development for the other targets. One apparent example is that WP8 Silverlight does not officially support `unsafe` code. The *Portable AForge* libraries containing `unsafe` code have been successfully built, but error messages stating that not all targets support `unsafe` have been displayed. It is likely that even the ability to build `unsafe` libraries for WP8 Silverlight will be disabled in the near future.

It is still possible to develop Windows Phone 8.0/8.1 Silverlight applications, but in order to do so it is necessary to download older *AForge* packages (version 2.2.5.50205 for *AForge.Core*  and version 2.2.5.50204 for the remaining *AForge* packages) from NuGet via the Package Manager Console. For example:

    PM> Install-Package portable.aforge.core -Version 2.2.5.50205
    PM> Install-Package portable.aforge.imaging -Version 2.2.5.50204