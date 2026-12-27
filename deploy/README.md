# Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`:

1. The image is type-checked and built on an arm64 runner, then pushed to `ghcr.io/j4ck3/muddra-web` as `:latest` and `:<commit sha>`.
2. The `deploy` job connects to the web host over SSH and sends the commit sha, plus the job's own GitHub token on stdin. The deploy key can only run `deploy.sh`, which fetches `compose.prod.yml` and the image for that commit and starts them.
3. If the new containers don't become healthy within 90 seconds, `deploy.sh` restores the previous version and the job fails.

Changes to Markdown files alone don't trigger a deploy.

## Rollback

Revert the commit and push. For something faster, open an earlier run in GitHub Actions and re-run its `deploy` job.

## Host setup (already done)

- `/home/ubuntu/c/hemsida-pappas/deploy.sh` is a copy of `deploy.sh`. It is not updated by a deploy, so copy it over after changing it here.
- `/home/ubuntu/c/hemsida-pappas/.env` holds the mail settings (`SmtpSettings__*`).
- `compose.yml` in that folder is overwritten by each deploy. Change `compose.prod.yml` here instead.
- `authorized_keys` has the CI key with `restrict,command="/home/ubuntu/c/hemsida-pappas/deploy.sh"`.
- Repository secrets: `DEPLOY_SSH_KEY`, `DEPLOY_HOST`, `DEPLOY_KNOWN_HOSTS`.
