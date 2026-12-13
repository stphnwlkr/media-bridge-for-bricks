# Changelog

## 1.4.0
- Add optional visual image focal points with a draggable marker, rule-of-thirds guides, and a live crop preview.
- Set a default in the Enhanced Media Manager and an optional featured-image override in the WordPress post sidebar.
- Apply positions as frontend CSS defaults in Bricks and WordPress so element styles can override them without `!important`.
- Reuse existing attachment positions saved by Media Focus Point.

## 1.3.2
- Retested upload, insert, and featured-image optimization on WordPress 7.2.
- Skip oversized JPEGs before Cimo decoding and explain Uplink’s megapixel cutoff.
- Optimize eligible WordPress image sizes during insertion while preserving originals above the 40-megapixel limit.
- Keep the standalone Media Library and omit the experimental block-editor Media Manager.

## 1.3.1
- Keep the upload window open until queued files finish processing. Uploaded images become selectable after the batch completes.
- Optimize existing images from the enhanced media picker before inserting them or setting a featured image.

## 1.3.0
* Tested with WordPress 7.2.
* Add an optional WebP optimizer for JPEG and PNG files in the enhanced upload queue when Cimo is unavailable. Preview the smaller file or switch back to the original before uploading.

## 1.2.2
* Fixes an issue where clicking a Ramka Gallery thumbnail in Gutenberg could open the image inside the editing frame and trigger an editor error. Thumbnails now select the gallery block in the editor.

## 1.2.1
* Saves changes to title, alt text, caption, and description when you leave a field, including when you click into another field or press Tab. Save also commits changes. Typing no longer triggers save requests.
* Shows the save confirmation below the inspector controls so it stays clear of the buttons.
* Defaults Ramka Gallery to a cropped mosaic and adds tile aspect-ratio options for original proportions, square, 4:3, 16:9, and 4:5. The lightbox shows the full photo.
* Adds an aperture button to view available EXIF photo details in the Ramka lightbox.
* Fixes oversized lazy-loaded thumbnails that could make the gallery jump when changing photos.

## 1.2.0
* Adds the separate Ramka Gallery block with the demo’s masonry photo wall, Peek and Theater views, scroll-snap navigation, zoom, and pull-to-dismiss.
* Adds a per-gallery opening view and visible photo limit with a +N tile in the Ramka Gallery and the existing custom Collection Gallery.

## 1.1.2
* Uses the original Dark appearance spacing as the shared layout for Light, Dark and Auto, with 18px manager padding.

## 1.1.1
* Fixes uploads being assigned to folders selected in previously closed media windows.
* Observes REST upload completion even when WordPress silently clears the uploading flag.
* Captures each upload destination when the file enters the queue, including Uncategorized.
* Keeps manager spacing and height consistent in Light, Dark and Auto appearance modes, including mobile layouts.
* Shows the installed version beside the WordPress media manager title.

## 1.1.0
* Automatically generates missing AVIF image sizes in the browser when the host lacks AVIF editing support, with custom crop support, progress and retry without duplicate uploads.
* Adds missing-size repair for existing images in Media Health. Preserves original AVIF files and EXIF, and validates attachment permissions and generated files.

* Fixes dialog and lightbox keyboard focus, background isolation, inspector keyboard scrolling, and accessibility labels. Uses Media Manager Settings for settings links.

* Restores Show EXIF in inspector in Enhanced display options and adds an administrator-controlled default on the EXIF settings tab.
* Adds Keep originals to native WordPress upload dialogs and the Add Media screen, allowing Cimo to be bypassed for metadata preservation.
* Refreshes native WordPress folder views and counts after uploads, deletions and folder assignment changes. Allows same-format recompression of existing and Cimo-optimized WebP images.
* Renames the plugin Uplink Media Manager and enables its WordPress features with any theme. Bricks integration is optional. Existing folder records, settings, shortcodes and block identifiers are retained.

* Fixes activation without Bricks, guards all required provider interfaces, uses the WordPress file uploader for conversion staging and bounds serialized reference traversal.
* Documents bundled editable source and limits notification assets to supported media and editor screens.

* Ports the Enhanced Manager interface and fixes from Etch 2.7.0, with local Web Awesome controls, consistent spacing, joined button groups, unified search and corrected input styling.
* Adds a dedicated Compression settings tab and administrator image-size exclusions honored by All sizes, with per-image overrides in Selected sizes.
* Adds drag-to-move folder assignment while retaining unrelated folder memberships and multiple-assignment actions.
* Refines inspector scrolling, compact format previews, large-preview quality controls, outside-click dismissal, close buttons and keyboard focus outlines.
* Adds local open-source Lucide outline icons, a compact selection toolbar with an information popup, and persistent error feedback.
* Adds Google Maps and Apple Maps links to photo-location maps and loads maps when opening Enhanced from the WordPress-default workflow.

* Adds All sizes, Main image only and Selected sizes with custom-size coverage, reversible partial conversion, and locally bundled Web Awesome controls.

* Adds preview-first image comparisons with per-format quality sliders and larger before-and-after previews.
* Adds quality adjustment, savings and Apply compression inside the larger preview.
* Adds a compression switch and WebP, AVIF, JPEG XL and JPG format settings. WebP and AVIF default on.
* Adds independent role permissions for compression and restoration. Both default to administrators; upload and image-edit permissions remain required.
* Adds JPEG XL fallback information beside the format heading and improves padding, keyboard controls and color contrast.


## 1.0.0
* Prepare the tested beta.15 feature set for the initial WordPress.org release.
* Use a numeric release version, matching package metadata and the prefixed gallery shortcode.


## 1.0.0-beta.15
* Show a prominent progress overlay during image comparison, encoding, saving and restoration.
* Keep processing status readable in light and dark appearances and prevent interaction until the operation finishes.


## 1.0.0-beta.14
* Add local WebP, AVIF and JPEG XL comparison and conversion across all stored image sizes, without Cimo Pro.
* Move compression, comparison, saved statistics and restoration into the Optimization tab.
* Update WordPress content, Bricks data and serialized settings for WebP/AVIF; retain original files for external links and restoration.
* Serve JPEG XL as optional picture sources with original-format fallbacks.
* Preserve EXIF through retained originals and save quality, completion time and per-size savings.


## 1.0.0-beta.13
* Fix post-upload PNG optimization with a locally bundled PNG compressor, matching the compressor used by Cimo Pro.
* Keep image formats and dimensions unchanged and retain Cimo backups. Report per-file errors and treat equal-size results as unchanged.


## 1.0.0-beta.12
* Count folder assignments independently of attachment parent publication status.
* Automatically refresh existing folder counters on an administrator visit after updating.
* Show checked and already-present assignments in import progress and completion.
* Clarify how to resume saved progress after an interrupted request.


## 1.0.0-beta.11
* Show a simple empty state when no source has folders available; hide import and cleanup controls.


## 1.0.0-beta.10
* Do not restore a completed import selection when the source has no folders left.
* Keep pending post-import actions tied to their original source.


## 1.0.0-beta.9
* Distinguish active, inactive and removed source plugins from retained folder data.
* Add optional verified legacy folder cleanup after import and a separate cleanup action.
* Deactivate site-active sources when authorized while preserving network activation.
* Bind cleanup to the current site, completed imports, explicit consent and preserved assignments.


## 1.0.0-beta.8
* Add Wicked Folders, Folders by Premio, Enhanced Media Library and WP Media Folder imports alongside HappyFiles.
* Add source detection and media-assignment counts, including retained records from inactive plugins.
* Preserve source-specific mappings, media-only scope and original options when resuming.
* Preserve new Wicked Folders sibling positions and omit synthetic WP Media Folder roots.


## 1.0.0-beta.7
* Add a resumable, administrator-only HappyFiles folder and media-assignment import.
* Add a Bricks folder-provider preference and documentation links.
* Match Enhanced Manager settings styling and help text to the original bridge.
* Harden media permissions and protected image metadata.


## 1.0.0-beta.6
* Add Cimo Pro post-upload optimization for the full image and remaining generated image sizes in the enhanced inspector.
* Keep Cimo backups, original formats and dimensions, and refresh optimization details after processing.
* Read original EXIF from Cimo backups when available.
* Add Gutenberg gallery and slideshow blocks using shared Uplink Media Manager folders.
* Hide Optimize on images with existing Cimo optimization data.


## 1.0.0-beta.5
* Bundle Leaflet 1.9.4, its readable source, images and BSD license inside the plugin.
* Add a separate external-map opt-in and service/privacy disclosures.

## 1.0.0-beta.4
* Add a GPS location map to both EXIF inspectors using Bricks' Leaflet library.
* Add satellite imagery, an OpenStreetMap layer, and a photo-location marker.
* Load maps only when GPS is enabled and valid coordinates are present.

## 1.0.0-beta.3
* Show the EXIF inspector tab automatically when metadata is present.
* Read Nikon lens tags and embedded EXIF when WordPress metadata contains empty defaults.

## 1.0.0-beta.2
* Match the original bridge admin UI.
* Add optional CIMO integration and optimization details.
* Add EXIF fields to the Bricks dynamic-data picker.

## 1.0.0-beta.1
* Initial Bricks-only release with enhanced and WordPress media views.
* Shared folders through the Bricks 2.4 media-folder provider API.
* Independent settings and folder storage with unrestricted nesting.
