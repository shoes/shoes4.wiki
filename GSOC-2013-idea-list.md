## SWT backend

* **Polish the layout manager.** Currently, layout works more-or-less as in Shoes 3. There are major and minor differences to iron out. Layout should match the old shoes3 for all of our example apps.

## App packaging

* **Design and implement an app packager for Linux and Windows.** Packaging exists for OS X apps, but we need Windows and Linux packaging to complement the existing OS X app packager. Packaging should be implemented in the [furoshiki gem](https://github.com/shoes/furoshiki), which will be used to package shoes apps, along with all required dependencies, for all major operating systems. This will enable a Shoes app to be packaged as a standalone package for OS X, Linux, and Windows. Users will not have to install any dependencies to run a packaged Shoes app. It may be possible to build upon the work done in [Releasy](https://github.com/Spooner/releasy/). 

## Hackety Hack

* **Build out Shoes 4 support for Hackety Hack.** Check what features hacketyhack (https://github.com/hacketyhack/hacketyhack) requires and implement them as far as possible.