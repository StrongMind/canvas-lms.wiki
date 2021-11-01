

# Deploy Changes From the Shim to Staging
## Commit to the canvas-lms Repository
```
cd canvas-lms
git pull --recurse-submodules
cd vendor
git submodule update --init
cd canvas_shim
git checkout master
cd canvas-lms/vendor
git add .
git commit
git push
```

## Commit Changes to the canvas-docker
```
cd canvas-docker
git submodule update --init
cd canvas-lms
git checkout master
git pull
git log ## to confirm your commit is there
cd canvas-docker
git add .
git commit
git push
```
This can take about 20 minutes as docker images are being uploaded into Docker Hub



