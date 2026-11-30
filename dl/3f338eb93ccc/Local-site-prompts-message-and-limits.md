TWO PROMPTS (paste into Claude Code in an empty folder)

1. Build a one-page website for a local business. Client: Harbor Lane Plumbing, a made-up demo plumber in Tampa, Florida (no real business). Mobile first. Sections: hero with a big tap-to-call button, services with prices "from", service area, a quote request form, and opening hours. Do NOT invent reviews, awards or certifications. One index.html file, fast, no frameworks. When it's done, open it in a headless browser, check it at phone and desktop width, and tell me the page weight.

2. Review index.html as the owner of Harbor Lane Plumbing, and list what is wrong, missing or invented (max 8 bullets). Then fix three things in the file. 1) Make every link, button and form field at least 44 px tall on a phone. 2) Add LocalBusiness JSON-LD for a Plumber using only details already on the page. 3) Put a marked TODO comment at every place a real fact must replace a placeholder. Invent nothing. Then re-check at phone and desktop width and tell me the new page weight.

FIRST MESSAGE TO A CLIENT (our template, not tested)

Hi Dave, I build simple websites for plumbers in Tampa. I noticed you don't have one, so I made you a preview of a homepage. Here is the link. If you want it live, it's $500 once, then $50 a month for hosting and changes. If it's not for you, no problem.

COST TABLE (all opened 30 Nov 2026)
Claude Pro (includes Claude Code): $20 a month, or $17 a month billed yearly ($200 up front). claude.com/pricing
Domain (.com): from $11.81. porkbun.com/products/domains (first-year versus renewal price not checked)
Hosting: $0 on the Cloudflare Pages Free plan (500 builds a month, 20,000 files per site, 25 MiB per file). developers.cloudflare.com/pages/platform/limits (commercial-use terms not checked: read them)
Taking payment: 2.9% + 30 cents per US domestic card, no monthly fee. stripe.com/pricing
Google Business Profile: free. google.com/intl/en_uk/business
What others ask (asking prices from companies that sell websites): DotGO lists freelancers at GBP 500-3,000 (about $654-$3,921), agencies GBP 3,000-10,000+ (about $3,921-$13,070), and its own sites from GBP 499 + VAT (about $652) then GBP 45 a month (about $59), at Wise mid-market GBP 1 = $1.307 on 30 Nov 2026. Wix lists designers and developers at $500-$10,000+ per project.

HONEST LIMITS: WHAT CLAUDE CANNOT SUPPLY (check every line before a real client sees the page)
[ ] A real phone number that someone answers (the demo uses a fake 555 number)
[ ] Real prices, and what each includes (Claude invented placeholders and labelled them as demo)
[ ] Real opening hours and the real service area
[ ] A quote form that reaches an inbox or phone someone checks (the demo form sends nothing)
[ ] Any licence or insurance wording the trade requires: ask the client which rules apply (we have not checked any state's rules)
[ ] Real photos and reviews, with permission. Never invented ones
[ ] A privacy notice if the form collects personal data
[ ] The domain registered in the client's name
[ ] A written scope: what is included, how many changes, price, when it is due
[ ] A test on a real phone. We only tested in a headless browser
Not legal advice. Check what your country and your client's trade require.

OUR RUN (30 Nov 2026, Claude Code 2.1.332, made-up client Harbor Lane Plumbing, SAMPLE, no real business)
Run 1, the build prompt: 48 seconds from pressing enter to the answer (clean folder, no extra skills). Page 9,700 bytes, 3,642 gzipped, 1 request, no console errors, no sideways scroll at 390 px. Our own check found 2 links shorter than 44 px.
Run 2, review plus three fixes: 47 seconds. Page 13,435 bytes, 4,710 gzipped. Claude listed the fake number, the form that goes nowhere, invented prices and an invented 'free quote' promise. It added structured data and 11 TODO markers.
