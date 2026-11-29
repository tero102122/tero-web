# Tero Games website

Plain HTML/CSS, no build step. Push it to GitHub and turn on **Settings → Pages → Deploy from branch (main, / root)**.

```
index.html                         Tero Games home (all games)
tero/index.html                    Tero
tero/privacy/                      Tero privacy policy
tero/support/                      Tero support page (the App Store "Support URL")
terrifico/index.html               Terrifico
terrifico/privacy/                 Terrifico privacy policy
terrifico/support/                 Terrifico support page (the App Store "Support URL")
rico-safari-salon/index.html       Rico's Safari Salon
rico-safari-salon/privacy/         Rico's Safari Salon privacy policy
rico-safari-salon/support/         Rico's Safari Salon support page (the App Store "Support URL")
app-ads.txt                        AdMob seller file
CNAME                              Custom domain for GitHub Pages (teroteroterotero.com)
```

## Adding store links

Each game page has two buttons (Google Play, App Store) marked with an HTML comment:

```html
<!-- Paste the Google Play URL in href (replace "#") -->
<a class="store" href="#" data-store="google-play" ...>
```

While `href="#"` the button is dimmed with a "Coming soon" badge. Put the real URL in `href` and it turns
into a normal working button. No other change is needed. To drop a store, delete its `<a class="store">` block.

## Privacy policy URLs (for Play Console)

The site is served at **https://teroteroterotero.com** (custom domain set in Settings → Pages; the `CNAME`
file holds it, DNS is on Cloudflare).

| Game | Privacy policy | Support |
|---|---|---|
| Tero | `https://teroteroterotero.com/tero/privacy/` | `https://teroteroterotero.com/tero/support/` |
| Terrifico | `https://teroteroterotero.com/terrifico/privacy/` | `https://teroteroterotero.com/terrifico/support/` |
| Rico's Safari Salon | `https://teroteroterotero.com/rico-safari-salon/privacy/` | `https://teroteroterotero.com/rico-safari-salon/support/` |

Set the store listings' developer website to `https://teroteroterotero.com` so AdMob finds
`https://teroteroterotero.com/app-ads.txt`.

The policies are copies of the ones in each game folder. If you edit a policy, update both copies.
