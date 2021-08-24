### How user select our GitHub Actions
In the following sections:
```yaml
- name: E2E Run Azure Functions Action
  uses: Azure/functions-action@v1
  id: functionapp_id
  with:
    app-name: ${{ env.AZURE_FUNCTIONAPP_NAME }}
    package: '${{ env.AZURE_FUNCTIONAPP_PACKAGE_PATH }}/output'
    publish-profile: ${{ secrets.GAE_FA_DOTNET3_LCON }}
```
The GitHub Host Runners only care about your GitHub repository location and branch name (e.g. Azure/functions-action@v1). So we need to release 

### How to do a release
1. Force push your content onto `releases/v1` branch.
2. Build the artifact with `npm install` and `npm run build`.
3. Add required lib and node_modules for dependencies using `git add lib node_modules -f`
3. Add a new commit again with `git add .` and `git commit -m "<message>"`
4. Git push the latest commit with the artifact onto `releases/v1`
5. Tag the latest commit with `git tag -m "v1.x.x" -a "v1.x.x"`
6. Push the tag onto Azure/functions-action, `git push origin v1.x.x`
7. Move the `v1` and point it to the latest commit by
  - Delete original v1 tag `git tag -d v1` and `git push --delete origin v1`
  - Make v1 point to the latest commit `git tag -m "v1" -a "v1"`
  - Push the new v1 tag onto Azure/functions-action, `git push origin v1`
8. Write up the release documentation in https://github.com/Azure/functions-action/releases.
  - You only need to write a release note for `v1.x.x`.
  - Do not write a release note for `v1` since it is constantly moving.

### Readings
[Official GitHub Action Versioning Guideline](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md)