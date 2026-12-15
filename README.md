# RemotiveTopology actions

Reusable GitHub Actions used across RemotiveLabs CI pipelines.

## Actions

| Action | Description |
|---|---|
| [`setup`](setup/README.md) | Install the RemotiveCLI with the Remotive Tools Manager: the version the workspace's `remotive.yaml` pins, elsewhere the version given, else the latest on a fresh runner. Optionally RemotiveBus. |
| [`auth`](auth/README.md) | Make a RemotiveCloud service account the account of the job's later steps, from secrets given as inputs. |
| [`build`](build/README.md) | Build a RemotiveTopology environment from instance files with `remotive topology build`. |
| [`generate`](generate/README.md) | **Deprecated**, use `setup`, `auth` and `build`. Generate a Docker Compose file from one or more RemotiveTopology description files with the RemotiveTopology container. |

### Internal

Used by RemotiveLabs' own release workflows, and changed to suit them:

| Action | Description |
|---|---|
| [`sync-docs`](sync-docs/README.md) | Publish a pre-packaged content tarball from a source repo into a central target repo (docs site, api aggregator, ...), opening + auto-merging a PR. Pure transport — packaging stays in the source workflow. |
| [`publish-schemas`](publish-schemas/README.md) | Publish JSON schemas to a bucket at the path their `$id` names — immutable per version — and stage the same layout in a tarball for `sync-docs`. |

## Versioning

The actions are released together, as tags on `main`: `vX.Y.Z` for a release, and the major tag
`vX`, which moves to the newest release of that major version. Pin one of them:

- `@v2`: the newest release whose inputs and outputs are compatible; a change that is not is a new
  major version.
- `@v2.0.0`: one release, which never moves.
- The full SHA of a commit on `main`, as GitHub recommends for third-party actions, for a change
  that is not released yet; a comment can say which one it is.

```yaml
- uses: remotivelabs/remotivelabs-topology-actions/setup@v2
- uses: remotivelabs/remotivelabs-topology-actions/auth@v2
- uses: remotivelabs/remotivelabs-topology-actions/build@v2.0.0
- uses: remotivelabs/remotivelabs-topology-actions/build@<commit-sha> # main, 2026-12-12
```

To release, tag a commit on `main` and push the tag; the `release` workflow makes the GitHub
release, with notes generated from the pull requests since the last one, and moves the major tag:

```bash
git tag v2.0.0 && git push origin v2.0.0
```

The `v1` tag is kept for `generate` as it was, and gets nothing new: the actions release as `v2`
and up.

See each action's README for full input documentation and usage examples.
