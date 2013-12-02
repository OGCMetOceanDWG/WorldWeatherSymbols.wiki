```
git clone https://github.com/OGCMetOceanDWG/WorldWeatherSymbols.git
vi VERSION.txt # update VERSION to x.y.z
vi HISTORY.txt # provide summary changes/fixes for this release
git commit -am 'update release version'
git push origin master
git tag -a x.y.z -m 'tagging x.y.z'
git push --tags
# generate static PNGs
make zip
# upload WorldWeatherSymbols-x.y.z-png.zip to https://github.com/OGCMetOceanDWG/WorldWeatherSymbols/releases/tag/x.y.z
vi VERSION.txt # update VERSION to x.y-dev
```