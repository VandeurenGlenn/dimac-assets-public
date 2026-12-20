# Dimac Assets · Publicatie

GitHub Actions maakt de publieke WebP-bestanden en fotolijsten voor GitHub Pages.
De private beheerapp levert alleen de foto's die voor publicatie klaarstaan.
Deze repository bewaart de publicatieworkflow. De gegenereerde foto's staan
in de Pages-deployment.

Uploads appear in `originals/<asset-id>`. The original bytes are preserved without
renaming the asset ID. Processed WebP widths and safe SVG files live in
`variants/<asset-id>/`. The Pages workflow deploys a separate artifact with the
media selected in published projects. Both directories in this repository are public.
