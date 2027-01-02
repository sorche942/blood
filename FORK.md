# This fork

Branch `address-of` is upstream's `dev` with a few commits on top: `git log upstream/dev..address-of`. Keep them few and small, each about one thing, and drop a commit as soon as upstream can do the same. Programs that depend on them: marrow, blood-lvk, blood-flecs, blood_lang and ichor.

## Following upstream

About 20 minutes, 12 GB of memory and swap. `VERSION` is what the new compiler says with `--version`; `OLD` is the version in use.

1. Rebase. Nobody else may have pushed meanwhile, which `--force-with-lease` checks at the end.
   ```sh
   git fetch origin && git fetch upstream
   git branch address-of-OLD address-of
   git rebase upstream/dev address-of
   git range-diff upstream/dev address-of-OLD address-of    # only context may differ
   ```
2. Build the compiler with the release that `.github/release/seed.json` names, or with the last version of this fork if it is that or newer. Only the packages it needs, and two jobs: with the whole workspace, 8 GB were not enough.
   ```sh
   . ~/.bashrc.d/blood.sh
   sh tools/stage-bootstrap-ws.sh /var/tmp/boot && cd /var/tmp/boot
   export BLOOD_TOOLCHAIN=local BLOOD_JOBS=2 BLOOD_THREADS=2
   ~/.blood-fork/OLD/blood build blood.drive.main -o new/blood
   new/blood build --std-store new/std-store                # belongs to this binary, and to no other
   ```
3. Test, in the checkout: `std/ffi`, and the files that our commits touch.
   ```sh
   new=/var/tmp/boot/new/blood
   $new check std compiler && $new test std/ffi && $new test compiler/llvm/closure_param_abi_tests.blood
   ```
   Many tests in `compiler/llvm` want the newest clang and fail at `cc != ""` without it. Compare with the same test on `upstream/dev` before blaming a commit of ours.
4. Install it beside the others. `~/.blood-fork/blood` itself is the default version; leave it until all programs ask for the new one.
   ```sh
   mkdir ~/.blood-fork/VERSION && mv new/blood new/std-store ~/.blood-fork/VERSION/
   ```
5. Try it with a real program, before anything asks for it: `tools/try_blood.sh VERSION` in ichor compares the code, the speed and the size with the version in use, and says yes or no. A no has been a regression in upstream before.
6. After a yes: `git push --force-with-lease origin address-of`, then `toolchain: "VERSION"` in the `workspace.blood` of each program.

If the version stays the same while the compiler changes, move the old folder away first and name both to the script: `tools/try_blood.sh /var/tmp/boot/new/blood VERSION`.
