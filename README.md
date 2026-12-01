# Bavi-Geometry Tools — VCC listing

VRChat Creator Companion (VCC) listing for **Bavi-Geometry Tools**: copy body blendshapes onto clothing, transfer
bone weights, and edit meshes in Unity's Scene view. Documentation: https://rappyr.github.io/Bavi-Geometry-Tools/

**Add to VCC:** open https://rappyr.github.io/Bavi-Geometry-VPM/ and press *Add to VCC*, or in VCC: *Settings >
Packages > Add Repository* and paste:

```
https://rappyr.github.io/Bavi-Geometry-VPM/index.json
```

## Packages

| Package | Repository |
|---|---|
| Bavi-Geometry Tools (`com.bavi.geometry`) | https://github.com/Rappyr/Bavi-Geometry-Tools |
| Bavi Shape Sliders (`com.bavi.shapesliders`) | https://github.com/Rappyr/Bavi-Shape-Sliders |

Bavi Scene Backup and Bavi Motion Patcher, utilities apart from the geometry tools, are in the Bavi Utilities listing:
https://rappyr.github.io/Bavi-VPM/

## Maintaining

* The listing is built from the GitHub releases of the repositories in [`source.json`](source.json) by VRChat's
  [package-list-action](https://github.com/vrchat-community/package-list-action) and published to GitHub Pages
  (from VRChat's [template-package-listing](https://github.com/vrchat-community/template-package-listing)).
* It rebuilds when `source.json` changes on `main`. After releasing a package, run **Build Repo Listing** from the
  Actions tab (or `gh workflow run build-listing.yml -R Rappyr/Bavi-Geometry-VPM`).
