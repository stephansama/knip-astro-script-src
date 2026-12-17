# knip: Astro `<script src>` reproduction

Knip's Astro compiler doesn't follow `<script src="...">` in `.astro` files, so modules loaded that way are reported as unused files.

## Steps

```sh
npm install
npx knip
```

## Actual

```
Unused files (2)
src/scripts/aliased.ts
src/scripts/relative.ts
```

## Expected

No unused files. [`src/pages/index.astro`](src/pages/index.astro) loads all three scripts:

```astro
<script src="../scripts/relative.ts"></script>
<script src="@/scripts/aliased.ts"></script>
<script>
	import "../scripts/inline.ts";
</script>
```

Astro bundles all three the same way. `npm run build` inlines all three `console.log` calls into `dist/index.html`. Knip only finds `inline.ts`.

## Versions

- knip 6.56.2
- astro 7.5.2
