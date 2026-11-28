# pay.martinluzak.sk

Jednoduchá statická stránka na donate (Stripe, PayPal).

## Úprava odkazov

Odkazy v `index.html`:

- `https://buy.stripe.com/fZu00k2hW7rG3Iz6Xz7bW03` (Stripe Dashboard → Payment Links → „Let customers choose what to pay“)
- `https://www.paypal.biz/lmartinl`

## Nedohľadateľnosť

- `<meta name="robots" content="noindex, nofollow">` v HTML
- hlavička `X-Robots-Tag: noindex` pre všetky súbory (`vercel.json`)
- zámerne **bez** `robots.txt` s `Disallow` – vyhľadávač musí stránku načítať, aby videl `noindex`
- stránka nie je v sitemap ani odkazovaná z martinluzak.sk

## Deploy (Vercel)

1. Vercel → Add New Project → importuj repo `pay` (Framework: Other, bez build príkazu)
2. Settings → Domains → pridaj `pay.martinluzak.sk`
3. DNS u registrátora: `CNAME pay → cname.vercel-dns.com`
