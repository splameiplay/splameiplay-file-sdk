<h1 align="center">
	<span align="center">SplameiPlay File SDK
</h1>
<p align="center">
	<img src="https://img.shields.io/github/check-runs/splameiplay/splameiplay-file-sdk/main">
	<img src="https://img.shields.io/github/issues/splameiplay/splameiplay-file-sdk">
	<img src="https://img.shields.io/github/license/splameiplay/splameiplay-file-sdk">
	<img src="https://img.shields.io/github/repo-size/splameiplay/splameiplay-file-sdk">
</p>
<p align="center">
	The official SDK to easily read and write SplameiPlay files within your app
</p>

> [!IMPORTANT]
> We're still working on this project so some parts of it, like the README or docs aren't complete so please bear with us!

<details>
<summary>Not on GitHub?</summary>

Changes, issues and pull requests are only read and accepted when made on GitHub. Other locations, such as Codeberg are mirrors and are not checked.

This is done to unify and make it easier to manage changes and issues that may pop up. If you need to make an issue or you want to help contribute to the creation of the SDK, please make them on the GitHub repository:

https://github.com/splameiplay/splameiplay-file-sdk
</details>

---

The SplameiPlay File SDK is the official Software Development Kit to make reading and creating SplameiPlay Files for your app as easy as possible. It doesn't take many lines of code to start using SplameiPlay files so you can easily drop it in to your project while still having control over the kind of files you create and read.

The SDK currently only supports C# (Both .NET Framework and Core) and Python but we're looking into expanding the SDK out further to more languages and platforms!

## Features

- Easy to drop-in and use
  - Drop in the SDK and quickly start creating and reading SplameiPlay files with minimal effort
- Small footprint
  - It only takes a few lines of code to start creating and reading SplameiPlay files despite it's small size!
- Official support
  - The SDK is officially supported by us so you'll get updates to the file syntax as soon as they're released
- You're in control
  - Create and read SplameiPlay files exactly how you need them. Your data, your type, your file.
- Open-source at core
  - The SDK is licenced under the Apache 2.0 licence so you can freely use the SDK how you need it, and help develop it for everyone else

## Installation

Currently, the SplameiPlay File SDK support the .NET Framework, .NET (Core) and Python. You should pick the right guide based on your target OS, platform and language.

### .NET (Core)

This applies to .NET (Core) with x64 (64-bit), on Windows and Linux. Other platforms are not supported and may not run the SDK!

1. Download the latest release from [GitHub Releases](https://github.com/splameiplay/splameiplay-file-sdk/releases) named `SplameiPlay.File.SDK.vX.X.X.X.Dotnet.Core.dll`
	- `vX.X.X.X` indicates the version you intend to use or download
    - If you can't update the SDK often to stay up-to-date or stability and security is your top priority, you should instead download the latest Long Term Support (LTS) release
2. Install the SDK based on your IDE or/and codebase
	- This may be by using an `Add reference` option within your code editor such as Visual Studio
	- Instead, it may be by using a special directory for references or plugins such as what Unity does

You can verify the SDK is installed by importing it when using the line `using SplameiPlay.SDK.File`. If it doesn't trigger an exception, the SDK should be installed!

### .NET Framework

This applies to the .NET Framework with x64 (64-bit), on Windows. Other platforms are not supported and may not run the SDK!

1. Download the latest release from [GitHub Releases](https://github.com/splameiplay/splameiplay-file-sdk/releases) named `SplameiPlay.File.SDK.vX.X.X.X.Dotnet.Framework.dll`
	- `vX.X.X.X` indicates the version you intend to use or download
    - If you can't update the SDK often to stay up-to-date or stability and security is your top priority, you should instead download the latest Long Term Support (LTS) release
2. Install the SDK based on your IDE or/and codebase
	- This may be by using an `Add reference` option within your code editor such as Visual Studio
	- Instead, it may be by using a special directory for references or plugins such as what Unity does

You can verify the SDK is installed by importing it when using the line `using SplameiPlay.SDK.File`. If it doesn't trigger an exception, the SDK should be installed!

### Python

This applies to Python with x64 (64-bit), x86 (32-bit) or ARM64, on Windows and Linux. Other platforms are not supported and may not run the SDK!

> [!TIP]
> You should always set up a virtual environment with Python to prevent conflicts with other projects. This is often required on Linux based systems

#### Using Pip (PyPi)

1. Run `pip install splameiplay-file-sdk` to install the SDK
    - You'll need an active internet connection to download the SDK. It's small and will only take a few seconds
2. Verify it installed by importing it: `import SplameiPlay_File_SDK`

> [!IMPORTANT]
> Pip will always install the latest release, even if it includes breaking changes. You should always read the patch notes and check if the breaking change version number (the first one) increments before blindly updating

> [!TIP]
> To prevent people developing with different versions of the SDK, it's best to set a static version in a `requirements.txt` file so everyone works on the same version. You can then update the version in said file when we release a new version of the SDK

#### Manual install

1. Download the latest release from [GitHub Releases](https://github.com/splameiplay/splameiplay-file-sdk/releases) named `SplameiPlay.File.SDK.vX.X.X.X.Python.whl`
	- `vX.X.X.X` indicates the version you intend to use or download
    - If you can't update the SDK often to stay up-to-date or stability and security is your top priority, you should instead download the latest Long Term Support (LTS) release
2. In the environment you wish to use, install the SDK using `pip install FILE_NAME`
    - Replace `FILE_NAME` with the file name of the SDK wheel file you downloaded
3. Verify it installed by importing it: `import SplameiPlay_File_SDK`

> [!NOTE]
> It's best to use Pip (PyPi) to install the SDK as it can automatically update the SDK for you (based on your codebase configuration), and tools like Dependabot can alert on SDK updates.

## Support

### Supported SDK versions

This is a list of all the languages and platforms currently supported, and the newest and oldest version of the SDK supported for each.

> Due to the age of the SDK (still a baby!), there is no LTS release yet. We'll update this when the first LTS release is made

|Language|Platform      |Oldest supported|Newest supported|LTS release|
|--------|--------------|----------------|----------------|-----------|
|C#      |.NET Framework|1.0.x.x         |1.0.x.x         |           |
|        |.NET Core     |1.0.x.x         |1.0.x.x         |           |
|Python  |Python        |1.0.x.x         |1.0.x.x         |           |

### Supported platform version

This is a list of all the versions of the language(s) and platform pairs that is supported by the SDK

|Language|Platform      |Supported version|
|--------|--------------|-----------------|
|C#      |.NET Framework|4.7              |
|        |.NET Core     |10.0             |
|Python  |Python        |3.8, 3.12, 3.13  |

## Contributing

Any support to this project will go a long way! You could help support by:

- Reporting issues / feature requests on the [issue page](https://github.com/splameiplay/splameiplay-file-sdk/issues)
- Forking the repository
- Making a Pull/Merge Request adding new features or fixing bugs
- Staring or watching the repository
- Sharing this respository

All contributions will be licenced under the Apache License 2.0 to keep the open-source nature of the app.

Please read `CONTRIBUTING.md` for everything you need to know before contributing!

## License

All code written directly for this project is licenced under the Apache License 2.0 unless otherwise stated. You can read the full licence in the `LICENCE` file and information about third party licences in the `THIRD_PARTY_LICENCES` file.

## Branding Rights

The name, branding, logo, etc. and any related assets for Splamei and SplameiPlay is property of Splamei. These assets are not licenced under the Apache License 2.0.

Any and all forks and derived works must use a different name (unless made for archiving purposes or contributing to this project) and cannot imply endorsement or affiliation with Splamei, SplameiPlay or projects.

## Socials

[Website](https://www.veemo.uk/)
[YouTube](https://youtube.com/@splameiplay)
[Twitter](https://twitter.com/splameiplay)
[Bluesky](https://bsky.app/profile/splameiplay.bsky.social)
[Discord](https://www.veemo.uk/discord)

## Built with ❤️ by Splamei, SplameiPlay and community
