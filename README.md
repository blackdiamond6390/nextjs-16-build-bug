# Next.js 16.0.1 Build Bug Reproduction

This repository demonstrates a critical bug in Next.js 16.0.1 where production builds fail with `TypeError: Cannot read properties of null (reading 'useState'/'useContext')` when using Client Components with React hooks.

## Bug Description

**Issue:** Production builds fail during static page generation
**Affected Versions:** Next.js 16.0.1 (stable) and 16.0.2-canary.3
**Status:** ✅ Dev server works perfectly, ❌ Build fails

## Error Message

```
Error occurred prerendering page "/_global-error"
TypeError: Cannot read properties of null (reading 'useContext')
    at ignore-listed frames {
  digest: '2965603335'
}
Export encountered an error on /_global-error/page: /_global-error, exiting the build.
```

## Reproduction Steps

### 1. Install dependencies

```bash
npm install
```

### 2. Verify dev server works (should work fine)

```bash
npm run dev
```

Visit http://localhost:3000/test - Page loads successfully ✅

### 3. Try production build (will fail)

```bash
npm run build
```

Build fails with the error above ❌

## Minimal Code Example

The bug occurs with this minimal client component (`app/test/page.tsx`):

```typescript
'use client'

export const dynamic = 'force-dynamic'

import { useState } from 'react'

export default function TestPage() {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  )
}
```

## Expected Behavior

- Build should succeed
- `export const dynamic = 'force-dynamic'` should prevent static generation
- Client components should be rendered dynamically at request time

## Actual Behavior

- Build fails with "Cannot read properties of null (reading 'useContext')"
- Even with `dynamic = 'force-dynamic'`, Next.js tries to pre-render pages
- React hooks are `null` during static generation
- Error occurs in Next.js-generated `/_global-error` page

## Environment

```
Operating System:
  Platform: linux
  Arch: x64
Binaries:
  Node: 22.20.0
  npm: 11.6.2
Relevant Packages:
  next: 16.0.1
  react: 19.2.0
  react-dom: 19.2.0
  typescript: 5.9.3
```

## Workarounds Attempted

All of these **FAILED** to fix the issue:

- ✅ Added `export const dynamic = 'force-dynamic'` → No effect
- ✅ Set `output: 'standalone'` in next.config.js → No effect
- ✅ Added `experimental.dynamicIO: true` → No effect
- ✅ Removed all hooks from component → Still fails
- ✅ Used `dynamic()` with `ssr: false` → Turbopack error
- ✅ Cleaned `.next` directory → No effect

## Related Issue

See full bug report with detailed analysis: [Next.js Issues](https://github.com/vercel/next.js/issues)

## Impact

🚫 **Cannot build production bundle**
🚫 **Cannot deploy to production**
✅ Development mode works fine

This completely blocks production deployments for Next.js 16 applications using Client Components with React hooks.

## License

MIT
