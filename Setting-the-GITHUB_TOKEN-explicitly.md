## Explicit access token injection

Starting with version `1.2.0` users no longer have to provide any GitHub access token to the action. Instead we read the automatically available `github.token` value from the [github context](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context) as mentioned [here](https://docs.github.com/en/actions/security-guides/automatic-token-authentication).

However if users want to provide their own token they may do so by passing a `GITHUB_TOKEN` environment variable:
```
- uses: mukunku/tag-exists-action@v1.6.0
  id: check-tag
  with: 
    tag: 'v1'
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```