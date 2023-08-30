To release new extension version, please fellow the steps below
1. Create new branch out of `main` called `release/v<VERSION>`
```sh
git checkout main
git pull
git checkout -b release/v<VERSION>
```
2. Install dependencies
```sh
npm ci
```
3. Generate new release
```sh
npm run generate:release
```
4. Fix any typos in the `CHANGELOG.md` file, then update the tag with latest changes
```sh
git tag -fa v<VERSION>
```
5. Package the extension
```sh
npm run package
```
6. Upload the package to Artifactory following this pattern `<VERSION>/vs-code-extension-for-project-credential-digger-<VERSION>.vsix`
7. Push the extension to the [marketplace](https://marketplace.visualstudio.com/manage) either via UI or by running
```sh
npm run publish
```
8. Push to GitHub
```sh
git push --follow-tags origin release/v<VERSION>
```
9. Create a PR, squash & merge to main
10. Create a release from the tag `v<VERSION>`