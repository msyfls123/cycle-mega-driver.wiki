## WebChannelMainDriver<MainToRendererChannels, RendererToMainChannels>

Terms Explanation:
- channel: the unique name by which between main and renderer communicates
- select: use channel to filter renderer sources, return reducer and automatically bind context to its output

### Source
- rendererSource:
  - select(channel: string) => `Reducer`: (msg$) => result$
  
  ```typescript
  interface msg {
    sender: WebContents
    payload: Serializable
  }
  interface result {
    data: Serializable
    broadcast?: boolean
  }
  ```

### Sink
- mainSink$:
  ```typescript
  interface result {
    webContentsId?: number
    channel: string
    data: Serializable
  }
  ```

### Helpers
- combineWebChannelReducers(...reducers: `Reducer`[]) => (rendererSource) => mainSink$
