<p align="center">
  <a href="https://spawndroid.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./spawndroid-wordmark-dark.png">
      <img alt="Spawndroid" src="./spawndroid-wordmark-light.png" width="300">
    </picture>
  </a>
</p>

<p align="center">
  <b>Real Android devices for every pull request.</b><br>
  Run Appium and WebDriver suites on containerised Android 12 to 16, or drive a live device by hand.
</p>

<p align="center">
  <a href="https://spawndroid.io">Website</a> ·
  <a href="https://docs.spawndroid.io">Docs</a> ·
  <a href="https://spawndroid.io/pricing">Pricing</a> ·
  <a href="https://app.spawndroid.io">Console</a>
</p>

---

### What you get

- **Tests on every pull request.** Connect the GitHub App and each push runs on real Android devices, with a check and a summary on the pull request.
- **A preview device per pull request.** Reviewers open the build on a live device from the PR, no emulator setup.
- **Any CI.** The [`spawndroid` CLI](https://github.com/spawndroid/cli) uploads your build, runs your suite and reports JUnit results from GitHub Actions or anywhere else.

### Get started

```yaml
- uses: spawndroid/cli@v0.3.1
  with:
    api-key: ${{ secrets.SPAWNDROID_API_KEY }}
```

Or from any shell: `npx spawndroid run`. See the [docs](https://docs.spawndroid.io) for the full setup.
