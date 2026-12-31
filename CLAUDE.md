# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Module::Info::File is a CPAN distribution built with Dist::Zilla. It retrieves module information (name, version, directory, file) from a file.

## Commands

Run these from the repository root; the tests use relative paths such as `t/lib/Baz.pm`.

```sh
prove -lr t                                        # all tests
prove -l t/File.t                                  # one test file
TEST_VERBOSE=1 prove -lv t/File.t                  # with diagnostics and object dumps
perlcritic --profile t/perlcriticrc lib script     # lint (severity 5)

dzil authordeps --missing | cpanm                  # install build plugins
dzil listdeps --author --missing | cpanm           # install dependencies
dzil test --release --author                       # adds critic, POD, kwalitee and Changes checks
dzil build                                         # build directory and tarball
dzil clean                                         # remove them
```

`dzil test` and `dzil build` overwrite `README.md` in the repository root. It is generated from the POD in `lib/Module/Info/File.pm`, so make documentation changes in the POD.

CI (`.github/workflows/ci.yml`) runs `dzil test --release --author`, then tests the built distribution on Perl 5.8 and later on Linux, and on a few versions on macOS and Windows.

## Architecture

The whole distribution is `lib/Module/Info/File.pm`, a subclass of `Module::Info` (by another author). The parent cannot report `name` and `inc_dir` for a module loaded from a file, so the subclass replaces `new_from_file`:

1. `Module::Metadata` parses the file for the package name (the first one, if there are several) and version.
2. `new_from_data` stores these as hash keys that the inherited accessors read: `name`, `dir`, `file`, `version`, plus our own `path`.

Things that follow from borrowing the parent's object layout:

- `file` holds only the **basename**, where the parent stores an absolute path. `path` holds the absolute one.
- Inherited methods that read the source through `file` (`packages_inside`, `modules_used` and so on) therefore resolve it against the current directory. Only `version()` swaps in `path` (see issue #15).
- The inherited `new_from_module` and `new_from_loaded` construct through our `new_from_file`, so they are affected too.

`version()` falls back to `Module::Info::version()` when `Module::Metadata` found no version. Two details there are deliberate:

- Test versions with `defined`, never for truth: a version of `0` is false.
- The `<` prefix on the filename is a security measure. The parent uses a two-argument `open`, so a name like `x|` would otherwise run as a command.

The parent returns the string `"undef"` for some declarations, including `our $VERSION = ...`. `t/Info.t` checks the parent behaviour this module depends on.

`script/version.pl` is a command line front end to the module.

## Constraints

- The declared minimum is Perl 5.006, so avoid newer features such as `//` and `say`.
- Runtime prerequisites are listed by hand in `dist.ini`.
- Files in the repository root are shipped to CPAN unless `MANIFEST.SKIP` excludes them (dot files are left out).
- `CONTRIBUTING.md` mentions `.editorconfig` and `.perlcriticrc`, which do not exist. The critic profile is `t/perlcriticrc`.

## Changes and releases

- Add user-visible changes to `Changes`, under `X.YY Not Released` until the release is dated.
- Contributors, including issue reporters, are listed under `ACKNOWLEDGEMENTS` in the POD.
- A release updates `$VERSION`, the "This POD describes version" line and the `Changes` date, then regenerates `README.md`.
- The maintainer runs `dzil release` (the CPAN upload) by hand. Afterwards the release commit gets an annotated tag (bare version, e.g. `1.02`) and a GitHub release with notes from `Changes`.
