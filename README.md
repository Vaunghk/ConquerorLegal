# conqueror-legal

Public hosting for Conqueror's Privacy Policy (App Store Connect requires a
publicly reachable URL).

`index.html` is a copy of `../docs/privacy.html` from the (private) app repo.
**When you edit the policy in the app, copy it here again and push** so the two
stay in sync.

## How it's published
1. Create a **public** GitHub repo named `conqueror-legal`.
2. Put `index.html` in its root.
3. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root** → Save.
4. Public URL: `https://vaunghk.github.io/conqueror-legal/`

Use that URL as the Privacy Policy URL in App Store Connect.
