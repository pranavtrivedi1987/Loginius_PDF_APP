# Scanner implementation tracking

## Required behavior

- No fixed page-sized guide.
- Detect the visible document boundary from live camera frames.
- Estimate the four page corners and continuously update them as the page moves or perspective changes.
- Draw the four ruler/boundary lines to the detected page geometry, including correct preview crop/rotation coordinate mapping.
- Derive displayed page width and height from the detected quadrilateral rather than a preset aspect ratio.
- Keep manual corner adjustment and perspective correction after capture.

## Known issue in the previously delivered ZIP

The last delivered `LoginiusPDF_color_visibility_fix.zip` was based on a reduced project snapshot and does not contain `MergePdfScreen.kt` or `PdfLibraryScreen.kt`. It is not a safe full-project baseline for further changes. The complete source archive needs to be committed before implementation work continues, so existing PDF library and merge features are not lost.

## Next implementation steps

1. Commit the complete Android Studio project source and Gradle configuration.
2. Correct live contour detection and stabilize corner tracking.
3. Map analyzer coordinates to the actual CameraX preview crop/rotation before drawing overlays.
4. Build and verify on Android Studio; record any remaining compile errors.
