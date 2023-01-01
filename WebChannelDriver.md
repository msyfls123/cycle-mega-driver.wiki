## WebChannelMainDriver<MainToRendererChannels, RendererToMainChannels>

Terms Explanation:
- channel: the unique name by which between main and renderer communicates
- category: webContents category which is specified by webContents$, one category may contain serval webContents

### Source
- rendererSource:
  - select(channel: string) -> msg$
  ```
  {
    sender: WebContents
    category?: string
    payload: Serializable
  }
  ```

### Sink
- mainSink$:
  ```
  {
    webContentsId?: number
    category?: string
    channel: string
    data: Serializable
  }
  ```
- webContents$:
  ```
  {
    webContentsId: number
    category: string
  }
  ```
