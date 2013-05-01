# Road Map #
- _v6.0_ 
  - _Extractor library_
  - _uTorrent support for hardlinking._
  - _Initial Scene exceptions - Support for scenes that reverse their filenames_
  - _Better logging for autoprocessTV/Movie_
- _v7.0 _
  - _Move logic to classes._
  - _Simplify and unify things like `category_search` and other complex methods_
  - _Refactor code into whatever architecture is decided on below._
  - _Transcoding support (possibly?)_
  - **More Scene exceptions to handle many different kinds of strange download formats (needs research)**
  - **Remove torrents after some time (process scheduling? cron? daemon?)**
  - **Per-tracker settings**
- _v8.0_
  - **Setup.py installation?**
  - _Headphones support?_
- **v9.0**
  - **Setup.py installation?**
  - **More Scene exceptions to handle many different kinds of strange download formats (needs research)**
  - **Remove torrents after some time (process scheduling? cron? daemon?)**
  - **Per-tracker settings**

# Proposed Code Changes #
`A list of features and other task that need to be done`
- Move logic into classes
- Define clean layers between levels of logic in app
- Reduce code re-use
- Remove dependencies on external libraries
- Have a clear strategy for how to handle incoming arguments/config variables
- Only load the code that we **need** to process an invocation
- Clear separation of processing strategies.  Possibly driver pattern.  See discussion on [#69](https://github.com/clinton-hall/nzbToMedia/issues/69) Other ideas: command pattern.  Adapter factory pattern.

# nzbToMedia Architecture #
`Discussion place for the overall architecture of the code`

## General Workflow ##
![nzbToMedia Workflow](http://yuml.me/7bc97a77)