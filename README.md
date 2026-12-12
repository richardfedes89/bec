# BEC – microsite loader fallback

`js/micro-loader.js` is an automatic copy of
`https://d39ion77s0ucuz.cloudfront.net/in-microsite/loader.js`,
refreshed every 6 hours by `.github/workflows/sync-micro-loader.yml`.

It is loaded from GTM on my.bestexpatscover.com only when the CloudFront copy fails:

https://cdn.jsdelivr.net/gh/richardfedes89/bec@main/js/micro-loader.js
