# PawTrail privacy policy

The PawTrail privacy policy, served by GitHub Pages at https://qubemobile.github.io/pawtrail-privacy-policy/.

This address is used in three places, so keep it stable:
- `PawTrailGame.PrivacyPolicyUrl` in the game (Settings → Privacy policy);
- the Play Console store listing;
- the AdMob GDPR message.

The site is plain HTML (`.nojekyll` turns off Jekyll).

## update.json

The game (1.0.7 and later) reads https://qubemobile.github.io/pawtrail-privacy-policy/update.json at launch:

```json
{"minVersionCode": 10007}
```

A build whose versionCode is below `minVersionCode` shows a required update that cannot be dismissed (Google Play's
immediate update, or the store listing). Raise it only after the newer version is live for everyone on Play.
A missing or unreadable file, no connection, or a value more than 100 above the installed versionCode never blocks.
GitHub Pages caches for about 10 minutes, so a change reaches players a little after the push.

## Publishing

In the repository's Settings → Pages, choose "Deploy from a branch", `main`, `/ (root)`.
