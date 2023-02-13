Welcome to the cycle-mega-driver wiki!

## Roadmap

- [x] Explicit Main Component Interface

Definitions
```typescript
import { makeBrowserWindowDriver, makeIpcMainDriver, makeApplicationMenuDriver, makeAppLifecyleDriver } from 'cycle-mega-driver/lib/main'
import { type IPCMainConfig, type IPCRendererConfig, type MenuId } from './constants'
import { type PickComponent, type CustomMain } from 'cycle-mega-driver/lib/utils/cyclejs'

export const MAIN_DRIVERS = {
  browser: makeBrowserWindowDriver(),
  ipc: makeIpcMainDriver<IPCMainConfig, IPCRendererConfig>(['visible']),
  menu: makeApplicationMenuDriver<MenuId>(),
  lifecycle: makeAppLifecyleDriver(),
}

type MainDrivers = typeof MAIN_DRIVERS

export type MainComponent = CustomMain<MainDrivers>
export type MatchMain<Options extends {
  SourceKeys: keyof MainDrivers
  SinkKeys?: keyof MainDrivers
  ExtraSources?: unknown
  ExtraSinks?: unknown
}> = PickComponent<MainDrivers, Options>
```
Uses
```typescript
import { type Observable } from 'rxjs'

import { type MatchMain } from './driver'

export const Menu: MatchMain<{
  SourceKeys: 'ipc'
  SinkKeys: 'menu'
  ExtraSources: { browserIds$: Observable<Set<number>> }
  ExtraSinks: unknown
}> = ({ ipc, browserIds$ }) => {
  ...
  // return { menu: new Observable(() => []) }
}
```

- [ ] Unit test
