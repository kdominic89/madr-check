# Changelog

Every published version is listed here with its digest.
A digest names both architectures of a version at once, `linux/amd64` and
`linux/arm64`, and it is what a workflow should pin.

## 0.2.0

```text
ghcr.io/kdominic89/madr-check@sha256:9a43142724a448422d145a1695ff6adbbb7a9fab665a70c2c62b37ed727ab854
```

- `index write` leaves a page named `index.md` alone that it did not write,
  and names it.
  0.1.1 wrote its index over it.
- A list of the records counts as an index kept by hand, as a table does:
  it is left alone and named, and no index is started beside it.
  0.1.1 started one.
- Links, link definitions and code are read by a Markdown parser,
  no longer line by line.
  A paragraph with more bracketed labels without a definition than are read
  one by one is a finding.
- The examples in the README name a version:
  the image never had a `latest` tag.

## 0.1.1

```text
ghcr.io/kdominic89/madr-check@sha256:933d050d1e8d7fa00b5b13191a26c19bf40fcbeb0e2a0c4e7e6384548a993a6d
```

- `index write` starts an index, `index.md` and `index.json`, in a directory
  that has none, where the profile has one: `doka` and `ai-devops`.
  0.1.0 wrote nothing there.
- The keys of `index.json` are promised for its `schema_version`;
  the README says how.

## 0.1.0

```text
ghcr.io/kdominic89/madr-check@sha256:6cf72273d511aa00676f48741bc3436e6a00bad82bdf9d84f37b7298137ea888
```

The first version.

- `validate` holds the records of a directory to the profile they follow:
  MADR 4.0.0, the Doka MADR Enterprise Profile 1.0, or the ai-devops profile.
- `index check` says whether the directory's index matches its records.
- `index write` writes the index again from the records.
