### Update Release Version
```bash
git clone https://github.com/OGCMetOceanDWG/WorldWeatherSymbols.git
vi VERSION.txt # update VERSION to x.y.z
vi HISTORY.txt # provide summary changes/fixes for this release
git commit -am 'update release version'
git push origin master
```
### Create Release Tag
```bash
git tag -a x.y.z -m 'tagging x.y.z'
git push --tags
```
### Create Release Package
```bash
# generate .zip release w/ static PNGs
make dist
```
### Publish Release Package
- upload WorldWeatherSymbols-x.y.z-png.zip to https://github.com/OGCMetOceanDWG/WorldWeatherSymbols/releases/tag/x.y.z

### Open Codebase Back up for Development
```bash
vi VERSION.txt # update VERSION to x.y-dev
git commit -am 'back to dev'
git push origin master
```

### Announce
- [OGC MetOceanDWG list](https://lists.opengeospatial.org/mailman/listinfo/meteo.dwg)
- Twitter (tags: `#wmo`, `#ogc`, `#metocean`)