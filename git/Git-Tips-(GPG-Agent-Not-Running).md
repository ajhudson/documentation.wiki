# GPG Agent Not Running

I got this error:

```
gpg: can't connect to the gpg-agent: IPC connect call failed

gpg: keydb_search failed: No agent running
```

Use this: `gpg-connect-agent reloadagent /bye`
