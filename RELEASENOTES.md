### 0.2.2


* Skip dependency resolution when ``LINK_PHASE`` is off, so a parallel multi-phase craft no longer aborts with `"MULLE__FOO__LIBRARY` was not found" before dependency libraries exist
* Clear ``LIBRARY_COMPILE_TARGET`` and ``LIBRARY_LINK_TARGET`` for header-only (INTERFACE) libraries, so callers can distinguish them and avoid personalizing a nonexistent target




* Point mulle-sde links in README to https://mulle-sde.github.io/
* Rename the "Legacy Installation" section to "Manual Installation"



* update AGENTS.md with a situation-to-command map, coding conventions and build/memory rules
* point generated add/install documentation at the new mulle-sde website

### 0.2.1


* Skip dependency resolution when ``LINK_PHASE`` is off, so a parallel multi-phase craft no longer aborts with `"MULLE__FOO__LIBRARY` was not found" before dependency libraries exist
* Clear ``LIBRARY_COMPILE_TARGET`` and ``LIBRARY_LINK_TARGET`` for header-only (INTERFACE) libraries, so callers can distinguish them and avoid personalizing a nonexistent target




* Point mulle-sde links in README to https://mulle-sde.github.io/
* Rename the "Legacy Installation" section to "Manual Installation"



* update AGENTS.md with a situation-to-command map, coding conventions and build/memory rules
* point generated add/install documentation at the new mulle-sde website

## 0.2.0




feature: support consuming mulle-atexit via CMake `add_subdirectory`

* CMake consumers can now `add_subdirectory` the project and link against the library target; dependencies resolve to CMake targets before falling back to `find_library`
* the object library now inherits include/usage requirements and build order from dependency targets
* dependency targets are exported transitively via INTERFACE so a single `target_link_libraries` works for consumers
* with multi-reflect enabled, only the active reflect header tree is included at build time



* add BSD license headers to all previously unlicensed source files
* fix copyright year to 2019 in the public header
* reorganize API documentation into asset/dox/api/toc/

* add BSD license headers to all previously unlicensed source files
* fix copyright year to 2019 in the public header
* reorganize API documentation into asset/dox/api/toc/
