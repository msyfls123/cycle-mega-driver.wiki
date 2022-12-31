## WebChannelMainDriver<MainToRendererChannels, RendererToMainChannels>

Terms Explanation:
- channel: the unique name by which between main and renderer communicates
- category: webContents category which is specified by webContents$, one category contains serval webContents

### Source
- rendererSource:
  - select(channel: string, category?: string) -> msg$
  ```
  {
    sender: WebContents
    payload: Serializable
  }
  ```

### Sink
- mainSink$:
  ```
  {
    webContentsId: number
    channel: string
    data: Serializable
  }
  ```
- webContents$:
  ```
  {
    webContentsId: number
    category: string
    type: Create | Destroy
  }
  ```
