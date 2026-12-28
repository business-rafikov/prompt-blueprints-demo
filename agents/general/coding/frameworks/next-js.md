# Next.js

The rules in `coding/frameworks/react` apply too. **MUST:** follow the [documentation](https://nextjs.org/docs) with the *App Router*, above all the guides *Production checklist* and *Data security*.

- Server Components first, `"use client"` as far down as possible.
- Rights are checked at every data access and in every Server Function, not only in the layout or in front of the routes.
- Access to data is in one place marked `server-only`, which returns only the needed fields.
- State for every cached part how long it is valid and what makes it invalid. Personal data never gets into a shared cache.
- Variables with `NEXT_PUBLIC_` are visible to everyone: `environment/environment`, *Web applications*.
