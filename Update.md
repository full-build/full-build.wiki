It is sometimes necessary to keep in sync with others. full-build allows easy synchronization both in term of source or binary references.

To do this, use command:
  fullbuild pull [--src|--bin]

By default, both sources and reference binaries are fetched. But you can be more picky and choose exactly what you want to update (because now, you are a full-build master ninja).

Spoiler: this can lamely fail. It's advised to not have pending changes in your repositories (no check is done before running) otherwise pull could not be possible.