# Deployment
Press CSS uses a simple script ([deploy.sh](https://github.com/frontiersusa/press-css/blob/master/deploy.sh)) to deploy to this repository. It does the following:
1. Updates [browserslist-stats.json](https://github.com/frontiersusa/press-css/blob/master/browserslist-stats.json). This will open the browser and ask for access to the Google Analytics account for Frontiers USA.
2. Bumps the current version using [release-it](https://github.com/webpro/release-it#readme).
3. After bumping, [release-it](https://github.com/webpro/release-it#readme) will also deploy to this repo while being able to create a new release.