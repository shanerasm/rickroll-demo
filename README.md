# rickroll-demo

Every push to `main` runs [rickroll-action](https://github.com/shanerasm/rickroll-action)
at chaos 1 with real runner audio. Open the latest workflow run and watch the log
get rolled, then download the artifact and run `open_me.sh` inside it.

```yaml
- uses: shanerasm/rickroll-action@v1
  with:
    chaos_level: "1"
    audio: "1"
```

That's the whole outside-world quickstart. For the LAN blast (chaos 3), point
`lan_host` at anything ssh-reachable: a VPS, a Pi, a cloud box. Your home LAN
needs a tailnet hop; see the action's README.
