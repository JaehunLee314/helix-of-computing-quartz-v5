## Build a static website

```
npx quartz build --serve
```

## Push to GitHub Repo

```
npx quartz sync
```

## Publish to Cloudflare Pages

- Remove `quartz-themes` from `quartz.config.yaml` and reinstall plugins using `npx quartz plugin install --from-config`.
- Use `git fetch --unshallow && npx quartz plugin install && npx quartz build` as a build command.
- Follow the instructions in [Hosting](https://quartz.jzhao.xyz/hosting#cloudflare-pages).