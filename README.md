<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=laircronos&fontSize=50&fontColor=fff&animation=fadeIn&fontAlignY=38&desc=LAIR%20on%20Cronos%20WebSite&descAlignY=60&descSize=14" width="100%"/>

<img src="https://skillicons.dev/icons?i=html,css,js&theme=dark" alt="Tech stack"/>

</div>

# laircronos

Static website for LAIR on Cronos. The [homepage](site/index.html), [roadmap](site/roadmap.html) and [tokenomics](site/tokenomics.html) are hand-authored HTML pages with shared assets.

## Verify and preview the site

Run these commands from the repository root. The [SHA-256 manifest](production.sha256) covers the published HTML, assets and server configuration.

```sh
sha256sum -c production.sha256
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

Open [the local homepage](http://127.0.0.1:8000/) and check the roadmap and tokenomics links. For deployment, publish `site/` as the document root. The checkout already contains the complete site.

## Licensing

Licensing scope and preserved third-party permissions are documented in [LICENSING.md](LICENSING.md). The [0xfunboy Non-Commercial License](LICENSE.md) covers eligible original material only.
