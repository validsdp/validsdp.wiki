Brief summary of the steps:

* Check that the CI passes with the specified versions of Coq and MathComp
* Ideally, also check that the tooling dedicated to the tarballs generation still work:
  * `cd libvalidsdp && make dist && cd dist.*/libvalidsdp-*-git && ./configure && make && make install`
  * `cd .. && make dist && cd dist.*/validsdp-*-git && ./configure && make`
  * Otherwise we could just add a job in the CI that tests this(?)
* Decide what will be the version of the new release, say `0.9.0`, the current version being `0.9.0-git` (given that `0.9.0-git < 0.9.0 < 0.9.1-git < 0.9.1`, etc.)
* **Push a commit in `master` that updates the `AC_INIT` macro to `0.9.0`** [here](https://github.com/validsdp/validsdp/blob/master/libvalidsdp/configure.ac#L5) and [here](https://github.com/validsdp/validsdp/blob/master/configure.ac#L5)
* Push an annotated tag: `git tag -a v0.9.0 -m "Version 0.9.0"` then `git push origin v0.9.0`
* Create a [GitHub release](https://github.com/validsdp/validsdp/releases) for this tag (put the compatible versions of Coq and MathComp in the description)
* Build the `.tar.gz`'s that correspond to the tag `v0.9.0`  
  * `cd libvalidsdp && make dist` → creates `libvalidsdp-0.9.0.tar.gz`
  * `cd .. && make dist` → creates `validsdp-0.9.0.tar.gz`
* Compute the corresponding `sha256` sums
* Open a PR in [coq-released](https://github.com/coq/opam-coq-archive/tree/master/released) for `coq-libvalidsdp` and `libvalidsdp`, after:
  * removing `cd libvalidsdp && ./autogen.sh &&` and `-C libvalidsdp` from the `opam` files to be submitted.
  * removing the `dev` fields in the Opam files
  * replacing `= "dev"` by `= "0.9.0"` for `coq-libvalidsdp` in the `coq-validsdp` Opam file
* **Push a commit in `master` that updates the `AC_INIT` macro to `0.9.1-git`** [here](https://github.com/validsdp/validsdp/blob/master/libvalidsdp/configure.ac#L5) and [here](https://github.com/validsdp/validsdp/blob/master/configure.ac#L5)