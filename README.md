# Virajp Tap

## How do I install these formulae?

`brew install virajp/tap/<formula>`

Or `brew tap virajp/tap` and then `brew install <formula>`.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "virajp/tap"
brew "<formula>"
```

## How do formulae get here?

This tap changes no formula. Each formula comes from its source repository.
The release CI of that repository writes the formula and pushes it here.

| Formula         | Source of the formula                                                                    | Writer                         |
| --------------- | ---------------------------------------------------------------------------------------- | ------------------------------ |
| `claude-status` | [`.config/homebrew/claude-status.rb`](https://github.com/virajp/claude-status/blob/main/.config/homebrew/claude-status.rb) | `bump-tap` job in `release.yml` |

To change a formula, change its source and release. Do not edit the formula in
this repository. The next release of the source repository overwrites it.

This tap runs checks only. `tests.yml` runs `brew test-bot` on each push and
pull request. The tap has no `brew bump` and no `brew pr-pull` workflow, because
a second writer can disagree with the source repository. Dependabot opens pull
requests for the action versions in `tests.yml`. It does not change formulae.

To add a formula, add its writer to the release CI of its source repository.
Then add a row to the table above.

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
