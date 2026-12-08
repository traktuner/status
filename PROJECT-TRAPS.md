# Project traps

- Put a self-hosted service's complete URL in one secret (`url: $SITE_X_URL`). Upptime copies the unresolved config text into public issues, so `https://id.$DOMAIN` published every subdomain label of the old repo. Affects `.upptimerc.yml`.
- Give every site an explicit `icon`. Without it the status page loads the favicon through a favicon service URL that contains the real hostname. Affects `.upptimerc.yml`.
- Point `tcp-ping` at a hostname that is not proxied by Cloudflare. A proxied hostname never opens the UrBackup client port, so the old Backup check stayed down. Affects `SITE_BACKUP_HOST`.
- Check the final URL and a health payload, not a redirect or a login page. Redirect hosts and Cloudflare Access hosts only prove that the edge answers. Affects `.upptimerc.yml`.
- Raise the `?v=N` suffix on every asset URL in `.upptimerc.yml` after changing a file in `assets/`. Cloudflare serves `status.oncloud.at` with `cache-control: max-age=31536000`, so a changed `logo.svg` or icon keeps the old version for a year. Affects `.upptimerc.yml`, `assets/`.
- Give the logo one static SVG file per color scheme and let `assets/oncloud.css` choose the file. A `prefers-color-scheme` rule inside an SVG loaded through `<img>` stayed light on iOS in dark mode, so the Carbon wordmark was almost invisible. Affects `assets/logo.svg`, `assets/logo-dark.svg`, `assets/oncloud.css`.
