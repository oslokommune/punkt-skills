# Consent

Oslo kommune's cookie banner. It opens automatically on the first visit when the user hasn't given consent, and renders a trigger that reopens the settings later (put it somewhere easy to find, such as the footer). You can also use [Oslo kommune's cookie banner](https://github.com/oslokommune/ukeweb_cookie_banner) directly.

**React:** `PktConsent` · **Elements:** `<pkt-consent>` · **Dark mode:** yes

Consent loads a script and a stylesheet from `cdn.web.oslo.kommune.no`, also when it comes through the footer's `includeConsent`: add that domain to `script-src` and `style-src` ([csp.md](csp.md)).

## Props / Attributes

| Prop (React)        | Attribute (Elements) | Type                               | Default                                   | Description                                              |
| ------------------- | -------------------- | ---------------------------------- | ----------------------------------------- | -------------------------------------------------------- |
| `triggerType`       | `triggerType`        | `"button"` \| `"link"` \| `"icon"` | `"button"`                                | Element that reopens the settings. Footer uses `"footerlink"` internally |
| `triggerText`       | `triggerText`        | string                             | `"Innstillinger for informasjonskapsler"` | Trigger text. The default follows `i18nLanguage`         |
| `i18nLanguage`      | `i18nLanguage`       | `"nb"` \| `"en"`                   | `"nb"`                                    | Language of the dialog and the default trigger text      |
| `googleAnalyticsId` | `googleAnalyticsId`  | string                             | —                                         | Google Analytics or Google Tag Manager id                |
| `hotjarId`          | `hotjarId`           | string                             | —                                         | Hotjar id                                                |
| `cookieDomain`      | `cookieDomain`       | string                             | —                                         | Cookie domain                                            |
| `cookieSecure`      | `cookieSecure`       | string                             | —                                         | Set cookies as secure (HTTPS only)                       |
| `cookieExpiryDays`  | `cookieExpiryDays`   | string                             | —                                         | Days before the cookies expire                           |
| `devMode`           | `devMode`            | boolean                            | `false`                                   | Dev mode for testing the consent settings                |

## Events

| Event (React)     | Event (Elements) | Description                           |
| ----------------- | ---------------- | ------------------------------------- |
| `onToggleConsent` | `toggle-consent` | The user saved or changed the consent |

## Example

```jsx
<PktConsent googleAnalyticsId="G-XXXXXXXXXX" triggerType="link" onToggleConsent={(e) => applyConsent(e.detail)} />
```

```html
<pkt-consent googleAnalyticsId="G-XXXXXXXXXX" triggerType="link"></pkt-consent>
```
