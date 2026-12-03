Written against v1.0.0.

The package pins `antecedent/patchwork` to exactly `2.2.6` and carries no patches. A patch added later is cut against that pin and listed in `composer.json`; patches apply in the listed order, and a later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

## Retired patches

Both patches the package carried retired when `antecedent/patchwork` `2.2.6` shipped their upstream fixes. Each patch file reverse-applies cleanly to the `2.2.6` tag with `git apply -p1 -R --check`, and neither applies forward, so the release carries each change as the patch wrote it. The files stay in this repository's history.

| Patch | Patched file in `antecedent/patchwork` | Upstream report | Upstream fix |
| --- | --- | --- | --- |
| `patchwork-directory-wrapper.patch` | `src/CodeManipulation/Stream.php` | `antecedent/patchwork#234` | `antecedent/patchwork#235` |
| `patchwork-internal-callback-line-numbers.patch` | `src/CodeManipulation/Actions/RedefinitionOfInternals.php` | `antecedent/patchwork#230` | `antecedent/patchwork#233` |

- **`patchwork-directory-wrapper.patch`** retained delegated directory wrappers: `dir_opendir` passed `true` to `static::alternate('opendir', ...)` so the stream kept the wrapper it opened, and the return path returned the resource only when it was an object.
- **`patchwork-internal-callback-line-numbers.patch`** kept the line breaks Patchwork removed when it rerouted a call to a callback-taking internal (`array_filter`, `array_map`, `usort` and the rest of its default list). Without it, a call whose first argument started on a new line lost that line break, every later line of the loaded file reported a line number one lower, and PCOV credited executed lines to the line above.

## How the set is verified

With no patches there is nothing to apply to the pin. To confirm a retirement, the retired patch file reverse-applies cleanly to the new pin's tag with `git apply -p1 -R --check` and does not apply forward.

Related: [Versioning](Versioning.md), [Adding or retiring a patch](Adding-or-retiring-a-patch.md).
