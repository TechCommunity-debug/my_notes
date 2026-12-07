# Angular

## Your Angular app is running slow. How to make Angular app fast?

- Depends on what is causing the delay.

**Solutions:**

- Caching (memoization) {storing redundant function call response in cache and returning it}.
- Pre-fetch certain HTTP responses.
- Async requests.
- Pagination.
- Lazy loading.
- Multi-threading: (many threads to fetch data in parallel). (>> \*not for Angular).
- changeDetection: `ChangeDetectionStrategy.OnPush`.
