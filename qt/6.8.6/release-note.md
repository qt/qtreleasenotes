Release note
============

Qt 6.8.6 long-term supported (LTS) commercial release is a patch
release made on the top of Qt 6.8.5. As a patch release,
Qt 6.8.6 does not add any new functionality but provides bug fixes and
other improvements and maintains both forward and backward
compatibility (source and binary) with the 6.8.x series.

Source codes are available via the Qt online installer and
the Qt Code Review tool (https://codereview.qt-project.org/). To get the
sources via Qt Code Review, you need to log in with a Qt Account that
has a valid commercial license. For detailed instructions, see
https://wiki.qt.io/Qt_6.8_Release#Getting_Source_Codes.

For detailed information about Qt, see the Qt 6.8 online documentation:
https://doc.qt.io/qt-6.8/.

Important Changes
-----------------

### Security fixes

* [CVE-2025-12385](https://nvd.nist.gov/vuln/detail/CVE-2025-12385) in qtdeclarative

### qtbase
* 3b0718f296d QDBusReply: apply Rule Of Zero
Enabled move constructor and move assignment operator.

* bf57c2899ba Upgrade Harfbuzz to 11.5.1
Upgraded Harfbuzz to version 11.5.1.

* 67a71c0eb89 Upgrade Harfbuzz to 12.1.0
Upgraded Harfbuzz to version 12.1.0.

* 4932c0e776e windeployqt: Add parameter to extend timeout of
qmlimportscanner
Add option to control timeout for qmlimportscanner runs.

* 157d99a5174 CMake: Relax handling of CMP0156 policy
CMake user projects will now use CMake's default value for the CMP0156
policy, except for Apple and Emscripten platforms which are forced to
NEW (when the policy is available).

* 794a6b09d0a Upgrade PCRE2 to 10.47
PCRE2 was updated to version 10.47.

* e81292b7319 Don't claim that PCRE2 is optional
Don't claim that using PCRE2 is optional.

* b9e77584c4b SQLite: Update SQLite to v3.51.0
Updated SQLite to v3.51.0

* 0549c301909 macOS: Disable window-modal native message boxes on Tahoe
Window-modal message boxes are no longer backed by native NSAlerts on
Tahoe, due to a bug that prevents the alert from responding to mouse
events for its buttons.

* 442a35192f1 SHA3: Replace git SHA with tag
Replaced version information of 'Secure Hash Algorithm SHA-3' from a
git SHA to a semantic version. The content remained the same though.

* 760294521a5 CMake: Add initial Cyclone DX v1.6 SBOM generation support
A new -sbom-cyclonedx-v1_6 configure option can be used to generate and
install a CycloneDX v1.6 SBOM (Software Bill of Materials) file for each
built Qt repository.

* c29770bc559 Update bundled libpng to version 1.6.51
libpng was updated to version 1.6.51

* 6a8da845cfa Update CLDR to v48
QLocale now uses v48 of the Unicode Consortium's Common Locale Data
Repository (CLDR).

* 6e1c4948f15 Upgrade Harfbuzz to 12.2.0
Upgraded Harfbuzz to version 12.2.0.

* 6f92b713f92 QRandomGenerator: remove direct use of HW instructions
This class no longer directly uses a hardware random number generator
on x86 systems, even if one is available. Instead, it will always use a
generator provided by the OS (so performance will be OS-specific),
though there should be no meaningful difference in the quality of the
samples generated.

* 3ad9d20bcfd Update bundled libpng to version 1.6.52
libpng was updated to version 1.6.52

* b11de01825e SQLite: Update SQLite to v3.51.1
Updated SQLite to v3.51.1

### qtdeclarative
* 118be445d5 Initialize QQuickGradientStop position to zero
The position property is now always initialized to 0.0; previously it
was left uninitialized.

### qtmultimedia
* e83dfd3b1 Update FFmpeg version in documentation
Updated FFmpeg to n7.1.2.

### qtgrpc
* b57113f7 QGrpcHttp2Channel: Report data loss for incomplete trailing
messages
finishes the communication with a non-ok QGrpcStatus (DataLoss) when
the stream is closed with unprocessed trailing data.

* 33e290fa QGrpcHttp2Channel: Implement dataframe decompression
Added missing decompression handling for 'deflate' and 'gzip'.


Fixes
-----

### qtbase
* [QTBUG-138459](https://qt-project.atlassian.net/browse/QTBUG-138459) WindowStaysOnTopHint flag removes fullscreen on window
* [QTBUG-140516](https://qt-project.atlassian.net/browse/QTBUG-140516) qtbase/src/tools/bootstrap can't be built for Android
* [QTBUG-140536](https://qt-project.atlassian.net/browse/QTBUG-140536) Android can't be built without EGL
* [QTBUG-140509](https://qt-project.atlassian.net/browse/QTBUG-140509) Main ABI libs are littered by secondary ABI libs
* [QTBUG-136493](https://qt-project.atlassian.net/browse/QTBUG-136493) FFmpeg not properly configured with multi-abi builds
* [QTBUG-140207](https://qt-project.atlassian.net/browse/QTBUG-140207) Crash when rapidly moving a dock widget
* [QTBUG-138947](https://qt-project.atlassian.net/browse/QTBUG-138947) QProgressBar completely blank on macOS 26
* [QTBUG-138942](https://qt-project.atlassian.net/browse/QTBUG-138942) Mac style (Widget and Quick) has issues on macOS 26
* [QTBUG-137219](https://qt-project.atlassian.net/browse/QTBUG-137219) Primitive restart does not work with D3D12
* [QTBUG-137936](https://qt-project.atlassian.net/browse/QTBUG-137936) Projects view displays files added by qt_add_resources()
in different subtrees
* [QTBUG-131923](https://qt-project.atlassian.net/browse/QTBUG-131923) QPainter::drawImage with CompositionMode_Source into
non-alpha image format produces transparent pixels
* [QTBUG-140694](https://qt-project.atlassian.net/browse/QTBUG-140694) Regression: Android: ImhNoPredictiveText on a text field
prevents text input completely
* [QTBUG-138858](https://qt-project.atlassian.net/browse/QTBUG-138858) Japanese input does not work well under landscape mode
on Android device
* [QTBUG-37980](https://qt-project.atlassian.net/browse/QTBUG-37980) Android: GET_EXTRACTED_TEXT_MONITOR flag not supported
* [QTBUG-140689](https://qt-project.atlassian.net/browse/QTBUG-140689) QToolBar Expansion Button Lacks Native Appearance on
macOS
* [QTBUG-137248](https://qt-project.atlassian.net/browse/QTBUG-137248) color scheme issue on Android with expanded client area
* [QTBUG-138567](https://qt-project.atlassian.net/browse/QTBUG-138567) QUndoStack::redo() does not notify state change when
command becomes obsolete
* [QTBUG-133410](https://qt-project.atlassian.net/browse/QTBUG-133410) Highlight faulty functionality of deprecated
QPrinter::PrinterResolution
* [QTBUG-140856](https://qt-project.atlassian.net/browse/QTBUG-140856) Android software keyboard is not working in landscape
mode
* [QTBUG-140923](https://qt-project.atlassian.net/browse/QTBUG-140923) Inaccurate QObject::startTimer documentation
* [QTBUG-141061](https://qt-project.atlassian.net/browse/QTBUG-141061) TLS handshake fails for IDN hostnames (non-Punycode) on
Schannel backend
* [QTBUG-113028](https://qt-project.atlassian.net/browse/QTBUG-113028) QNetworkReply::RemoteHostClosedError error when using
Secure Channel library (configure option -schannel)
* [QTBUG-141181](https://qt-project.atlassian.net/browse/QTBUG-141181) What do with CMP0156 and CMake 4
* [QTBUG-135978](https://qt-project.atlassian.net/browse/QTBUG-135978) Adding -ObjC linking flag breaks iOS build
* [QTBUG-140211](https://qt-project.atlassian.net/browse/QTBUG-140211) WASM: libQt6Core.a is linked twice
* [QTBUG-140672](https://qt-project.atlassian.net/browse/QTBUG-140672) [VxWorks] 6.8.4 -> 6.8.5 build regression on Intel in
qfloat16.h
* [QTBUG-138419](https://qt-project.atlassian.net/browse/QTBUG-138419) [Reg 6.8.1->6.8.2] QMenu crash on QProcessEvent call
* [QTBUG-140132](https://qt-project.atlassian.net/browse/QTBUG-140132) Crash after deleting a popup menu in modal dialog event
processing
* [QTBUG-141255](https://qt-project.atlassian.net/browse/QTBUG-141255) Wrong conversion from ARGB with premultiplied alfa to
FP16
* [QTBUG-139345](https://qt-project.atlassian.net/browse/QTBUG-139345) setWindowIcon(QIcon()) on QMdiSubWindow resets to the
default icon instead of removing the icon
* [QTBUG-140208](https://qt-project.atlassian.net/browse/QTBUG-140208) QAndroidApplication::context() doesn't have all methods
of QJniObject
* [QTBUG-140467](https://qt-project.atlassian.net/browse/QTBUG-140467) a11y: Assert hit when using AT-SPI Text's
GetTextBeforeOffset in QLineEdit
* [QTBUG-141466](https://qt-project.atlassian.net/browse/QTBUG-141466) [FTBFS] include could not find requested file
"Qt6QmlToolsAdditionalTargetInfo.cmake"
* [QTBUG-139966](https://qt-project.atlassian.net/browse/QTBUG-139966) QScreen::refreshRateChanged signal is not fired when the
refresh rate changes
* [QTBUG-141618](https://qt-project.atlassian.net/browse/QTBUG-141618) Windows 11 x64: MinGW build with GCC 15 fails in third
party error: 'decimal_point' may be used uninitialized
* [QTBUG-141187](https://qt-project.atlassian.net/browse/QTBUG-141187) Calling QTabBar::addTab/insertTab repeatedly is very
slow (O(N^2)) even if the parent QTabWidget is not visible
* [QTBUG-135038](https://qt-project.atlassian.net/browse/QTBUG-135038) QFileSystemModel is leaking nodes
* [QTBUG-137203](https://qt-project.atlassian.net/browse/QTBUG-137203) Request to add an option for case sensitivity in
QNetworkRequest::setRawHeader().
* [QTBUG-141689](https://qt-project.atlassian.net/browse/QTBUG-141689) Qt6 on macOS Tahoe: Qt::WindowModal disables clicks on
QMessageBox
* [QTBUG-131115](https://qt-project.atlassian.net/browse/QTBUG-131115) [VxWorks] QTimezone is not enabled for VxWorks
* [QTBUG-141819](https://qt-project.atlassian.net/browse/QTBUG-141819) [Reg 6.8.4->6.8.5] Setting background-color in the
StyleSheet causes the QTextEdit border not to render properly with the
Windows 11 style.
* [QTBUG-117832](https://qt-project.atlassian.net/browse/QTBUG-117832) Qt-6.5 + iOS + QFileDialog::getOpenFileUrl(), unable to
read file content
* [QTBUG-140897](https://qt-project.atlassian.net/browse/QTBUG-140897) [REG:6.8->6.9.3,6.10.0] QML TextField on Android 16
doesn't show keyboard on first tap.
* [QTBUG-140361](https://qt-project.atlassian.net/browse/QTBUG-140361) Standard theme menu icons on macOS Tahoe are too large
* [QTBUG-141916](https://qt-project.atlassian.net/browse/QTBUG-141916) QSpinBox/QDoubleSpinBox does not factor in up/down
button size
* [QTBUG-133845](https://qt-project.atlassian.net/browse/QTBUG-133845)  QSpinBoxes take too much vertical space if an
application-wide style sheet is set since Qt 6.8.2
* [QTBUG-141899](https://qt-project.atlassian.net/browse/QTBUG-141899) QList::assign breaks basic exception guarantee
* [QTBUG-141942](https://qt-project.atlassian.net/browse/QTBUG-141942) Crash in png lib
* [QTBUG-141918](https://qt-project.atlassian.net/browse/QTBUG-141918) QList asserts during assignment
* [QTBUG-141994](https://qt-project.atlassian.net/browse/QTBUG-141994) Static build and disabling deprecated up to 6.6 results
in FTBS
* [QTBUG-142126](https://qt-project.atlassian.net/browse/QTBUG-142126) qt_generate_deploy_app_script deploys wrong architecture
in cross compile for WoA
* [QTBUG-139964](https://qt-project.atlassian.net/browse/QTBUG-139964) Standard theme menu icons on macOS Tahoe do not match
Apple
* [QTBUG-134441](https://qt-project.atlassian.net/browse/QTBUG-134441) macOS: keyboard shortcut Meta+D results Ambiguous
shortcut
* [QTBUG-141912](https://qt-project.atlassian.net/browse/QTBUG-141912) QPicturePaintEngine crashes when its buffer runs full
* [QTBUG-135381](https://qt-project.atlassian.net/browse/QTBUG-135381) QFileDialog's name filter case sensitivity is not clear
* [QTBUG-142041](https://qt-project.atlassian.net/browse/QTBUG-142041) Starting a QProcess breaks std::cin (syscall not
restarted after SIGCHLD)
* [QTBUG-141761](https://qt-project.atlassian.net/browse/QTBUG-141761) Crash when moving a dock of QDockWidget in and out of
the main window
* [QTBUG-140053](https://qt-project.atlassian.net/browse/QTBUG-140053) Suspect QLockFail::lock() may fail sporadically on
Windows
* [QTBUG-138201](https://qt-project.atlassian.net/browse/QTBUG-138201) Arranging QDockWidgets programatically causes
segmentation faults
* [QTBUG-139692](https://qt-project.atlassian.net/browse/QTBUG-139692) HTTP request results in NoError error on GOAWAY
* [QTBUG-140189](https://qt-project.atlassian.net/browse/QTBUG-140189) 347 - tst_qrhi (Failed)
* [QTBUG-29917](https://qt-project.atlassian.net/browse/QTBUG-29917) QDBusReply::error() should be const
* [QTBUG-140627](https://qt-project.atlassian.net/browse/QTBUG-140627) 499 - tst_qrhiwidget (Failed)
* [QTBUG-140643](https://qt-project.atlassian.net/browse/QTBUG-140643) QLocale::timeFormat(QLocale::NarrowFormat) returns
seconds for some locales
* [QTBUG-139128](https://qt-project.atlassian.net/browse/QTBUG-139128) QObject::connect(): clarify what a valid method is, in
the string-based overloads
* [QTBUG-130278](https://qt-project.atlassian.net/browse/QTBUG-130278) [Reg 6.7.2 -> 6.8.0][macOS] QLocale::LongFormat no
longer produces reversible conversion between QDateTime and QString
* [QTBUG-140494](https://qt-project.atlassian.net/browse/QTBUG-140494) QAbstractItemView with AStyledItemDelegate and
Windows11Style
* [QTBUG-100377](https://qt-project.atlassian.net/browse/QTBUG-100377) [REG 5.15 -> 6.2] Date.parse() can't handle some dates
on Qt 6 but works in Qt 5
* [QTBUG-140181](https://qt-project.atlassian.net/browse/QTBUG-140181) Build failure in QtDeclarative with latest nightly
libc++
* [QTBUG-139697](https://qt-project.atlassian.net/browse/QTBUG-139697) Provide a public "bind" API for QCoapClient, or at least
filter out unexpected replies not from peer
* [QTBUG-139690](https://qt-project.atlassian.net/browse/QTBUG-139690) SwipeView Android Expanded Client Area hides
NavigationBar
* [QTBUG-139950](https://qt-project.atlassian.net/browse/QTBUG-139950) tst_QGraphicsProxyWidget::windowOpacity is flaky and/or
failing on macOS
* [QTBUG-130480](https://qt-project.atlassian.net/browse/QTBUG-130480) Windows 11 Style does not change the palette before
QEvent::PaletteChange
* [QTBUG-110696](https://qt-project.atlassian.net/browse/QTBUG-110696) Qt6CoreMacros.cmake should take AUTOGEN_BUILD_DIR into
account
* [QTBUG-139336](https://qt-project.atlassian.net/browse/QTBUG-139336) Moving app window between to different DPR screens can
result in poor scaling
* [QTBUG-122624](https://qt-project.atlassian.net/browse/QTBUG-122624) REG: QDirIterator unicode handling broke in Qt 6.8
* [QTBUG-141663](https://qt-project.atlassian.net/browse/QTBUG-141663) Missing option to force VSync on VxWorks target
* [QTBUG-141803](https://qt-project.atlassian.net/browse/QTBUG-141803) Qt doesn't help debug "Unknown exception is thrown from
an Qt event handler"
* [QTBUG-131107](https://qt-project.atlassian.net/browse/QTBUG-131107) QVideoFrame::toImage / qImageFromVideoFrame not safe to
call from worker thread
* [QTBUG-142185](https://qt-project.atlassian.net/browse/QTBUG-142185) tst_qguieventdispatcher::postEventFromThread is flakey
on macOS 26
* [QTBUG-141949](https://qt-project.atlassian.net/browse/QTBUG-141949) Update CLDR to v48
* [QTBUG-139986](https://qt-project.atlassian.net/browse/QTBUG-139986) QStateMachine tests aren't running on the CI
* [QTBUG-142157](https://qt-project.atlassian.net/browse/QTBUG-142157) QCursor::pos() doesn't match enter event position
* [QTBUG-135049](https://qt-project.atlassian.net/browse/QTBUG-135049)  Connection error: GOAWAY invalid stream/error code (1)
* [QTBUG-138759](https://qt-project.atlassian.net/browse/QTBUG-138759) [VxWorks] some vxworks socket errorhandling is missing
from 6.x
* [QTBUG-69423](https://qt-project.atlassian.net/browse/QTBUG-69423) QRandomGenerator not random on certain Windows
installations
* [QTBUG-129193](https://qt-project.atlassian.net/browse/QTBUG-129193) Qt compiled with gcc 13 and -march=bdver4/-mtune=bdver4
causes segfaults in tests, downstream applications

### qtdeclarative
* [QTBUG-139632](https://qt-project.atlassian.net/browse/QTBUG-139632) qmlls, qmllint, and qmlsc don't recognize required
properties set using "on" syntax
* [QTBUG-126558](https://qt-project.atlassian.net/browse/QTBUG-126558) startSystemMove and startSystemResize don't have qml
documentation
* [QTBUG-138709](https://qt-project.atlassian.net/browse/QTBUG-138709) [Reg]Qmlformat indents functions incorrectly
* [QTBUG-138480](https://qt-project.atlassian.net/browse/QTBUG-138480) Top flaky test:
tst_qquickwidget::focusOnClickInProxyWidget
* [QTBUG-140481](https://qt-project.atlassian.net/browse/QTBUG-140481) SpinBox up down indicators visually remain pressed
* [QTBUG-138518](https://qt-project.atlassian.net/browse/QTBUG-138518) [REG: 6.8.2 → 6.8.3] Inconsistent behavior of
QQmlEngine::clearComponentCache
* [QTBUG-139561](https://qt-project.atlassian.net/browse/QTBUG-139561) Crash when layer.enabled bound to MouseArea's
containsMouse
* [QTBUG-140018](https://qt-project.atlassian.net/browse/QTBUG-140018) [REG 6.9.1->6.9.2] QQuickStackElement::initialize null
dereference
* [QTBUG-123631](https://qt-project.atlassian.net/browse/QTBUG-123631) ScrollView Padding Property
* [QTBUG-138465](https://qt-project.atlassian.net/browse/QTBUG-138465) Line edits are not visible on macOS 26
* [QTBUG-140838](https://qt-project.atlassian.net/browse/QTBUG-140838) Top flaky test: tst_QQuickTextField::contextMenuDelete
* [QTBUG-139626](https://qt-project.atlassian.net/browse/QTBUG-139626) AOT-compiled code crashes when accessing members of
QList<QVariantMap>
* [QTBUG-137404](https://qt-project.atlassian.net/browse/QTBUG-137404) Broken Text Outline Rendering with Text.Outline When
Using Software Graphics API
* [QTBUG-141063](https://qt-project.atlassian.net/browse/QTBUG-141063) Conflict (409) is not a network error so it should be
handled by status code
* [QTBUG-136783](https://qt-project.atlassian.net/browse/QTBUG-136783) PathLine is not rendered when setting the display's
scale to 100%.
* [QTBUG-140690](https://qt-project.atlassian.net/browse/QTBUG-140690) JavaScript function return type list<T> cannot be
correctly assigned to prop if annotated
* [QTBUG-85490](https://qt-project.atlassian.net/browse/QTBUG-85490) REG: Quick 2 TextField doesn't respect IntValidator top,
bottom
* [QTBUG-32298](https://qt-project.atlassian.net/browse/QTBUG-32298) The canvas component method getImageData() will not
release the frame buffer from system memory.
* [QTBUG-139699](https://qt-project.atlassian.net/browse/QTBUG-139699) Incorrect calculations involving Layout.preferredHeight
and Layout.fillHeight in nested layouts
* [QTBUG-140068](https://qt-project.atlassian.net/browse/QTBUG-140068) Material background is black with color #FAFAFA
* [QTBUG-126193](https://qt-project.atlassian.net/browse/QTBUG-126193) Crash in XR when clicking on Slider in Android Style
* [QTBUG-141161](https://qt-project.atlassian.net/browse/QTBUG-141161) FAIL!  : tst_qquickwidget::focusOnClickInProxyWidget()
Received a fatal error.
* [QTBUG-139400](https://qt-project.atlassian.net/browse/QTBUG-139400) Properly manage QtEditText focus and InputConnection
callbacks
* [QTBUG-136943](https://qt-project.atlassian.net/browse/QTBUG-136943) Software renderer: Visual glitches when moving things
around a Flickable
* [QTBUG-132914](https://qt-project.atlassian.net/browse/QTBUG-132914) Qt Quick Drawer cannot be opened by touch when window is
rotated
* [QTBUG-140533](https://qt-project.atlassian.net/browse/QTBUG-140533) Responsive layouts example does not lay out if shown
with a size bigger than NxM
* [QTBUG-131895](https://qt-project.atlassian.net/browse/QTBUG-131895) cursor "stuck" in previous field with
nextItemInFocusChain().forceActiveFocus()
* [QTBUG-141182](https://qt-project.atlassian.net/browse/QTBUG-141182) QML ProgressBar has broken layout on macOS 26
* [QTBUG-141194](https://qt-project.atlassian.net/browse/QTBUG-141194) qmllint - Warnings when setting FlexboxLayout.direction
in Visual Studio Code/VSCodium
* [QTBUG-139344](https://qt-project.atlassian.net/browse/QTBUG-139344) call TreeView's expand in delegate will add extra items
* [QTBUG-
141060](https://qt-project.atlassian.net/browse/QTBUG-141060) tst_RenderControl::renderAndReadBackWithVulkanAndCustomDepthTextu
re fails on rx480
* [QTBUG-139679](https://qt-project.atlassian.net/browse/QTBUG-139679) Custom key handling in TextArea broken
* [QTBUG-136959](https://qt-project.atlassian.net/browse/QTBUG-136959) Read-only TextEdit overrides all Shortcuts when it has
activeFocus
* [QTBUG-141105](https://qt-project.atlassian.net/browse/QTBUG-141105) [REG] SIGSEGV in QQmlDelegateModelItem::destroyObject(),
accesses invalid QObjectData
* [QTBUG-140900](https://qt-project.atlassian.net/browse/QTBUG-140900) Crash when assigning a function declaration to a
ListElement(for nested lists)
* [QTBUG-139603](https://qt-project.atlassian.net/browse/QTBUG-139603) Menu does not propagate Material style to submenus with
popupType: Popup.Window
* [QTBUG-140400](https://qt-project.atlassian.net/browse/QTBUG-140400) Regression: QInputMethodEvent::Selection start does not
work anymore with commit string
* [QTBUG-94253](https://qt-project.atlassian.net/browse/QTBUG-94253) When an inputmask is set on a TextInput then it will
overwrite the first character if the cursor starts from position 0 after
typing the second character
* [QTBUG-141229](https://qt-project.atlassian.net/browse/QTBUG-141229) Built-in ScrollBars still visible when customising
ScrollView
* [QTBUG-102811](https://qt-project.atlassian.net/browse/QTBUG-102811) "ScrollView + ListView + DelegateModel" crashes when
`reuseItems: true` and the size of ScrollView depends on delegate items
* [QTBUG-141646](https://qt-project.atlassian.net/browse/QTBUG-141646) Infinite loop in garbage collector, freezing Application
* [QTBUG-141420](https://qt-project.atlassian.net/browse/QTBUG-141420) qmlcachegen: calling func(obj) clones obj instead of
passing it by ref
* [QTBUG-141704](https://qt-project.atlassian.net/browse/QTBUG-141704) Crash when destroying QQmlPropertyMap
* [QTBUG-133368](https://qt-project.atlassian.net/browse/QTBUG-133368) Qt Quick Software Renderer: Colour changes at fractional
coordinates produce a stray black line
* [QTBUG-141090](https://qt-project.atlassian.net/browse/QTBUG-141090) RangeSlider first.value/second.value error when should
be integer
* [QTBUG-140875](https://qt-project.atlassian.net/browse/QTBUG-140875) QML Text - multi-line text is not always elided
correctly when item is resized
* [QTBUG-140181](https://qt-project.atlassian.net/browse/QTBUG-140181) Build failure in QtDeclarative with latest nightly
libc++
* [QTBUG-141849](https://qt-project.atlassian.net/browse/QTBUG-141849) Property binding generates incorrect JavaScript object
* [QTBUG-118847](https://qt-project.atlassian.net/browse/QTBUG-118847) cpp object property getter is called too often for local
qml var access
* [QTBUG-127322](https://qt-project.atlassian.net/browse/QTBUG-127322) JSON.stringify() on property of type QVariantList reads
property for every list element
* [QTBUG-139687](https://qt-project.atlassian.net/browse/QTBUG-139687) [REG 6.6 → 6.8] Broken list property update when the
setter delays modification
* [QTBUG-140757](https://qt-project.atlassian.net/browse/QTBUG-140757) [Reg 6.9->6.10] Performance regression in
delegates_item_childrenRect QmlBench benchmark
* [QTBUG-142097](https://qt-project.atlassian.net/browse/QTBUG-142097) Freeze due to infinite loop in garbage collector
* [QTBUG-141883](https://qt-project.atlassian.net/browse/QTBUG-141883) CalendarModel cannot be updated properly
* [QTBUG-138947](https://qt-project.atlassian.net/browse/QTBUG-138947) QProgressBar completely blank on macOS 26
* [QTBUG-138942](https://qt-project.atlassian.net/browse/QTBUG-138942) Mac style (Widget and Quick) has issues on macOS 26
* [QTBUG-127605](https://qt-project.atlassian.net/browse/QTBUG-127605) [QtQuick.Dialogs/Wayland] Native FileDialog does not
respect Qt.ApplicationModal flag
* [QTBUG-138946](https://qt-project.atlassian.net/browse/QTBUG-138946) QSlider issues on macOS 26
* [QTBUG-140364](https://qt-project.atlassian.net/browse/QTBUG-140364) QQuickGradientStop does not use default position when it
is not provided
* [QTBUG-138744](https://qt-project.atlassian.net/browse/QTBUG-138744) FluentWinUI3 ComboBox popup is not resized when
dynamically reloading the model
* [QTBUG-139269](https://qt-project.atlassian.net/browse/QTBUG-139269) REG[6.8.3->6.8.4] Nested Popup with an exit transition
causes crash on close
* [QTBUG-133755](https://qt-project.atlassian.net/browse/QTBUG-133755) tst_customization has an unusually long runtime (several
hours)
* [QTBUG-100377](https://qt-project.atlassian.net/browse/QTBUG-100377) [REG 5.15 -> 6.2] Date.parse() can't handle some dates
on Qt 6 but works in Qt 5
* [QTBUG-141365](https://qt-project.atlassian.net/browse/QTBUG-141365) android/QtQuickView.java:146: error: cannot find symbol
windowReference()
* [QTBUG-89033](https://qt-project.atlassian.net/browse/QTBUG-89033) Do not use versioned QML imports in Qt 6 documentation &
examples
* [QTBUG-140073](https://qt-project.atlassian.net/browse/QTBUG-140073) Missing symbols in Java files in qtdeclarative
* [QTBUG-95788](https://qt-project.atlassian.net/browse/QTBUG-95788) Singletons with clearComponentCache don't fully work
* [QTBUG-141465](https://qt-project.atlassian.net/browse/QTBUG-141465) Reconfigure: CMake wants to use Linguist tools that
haven't been built yet
* [QTBUG-133449](https://qt-project.atlassian.net/browse/QTBUG-133449) VxWorks doesn't have JIT enabled
* [QTBUG-140134](https://qt-project.atlassian.net/browse/QTBUG-140134) Ugly spin boxes on macOS 26 (up/down buttons)
* [QTBUG-137203](https://qt-project.atlassian.net/browse/QTBUG-137203) Request to add an option for case sensitivity in
QNetworkRequest::setRawHeader().

### qtactiveqt
* [QTBUG-139731](https://qt-project.atlassian.net/browse/QTBUG-139731) Axserver crashes on exit if command line arguments
passed after standard Qt arguments (removed by QApp)
* [QTBUG-140884](https://qt-project.atlassian.net/browse/QTBUG-140884) dumpcpp generates incomplete .h and .cpp

### qtmultimedia
* [QTBUG-140431](https://qt-project.atlassian.net/browse/QTBUG-140431) apalis-imx6: media Player example fails to play video
* [QTBUG-140122](https://qt-project.atlassian.net/browse/QTBUG-140122) Background Color Difference During Video Playback
Between Windows Media Player and Qt Media Player Example
* [QTBUG-140451](https://qt-project.atlassian.net/browse/QTBUG-140451) TS video playback: no audio on Windows, corrupted audio
on macOS
* [QTBUG-140646](https://qt-project.atlassian.net/browse/QTBUG-140646) Error pops up at the end of playing audio file (mp4a
with ALAC codec) recorded with audio recorder example
* [QTBUG-140558](https://qt-project.atlassian.net/browse/QTBUG-140558) Pulseaudio leaks
* [QTBUG-124734](https://qt-project.atlassian.net/browse/QTBUG-124734) multimedia player example does not obey palette
* [QTBUG-140658](https://qt-project.atlassian.net/browse/QTBUG-140658) audio recorder example: AudioLevel element in gui does
nothing
* [QTBUG-137950](https://qt-project.atlassian.net/browse/QTBUG-137950) Application crash when loading a camera CaptureSession
on Windows
* [QTBUG-141840](https://qt-project.atlassian.net/browse/QTBUG-141840) QSoundEffect hangs when switching source url
* [QTBUG-141789](https://qt-project.atlassian.net/browse/QTBUG-141789) [reg 6.7.3->6.8/9/10] Audio Output Example freezes
* [QTBUG-135598](https://qt-project.atlassian.net/browse/QTBUG-135598) [Windows] Sporadic crashes when call
QVideoFrame::toImage() from working thread

### qttools
* [QTBUG-105097](https://qt-project.atlassian.net/browse/QTBUG-105097) \since says the macro is a function even if it isn't
* [QTBUG-69423](https://qt-project.atlassian.net/browse/QTBUG-69423) QRandomGenerator not random on certain Windows
installations
* [QTBUG-129193](https://qt-project.atlassian.net/browse/QTBUG-129193) Qt compiled with gcc 13 and -march=bdver4/-mtune=bdver4
causes segfaults in tests, downstream applications

### qtdoc
* [QTBUG-139937](https://qt-project.atlassian.net/browse/QTBUG-139937) Missing section in Android's getting started
documentation
* [QTBUG-138093](https://qt-project.atlassian.net/browse/QTBUG-138093) winrt::init_apartment(multithreaded) causes
QFileDialog::getOpenFileName to get stuck
* [QTBUG-138991](https://qt-project.atlassian.net/browse/QTBUG-138991) localization documentation shows wrong catalog name for
Qt WebSockets

### qtlocation
* [QTBUG-140841](https://qt-project.atlassian.net/browse/QTBUG-140841) Submodule update failure in Qt Location after Qt Qml
change
* [QTBUG-139780](https://qt-project.atlassian.net/browse/QTBUG-139780) Qt Positioning: Discrepancy between documented type
names and actual type names

### qtpositioning
* [QTBUG-141558](https://qt-project.atlassian.net/browse/QTBUG-141558) Replace instances of QT_NO_ASCONST with QT_NO_QASCONST

### qtconnectivity
* [QTBUG-140825](https://qt-project.atlassian.net/browse/QTBUG-140825) QBluetoothDeviceInfo::isCached() always returns true on
Windows

### qt3d
* [QTBUG-140939](https://qt-project.atlassian.net/browse/QTBUG-140939) Qt3DExtra after Qt 6.9

### qtwebchannel
* [QTBUG-141648](https://qt-project.atlassian.net/browse/QTBUG-141648) Few WebChannel object registration crashes

### qtwebengine
* [QTBUG-122766](https://qt-project.atlassian.net/browse/QTBUG-122766) QPdfSearchModelPrivate::doSearch warning "not found in
context" happens sometimes
* [QTBUG-140515](https://qt-project.atlassian.net/browse/QTBUG-140515) User-Agent set via QWebEngineUrlRequestInterceptor is
ignored for reloads
* [QTBUG-140029](https://qt-project.atlassian.net/browse/QTBUG-140029) [macOS] Deployment target not detected for Qt Pdf
* [QTBUG-140032](https://qt-project.atlassian.net/browse/QTBUG-140032) [macOS] GnObject_Pdf linker error
* [QTBUG-140234](https://qt-project.atlassian.net/browse/QTBUG-140234) Memory leak on repeated setUrl() calls in QWebEnginePage
with QWebEngineView
* [QTBUG-131443](https://qt-project.atlassian.net/browse/QTBUG-131443) QPdfView mouseEvents don’t have correct position when
scrolled
* [QTBUG-141476](https://qt-project.atlassian.net/browse/QTBUG-141476) <select> element does not work in Weston
* [QTBUG-140321](https://qt-project.atlassian.net/browse/QTBUG-140321) When QT_QPA_PLATFORM is set to wayland, QtWebEngine
cannot select items in a <select> element.
* [QTBUG-139709](https://qt-project.atlassian.net/browse/QTBUG-139709) Qt WebEngine: HTML "select" elements have excessive gap
* [QTBUG-135040](https://qt-project.atlassian.net/browse/QTBUG-135040) macos: Voice Over rect is wrongly calculated for
WebEngine
* [QTBUG-138747](https://qt-project.atlassian.net/browse/QTBUG-138747) Virtual Keyboard is not displayed after selecting the
pull-down menu of the Web with QtWebEngine + QVK + Wayland
* [QTBUG-141739](https://qt-project.atlassian.net/browse/QTBUG-141739) [REG 6.9.2-6.9.3] Sporadic deadlocks on WebEngineView
destruction
* [QTBUG-141214](https://qt-project.atlassian.net/browse/QTBUG-141214) WebEngine freezes UI
* [QTBUG-136637](https://qt-project.atlassian.net/browse/QTBUG-136637) Missing libxml2.so.2 with libxml2 2.14
* Update bundled libpng to version 1.6.52
  * CVE-2025-66293
  * CVE-2025-65018
  * CVE-2025-64720
  * CVE-2025-64506
  * CVE-2025-64505
* Security patch level 142.0.7444.176
  * CVE-2025-24928
  * CVE-2025-13224
  * CVE-2025-13223
  * CVE-2025-13042
  * CVE-2025-12726
  * CVE-2025-12443
  * CVE-2025-12441
  * CVE-2025-12438
  * CVE-2025-12433
  * CVE-2025-12429
  * CVE-2025-11756
  * CVE-2025-11460
  * CVE-2025-6021

### qtdatavis3d
* [QTBUG-138512](https://qt-project.atlassian.net/browse/QTBUG-138512) The classes in the Qt DataVisualization module do not
use the application's QLocale by default.

### qtvirtualkeyboard
* [QTBUG-126402](https://qt-project.atlassian.net/browse/QTBUG-126402) QML virtual keyboard behavior regression between 5.x and
6.x
* [QTBUG-137731](https://qt-project.atlassian.net/browse/QTBUG-137731) Shadow Input is not properly displayed with
DesktopInputPanel with fullScreenMode = true
* [QTBUG-140553](https://qt-project.atlassian.net/browse/QTBUG-140553) qmllint does not recognize
VirtualKeyboardSettings.wordCandidateList
* [QTBUG-140521](https://qt-project.atlassian.net/browse/QTBUG-140521) QML InputMethod crashes
* [QTBUG-136149](https://qt-project.atlassian.net/browse/QTBUG-136149) Qt Virtual Keyboard: Add alt texts

### qtquick3d
* [QTBUG-140392](https://qt-project.atlassian.net/browse/QTBUG-140392) Material.OpaquePrePassDepthDraw Option Causing Graphical
Artifacts with Instancing and CustomMaterial
* [QTBUG-140670](https://qt-project.atlassian.net/browse/QTBUG-140670) Regression: Item2D not updated correctly
* [QTBUG-139616](https://qt-project.atlassian.net/browse/QTBUG-139616) Setting ExtendedSceneEnvironment.adjustmentContrast
causes scene to go black
* [QTBUG-139324](https://qt-project.atlassian.net/browse/QTBUG-139324) Quick3D Frame view is empty in creator QML profiler
* [QTBUG-140780](https://qt-project.atlassian.net/browse/QTBUG-140780) Setting Sphere Geometry pickable: true, causes crash in
Quick 3D
* [QTBUG-140855](https://qt-project.atlassian.net/browse/QTBUG-140855) Qt Quick3d automatic LoD not working With CustomMaterial
* [QTBUG-140857](https://qt-project.atlassian.net/browse/QTBUG-140857) Qt Quick3d automatic LoD: Visual Artifacts with enabled
OpaquePrePassDepthDraw on any other object on same scene
* [QTBUG-140715](https://qt-project.atlassian.net/browse/QTBUG-140715) Qt Quick3d LoD with Instance dirty table is not updated
correctly.
* [QTBUG-141222](https://qt-project.atlassian.net/browse/QTBUG-141222) OpenXR: xrWaitFrame() blocks the main thread

### qtshadertools
* [QTBUG-141348](https://qt-project.atlassian.net/browse/QTBUG-141348) ERROR: AddressSanitizer: stack-buffer-overflow

### qthttpserver
* [QTBUG-138410](https://qt-project.atlassian.net/browse/QTBUG-138410) QtHttpServer: The HTTP/1.0 support is incomplete

### qtgrpc
* [QTBUG-129286](https://qt-project.atlassian.net/browse/QTBUG-129286) GRPC: Implement HTTP/2 dataframe decompression
* [QTBUG-141780](https://qt-project.atlassian.net/browse/QTBUG-141780) Top flaky test:
QtGrpcClientEnd2EndTest::clientHandlesCompression

### qtquickeffectmaker
* [QTBUG-140905](https://qt-project.atlassian.net/browse/QTBUG-140905) [REG: 6.9.1 -> 6.10] Del key not usable in QQEM code
editor

Known Issues
------------

* Check that your system meets Qt's requirements:
https://doc.qt.io/qt-6.8/supported-platforms.html

* The RTA (release test automation) reported issues in Qt 6.8.x:
https://qt-project.atlassian.net/issues/?filter=10287

* See Qt 6.8 known issues from:
https://wiki.qt.io/Qt_6.8_Known_Issues

* Qt 6.8.6 Open issues in Jira:
https://qt-project.atlassian.net/issues/?filter=18451


Credits for the release goes to:
---------------------------------

Eirik Aavitsland  
Chris Adams  
Laszlo Agocs  
Konsta Alajärvi  
Stanislav Aleksandrov  
Dimitrios Apostolou  
Vladimir Belyavsky  
Nicholas Bennett  
Tim Blechmann  
Eskil Abrahamsen Blomfeldt  
Joerg Bornemann  
Assam Boudjelthia  
Marcell Brauner  
Kai Uwe Broulik  
Michael Brüning  
Eren Bursali  
Olivier De Cannière  
Alexei Cazacov  
Kaloyan Chehlarski  
Wang Chuan  
Alexandru Croitor  
Mitch Curtis  
Giuseppe D'Angelo  
Pavel Dubsky  
Artem Dyomin  
Alexey Edelev  
Oliver Eftevaag  
Christian Ehrlicher  
Andreas Eliasson  
John Paul Adrian Glaubitz  
Julian Greilich  
Robert Griebl  
Kaj Grönholm  
Richard Moe Gustavsen  
Lucie Gérard  
Mikko Hallamaa  
Moss Heim  
Ulf Hermann  
Øystein Heskestad  
Volker Hilsheimer  
Samuli Hölttä  
Masoud Jami  
Morteza Jamshidi  
Allan Sandfeld Jensen  
Jonas Karlsson  
Ilya Katsnelson  
Igor Khanin  
Ali Kianian  
Friedemann Kleint  
Michal Klocek  
Sze Howe Koh  
Jarkko Koivikko  
Tomi Korpipaa  
Jani Korteniemi  
Fabian Kosmale  
Santhosh Kumar  
Kai Köhne  
Inho Lee  
Frédéric Lefebvre  
Jie Liu  
Robert Löhning  
Thiago Macieira  
Jan Moeller  
Marc Mutz  
Antti Määttä  
Andy Nichols  
Mårten Nordheim  
Dennis Oberst  
Karim Pinter  
Joni Poikelin  
Rami Potinkara  
Sakaria Pouke  
Dheerendra Purohit  
MohammadHossein Qanbari  
Liang Qi  
Topi Reinio  
Konstantin Ritt  
Kaarle Ritvanen  
Shawn Rutledge  
Ahmad Samir  
Mike Senter  
Luca Di Sera  
Nick Shaforostov  
Sami Shalayel  
Kristoffer Skau  
Nils Petter Skålerud  
Ivan Solovev  
Axel Spoerl  
Christian Strømme  
Tarja Sundqvist  
Lars Sutterud  
Jan Arve Sæther  
Morten Sørvig  
Elias Toivola  
Paul Olav Tvete  
Peter Varga  
Bror Wetlesen Vedeld  
Tor Arne Vestbø  
Olli Vuolteenaho  
Michael Weghorn  
Edward Welbourne  
Paul Wicking  
Piotr Wiercinski  
Oliver Wolff  
Semih Yavuz  
Michał Łoś  
