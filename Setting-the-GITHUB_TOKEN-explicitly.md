## Explicit access token injection

Starting with version `1.2.0` users no longer have to provide any GitHub access token to the action. Instead we read the automatically available `github.token` value from the [github context](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context) as mentioned [here](https://docs.github.com/en/actions/security-guides/automatic-token-authentication).

However if users still want to provide their own token there are two ways to do so.

### 1. Use the `GITHUB_TOKEN` environment variable
This is the old school way of passing your access token. You can use the automatically available `${{ secrets.GITHUB_TOKEN }}` secret or provide your own.
```
- uses: mukunku/tag-exists-action@v1.5.0
  id: check-tag
  with: 
    tag: 'v1'
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 2. Use the hidden `github_token` action parameter
Our [action.yml](https://github.com/mukunku/tag-exists-action/blob/master/action.yml) defines an input parameter named `github_token` that we don't mention in the readme. It's possible to also provide your access token via this parameter.
```
- uses: mukunku/tag-exists-action@v1.5.0
  id: check-tag
  with: 
    tag: 'v1'
    github_token: ${{ secrets.GITHUB_TOKEN }}
```
***

**Note**: If both options are used the environment variable will take precedence.