Brief summary of the steps:

* Check that the CI passes with the specified versions of Coq and MathComp
* Decide what will be the version of the new release, say `0.9.0`, the current version being `0.9.0-git` (given that `0.9.0-git < 0.9.0 < 0.9.1-git < 0.9.1`, etc.)
* **Push a commit in `master` that updates the `AC_INIT` macro to `0.9.0`** [here](https://github.com/validsdp/validsdp/blob/master/libvalidsdp/configure.ac#L5) and [here](https://github.com/validsdp/validsdp/blob/master/configure.ac#L5)
* Push an annotated tag: `git tag -a v0.9.0 -m "Version 0.9.0"` then `git push origin v0.9.0`
* Create a [GitHub release](https://github.com/validsdp/validsdp/releases) for this tag (put the compatible versions of Coq and MathComp in the description)
* Retrieve the `.tar.gz` that corresponds to the tag `v0.9.0`  
  e.g. https://github.com/validsdp/validsdp/archive/v0.9.0.tar.gz (but this requires Autoconf, FIXME)
* Compute the corresponding `sha256` sum and open a PR in [coq-released](https://github.com/coq/opam-coq-archive/tree/master/released) for `coq-libvalidsdp` and `libvalidsdp`.
* **Push a commit in `master` that updates the `AC_INIT` macro to `0.9.1-git`** [here](https://github.com/validsdp/validsdp/blob/master/libvalidsdp/configure.ac#L5) and [here](https://github.com/validsdp/validsdp/blob/master/configure.ac#L5)