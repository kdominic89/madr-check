# madr-check

Holds a directory of decision records (ADRs) to its profile and keeps its
index.
One statically linked program in a container: no shell, no network.

## Use

Run it in the repository whose records you want checked:

```sh
docker run --rm --network none --volume "$PWD:/work:ro" \
  ghcr.io/kdominic89/madr-check:0.2.0 validate docs/decisions
```

Every finding names its file and line.
Any finding is a non-zero exit, so the same line works as a pull request check.

Name a version, as above: the image has no `latest` tag.

## Commands

| Command | What it does |
| --- | --- |
| `validate [DIR]` | Holds the records to the profile they follow. |
| `index check [DIR]` | Says whether the index matches the records. Writes nothing. |
| `index write [DIR]` | Writes the index again from the records. |

`DIR` defaults to `docs/decisions`.

`index write` changes files, so it needs the mount writable.
On Linux it also needs your own identity,
because the program in the image does not run as you:

```sh
docker run --rm --network none --user "$(id -u):$(id -g)" \
  --volume "$PWD:/work" \
  ghcr.io/kdominic89/madr-check:0.2.0 index write docs/decisions
```

Text you wrote around the index table is kept as it is.
An index somebody keeps by hand, as a table or as a list of the records,
is left alone and named, and no second one is started beside it.

A directory that has no index yet gets one started, `index.md` and
`index.json`, where its profile has one: `doka` and `ai-devops`, not `madr`.
A page that already has the name `index.md` and was not written by this
program is left alone and named, whatever it holds.
No index is written from records that do not satisfy their profile;
the command then exits 1 and names what is wrong.

### The data index

`index.json` is the index for programs.
It is written the same way for the same records, byte for byte.

```json
{
  "schema_version": 1,
  "decisions": [
    {
      "id": "ADR-0001",
      "title": "...",
      "status": "accepted",
      "date": "2026-01-31",
      "path": "ADR-0001-example.md",
      "supersedes": [],
      "superseded_by": null,
      "amends": [],
      "amended_by": [],
      "depends_on": []
    }
  ]
}
```

What `schema_version` 1 promises: no key above goes away and none changes
its meaning, or the number rises.
New keys may be added under the same number, so a reader takes the keys it
knows, ignores the rest and refuses a `schema_version` it does not know.

## Profiles

`--profile auto`, the default, reads the profile from the keys the records
carry.
To name it instead:

| Value | Profile |
| --- | --- |
| `madr` | MADR 4.0.0 |
| `doka` | Doka MADR Enterprise Profile 1.0 |
| `ai-devops` | the ai-devops profile |

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | No finding. |
| 1 | At least one finding; each is printed as `path:line: message`. |
| 2 | The directory could not be judged, for example a mount that is read-only when the index is to be written. |

## Pin it

A tag can be moved and a digest cannot.
In a workflow, name the image by the digest of the version you checked,
`ghcr.io/kdominic89/madr-check@sha256:...`, and not by its tag.
The digest of every version is in the [changelog](CHANGELOG.md).

## Reporting a problem

A finding you think is wrong, or a record the program should refuse and does
not: open an issue here, with the command and the smallest record that shows
it.
A vulnerability is reported privately, as [SECURITY.md](SECURITY.md) says.

The source is not published, so there is nothing to send a change against.

## Terms

Free to run and to pass on unmodified, also commercially.
The full terms are in [TERMS.md](TERMS.md).
The same file is in the image under `/licenses`, beside the license notices of
the open-source crates linked into the program.
