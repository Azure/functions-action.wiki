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

### Readings
[Official Versioning](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md)