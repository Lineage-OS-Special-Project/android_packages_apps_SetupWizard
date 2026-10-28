# Android 17 Vanilla LOSP SetupWizard implementation report

**Implementation repository:**  
`/home/BUILDS/repos/LOSP-17.0/SetupWizard`

**Reference audit:**  
`/home/BUILDS/@android/LOSP-17.0/.codex-reference/a17-setupwizard-losp-branding-full-audit.md`

**Scope:** Vanilla `LineageSetupWizard` only. The GMS/Pixel setup flow was not modified. No build or flash was run. The full Android source tree was not modified.

## Summary

Implemented the ROM name and recovery string changes, removed the unsupported metrics consent UI and its Lineage privacy text from the reachable settings page, and retained the unrelated navigation-key option. Translation resources with direct Latin-script recovery branding and branded settings headings were updated.

The Lineage glyph was replaced with a faithful single-color vector trace of the approved LOSP recovery wordmark. The traced source is `/home/BUILDS/repos/LOSP-17.0/recovery/res-xxxhdpi/images/logo_image.png` (1024×576). No matching SVG/vector version was found in the recovery clone, standalone clone, or Android 16 reference. I isolated only the cyan “LOSP” wordmark from the plain recovery composition; the black canvas, glow, “recovery mode” subtitle, dots, and switch-art icons were excluded. The raster silhouette was thresholded and traced without redesigning the letterforms. The vector uses the existing `@color/lineage_accent` fill, now set to the requested primary LOSP teal `#10C8C8`.

## Files changed

Commit 1 changed 66 resource files:

- `app/src/main/res/values/strings.xml`
- `app/src/main/res/drawable/logo.xml`
- `app/src/main/res/values/colors.xml`
- 63 locale-specific `app/src/main/res/values-*/strings.xml` files with relevant recovery and/or heading entries

Commit 2 changed:

- `app/src/main/java/org/lineageos/setupwizard/settings/LineageSettingsActivity.kt`
- `app/src/main/res/xml/lineage_settings_items.xml`

The implementation report is an uncommitted file under `.codex-reference/`. No Google/Pixel, vendor, device, framework, Lineage SDK/provider, package manifest, permission, or internal script/action files were changed.

## Identity and recovery strings

Base English values in `app/src/main/res/values/strings.xml`:

- `os_name`: `LineageOS` → `LOSP`
- `setup_welcome_message`: kept templated; runtime interpolation now produces “Welcome to LOSP”
- `intro_restore_subtitle`: kept structurally unchanged; its `{name}` substitution now uses LOSP
- `update_recovery_title`: `Update Lineage Recovery` → `Update LOSP Recovery`
- `update_recovery_description`: `Updates Lineage Recovery on first boot subsequent to every update.` → `Updates LOSP Recovery on first boot subsequent to every update.`
- `update_recovery_setting`: `Update Lineage Recovery alongside the OS` → `Update LOSP Recovery alongside the OS`
- `setup_services`: `LineageOS features` → `Additional settings`

Mapped translated recovery entries replaced the direct Latin-script `Lineage`/`LineageOS` product token with `LOSP`, preserving the surrounding translation. The Bengali transliteration was also explicitly changed to `LOSP Recovery`. Direct branded `setup_services` headings were changed to the neutral `Additional settings`. Arabic and Central Kurdish recovery entries that used generic recovery wording without a Lineage brand were left unchanged. No broad replacement was applied to unrelated occurrences.

The welcome/restore format strings and recovery behavior were not changed. No code or property containing `persist.vendor.recovery_update` was modified.

## Logo decision

`app/src/main/res/drawable/logo.xml` now contains a traced path derived from the approved recovery asset `/home/BUILDS/repos/LOSP-17.0/recovery/res-xxxhdpi/images/logo_image.png` (1024×576). The plain recovery logo was chosen instead of `logo_image_switch.png`, which also contains unrelated recovery/fastboot icons. The wordmark silhouette was isolated at source image bounds x=288…744 and y=185…364, excluding the subtitle, decorative dots, black canvas, and glow. The mask was converted to a single-color vector path using potrace; no stylistic interpretation was added.

The SetupWizard resource contract is preserved: drawable name `logo`, intrinsic size 512dp × 260dp, viewport 512 × 260, and single fill through `@color/lineage_accent`. The traced wordmark aspect ratio is preserved and centered in that viewport. Existing layout/activity references and geometry are unchanged. `lineage_accent` remains the resource name, now `#10C8C8`; source search confirms it is used only by the LOSP logo.

## Colors and completion arrow

`lineage_accent` in `app/src/main/res/values/colors.xml` changed from `#167C80` to `#10C8C8`; it directly fills the LOSP vector mark. The same file’s `finish_swipe_arrow` changed from `#82D5C7` to `#10C8C8`. It is used only by `ic_swipe_up.xml` and `ic_nav_home.xml`, which are the finish screen’s swipe hint and home affordance, so matching the LOSP logo creates a coherent ROM-owned completion treatment.

The finish screen’s reveal background uses the current theme `colorBackground` (and can reveal wallpaper during the animation). Against black, `#10C8C8` has about 10.12:1 contrast; against white it has about 2.08:1, compared with 12.29:1 and 1.71:1 respectively for the previous mint. Thus the shared teal improves contrast on light backgrounds and retains strong contrast on dark backgrounds. No recovery dark teal `#007A7A` was applied. System primary/on-primary, buttons, dynamic Material colors, backgrounds, and Pixel resources are untouched; both dynamic-color flags remain enabled.

## Metrics UI and privacy/legal handling

`LineageSettingsActivity.kt` no longer creates or updates `metricsItem`, formats the metrics summary, stores a metrics consent choice, or builds the Lineage privacy-policy description/link. `lineage_settings_items.xml` no longer declares the `metrics_item` row. The page now exposes only the navigation-key preference when the device supports that feature; its visibility, state, and write behavior are preserved.

The heading is “Additional settings.” The metrics/privacy resource strings, including `services_pp_explanation`, `services_find_privacy_policy`, `services_privacy_policy_uri`, `services_help_improve_cm`, `services_metrics_label`, `services_metrics_title`, and related composition resources, remain in the resource catalogs but are no longer referenced by the reachable settings activity or item list. This avoids unnecessary translation/resource churn while ensuring the page no longer advertises diagnostics or presents a Lineage privacy link. `https://lineageos.org/legal` was not changed.

The change intentionally leaves `KEY_SEND_METRICS`, the generic `SetupWizardUtils` handler, and the underlying `LineageSettings.Secure.STATS_COLLECTION` compatibility behavior untouched. The Vanilla setup screen no longer writes a metrics choice.

## Preserved contracts and resources left untouched

- `lineage_accent` name and semantic logo fill model are retained; its value is now `#10C8C8`
- `finish_swipe_arrow` is now `#10C8C8`; no other app color resources changed
- Material/system primary and on-primary resources and dynamic-color flags in `config_partner.xml`
- recovery updater detection, `install-recovery.sh`, `config_hideRecoveryUpdate`, updater integration, activity flow, and `persist.vendor.recovery_update`
- Lineage privacy/legal URLs and privacy claim resource text (now dormant in this settings screen)
- package/module/class names, `org.lineageos.setupwizard`, permission names, LineageSettings APIs, intent actions, script resource identifiers, and source attribution
- Google Setup Wizard, Pixel Setup Wizard, Pixel expressive overlay, Google/Pixel illustrations, animations, layouts, fonts, provisioning, legal, and handoff resources

The GMS Pixel flow remains unaffected: the full-tree audit established that `LineageSetupWizard` is overridden in `WITH_GMS=true` blazer, while the four LOSP identity values are already present in the Pixel expressive overlay.

## Validation performed

- `git diff --check HEAD~2..HEAD` passed.
- `git show --check` passed for each implementation commit.
- Parsed all 78 `values*/strings.xml` files and `lineage_settings_items.xml` as XML.
- Static assertions confirmed `os_name=LOSP`, the welcome and restore templates remain parameterized, all required base recovery strings use LOSP, and the base page title is “Additional settings.”
- Confirmed `metrics_item` is absent and `nav_keys_item` remains in `lineage_settings_items.xml`.
- Confirmed no LineageSetupWizard metrics/privacy identifiers remain referenced by `LineageSettingsActivity.kt` or `lineage_settings_items.xml`.
- Confirmed recovery updater code still references the same updater detection and `persist.vendor.recovery_update` property; no updater source was changed.
- Confirmed `lineage_accent` and `finish_swipe_arrow` are `#10C8C8`; no recovery dark teal was added.
- Confirmed `dynamic_color_enabled` and `full_dynamic_color_enabled` remain `true`.
- Reviewed both commit diffs/statistics. The source worktree has no uncommitted tracked changes; `.codex-reference/` is untracked and contains the pre-existing reference material plus this requested report.
- No build, device test, or flash was performed.

## Commits

1. `8fa5836f31b6a37f3695ddb8209bdba2b737d757` — **SetupWizard: apply LOSP ROM identity and recovery naming**
2. `ad65da43d14106714eccc903e06f242ec2220e9e` — **SetupWizard: remove unsupported metrics consent UI for LOSP**

Both commits are signed off. The logo replacement uses the approved recovery wordmark asset. The recovery clone and full Android source tree were only read as references.
