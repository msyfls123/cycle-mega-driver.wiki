## Source
```typescript
interface BrowserWindowSource {
  select(e: string) => Observable<{event: e, args: any[], browserWindowId: number}>
  
}
```

## Sinks
```typescript
interface BrowserWindowAction {
  id?: number
  visible?: boolean
  x?: number
  y?: number
  width?: number
  height?: number
}
```

\* You should either provide an `id` in action or specify it with `@cycle/isolate`.