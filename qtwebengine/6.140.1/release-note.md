Release notes
=============
Qt WebEngine and Qt Pdf 6.140.1 release aka QWE

The QWE 6.140 series is binary compatible with the versions that were part of the Qt 6.11.x series.
Applications compiled for 6.11 will continue to run with 6.140, except for the possible runtime issue mentioned below.

QWE 6.140.1 can be build against Qt version 6.12.1, 6.12.0, 6.11.3, 6.11.2, and 6.8.9,
but prebuild binaries will only be made available against Qt 6.12.1.

The Chromium copy inside Qt WebEngine has applied security patches up to and including Chromium 158.0.8127.89

Important Notes
---------------
Note between 6.12.0 and 6.12.1 Qt had a binary change in private API used by Qt Pdf that made it binary incompatible.
So if you need to support 6.12.0 build specifically against it.

### Security fixes
* [CVE-2025-54874](https://nvd.nist.gov/vuln/detail/CVE-2025-54874)
* [CVE-2026-14414](https://nvd.nist.gov/vuln/detail/CVE-2026-14414): Insufficient validation of untrusted input in Skia
* [CVE-2026-76025](https://nvd.nist.gov/vuln/detail/CVE-2026-76025)
* [CVE-2026-76028](https://nvd.nist.gov/vuln/detail/CVE-2026-76028)
* [CVE-2026-76030](https://nvd.nist.gov/vuln/detail/CVE-2026-76030)
* [CVE-2026-79230](https://nvd.nist.gov/vuln/detail/CVE-2026-79230): Improper input validation in ANGLE
* [CVE-2026-87626](https://nvd.nist.gov/vuln/detail/CVE-2026-87626): Incorrect authorization in DeviceBoundSessionCredentials
* [CVE-2026-103626](https://nvd.nist.gov/vuln/detail/CVE-2026-103626): Incorrect authorization in FileSystem
* [CVE-2026-106329](https://nvd.nist.gov/vuln/detail/CVE-2026-106329): Incorrect authorization in FileSystem
* [CVE-2026-113097](https://nvd.nist.gov/vuln/detail/CVE-2026-113097): Use after free in FileSystem
* [CVE-2026-113117](https://nvd.nist.gov/vuln/detail/CVE-2026-113117): Out of bounds read in ANGLE
* [CVE-2026-1192721](https://nvd.nist.gov/vuln/detail/CVE-2026-1192721)
* [CVE-2026-121060](https://nvd.nist.gov/vuln/detail/CVE-2026-121060): Incorrect authorization in FileSystem
* [CVE-2026-121071](https://nvd.nist.gov/vuln/detail/CVE-2026-121071): Incorrect authorization in FileSystem
* [CVE-2026-121104](https://nvd.nist.gov/vuln/detail/CVE-2026-121104): Incorrect authorization in FileSystem
* [CVE-2026-121135](https://nvd.nist.gov/vuln/detail/CVE-2026-121135): Security issue in Platform
* [CVE-2026-121184](https://nvd.nist.gov/vuln/detail/CVE-2026-121184): Out of bounds read in Media
* [CVE-2026-126842](https://nvd.nist.gov/vuln/detail/CVE-2026-126842): Use after free in ANGLE
* [CVE-2026-126844](https://nvd.nist.gov/vuln/detail/CVE-2026-126844): Uninitialized resource in Skia
* [CVE-2026-126845](https://nvd.nist.gov/vuln/detail/CVE-2026-126845): Uninitialized resource in GPU
* [CVE-2026-126846](https://nvd.nist.gov/vuln/detail/CVE-2026-126846): Use after free in Skia
* [CVE-2026-126849](https://nvd.nist.gov/vuln/detail/CVE-2026-126849): Type confusion in V8
* [CVE-2026-126850](https://nvd.nist.gov/vuln/detail/CVE-2026-126850): Incorrect authorization in SiteIsolation
* [CVE-2026-126852](https://nvd.nist.gov/vuln/detail/CVE-2026-126852): Use after free in MediaStream
* [CVE-2026-126854](https://nvd.nist.gov/vuln/detail/CVE-2026-126854): Incorrect authorization in Layout
* [CVE-2026-126856](https://nvd.nist.gov/vuln/detail/CVE-2026-126856): Incomplete cleanup in Cache
* [CVE-2026-126857](https://nvd.nist.gov/vuln/detail/CVE-2026-126857): Out of bounds read in Skia
* [CVE-2026-126858](https://nvd.nist.gov/vuln/detail/CVE-2026-126858): Uninitialized resource in ANGLE
* [CVE-2026-126859](https://nvd.nist.gov/vuln/detail/CVE-2026-126859): Link following in FileSystem
* [CVE-2026-126860](https://nvd.nist.gov/vuln/detail/CVE-2026-126860): Incorrect authorization in FileSystem
* [CVE-2026-126861](https://nvd.nist.gov/vuln/detail/CVE-2026-126861): Use after free in Media
* [CVE-2026-126862](https://nvd.nist.gov/vuln/detail/CVE-2026-126862): Improper input validation in Core
* [CVE-2026-126863](https://nvd.nist.gov/vuln/detail/CVE-2026-126863): Use after free in HTML
* [CVE-2026-126864](https://nvd.nist.gov/vuln/detail/CVE-2026-126864): Use after free in V8
* [CVE-2026-126865](https://nvd.nist.gov/vuln/detail/CVE-2026-126865): Use after free in DOM
* [CVE-2026-126870](https://nvd.nist.gov/vuln/detail/CVE-2026-126870): Uninitialized resource in ANGLE
* [CVE-2026-126872](https://nvd.nist.gov/vuln/detail/CVE-2026-126872): Incorrect authorization in FileSystem
* [CVE-2026-126874](https://nvd.nist.gov/vuln/detail/CVE-2026-126874): Type confusion in V8
* [CVE-2026-126875](https://nvd.nist.gov/vuln/detail/CVE-2026-126875): Missing authorization in V8
* [CVE-2026-126876](https://nvd.nist.gov/vuln/detail/CVE-2026-126876): Integer overflow in Skia
* [CVE-2026-126877](https://nvd.nist.gov/vuln/detail/CVE-2026-126877): Use after free in Dawn
* [CVE-2026-126879](https://nvd.nist.gov/vuln/detail/CVE-2026-126879): Use after free in Layout
* [CVE-2026-126880](https://nvd.nist.gov/vuln/detail/CVE-2026-126880): Type confusion in V8
* [CVE-2026-126881](https://nvd.nist.gov/vuln/detail/CVE-2026-126881): Improper initialization in Media
* [CVE-2026-126882](https://nvd.nist.gov/vuln/detail/CVE-2026-126882): Information leak in Skia
* [CVE-2026-126884](https://nvd.nist.gov/vuln/detail/CVE-2026-126884): Out of bounds read in Skia
* [CVE-2026-126885](https://nvd.nist.gov/vuln/detail/CVE-2026-126885): Use after free in ServiceWorker
* [CVE-2026-126887](https://nvd.nist.gov/vuln/detail/CVE-2026-126887): Use after free in Animation
* [CVE-2026-126889](https://nvd.nist.gov/vuln/detail/CVE-2026-126889): Off-by-one error in V8
* [CVE-2026-126890](https://nvd.nist.gov/vuln/detail/CVE-2026-126890): Out of bounds read in Media
* [CVE-2026-126891](https://nvd.nist.gov/vuln/detail/CVE-2026-126891): Use after free in V8
* [CVE-2026-126894](https://nvd.nist.gov/vuln/detail/CVE-2026-126894): Out of bounds read in Skia
* [CVE-2026-126895](https://nvd.nist.gov/vuln/detail/CVE-2026-126895): Use after free in CSS
* [CVE-2026-126896](https://nvd.nist.gov/vuln/detail/CVE-2026-126896): Missing authorization in V8
* [CVE-2026-126898](https://nvd.nist.gov/vuln/detail/CVE-2026-126898): Uninitialized resource in Skia
* [CVE-2026-126899](https://nvd.nist.gov/vuln/detail/CVE-2026-126899): Use after free in Elements
* [CVE-2026-126901](https://nvd.nist.gov/vuln/detail/CVE-2026-126901): Use after free in PDF
* [CVE-2026-126902](https://nvd.nist.gov/vuln/detail/CVE-2026-126902): Incorrect reference resolution in Browser
* [CVE-2026-126903](https://nvd.nist.gov/vuln/detail/CVE-2026-126903): Improper state validation in ANGLE
* [CVE-2026-126904](https://nvd.nist.gov/vuln/detail/CVE-2026-126904): Use after free in Compositing
* [CVE-2026-126906](https://nvd.nist.gov/vuln/detail/CVE-2026-126906): Race condition in Extensions
* [CVE-2026-126907](https://nvd.nist.gov/vuln/detail/CVE-2026-126907): Uninitialized resource in Media
* [CVE-2026-126908](https://nvd.nist.gov/vuln/detail/CVE-2026-126908): Type confusion in V8
* [CVE-2026-126910](https://nvd.nist.gov/vuln/detail/CVE-2026-126910): Type confusion in V8
* [CVE-2026-126911](https://nvd.nist.gov/vuln/detail/CVE-2026-126911): Use after free in Accessibility
* [CVE-2026-126912](https://nvd.nist.gov/vuln/detail/CVE-2026-126912): Buffer overflow in Skia
* [CVE-2026-126913](https://nvd.nist.gov/vuln/detail/CVE-2026-126913): Out of bounds read in Compositing
* [CVE-2026-126914](https://nvd.nist.gov/vuln/detail/CVE-2026-126914): Uninitialized resource in Skia
* [CVE-2026-126915](https://nvd.nist.gov/vuln/detail/CVE-2026-126915): Use of uninitialized variable in Skia
* [CVE-2026-126916](https://nvd.nist.gov/vuln/detail/CVE-2026-126916): Integer overflow in V8
* [CVE-2026-126918](https://nvd.nist.gov/vuln/detail/CVE-2026-126918): Use after free in Layout
* [CVE-2026-126919](https://nvd.nist.gov/vuln/detail/CVE-2026-126919): Use after free in BrowserTag
* [CVE-2026-126920](https://nvd.nist.gov/vuln/detail/CVE-2026-126920): Information leak in Skia
* [CVE-2026-126921](https://nvd.nist.gov/vuln/detail/CVE-2026-126921): Use after free in Accessibility
* [CVE-2026-126922](https://nvd.nist.gov/vuln/detail/CVE-2026-126922): Out of bounds read in Skia
* [CVE-2026-130909](https://nvd.nist.gov/vuln/detail/CVE-2026-130909): Use after free in Extensions
* [CVE-2026-130910](https://nvd.nist.gov/vuln/detail/CVE-2026-130910): Protection mechanism failure in ANGLE
* [CVE-2026-130914](https://nvd.nist.gov/vuln/detail/CVE-2026-130914): Uninitialized resource in ANGLE
* [CVE-2026-130940](https://nvd.nist.gov/vuln/detail/CVE-2026-130940): Improper state validation in GPU
* [CVE-2026-130946](https://nvd.nist.gov/vuln/detail/CVE-2026-130946): Incorrect authorization in PerformanceAPIs
* [CVE-2026-130951](https://nvd.nist.gov/vuln/detail/CVE-2026-130951): Use after free in Plugins
* [CVE-2026-130952](https://nvd.nist.gov/vuln/detail/CVE-2026-130952): Uninitialized resource in Network
* [CVE-2026-130954](https://nvd.nist.gov/vuln/detail/CVE-2026-130954): Incorrect reference resolution in ANGLE
* [CVE-2026-130957](https://nvd.nist.gov/vuln/detail/CVE-2026-130957): Improper state validation in Performance
* [CVE-2026-130961](https://nvd.nist.gov/vuln/detail/CVE-2026-130961): Incorrect authorization in Media
* [CVE-2026-130970](https://nvd.nist.gov/vuln/detail/CVE-2026-130970): Uninitialized resource in GPU
* [CVE-2026-130977](https://nvd.nist.gov/vuln/detail/CVE-2026-130977): Uninitialized resource in Dawn
* [CVE-2026-130979](https://nvd.nist.gov/vuln/detail/CVE-2026-130979): Use after free in Forms
* [CVE-2026-130980](https://nvd.nist.gov/vuln/detail/CVE-2026-130980): Use after free in Layout
* [CVE-2026-130984](https://nvd.nist.gov/vuln/detail/CVE-2026-130984): Incorrect authorization in Canvas
* [CVE-2026-130994](https://nvd.nist.gov/vuln/detail/CVE-2026-130994): Use after free in WebGL
* [CVE-2026-130996](https://nvd.nist.gov/vuln/detail/CVE-2026-130996): Out of bounds write in ANGLE
* [CVE-2026-131002](https://nvd.nist.gov/vuln/detail/CVE-2026-131002): Uninitialized resource in GPU
* [CVE-2026-131007](https://nvd.nist.gov/vuln/detail/CVE-2026-131007): Uninitialized resource in GPU
* [CVE-2026-131008](https://nvd.nist.gov/vuln/detail/CVE-2026-131008): Use after free in GarbageCollection
* [CVE-2026-131013](https://nvd.nist.gov/vuln/detail/CVE-2026-131013): Buffer overflow in Skia
* [CVE-2026-131021](https://nvd.nist.gov/vuln/detail/CVE-2026-131021): Use after free in Accessibility
* [CVE-2026-131023](https://nvd.nist.gov/vuln/detail/CVE-2026-131023): Race condition in Core
* [CVE-2026-131025](https://nvd.nist.gov/vuln/detail/CVE-2026-131025): Out of bounds read in ANGLE
* [CVE-2026-131031](https://nvd.nist.gov/vuln/detail/CVE-2026-131031): Out of bounds write in GPU
* [CVE-2026-131039](https://nvd.nist.gov/vuln/detail/CVE-2026-131039): Use after free in Mojo
* [CVE-2026-131045](https://nvd.nist.gov/vuln/detail/CVE-2026-131045): Incorrect authorization in PerformanceAPIs
* [CVE-2026-131050](https://nvd.nist.gov/vuln/detail/CVE-2026-131050): Use after free in Mojo
* [CVE-2026-131057](https://nvd.nist.gov/vuln/detail/CVE-2026-131057): Out of bounds read in ANGLE
* [CVE-2026-131060](https://nvd.nist.gov/vuln/detail/CVE-2026-131060): Buffer overflow in Media
* [CVE-2026-131063](https://nvd.nist.gov/vuln/detail/CVE-2026-131063): Use after free in CameraCapture
* [CVE-2026-131065](https://nvd.nist.gov/vuln/detail/CVE-2026-131065): Use after free in Autofill
* [CVE-2026-131068](https://nvd.nist.gov/vuln/detail/CVE-2026-131068): Use after free in DOM
* [CVE-2026-131076](https://nvd.nist.gov/vuln/detail/CVE-2026-131076): Uninitialized resource in GPU
* [CVE-2026-131079](https://nvd.nist.gov/vuln/detail/CVE-2026-131079): Use after free in Bindings
* [CVE-2026-131083](https://nvd.nist.gov/vuln/detail/CVE-2026-131083): Uninitialized resource in GPU
* [CVE-2026-131090](https://nvd.nist.gov/vuln/detail/CVE-2026-131090): Use after free in Geometry
* [CVE-2026-131092](https://nvd.nist.gov/vuln/detail/CVE-2026-131092): Use after free in Mojo
* [CVE-2026-131100](https://nvd.nist.gov/vuln/detail/CVE-2026-131100): Use after free in Loader
* [CVE-2026-131101](https://nvd.nist.gov/vuln/detail/CVE-2026-131101): Out of bounds read in Editing
* [CVE-2026-131103](https://nvd.nist.gov/vuln/detail/CVE-2026-131103): Uninitialized resource in GPU
* [CVE-2026-134401](https://nvd.nist.gov/vuln/detail/CVE-2026-134401): Improper input validation in Variations
* [CVE-2026-141683](https://nvd.nist.gov/vuln/detail/CVE-2026-141683): Use after free in Canvas
* [CVE-2026-141687](https://nvd.nist.gov/vuln/detail/CVE-2026-141687): Use after free in SVG
* [CVE-2026-141690](https://nvd.nist.gov/vuln/detail/CVE-2026-141690): Use after free in Editing
* [CVE-2026-141711](https://nvd.nist.gov/vuln/detail/CVE-2026-141711): Use after free in Navigation
* [CVE-2026-141722](https://nvd.nist.gov/vuln/detail/CVE-2026-141722): Use after free in Preload
* [CVE-2026-141728](https://nvd.nist.gov/vuln/detail/CVE-2026-141728): Use after free in Animation
* [CVE-2026-141729](https://nvd.nist.gov/vuln/detail/CVE-2026-141729): Buffer overflow in ANGLE
* [CVE-2026-141764](https://nvd.nist.gov/vuln/detail/CVE-2026-141764): Out of bounds read in Blink
* [CVE-2026-141809](https://nvd.nist.gov/vuln/detail/CVE-2026-141809): Improper input validation in GPU
* [CVE-2026-141839](https://nvd.nist.gov/vuln/detail/CVE-2026-141839): Use after free in IndexedDB
* [CVE-2026-141847](https://nvd.nist.gov/vuln/detail/CVE-2026-141847): Use after free in Skia
* [CVE-2026-141857](https://nvd.nist.gov/vuln/detail/CVE-2026-141857): Use after free in Web Authentication (Passkeys & Security Keys)
* [CVE-2026-141877](https://nvd.nist.gov/vuln/detail/CVE-2026-141877): Integer overflow in Skia
* [CVE-2026-141885](https://nvd.nist.gov/vuln/detail/CVE-2026-141885): Buffer overflow in ANGLE
* [CVE-2026-141887](https://nvd.nist.gov/vuln/detail/CVE-2026-141887): Improper state validation in ANGLE
* [CVE-2026-141896](https://nvd.nist.gov/vuln/detail/CVE-2026-141896): Use after free in Fonts
* [CVE-2026-141903](https://nvd.nist.gov/vuln/detail/CVE-2026-141903): Use after free in Layout
* [Security bug 576941003](https://issues.chromium.org/issues/576941003)
* [Security bug 577346013](https://issues.chromium.org/issues/577346013)

Fixes
-----

* [QTBUG-150590](https://qt-project.atlassian.net/browse/QTBUG-150590) A page cannot load an extension's web accessible
resources
* [QTBUG-150591](https://qt-project.atlassian.net/browse/QTBUG-150591) An extension whose service worker calls
chrome.i18n.getMessage() never starts
* [QTBUG-150873](https://qt-project.atlassian.net/browse/QTBUG-150873) PDF single-page example: seeing blank pages when
cycling through search results
* [QTBUG-150872](https://qt-project.atlassian.net/browse/QTBUG-150872) PdfSearchModel finds some incorrect results
* [QTBUG-150593](https://qt-project.atlassian.net/browse/QTBUG-150593) An extension document cannot close its own window
* [QTBUG-151304](https://qt-project.atlassian.net/browse/QTBUG-151304) An extension calling chrome.offscreen.createDocument()
crashes in RenderWidgetHostViewQt::Hide()
* [QTBUG-145417](https://qt-project.atlassian.net/browse/QTBUG-145417) QPdfView does not scroll to search result rectangle in
MultiPage mode
* [QTBUG-151340](https://qt-project.atlassian.net/browse/QTBUG-151340) WebEngine: screen sharing on wayland broken using the
new API
* [QTBUG-152094](https://qt-project.atlassian.net/browse/QTBUG-152094) Crash on CHECK(!current_paint_) in
viz::SkiaOutputSurfaceImpl::BeginPaintCurrentFrame() /
BeginPaintRenderPass()
* [QTBUG-143034](https://qt-project.atlassian.net/browse/QTBUG-143034) [REG 6.8.3-6.9.0] Crash in Qt6WebEngineCore after D3D11
smoke test failure (vertex shader creation)
* [QTBUG-147221](https://qt-project.atlassian.net/browse/QTBUG-147221) QtPdf static -debug-and-release build produces
Qt6Pdf.lib with mixed MT/MTd runtimes
* [QTBUG-150317](https://qt-project.atlassian.net/browse/QTBUG-150317) 6.140 gets udpate round from dev
* [QTBUG-149668](https://qt-project.atlassian.net/browse/QTBUG-149668) [Reg Qt 6.11.2->6.12.0b3] Configuring a CMake project
now takes ~9x longer
* [QTBUG-136476](https://qt-project.atlassian.net/browse/QTBUG-136476) PdfSearchModel skips first match during first run
* [QTBUG-152432](https://qt-project.atlassian.net/browse/QTBUG-152432) QDoc silently discards unresolved \fn commands
* [QTBUG-59769](https://qt-project.atlassian.net/browse/QTBUG-59769) Unable to create file. File name too long

Known Issues
------------
* Check that your system meets requirements:
  https://doc.qt.io/qtwebengine/qtwebengine-platform-notes.html
* RTA reported issues from Qt 6.140.1
  https://qt-project.atlassian.net/issues/?filter=25745
* Qt 6.140.1 Open issues in Jira:
  https://qt-project.atlassian.net/issues/?filter=25746

Credits for the release goes to:
---------------------------------

* Anu Aliyas
* Vladimir Belyavsky
* Joerg Bornemann
* Michael Brüning
* Kaloyan Chehlarski
* Simo Fält
* Jani Heikkinen
* Allan Sandfeld Jensen
* Ville Kivelä
* Friedemann Kleint
* Michal Klocek
* Sze Howe Koh
* Antti Kokko
* Vladimir Minenko
* Louis Opter
* Cajus Pollmeier
* Topi Reinio
* Shawn Rutledge
* Peter Varga
* Paul Wicking
