⚠️ _Note: we no longer release new versions of the Delivery SDK via AppVeyor's UI_

# Milestones:
- use [milestones](https://github.com/Kentico/delivery-sdk-net/milestones) to track what's about to be released (merged PRs)
  - **Title:**
    - when there is no milestone, [create a new one called vNext](https://github.com/Kentico/delivery-sdk-net/milestones/new)
    - once there are issues/PRs assigned to a milestone, rename it according to [SemVer](https://semver.org)
  - **Description:** use a milestone's description to keep track of fixed issues and breaking changes (to be used later when releasing a new version)

# Releasing a new version:
Once you're happy with the state of the `master` branch and want to release a new version:

1. Go to [Releases](https://github.com/Kentico/delivery-sdk-net/releases)
2. [Draft a new release](https://github.com/Kentico/delivery-sdk-net/releases/new)
    - Tag: version according to [SemVer](https://semver.org), e.g. (4.0.0)
    - Title: empty
    - Description: empty
    - Pre-release: empty
3. Publish the release
4. Wait for the [build to complete](https://ci.appveyor.com/project/kentico/deliver-net-sdk)
    - It'll upload new NuGet packages to NuGet.org (including symbol packages)
    - It'll upload new NuGet packages to the new GitHub release and create a link to NuGet.org
5. Click "Edit release" on GitHub
6. Copy & paste release notes from the current milestone (fixed issues, breaking changes, etc.) and save it
7. Close the current milestone and create a new one called `vNext`

