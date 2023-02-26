## IpcMainSource<SourceFromRenderer, SinkToRenderer>

Terms Explanation:
- channel: the unique name by which between main and renderer communicates
- select: use channel to filter renderer sources, return reducer and automatically bind context to its output

### Definition
  ```typescript
  export interface IpcSource<Channel, Data> {
    channel: Channel;
    data: Data;
    event: IpcMainEvent;
    browserWindow?: BrowserWindow;
  }

  export declare type ChannelConfigToWebSink<T extends Obj> = {
    [K in keyof T]: {
        channel: K;
        data: T[K];
    } & IpcScope;
  }[keyof T];

  export declare class IpcMainSource<Source extends Obj, Sink extends Obj> {
    select: <K extends keyof Source>(name: K) => Observable<IpcSource<K, Source[K]>>;
    createSink: (data: OneEvent<Sink>) => ChannelConfigToWebSink<Sink>;
  }
  ```

### Usage
```typescript
function main({ ipc, browser }) {
  const toggle$ = ipc.select('toggle-focus')
  const blur$ = browser.select('blur')
  const browserSink = toggle$.pipe(map(flag => browser.createSink({ focus: flag })))
  const ipcSink = blur$.pipe(map(() => ipc.createSink({ visible: false }))
  return { browser: browserSink, ipc: ipcSink }
})

run(main, { ipc: makeIpcMainDriver(), browser: makeBrowserWindowDriver() })
```
