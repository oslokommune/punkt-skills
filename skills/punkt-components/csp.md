# Content Security Policy (CSP)

Punkt loads fonts, scripts and animations from `https://punkt-cdn.oslo.kommune.no/` and icons from `https://cdn.ikoner.oslo.kommune.no/`. An app with a Content Security Policy must allow both, with npm and CDN setups alike. Always tell the user to configure this when setting up Punkt.

## Steps

1. Add the base policy below.
2. Add the rows from [Components that need a second domain](#components-that-need-a-second-domain) for each of those components you use.
3. If you set your own icon `path`, animation path or `dataUrl`, allow that URL instead of the Punkt one.
4. Verify (see [Verify](#verify)).

## Base policy

```
Content-Security-Policy:
  default-src 'self';
  font-src 'self' https://punkt-cdn.oslo.kommune.no/;
  img-src 'self' https://punkt-cdn.oslo.kommune.no/ blob:;
  script-src 'self' https://punkt-cdn.oslo.kommune.no/;
  style-src 'self' 'unsafe-inline' https://punkt-cdn.oslo.kommune.no/;
  connect-src 'self' https://punkt-cdn.oslo.kommune.no/ https://cdn.ikoner.oslo.kommune.no/;
```

- Icons are fetched with `fetch()`, so the icon domain belongs in `connect-src`. Without it no icons show.
- `blob:` in `img-src` lets File Upload preview local images. Keep `blob:` out of `script-src`.
- Punkt needs `'unsafe-inline'` in `style-src` because of SVG styling and some web component features. CSP nonces are the alternative, but need server-side setup.

## Components that need a second domain

These reach `https://cdn.web.oslo.kommune.no/`, a different domain from the one above:

| Component                                                | Add                                                                         | Why                                       |
| -------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------- |
| Global header, footer, header menu                       | `connect-src https://cdn.web.oslo.kommune.no/`                              | Fetches the shared header/footer payload  |
| Consent, and footer with `includeConsent`                | `script-src https://cdn.web.oslo.kommune.no/` and `style-src` the same      | Loads a script and a stylesheet           |
| Global header search, if you use `form-action`           | `form-action https://www.oslo.kommune.no/`                                  | Submits a `GET` form to the search target |

The header, footer and header menu share one endpoint, so one `connect-src` entry covers all three.

If you can't allow the endpoint, fetch the payload on the server and pass it as `data`: the browser then never contacts it. Otherwise drop the global footer with `skipGlobal`, or use the service header instead of the global one.

## Verify

CSP errors are easy to miss: the footer hides its global band silently when the fetch fails. After deploying the policy, load a page that uses every Punkt component you have and check:

- The browser console shows no CSP violation reports.
- Icons render, and Oslo Sans is the font.
- The global header menu and the footer's blue band appear. Listen to `onDataError` / `data-error` to catch a failed fetch.
- With File Upload thumbnails, a picked image shows its preview.
