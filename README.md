# Liber Loagaeth: legal

The privacy notice, terms of use and disclaimers for the Liber Loagaeth iOS
app, published here so the App Store listing has a public URL to point at.

`index.html` is generated. Do not edit it by hand. It is built from
`mobile/src/data/legal.ts` in the app repository, which is the same file the
app itself reads, so the page and the app cannot drift apart.

To regenerate after changing the text:

    cd mobile
    npm run legal -- /path/to/this/repo/index.html

Then commit and push. Raising `TERMS_VERSION` in `mobile/src/lib/consent.ts`
brings the terms back in front of everyone who already accepted them, which is
what you want whenever a change actually matters to a reader.
