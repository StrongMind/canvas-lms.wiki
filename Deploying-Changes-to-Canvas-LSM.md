

# Deploy Changes From the Shim to Staging
```cd canvas-lms
git pull --recurse-submodules
cd vendor
git submodule update --init
cd canvas_shim
git checkout master
cd canvas-lms/vendor
git status
git add .
git status
```

