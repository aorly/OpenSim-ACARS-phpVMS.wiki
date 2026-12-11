# Scenery integration and Blade example

Implemented 11 December 2026. Available in repository main; not included in the original v0.1.0 release archive. JetsGo received a targeted deployment. No new database migrations or desktop changes.

## Default phpVMS

The module registers an authenticated **My scenery** frontend link through `ModuleService::addFrontendLink`. Themes must render module links to display it. Direct URL: `/acars/profile/scenery`.

The Blade page supports simulator selection, ICAO/name search and 50-row pagination using GET forms, with no React or JavaScript requirement. It shows last receipt time, stale scans, unknown airport names, empty scans and missing-module-table states. It uses the host `app` layout and Bootstrap form/table classes. No core/vendor template overwrite is required.

### Example own-profile link

Add this to your theme’s profile view, passing that view’s pilot model (not an arbitrary requested owner ID):

```blade
@includeIf('jetsgoacars::partials.scenery-link', ['profileUser' => $user])
```

The installed partial checks that the viewed pilot is the signed-in user before rendering the link. JetsGo’s classic profile uses this exact include. The partial is shipped at `modules/JetsGoAcars/Resources/views/partials/scenery-link.blade.php`.

### Example complete library page

```blade
@extends('app')
@section('title', 'My scenery')
@section('content')
<div class="container py-4">
    @include('jetsgoacars::partials.scenery-tab')
</div>
@endsection
```

Protect the page route with `web` and `auth` middleware. The partial resolves the signed-in user’s library. Do not embed the full library in another pilot’s public profile. For filtered views use the module’s existing page/controller, which validates input and supplies `inventory` to the partial. Theme authors can override the module view through their normal phpVMS view override mechanism.

## Optional React adapter

JetsGo profile now has an owner-only **My scenery** tab. It fetches `GET /acars/profile/scenery/data` using the existing authenticated website session, never the pilot’s desktop API key. Both interfaces use `AcarsSceneryInventory`.

Supported query fields: `simulator` (up to 32 characters), `q` (up to 100 characters), `page` (positive integer). Responses are private/no-store and include schema, availability, simulator list, scan metadata, airport rows, total/page/per_page/last_page. Search is literal; wildcard characters cannot broaden it. The server derives ownership from the signed-in session and ignores any client owner ID.

The React adapter provides refresh, search, reset, pagination and explicit loading/failure states; pending requests are cancelled when filters change or the tab unmounts. No browser persistent cache is used. It links back to the classic library.

## Verification and limitations

- Inventory tests cover two pilots, simulator isolation, empty/stale scans, unknown airports, literal wildcard searches and pagination.
- PHP/compiled Blade checks and React production build passed.
- Live classic and React views showed the same 30 entries; LPPR/LPPT search returned the matching entry.
- A clean uncustomized phpVMS installation has not been exercised end to end; stock-compatible layout/menu contracts were checked in source.
- The inventory contains scanner-reported identifiers, not proof of scenery package ownership or current installation. Existing historical scanner false positives are not silently deleted.
- No geometry upload, flight-finder ranking, dispatch badges or scan conflict/replacement changes were shipped in this batch.
- Source changes are not a new signed module release. The v0.1.0 updater’s local-change protection should remain intact; publish a verified signed release before using the updater to advance this customized installation.

## Tests

```sh
php tests/scenery.php /path/to/phpvms/vendor/autoload.php
```
