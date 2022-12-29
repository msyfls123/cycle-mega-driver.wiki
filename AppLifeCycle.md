## source
- ready$ - [ready](https://www.electronjs.org/docs/latest/api/app#event-ready) event
- beforeQuit$ - [before-quit](https://www.electronjs.org/docs/latest/api/app#event-before-quit) events
- willQuit$ - [will-quit](https://www.electronjs.org/docs/latest/api/app#event-will-quit) events
- quit$ - [quit](https://www.electronjs.org/docs/latest/api/app#event-quit) events. These contain an additional exitCode property.
- activate$ - [activate](https://www.electronjs.org/docs/latest/api/app#event-activate) events
- openFile$ - [open-file](https://www.electronjs.org/docs/latest/api/app#event-open-file-macos) events
- openUrl$ - [open-url](https://www.electronjs.org/docs/latest/api/app#event-open-url-macos) events

## sink
| Property           | Default    | Description                                                                |
|--------------------|------------|----------------------------------------------------------------------------|
|`state`             | `'started'`| Set to `'quitting'` to initiate a quit event, `'exiting'` to force an exit |
|`exitCode`          | 0          | If `state` is set to `'exiting'`, sends this as the exit code              |
|`isQuittingEnabled` | `true`     | If `false`, `before-quit` events will be cancelled                         |