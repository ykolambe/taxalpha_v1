# Tax Alpha

Tax Alpha is a single-page marketing site for an Indian tax and compliance practice. The page presents GST, income-tax return (ITR), TDS, accounting and bookkeeping, company (MSME / UDYAM) registration, and export-oriented filing, each with a starting price in rupees, and asks the visitor for a mobile number and an optional referral code.

This is an early-stage project from 2022. `package.json` is version `0.1.0`. The footer reads “Copyright © 2022 Tax Alpha Pvt. Ltd.” The git history runs from the initial commit on 21 August 2022 through the last commit on 3 September 2022. Nothing in the repository is newer than that. It is a portfolio snapshot of the site as it stood then, with the behaviour described below.

## What you see on the page

`App` renders one `Home` screen. There is no router and no second page.

1. **Header.** Logo plus the labels Home, Services, FAQ, Notices, and Contact Us. Services opens a CSS dropdown for GST, ITR, TDS, Accounting and Book Keeping, Company Registration, and Export. A hamburger toggles a `responsive` class on the bar. The labels are plain text: they do not route, scroll, or open a page.
2. **Slogan.** “Accurate | Accredited | Affordable”.
3. **Promo carousel.** `react-simple-image-slider` auto-plays three images (a referral photo, a refer-and-earn graphic, and a ₹50-off graphic), with bullets and arrows. The same lead form sits under the slider.
4. **Contact band.** Copy that says to connect for tax filing and tax savings, plus WhatsApp and email images, and the lead form again.
5. **Service accordion.** Heading “We have range of services for your taxation problems”. Six rows expand to show plan cards. At most one row is open. Each card lists what the plan includes, a struck-through previous price, the current price, and a tax or billing note. The same lead form sits at the bottom of an open row.
6. **Testimonials.** The heading on the page is “Testinomials”. The slider underneath repeats the three promo images. There are no written reviews in the source.
7. **Footer.** Column labels (Services, About Us, Terms and Conditions, FAQs, Privacy Policy, Notices, Glossary, News, Contact Us) and the contact line shown on the page: `support@taxalpha.in` and `+91 8959040813`. The labels are not links.

The lead form (`Submit`) has a mobile-number field marked required, an optional referral-code field, and a submit button. The offer line is “Share Your Details Below | Enjoy ₹ 50 off on fees for first time”. Both inputs are fixed to `value=""`, and the button has no submit handler. Typing does not change the fields, and nothing is sent anywhere.

## Service catalog

Prices below are the ones hardcoded in `src/components/data.js` and shown when an accordion row is open. “Was” is the struck-through `oldprice`.

| Area | Plan | Price |
| --- | --- | --- |
| GST | Registration (obtain a GSTIN) | ₹999 (was ₹1,599), inclusive of taxes |
| GST | Nil return (nil GSTR-3B and GSTR-1; no sale, no purchase) | ₹249 per month (was ₹499) |
| GST | Monthly return for a normal dealer (GSTR-1, GSTR-3B, ITC matching) | ₹999 per month (was ₹1,599) |
| GST | Composition scheme (quarterly CMP-08; annual return not included) | ₹749 per quarter (was ₹1,599) |
| GST | GSTR-9 annual return for a normal dealer | ₹4,499 per year (was ₹5,599) |
| GST | Annual return for a composition dealer (GSTR-9A and GSTR-4) | ₹2,999 per year (was ₹3,999) |
| ITR | One salary and one house property | ₹499 per year (was ₹799) |
| ITR | More than one salary and more than one house property | ₹949 per year (was ₹1,499) |
| ITR | Capital gains, plus salary, house property, other sources, exempt income | ₹1,799 per year (was ₹2,499) |
| ITR | Business / professional / freelancer, non-audit, no balance sheet or P&L | ₹1,499 per year (was ₹1,999) |
| ITR | Same, with balance sheet and P&L | ₹1,999 per year (was ₹2,499) |
| ITR | Capital gains plus business / professional, with balance sheet and P&L | ₹2,999 per year (was ₹3,999) |
| Accounting | Accounting and bookkeeping | ₹999 per month (was ₹1,599) |
| TDS | TDS return filing | ₹999 per quarter per return (was ₹1,599) |
| Company | MSME / UDYAM registration | ₹999 (was ₹1,599), inclusive of taxes |
| Export | Return filing for an export-oriented business | ₹2,500 (was ₹3,999), inclusive of taxes |

`Services.js` is a second layout of the same six areas as a card grid (GST and ITR from ₹499, accounting and TDS from ₹999, company registration from ₹999, export from ₹2,500). `Home` imports that component and does not render it. The accordion is the catalog on the page.

## Tech stack

Declared in `client/tax-alpha-v1/package.json` and visible in the source:

- **React 18.2** and **React DOM 18**, started with `ReactDOM.createRoot` in `src/index.js`.
- **Create React App 5** via `react-scripts` 5.0.1 (`start`, `build`, `test`, `eject`). The app has not been ejected.
- **Material UI 5** (`@mui/material`, `@mui/icons-material`, `@mui/styles`) and **Emotion**. `Header.js` imports `TextField` and `ArrowDropDownIcon`. Those components are not placed in the JSX. The bar on the page is custom CSS.
- **react-bootstrap**, used for `Image` on each accordion row.
- **react-simple-image-slider** for the promo and testimonials carousels.
- **Firebase 9.9.3** is a dependency. It is not imported anywhere under `src/`. There is no `initializeApp` call and no Firebase web config in the repo. Hosting is configured anyway: `firebase.json` publishes the `build` directory, and `.firebaserc` sets the default project id to `taxalpha-44c73`. That id is a project name, not an API key.
- **better-react-carousel** and **carousel-react-rcdev** are dependencies. No component imports them.
- **Testing Library** and **web-vitals**, both left from Create React App. `App.test.js` still searches for the text “learn react”, which this page does not render, so the default test fails on that assertion.
- Styling is plain CSS under `src/css/`, one file per section. There is no CSS-in-JS on the rendered page.

## Folder structure

The repository root holds this README. The app is the Create React App in `client/tax-alpha-v1/`.

```
.
├── README.md
└── client/tax-alpha-v1/
    ├── package.json
    ├── package-lock.json
    ├── firebase.json              # Hosting; public directory is "build"
    ├── .firebaserc                # default project id: taxalpha-44c73
    ├── .firebase/                 # Hosting upload cache from a 2022 deploy
    ├── public/                    # index.html (title "Tax Alpha"), icons, manifest
    └── src/
        ├── index.js               # createRoot, StrictMode, reportWebVitals
        ├── App.js                 # renders Home
        ├── App.test.js            # leftover Create React App test
        ├── components/
        │   ├── Home.js            # page composition
        │   ├── Header.js          # top bar
        │   ├── Slogan.js
        │   ├── Info.js            # promo slider + lead form
        │   ├── Ad.js              # contact band + lead form
        │   ├── Submit.js          # mobile + referral fields
        │   ├── Accordian.js       # one-open accordion
        │   ├── AccordionItem.js
        │   ├── ServiceCardsArray.js
        │   ├── ServiceCard.js
        │   ├── CardIncludes.js
        │   ├── data.js            # catalog: copy, prices, and some inline images
        │   ├── Testinomials.js
        │   ├── Footer.js
        │   ├── Services.js            # card grid; imported, not rendered
        │   ├── ServicesAccordians.js  # not imported by the page
        │   ├── images.js              # unused URL list
        │   └── utils/content.js       # unused placeholder accordion copy
        ├── css/                   # Header, Slogan, Info, Ad, Submit, Accordion, cards, Footer, …
        └── *.png, *.jpg, *.svg    # logo, service icons, WhatsApp, email, promo art
```

`data.js` also inlines JPEG and PNG image data for the TDS, company, and export rows. Several promo files (`50off.png`, `referandearn.png`, `referral1.jpg`) are imported in more than one component. `public/manifest.json` still has the Create React App sample name.

`build/` is gitignored. A previous production bundle is not in the tree. `.firebase/hosting.YnVpbGQ.cache` is a filename-and-hash list from a Hosting upload (the cache timestamps fall on 2 September 2022). It does not contain keys.

## How to run

The commands below are the Create React App scripts in `client/tax-alpha-v1/package.json`. From the repository root:

```bash
cd client/tax-alpha-v1
npm install
npm start
```

The dev server is [http://localhost:3000](http://localhost:3000). The page reloads when you edit a file.

```bash
npm test          # CRA test runner; the checked-in test expects "learn react"
npm run build     # production bundle in client/tax-alpha-v1/build
```

`react-scripts` 5.0.1 is the 2022 toolchain this repo was written with. It was used with Node 14 and Node 16. On a current Node release, `npm install` or `npm start` can fail. If it does, run the same commands under Node 16.

Hosting, if you have the Firebase CLI and access to project `taxalpha-44c73`:

```bash
npm run build
npx firebase deploy --only hosting
```

No Firebase web config is committed, and the React code never reads one. Deploying Hosting publishes the static bundle only. There is no backend in this repository to configure.
