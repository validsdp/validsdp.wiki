Brief summary of the steps:

* Check that the CI passes with the specified versions of Coq and MathComp
* Create a [GitHub release](https://github.com/validsdp/validsdp/releases) (put the compatible versions of Coq and MathComp in the description)
* Open a PR in [coq-released](https://github.com/coq/opam-coq-archive/tree/master/released) for `coq-libvalidsdp` and `coq-validsdp`, after:
  * removing the `dev` fields in the .opam files
  * adding `url { ⏎ src: "…/validsdp-0.9.0.tar.gz" ⏎ checksum:"sha256=…" ⏎ }`
  * replacing `= "dev"` by `= version` for `coq-libvalidsdp` in the `coq-validsdp.opam` file
