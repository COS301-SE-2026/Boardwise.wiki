# Boardwise PWA: Research, Implementation, and Publishing Plan

## Document purpose

This page records the research, technical decision, implementation work, validation, limitations, and publishing plan for the Boardwise Progressive Web App (PWA). It is intended to provide the team with enough context to review the decision and continue the work without relying on information held by one developer.

**Project area:** Frontend / mobile experience  
**Implementation branch:** `fe/task/pwa-mobile-installation`  
**Status:** Browser installation implemented and locally validated; production deployment and store packaging remain future work.

## Executive summary

Boardwise was already a responsive Nuxt web application, so the most practical way to provide an installable desktop and mobile experience was to enhance the existing frontend as a PWA rather than create and maintain separate native applications.

The investigation concluded that Boardwise should use a phased approach:

1. Make the existing web application installable and reliable as a browser-delivered PWA.
2. Deploy it to the production HTTPS domain with the correct production API and WebSocket configuration.
3. Validate the public application with browser tooling and PWABuilder.
4. Package the same public PWA for selected application stores only after production readiness is confirmed.

The current implementation adds a web app manifest, application icons, a generated service worker, install and update experiences, offline messaging, mobile navigation, a fixed-origin local preview, and mobile browser tests. It has been installed and launched successfully as a standalone Windows application. Some server-dependent features still require backend and environment work before release; those limitations are documented below.

## Research question

The research focused on the following question:

> How can Boardwise provide an installable mobile and desktop application experience while retaining its existing Nuxt codebase and leaving a practical route to application-store publication?

The investigation considered four approaches.

| Option | Advantages | Disadvantages | Conclusion |
|---|---|---|---|
| Responsive website only | No additional packaging or install workflow | No app-style installation, weaker re-engagement, limited offline behavior | Insufficient for the issue requirements |
| Separate native Android and iOS apps | Maximum platform-specific control | New codebases, duplicated features, higher testing and maintenance cost | Not justified for the current project stage |
| Browser-installable PWA | Reuses the Nuxt application, installable, supports caching and standalone display | Platform capabilities and install UX differ by browser | Best immediate solution |
| PWA plus later store packages | Retains one web codebase and creates a route to Microsoft, Google Play, and Apple distribution | Store accounts, metadata, review, signing, and platform testing are still required | Recommended phased solution |

## Research findings

### 1. A PWA is still a web application

A Progressive Web App uses normal web technologies but can provide an experience closer to a platform application. It is served from the web, can be linked and updated like a website, and may also be installed with its own icon and standalone window.

This was important for Boardwise because the product already had a working Nuxt/Vue frontend. PWA enhancement could therefore be added without replacing the existing routing, components, services, authentication, or API integration.

### 2. Installability depends on the manifest, a secure origin, and browser criteria

The research identified the following baseline requirements:

- A web app manifest that describes the application.
- Application name and short name.
- A start URL and an appropriate display mode, such as `standalone`.
- Icons in suitable sizes, including 192 × 192 and 512 × 512 pixels for Chromium-based installation checks.
- A secure public HTTPS origin. Localhost is treated as secure for development.
- A service worker and/or other browser-specific installability conditions where required.

Browsers do not all present installation in the same way. Chromium browsers may expose an install event that can support a custom prompt. iOS does not support that custom event, so users normally install through Safari's Share menu and **Add to Home Screen**.

### 3. Service workers enable the app shell and update lifecycle

A service worker can intercept requests and cache selected resources. This enables faster repeat loads and makes an offline application shell possible. It does not automatically make all Boardwise features work offline.

Features that require fresh server data—authentication, chats, uploads, marketplace requests, profile changes, and searches—still require a network connection unless each feature is given a deliberate data synchronization strategy. The implementation therefore uses honest offline messaging rather than claiming complete offline functionality.

### 4. Installation does not change the application's origin

An installed PWA continues to use the origin from which it was installed. For example, the local production preview remains `http://localhost:4173` after installation. This matters because:

- the backend must allow the frontend origin in CORS configuration;
- STOMP/WebSocket configuration may have a separate allowed-origin list;
- the production frontend must be built with production API URLs;
- production HTTP requests and WebSocket connections must use HTTPS and WSS where applicable.

Installing the PWA does not package or host the Java backend, MongoDB, scraper service, or AI gateway. Those services remain independently deployed infrastructure.

### 5. PWABuilder packages a public PWA; it does not replace deployment

PWABuilder can validate a PWA and generate packages for Microsoft Store, Google Play, and the Apple App Store. Its documented prerequisites include:

- a publicly available URL;
- a complete web manifest; and
- HTTPS.

The packaging flow begins by submitting the public URL, reviewing the scorecard and action items, selecting **Package for stores**, supplying platform metadata, and downloading the generated package.

Application-store publication also requires the appropriate developer account, store listing information, legal/privacy information, screenshots, signing, platform testing, and review. These steps should happen only after the production web PWA is stable.

## Decision and rationale

The selected approach is **PWA first, optional store packages second**.

This conclusion was reached because it:

- reuses the existing Nuxt frontend and team skills;
- provides an installable desktop and mobile experience;
- avoids maintaining separate native implementations of the same features;
- supports an offline shell and controlled update lifecycle;
- preserves normal web deployment and discoverability;
- leaves a documented path to app-store distribution through PWABuilder; and
- lets the team fix production integration once rather than independently in several clients.

Store packaging was not selected as the first milestone because PWABuilder requires a working public HTTPS application. Packaging a local or partially integrated build would hide deployment problems rather than solve them.

## Boardwise implementation

### PWA tooling and configuration

Boardwise uses the Nuxt PWA module with Workbox to generate the manifest integration and service worker during a production PWA build.

Key integration points include:

| Area | Boardwise implementation |
|---|---|
| Nuxt PWA configuration | `frontend/nuxt.config.ts` |
| Manifest injection | `<NuxtPwaManifest />` in `frontend/app.vue` |
| Web manifest | `frontend/public/manifest.webmanifest` and Nuxt PWA configuration |
| Service worker | Generated into `.output/public/sw.js` during the PWA build |
| Install behavior | `frontend/composables/usePwaInstall.ts` and `frontend/components/pwa/PwaInstallPrompt.vue` |
| Update feedback | PWA update notice rendered by `frontend/app.vue` |
| Offline feedback | `frontend/components/pwa/PwaOfflineNotice.vue` and `frontend/public/offline.html` |
| Mobile navigation | `frontend/components/layout/MobileBottomNav.vue` |
| Shared responsive styles | `frontend/assets/theme.css` |
| Fixed local preview | `frontend/scripts/preview-pwa.mjs` |
| Mobile tests | `frontend/playwright.mobile.config.ts` and `frontend/tests/mobile/public-pages.spec.ts` |

### Manifest and application assets

The implementation provides:

- application identity and theme colours;
- standalone display behavior;
- a defined application start route;
- 192 × 192 and 512 × 512 icons;
- a maskable 512 × 512 icon for adaptive launchers; and
- an Apple touch icon.

Files:

- `frontend/public/icon-192.png`
- `frontend/public/icon-512.png`
- `frontend/public/icon-maskable-512.png`
- `frontend/public/apple-touch-icon.png`

### Installation experience

The install composable captures the Chromium `beforeinstallprompt` event and exposes it to the Boardwise UI. The prompt remains dismissible and does not prevent users from using the normal website. The application also checks whether it is already running in standalone mode to avoid showing an unnecessary install prompt.

Because installation APIs vary by platform, the custom prompt is an enhancement rather than the only installation route. Browser-provided installation remains available, and iOS requires platform-specific user guidance.

### Offline and update experience

The Workbox-generated service worker precaches the application shell and static build output. Boardwise also displays an offline notice explaining that cached pages may open while server-dependent operations require connectivity.

The update UI informs users when a newer service-worker-controlled version is available. This reduces confusion when an installed application has cached an older frontend release.

### Mobile experience

A mobile bottom navigation component was added for small screens. It provides direct routes to the main destinations and a **More** menu for secondary destinations. Shared styles add appropriate touch targets, safe-area spacing, responsive layouts, and overflow handling.

The navigation is hidden on routes where it would interfere with authentication, landing, or focused reader experiences.

### Reproducible local production preview

Development mode is not a reliable test of production service-worker behavior. Boardwise therefore includes a production-preview script with a fixed origin:

```bash
cd frontend
npm run build:pwa
npm run preview:pwa
```

The preview is served at:

```text
http://localhost:4173
```

The fixed port is important because the backend must explicitly allow the installed application's origin during local integration testing.

## Validation completed

The following checks were completed during implementation:

- The Nuxt production PWA build completed and generated a service worker.
- The generated build contained the web manifest and application icons.
- The production preview ran on the fixed `http://localhost:4173` origin.
- The application was installable from a Chromium-based browser.
- The installed application opened in a standalone Windows window with its own application identity.
- Authentication reached the backend after the local PWA origin was allowed by CORS.
- Core navigation and the mobile bottom navigation were visually checked.
- Basic authenticated routes, community joining, chat messages, and the user manual were exercised during local testing.
- Mobile public-page tests and a dedicated Playwright configuration were added.

These checks demonstrate that the install workflow works. They do **not** yet constitute production or application-store acceptance testing.

## Known limitations and issues discovered

### WebSocket/STOMP origin handling

The installed preview attempted to connect to:

```text
ws://localhost:8088/api/sb/stomp
```

The WebSocket handshake returned `403 Forbidden` even after standard HTTP CORS allowed `http://localhost:4173`. This demonstrated that the backend WebSocket endpoint has its own allowed-origin configuration. Production must allow the public PWA origin in both normal CORS and WebSocket/STOMP configuration.

### Marketplace backend response

Marketplace search returned HTTP 500 during local PWA testing. Backend logs showed two separate server-side conditions:

- a query for the title `Monopoly` expected one result but found duplicates; and
- `SCRAPER_SERVICE_URL` was unset, causing a downstream connection attempt to fail.

This is not caused by PWA installation. It must be resolved in backend data handling and environment configuration.

### Network-dependent features

The offline shell should not be interpreted as full offline support. Chats, search, uploads, marketplace data, authentication, and profile mutations require reachable services. A future offline-data feature would need explicit storage, conflict resolution, retry, and security design.

### Platform differences

Install prompts, icon masks, splash behavior, notifications, background execution, and store policies differ across browsers and operating systems. Passing a desktop Chromium install test is therefore only one part of validation.

## Evidence to attach to the issue / pr / wiki soon

The following screenshots should be uploaded with this page or attached to the implementation issue:

1. Browser developer tools showing the loaded manifest and no manifest errors.
2. Browser developer tools showing the active service worker and controlled page.
3. The Boardwise install prompt or browser install control.
4. Boardwise running in its standalone installed window.
5. Mobile viewport showing the bottom navigation.
6. Offline notice after switching the browser network to offline.
7. Network evidence for the API and WebSocket configuration during integration testing.

Each image should have a short caption stating the build, browser, operating system, and what the image proves.

## Publishing plan

### Phase 1 — Production readiness

- Merge the PWA implementation after review and automated checks.
- Deploy the frontend to the final public HTTPS origin.
- Build with `APP_ENV=prod` and verify `PROD_API_BASE`, `PROD_WS_API_BASE`, and `PROD_FAST_API_BASE`.
- Use HTTPS for browser requests and WSS for WebSockets.
- Add the exact production frontend origin to HTTP CORS and STOMP/WebSocket allowed origins.
- Configure required backend service URLs and fix known server-side 500 errors.
- Confirm that the manifest, icons, and service worker are served with correct content types and without redirects to sign-in pages.

### Phase 2 — Cross-platform acceptance testing

- Test installation, launch, update, and uninstall on current Edge and Chrome desktop.
- Test Chrome on Android, including the maskable icon and standalone launch.
- Test Safari on iOS/iPadOS using **Add to Home Screen**.
- Test authentication, token persistence, logout, profile features, library, global search, marketplace, uploads, chat, and community functions.
- Test WebSocket reconnection after sleep, network loss, and app relaunch.
- Test offline launch and confirm the UI does not promise unavailable server functionality.
- Run Lighthouse/PWA checks and inspect the manifest and service worker in browser developer tools.
- Complete accessibility and responsive regression checks.

### Phase 3 — PWABuilder validation

1. Open [PWABuilder](https://www.pwabuilder.com/).
2. Submit the production Boardwise HTTPS URL.
3. Review the PWA scorecard and resolve every relevant action item.
4. Confirm the detected name, description, start URL, scope, colours, icons, display mode, and service worker.
5. Add any recommended store assets, such as application screenshots.
6. Re-run validation after each production change.

### Phase 4 — Store packaging and submission

The product team should choose target stores based on users and release capacity. For each selected platform:

- create or confirm the organization developer account;
- agree on the public app name, short description, full description, category, and support contact;
- prepare screenshots and promotional graphics in the required sizes;
- provide a privacy-policy URL and any required legal declarations;
- generate the package through PWABuilder;
- complete platform signing and identity configuration;
- test the generated package on real devices;
- use the store's private or test distribution channel first; and
- submit for review only after the packaged build passes the release checklist.

Store packages should point to the same production PWA, not the local preview.

### Phase 5 — Release and update operations

Most frontend improvements are delivered by deploying a new version of the web PWA, after which installed clients receive the update through the service-worker lifecycle. The team should still maintain a release process that includes:

- version and deployment notes;
- service-worker update testing;
- rollback planning;
- cache behavior monitoring;
- error and API monitoring;
- periodic manifest and icon review; and
- repackaging when a store wrapper, signing configuration, platform requirement, or store metadata must change.

## Definition of done for publication

The PWA is ready for public promotion or store packaging when all of the following are true:

- [ ] The production URL is public and uses HTTPS.
- [ ] The manifest passes validation and all icons display correctly.
- [ ] The service worker installs, activates, updates, and recovers safely.
- [ ] The app installs and launches in standalone mode on supported platforms.
- [ ] Production REST and WebSocket endpoints work from the installed origin.
- [ ] Authentication and all release-critical features pass acceptance testing.
- [ ] Offline behavior is understandable and does not risk losing user changes.
- [ ] Accessibility and responsive checks pass.
- [ ] Privacy policy, support details, screenshots, descriptions, and store metadata are approved.
- [ ] Test packages pass on real target devices before public store submission.

## References

- MDN Web Docs, [Progressive web apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- MDN Web Docs, [Making PWAs installable](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- MDN Web Docs, [Web app manifest](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest)
- MDN Web Docs, [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- Vite PWA, [Nuxt integration](https://vite-pwa-org.netlify.app/frameworks/nuxt)
- Google Chrome Developers, [Debug Progressive Web Apps](https://developer.chrome.com/docs/devtools/progressive-web-apps/)
- PWABuilder, [Quick Start](https://docs.pwabuilder.com/#/builder/quick-start)
- PWABuilder, [Suite Documentation](https://docs.pwabuilder.com/)

## Final conclusion

The work confirms that Boardwise can provide an installable application experience without creating a second frontend codebase. The PWA foundation is implemented and locally proven. The next engineering priority is not additional packaging; it is production integration—correct HTTPS/WSS endpoints, explicit allowed origins, healthy dependent services, and complete cross-platform acceptance testing. Once the public production PWA passes those checks, PWABuilder provides a practical route to optional store distribution.
