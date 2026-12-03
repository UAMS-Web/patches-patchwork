# uams-web/patches-patchwork

Patches that UAMS-Web repositories apply to [`antecedent/patchwork`](https://github.com/antecedent/patchwork) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

This package pins `antecedent/patchwork` to exactly `2.2.6`. It carries no patches: `2.2.6` ships the upstream fixes for both patches it carried, so both are retired.

## Install

This package is read from GitHub with a `vcs` repository, not from Packagist. The consumer's root `composer.json` lists it (Composer reads `repositories` only from the root project):

```json
"repositories": [
  { "type": "vcs", "url": "https://github.com/UAMS-Web/patches-patchwork.git" }
]
```

An application requires it in `require` (the plugin applies a dependency's patches only from `packages` in `composer.lock`):

```bash
composer require --no-plugins uams-web/patches-patchwork:^1.0
```

A package that another repository installs requires it with `--dev` and lists the patch files in its own root `patches.json`. The full procedure, including `composer patches-relock` and `composer patches-repatch`, is the `upstream-patch-lifecycle` skill's *Moving a consumer to the package*.

Patch paths are relative to the consumer's root and start `vendor/uams-web/patches-patchwork/patches/`, so a consumer with a non-default `vendor-dir` is not covered.

## Patches

None. Any patch added later is written against the pin, and patches apply in the order they are listed in `composer.json`; a later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

The patches it carried before `2.2.6` are retired: that release ships both upstream fixes. The wiki's Patches page records each one, its upstream report and the fix.

A consumer adopts the release that moves the pin to `2.2.6` and drops any entry it lists for a retired patch file. Removing the package from a consumer is the `upstream-patch-lifecycle` skill's job.

The [wiki](https://github.com/UAMS-Web/patches-patchwork/wiki) documents using the package and changing it.

## Versioning

| Change | Release |
| --- | --- |
| A patch's content changes, same upstream pin | patch |
| A patch is added or retired, or the pin moves within the upstream major | minor |
| The pin moves to a new upstream major | major |

Retiring both patches and moving the pin from `2.2.4` to `2.2.6`, within the upstream major, is a minor release.

## Verifying the set

With no patches there is nothing to apply. To confirm the retirement, each retired patch file reverse-applies cleanly to the `2.2.6` tag of `antecedent/patchwork` with `git apply -p1 -R --check` (read from this repository's history), and none applies forward.

## License

MIT, see [`LICENSE`](LICENSE). The patches modify `antecedent/patchwork`, which is also MIT licensed.
