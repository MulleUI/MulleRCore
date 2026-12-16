### 0.2.1







* README now shows how to add MulleRCore as a cmake subproject via FetchContent, replacing the old clib instructions
* add note that MulleObjC is no longer a direct dependency and is now available transitively through MulleUIApplication



* MulleRCore no longer lists MulleObjC as a direct dependency
* README add/install instructions rewritten around `mulle-sde add` and clib
* source files now carry explicit BSD-style license headers



* AGENTS.md rewritten as a situation-to-command reference with hard rules, verification guidance, and C/mulle-objc style notes
* add howto corpus manifest (asset/howto/BRAIN.md, TOC.md) for MulleRCore

## 0.2.0







feature: add robust `add_subdirectory` and `find_package` consumption support

* `add_subdirectory` consumers now inherit include directories, dependency targets and build ordering, so a plain `target_link_libraries(` app PRIVATE MulleRCore) suffices
* installed `find_package(MulleRCore)` config resolves and re-exports dependencies by name, so consumers no longer get undefined symbols from unresolved dependencies
* force-link whole-archive requirement is propagated to consumers via an exported interface wrapper (cmake 3.24+)
* add `USE_DEPENDENCY_DIR` option; automatically disabled for `add_subdirectory` builds so no SDK/dependency directory is searched
* stage-2 library sources now inherit dependency usage requirements and wait for staged headers
* Windows executables embed a UTF-8 activeCodePage manifest by default


## 0.1.0




feature: add window style-mask helper and migrate demos to UIApplication run loop

* new +[RCoreOSWindow effectiveWindowStyleMask:graphicsHints:] class method for window style handling
* demo apps now run windows via [UIApplication sharedInstance] and [app runWindow:] instead of the UIApplicationRunWindow() function


### 0.0.1

Various small improvements
