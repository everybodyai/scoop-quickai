# scoop-quickai

[Scoop](https://scoop.sh) bucket for [QuickAI](https://github.com/everybodyai/quickai), a free, open
source desktop application that runs AI models on your own computer.

[![Tests](https://github.com/everybodyai/scoop-quickai/actions/workflows/ci.yml/badge.svg)](https://github.com/everybodyai/scoop-quickai/actions/workflows/ci.yml)
[![Excavator](https://github.com/everybodyai/scoop-quickai/actions/workflows/excavator.yml/badge.svg)](https://github.com/everybodyai/scoop-quickai/actions/workflows/excavator.yml)

## Install

```pwsh
scoop bucket add quickai https://github.com/everybodyai/scoop-quickai
scoop install quickai/quickai
```

Then start it from the Start menu (`QuickAI`) or with `quickai` in a terminal.
Update with `scoop update quickai`.

The download is about 47 MB: the application alone. On the first start it offers a llama.cpp build suited to
your graphics card, and models, to download.
Running models needs Microsoft's Visual C++ runtime. Many PCs already have it; if you see "VCRUNTIME140.dll was
not found", or a model does not start, install [Microsoft's Visual C++ runtime (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
and open QuickAI again.

The exe is not code-signed, so Windows SmartScreen may warn the first time it runs.

## How this bucket is kept current

The manifest in `bucket/` has `checkver` and `autoupdate` entries, so the Excavator workflow
(every four hours) picks up each new release of QuickAI and commits the new version and
hash. Bugs in the app belong in the
[main project](https://github.com/everybodyai/quickai/issues); problems with this manifest
(a failed install, a hash error) belong here.
