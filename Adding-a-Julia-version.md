To update the Julia versions that Juliaup knows about, run [this](https://github.com/JuliaLang/juliaup/actions/workflows/updateversiondb.yml) workflow. The workflow automatically pulls known Julia versions from the official `versions.json`, and then opens a PR on this repository here that integrates the changes into Juliaup.

At some point we will trigger runs of this workflow to happen automatically whenever `versions.json` is updated.

To change which version Juliaup considers the LTS version, update the first lines in [this](https://github.com/JuliaLang/juliaup/blob/main/scripts/versiondb/updateversiondb.jl) script.