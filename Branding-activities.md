## Branding activities for Preview releases

* Create and push a new release branch, e.g.: `release/8.0-preview5`.
* Create a new publishing channel for the snapped release:
    ```powershell
    # <release version> is something like "8.0-preview5"
    # <release channel> is something like ".NET 8 Preview 5"
    darc add-default-channel --repo https://github.com/dotnet/extensions --branch release/<release version> --channel '<release channel>'
    ```
* Create a new subscription for the snapped release:
    ```powershell
    # <release version> is something like "8.0-preview5"
    # <release channel> is something like ".NET 8 Preview 5"
    darc add-subscription --source-repo 'https://github.com/dotnet/aspnetcore' --target-repo 'https://github.com/dotnet/extensions' --target-branch 'release/<release version>' --channel '<release channel>' --update-frequency EveryDay --trigger
    darc add-subscription --source-repo 'https://github.com/dotnet/arcade' --target-repo 'https://github.com/azure/dotnet/extensions' --target-branch 'release/<release version>' --channel '.NET Eng - Latest' --update-frequency EveryWeek --trigger
    ```
* Update merge policies for the new subscriptions with the following:
    ```
    Merge Policies:
    - Name: AllChecksSuccessful
      Properties:
        ignoreChecks:
        - WIP
        - license/cla
    ```
    Run the following command:
    ```powershell
    darc update-subscription --id <subscription id>
    ```
* Create [new milestone](https://github.com/dotnet/extensions/milestones) (e.g.: `8.0 Preview6`)
* Update `PreReleaseVersionIteration` in [eng/Versions.props](https://github.com/dotnet/extensions/blob/7b7deb411dd0ceadcff22106ada65874a3b9adbc/eng/Versions.props#L7) to match the preview iteration.
* Update the milestone in [.github/fabricbot.json](https://github.com/dotnet/extensions/blob/7b7deb411dd0ceadcff22106ada65874a3b9adbc/.github/fabricbot.json#L648).
* Commit the changes to the main branch.
