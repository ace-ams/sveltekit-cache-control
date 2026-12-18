# SvelteKit Cache Control

A simple way to add control caching in your SvelteKit project.

> Moved from `@born05/sveltekit-cache-control`. From 1.6.0 on, the package is published as
> `@ace-ams/sveltekit-cache-control`; the old name gets no new releases. To switch, replace the
> dependency and change the import path, the API is the same.

Install:

```
npm i -D @ace-ams/sveltekit-cache-control
```

Example usage:

```ts
import { sequence } from '@sveltejs/kit/hooks';
import type { Handle } from '@sveltejs/kit';
import { env } from '$env/dynamic/private';
import { cacheControlHandle } from '@ace-ams/sveltekit-cache-control';

const svelteHandle: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);

  return response;
};

export const handle = sequence(
  cacheControlHandle(env.REDIS_URL, { etagCacheKey: 'some-etag' }),
  svelteHandle,
);
```
