---
rfc: N  # the next number not used on the branch or by an open pull request, never reused, reserved by opening the RFC's pull request early (status idea or planned); the file is rfcs/NNNN-name.md; on a clash, the pull request merged second renumbers
title: "Title"
authors: "First Author ([@first-author](https://github.com/first-author)), Second Author; input from Third Person ([@third-person](https://github.com/third-person)), Fourth Person"  # names, no email addresses; GitHub handles optional
status: "planned"  # idea, planned, draft, under review, accepted, specified, released, rejected or withdrawn; changed in the RFC's pull request as it goes along (planned, then draft, then under review), and to the decision before it is merged
type: "data model; storage format; Spatial AnnData; discussion"  # keep what applies: any of data model, storage format, Spatial AnnData; or discussion alone, when the RFC changes neither
created: YYYY-MM-DD
---

# RFC N: Title

## Abstract

One paragraph: what changes, why, and for whom.

## Description

The problem, with concrete use cases, and the scope of the proposal. Together with the two sections
below, it is self-sufficient: a reader can fully understand and implement the proposal from them.
Plain language, with figures, pseudocode or examples on top where they help.

## Data model

The changes to the abstract data model: new or changed concepts, independent of how they are stored.
Leave this section out when the data model does not change. A change to the data model always also
changes the storage format, since each storage format version encodes one data model version.

## Storage format

How the proposal is stored on disk: the files, their organization and metadata, and the use of Zarr
or Parquet; then compatibility: reading old stores, writing new ones, migration.

## Related work

Other formats, standards and implementations that address the same problem, and the designs that
were considered, with the reasons they were not chosen.

## Implementation

The implementations that read and write the proposal, with links to their pull requests, and the
pull request with the changes to the specification.

## Discussion

Links to where the RFC is discussed (its pull request, and any Zulip topics or calls), and the open
questions. When the RFC is decided, before its pull request is merged: the decision and its
reasons, the main arguments, how significant concerns were addressed and the questions left for
later, as a summary, not every comment.

## References

Links and citations.
