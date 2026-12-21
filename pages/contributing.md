# Contributing

SpatialData is shaped by the people who use it. Whether you write a reader in another language or
just find a sentence here unclear, every contribution counts, from a typo fix to a new element
type; you do not need to be a SpatialData developer, and questions and half-formed ideas are
welcome. The quickest way in is to say hello on the
[#spatialdata-dev channel](https://scverse.zulipchat.com/#narrow/channel/443514-spatialdata-dev)
of the scverse Zulip.

## How to take part

1. Discuss an idea on [Zulip](https://scverse.zulipchat.com/#narrow/channel/443514-spatialdata-dev),
   or suggest a change in a [GitHub issue](https://github.com/scverse/spatialdata-spec/issues),
   ideally together with a pull request.
2. A particularly large feature or a big breaking change comes with an RFC (see
   {ref}`contributing-rfcs`). Once approved, a change lands in the next version of the
   specification (see {ref}`storage-next`); the {ref}`compatibility-matrix` records which
   implementation releases support it.

A change to the in-memory format of one language does not always require changes in the others,
but sometimes it affects several languages. If in doubt, open an issue in the corresponding
implementation repository, or tag its developers, to make them aware:

- Python: [scverse/spatialdata](https://github.com/scverse/spatialdata/issues)
- R: [HelenaLC/spatialdataR](https://github.com/HelenaLC/spatialdataR/issues)
- JavaScript: [Taylor-CCB-Group/SpatialData.js](https://github.com/Taylor-CCB-Group/SpatialData.js/issues)

(contributing-rfcs)=
## RFCs

An RFC (request for comments) is a written proposal that is discussed and refined in the open
before anything is decided. All RFCs are listed on the {doc}`RFC page <rfcs>`, whatever their
status, as the record of a design and the reasons for it.

### When to write an RFC

- The change adds a concept to the abstract data model, or changes the meaning of an existing one.
- The change needs a new storage format version and affects several element types, or affects
  readers and writers in more than one language.
- There are several reasonable designs, and the choice needs input from the community.

### Process

```{image} img/rfc-process-light.svg
:class: only-light rfc-figure
:align: right
:width: 339px
:alt: The RFC process in ten steps. Pitch (community, status idea), Plan (RFC authors, planned), Propose (RFC authors, draft), Announcement (developers, under review), Discuss (community), Revise (RFC authors, may lead to withdrawn), Decision (developers, accepted or rejected), Specify (RFC authors), Review (developers, specified), Release (developers, released). Revisions go back to Announcement, specification changes of the design back to Revise, review changes back to Specify.
```

```{image} img/rfc-process-dark.svg
:class: only-dark rfc-figure
:align: right
:width: 339px
:alt: The RFC process in ten steps. Pitch (community, status idea), Plan (RFC authors, planned), Propose (RFC authors, draft), Announcement (developers, under review), Discuss (community), Revise (RFC authors, may lead to withdrawn), Decision (developers, accepted or rejected), Specify (RFC authors), Review (developers, specified), Release (developers, released). Revisions go back to Announcement, specification changes of the design back to Revise, review changes back to Specify.
```

An RFC is decided before the specification is changed, so that a design is never revised in two
places at once. The figure shows who takes each step and how the status of the RFC changes.

1. **Pitch**. Float an idea on Zulip or in an issue, without a full RFC yet. To list it on the
   {doc}`RFC page <rfcs>` already, open its pull request (see Plan) with status *idea*.
2. **Plan**. Agree with the developers to write up the proposal, and open its pull request against
   the branch [`rfcs`](https://github.com/scverse/spatialdata-spec/tree/rfcs), if there is none
   yet: one pull request per RFC, until it is decided. It adds `rfcs/<number>-<name>.md` from the
   {doc}`template <rfcs/template>`, at first with only the header and abstract, status *planned*,
   as a draft pull request; that reserves its number and lists it on the RFC page.
3. **Propose**. Write the RFC in its pull request, status *draft*. The RFC explains the motivation,
   the design, the alternatives considered and the implications, in enough detail to decide on the
   design and later specify it. While the pull request is open, the RFC page lists the RFC from it,
   links the pull request and the preview it deploys, and shows the status the RFC has in it.
4. **Announcement**. When the RFC is ready for comments, its authors change its status to
   *under review* in the pull request, and comments are called for on Zulip, with a link to it.
5. **Discuss**. Comments go to the pull request: on a passage, as a review comment on its lines; on
   the whole, in its conversation. Feedback from Zulip, calls or elsewhere is summarized there. Until
   the decision, the RFC is the only place the design is written down; no pull requests against the
   specification are opened yet. Prototype implementations are welcome to test feasibility, linked
   from the Implementation section.
6. **Revise**. Update the RFC by further commits to its pull request, not by rewriting the ones
   that were commented on (force-pushing), so that the comments stay with the lines they are about;
   a substantial revision is announced again. The authors can also withdraw the RFC.
7. **Decision**. Once the comments have been considered, the RFC is decided following the
   [scverse governance](https://github.com/scverse/governance/blob/main/roles.md#decision-making-process),
   and the decision, its reasons and the discussion are summarized in the Discussion section. The
   pull request is then merged with the status *accepted*, *rejected* or *withdrawn*, so that every
   RFC stays on the RFC page whatever its outcome. An acceptance agrees on the design, not on a
   release, and names who writes the specification pull requests, by default the RFC authors.
8. **Specify**. Open pull requests for the accepted design against
   [`storage-format`](https://github.com/scverse/spatialdata-spec/tree/storage-format), the draft of the next version (see
   {ref}`storage-next`), and, if the data model changes, against
   [`data-model`](https://github.com/scverse/spatialdata-spec/tree/data-model) (see {ref}`contributing-versions`); the RFC links them from its Implementation
   section with the release (see Release). A substantive change of the design goes back into the
   RFC first, as a revision.
9. **Review**. The pull requests are merged after an approving review by another developer, which
   does not reopen the decision. Editorial clarifications are settled here, and the RFC is updated
   where needed; requested changes go back to Specify.
10. **Release**. A release includes only specified changes that meet its requirements (see
    {ref}`contributing-versions`). Before a version is released, one pull request against `rfcs`
    updates every *accepted* RFC: *specified* in it, with the specification pull requests in its
    Implementation section, or moved to a later version, so that none waits without a plan. When
    the version is released with an implementation that reads and writes it, another one sets its
    RFCs to *released* and links them to that version: the RFCs of a release are updated together,
    not each by a pull request of its own.

(contributing-versions)=
## Versions and releases

The specification has two parts, each with its own versions and its own branch: the abstract data
model on [`data-model`](https://github.com/scverse/spatialdata-spec/tree/data-model), the storage
format on [`storage-format`](https://github.com/scverse/spatialdata-spec/tree/storage-format). Each
storage format version encodes one data model version, and its pages include the text of that data
model version (see {ref}`contributing-structure`): the website builds them together, so that the
data model is written once, for every storage format that encodes it. Releases are tags
`data-model-<version>` and `storage-format-<version>`, the text as first released; they are never
moved.

The branches hold the **development version**: changes are pull requests against them, merged once
accepted, and the website shows the result as `dev`, next to the released versions, until a release
collects them. Each pull request that changes the text adds a line under *Unreleased* to the
changelog of its part (`data-model-changelog.md`, `storage-format-changelog.md`), which every
version of the website shows. A change that touches both parts is two pull requests, one against each branch, that
link to each other. A change that needs a new version also gives the draft's container format
version a `-dev` suffix and lists the change in {ref}`storage-next`.

Each released version is built from its tag, or, once it has been corrected, from its branch
`maintenance/storage-format-<version>` (or `maintenance/data-model-<version>`). That branch takes
only corrections: bug fixes to the prose and clarifications, which change neither what is valid nor
what is recommended. Under its
title, each specification page says whether its text is as released or corrected since, linking the
changes; its footer names the commit the text was built from and the release tag.

### When a new version starts

The specification decides when a version starts and when it is released, following the
{ref}`decision process <contributing-rfcs>`, independently of any implementation. A new version is
opened when at least one of these is true:

- a change to the stored bytes is needed (new key, new payload, changed meaning of an existing
  key);
- a new element type is introduced;
- an upstream standard the format depends on (NGFF, AnnData, GeoParquet) releases a version worth
  adopting, such as NGFF 0.6 with RFC-5 transformations.

### Release

A version is released once its accepted changes are complete and implemented in at least one
implementation, with regenerated example stores, and no accepted RFC is left without a plan (see
{ref}`contributing-rfcs`). Then, in one pull request:

1. its container format version loses the `-dev` suffix;
2. {doc}`storage-format-versions` (and {doc}`data-model-versions`, if the data model changes) list
   it as current, and the previous version as deprecated, and the section *Unreleased* of the
   changelog becomes the section of the version;
3. the commit is tagged `storage-format-<version>` (and `data-model-<version>` on `data-model`, for
   a new data model version), and [`versions.toml`](https://github.com/scverse/spatialdata-spec/blob/site/versions.toml) on the branch `site` lists it, built from
   its tag, which publishes it on the website; pushing the tag also creates the GitHub release, with
   the section of the changelog as notes. A patch release needs only the changelog section and the
   tag.

The normative content of a released version is not changed afterwards; corrections are made as
described above. Implementations adopt the version in their own releases; the
{ref}`compatibility-matrix` records which releases read and write it.

(contributing-structure)=
## Structure of the specification pages

[`data-model.md`](https://github.com/scverse/spatialdata-spec/blob/data-model/data-model.md), on the branch `data-model`, holds the
abstract data model. Each section's text, below its heading, sits between two comment markers
named after the section's label:

```text
(spec-tables)=
## Tables

% begin spec-tables
...
% end spec-tables
```

[`storage-format.md`](https://github.com/scverse/spatialdata-spec/blob/storage-format/storage-format.md), on the branch `storage-format`,
has the same sections. Each one repeats the heading, includes the data model text between the
markers, and follows it with the storage format; the website build puts `data-model.md` next to
it:

````text
(storage-tables)=
## Tables

:::{include} data-model.md
:start-after: % begin spec-tables
:end-before: % end spec-tables
:::

(storage-tables-layout)=
### Layout
...
````

A change to the data model is therefore made once, in `data-model.md`, and appears on the data
model page and on the storage format page of every version that encodes it. Moving or renaming a
marker changes what the storage format pages include: the preview of a pull request against
`data-model` builds them all, so that a broken include shows there.
On the storage format page, the included text is marked *Data model* with a line beside it.

- **Data model sections** are normative, and readability comes first: plain, human-readable English
  for everyone. Prefer positive statements. Keep implementation details out; move history and
  outlook into footnotes (`[^name]`), with the footnote text inside the section's markers so that
  it is included with it.
- **Storage format sections** are normative and must be unambiguous. They state only what the
  storage format adds, and link to the data model for the concepts (`{ref}` to the `spec-*`
  anchors) instead of repeating them. Give every subsection heading a `storage-*` label.
- **Section headings** cannot go inside tabs (such as the transformation types). There, use a
  rubric with a label, which gets a "¶" permalink that also records the selected tabs:

  ````text
  (storage-tables-layout)=
  ```{rubric} Layout
  ```
  ````

- **Figures** go in `img/` and are included with `{figure}`, `:figclass: spec-figure`
  and an `:alt:` text.

## Writing rules

- Use the RFC 2119 key words MUST, SHOULD and MAY in plain capitals (not bold), and mean them:
  always in the storage format, in the data model only where they make a constraint clearer.
- Specify only what NGFF, AnnData, Zarr, Parquet or GeoParquet leave open; link to them for the rest.
- Write the pages as the specification of their version alone, without referring to other
  versions; the {doc}`version history <storage-format-versions>` is the only place that compares
  versions.
- The normative text specifies the format, not an implementation: name the `spatialdata` package
  (or another implementation) only in implementation notes and footnotes.

- Use the custom admonitions:
  - *Implementation note* (`implementation-note`, non-normative);
  - *Divergence from NGFF* (`ngff-divergence`).
- The pages state what is decided. Open questions go into an issue or an RFC, and candidate changes
  into {ref}`storage-next`.
- JSON examples come from real stores; abbreviate with `...` if needed.
- Cite as a link, for example `([Marconato et al., 2025](https://doi.org/10.1038/s41592-024-02212-x))`.
- Short sentences, no filler. If a paragraph does not change what an implementer would do, delete
  it.

## Building the site

The website, including this guide, is on the branch
[`site`](https://github.com/scverse/spatialdata-spec/tree/site), which builds every version listed in
its `versions.toml` into one site, and the RFCs, from the branch
[`rfcs`](https://github.com/scverse/spatialdata-spec/tree/rfcs), once, at its root; its README
describes how to build and preview it locally.

## Licensing

The text of the specification, of this guide and of the RFCs is licensed under
[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/); the code (the website and the tools) under
BSD-3-Clause. A contribution is made under the same licences.
