# RV Anveshana & KiranaLang Open-Source Documentation Hub

Root GitHub Pages portal (`https://rvanveshana.github.io/`) unifying documentation, crawler configuration, and sitemaps across the entire KiranaLang open-source ecosystem.

## What This Repository Serves

| File | Purpose |
| :--- | :--- |
| `index.html` | Landing portal with four learning tracks (Language, Desktop & Local AI, Embedded & Pin-Mux, Tooling) and project cards for all 13 public projects |
| `404.html` | Root fallback page linking back to the hub, KiranaLang Docs, Stdlib API, and KiranaDoc |
| `robots.txt` | Origin-wide crawl rules (`Allow: /`, `Disallow: /*/v*/`, `Disallow: /kiranalang/dev/`) and sitemap declarations |
| `sitemap-index.xml` | Master sitemap index aggregating all 14 ecosystem documentation sitemaps |
| `sitemap.xml` | Root portal URL manifest |
| `.nojekyll` | Disables Jekyll preprocessing on GitHub Pages |

## Indexed Documentation Sites

1. **KiranaLang** — [Docs](https://rvanveshana.github.io/kiranalang/) · [Stdlib API](https://rvanveshana.github.io/kiranalang/api/latest/)
2. **KiranaPkg (`kpkg`)** — [Docs](https://rvanveshana.github.io/kiranapkg/latest/)
3. **KiranaEmbedded** — [Docs](https://rvanveshana.github.io/kirana-embedded/latest/)
4. **Kirana VS Code** — [Docs](https://rvanveshana.github.io/kirana-vscode/latest/)
5. **KiranaLint** — [Docs](https://rvanveshana.github.io/kiranalint/latest/)
6. **KiranaDoc** — [Docs](https://rvanveshana.github.io/kiranadoc/latest/)
7. **KiranaReport** — [Docs](https://rvanveshana.github.io/kiranareport/latest/)
8. **kproc** — [GitHub Docs](https://github.com/rvanveshana/kproc#documentation) · [PyPI](https://pypi.org/project/kproc/)
9. **KiranaUI** — [Docs](https://rvanveshana.github.io/kiranaui/latest/)
10. **KiranaDB** — [Docs](https://rvanveshana.github.io/kiranadb/latest/)
11. **KiranaIMG** — [Docs](https://rvanveshana.github.io/kiranaimg/latest/)
12. **KiranaONNX** — [Docs](https://rvanveshana.github.io/kiranaonnx/latest/)
13. **KiranaVec** — [Docs](https://rvanveshana.github.io/kiranavec/latest/)

## Maintaining This Portal

When adding a new public Kirana ecosystem repository:

1. Add a project card in `index.html` linking to its `/latest/` docs route and GitHub repository.
2. Add its `<sitemap>` entry to `sitemap-index.xml`.
3. Add its `Sitemap:` line to `robots.txt`.

---

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) ([Corporate Sponsorship](https://rvanveshana.com/contact/)) · [Support via Razorpay](https://razorpay.me/@ravikiranabyadarahalli)
