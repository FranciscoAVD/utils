```typescript
type TryCatchResult_T<T> =
  | { data: T; error: null }
  | { data: null; error: Error };

async function tryCatch<T>(
  fn: Promise<T>,
): Promise<TryCatchResult_T<T>> {
  try {
    const res = await fn;
    return { data: res, error: null };
  } catch (err) {
    return {
      data: null,
      error: err instanceof Error ? err : new Error(String(err)),
    };
  }
}
```
