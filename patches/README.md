# Transport only

`que-unified-apple-redesign.patch` is a full redesign of the `mwatterson1991/que`
app (Apple-style dark UI, tabs, new icon), generated in a session that could not
push to that repo. It is parked here so a session on `que` can fetch it.

In a checkout of `que`, on `main`:

```
git checkout -b redesign main
curl -L -o redesign.patch https://raw.githubusercontent.com/mwatterson1991/morningque-site/claude/alarm-dark-mode-redesign-fv969h/patches/que-unified-apple-redesign.patch
git apply --index --binary redesign.patch
npm install
npm run typecheck
git commit -am "Unify UI on Apple dark design system; tabs; new icon"
git push -u origin redesign
eas build --platform ios --profile preview
```

Delete this folder (or the whole branch) once the patch has landed in `que`.
