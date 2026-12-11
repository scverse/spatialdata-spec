---
rfc: 7
title: "Simple Spatial AnnData"
authors: "Jan Gleixner ([@jan-glx](https://github.com/jan-glx))"
status: "draft"
type: "Spatial AnnData"
created: 2026-12-11
---

# RFC 7: Simple Spatial AnnData

## Abstract

A profile of Spatial AnnData ({doc}`RFC 6 <0006-spatial-anndata>`) for the common case: 2D cell or spot locations in
`obsm["spatial"]` and a few scalar `obs` properties such as cell areas, for one or several samples.
Every object that follows the profile is a valid Spatial AnnData object, so full implementations
read it unchanged; software that implements only the profile writes conforming objects with a few
fixed choices, and reads them with one `obs` column that tools such as squidpy can use directly to
keep neighbour graphs within a sample and coordinate system. For writers of spatial tables and for
analysis tools that need a simple, safe default rather than the full specification.

## Description

A profile restricts Spatial AnnData for a common case and adds conventions on top of it. Every
object that follows a profile conforms to Spatial AnnData; software unaware of the profile ignores
its additions.

The profile covers 2D cell or spot locations in `obsm["spatial"]` and scalar `obs` properties such
as cell areas, for one or several samples. An object follows the profile if every row's
`obsm["spatial"]` descriptor carries the marker

```python
"extensions": {"spatialdata-spec.scverse.org":
               "https://spatialdata-spec.scverse.org/spatial-anndata-simple/0.1"}
```

Producers that set the marker:

- write `obsm["spatial"]` as a NumPy array of shape `(n, 2)` with `"ndim": 2` and
  `"transforms_as": "point"`;
- describe further keys only as `obs` scalars, with law `tensor` and valence `[0, 0]`, or without
  `transforms_as`;
- set `cs`, `unit` and `group_keys` in every descriptor; use one point unit per coordinate system,
  `"micrometer"` or `"pixel"`, and for areas `"micrometer^2"` or `"pixel"`
  ([property descriptors](https://spatialdata-spec.scverse.org/rfcs/0006-spatial-anndata.html#rfc6-descriptors));
- write `obs["__group_x_cs"]`, a string with one value per combination of group
  ([groups](https://spatialdata-spec.scverse.org/rfcs/0006-spatial-anndata.html#rfc6-groups)) and CS ID; values of different combinations MUST NOT collide, for
  example `"_".join((*group_values, cs_id))`;[^group-x-cs]
- update `obs["__group_x_cs"]` whenever the coordinate system or grouping of a row changes.

Software that changes rows without maintaining `obs["__group_x_cs"]` creates new descriptors
without the marker ([extensions](https://spatialdata-spec.scverse.org/rfcs/0006-spatial-anndata.html#rfc6-extensions)), so those rows leave the profile.

Consumers MAY restrict proximity operations to rows with equal `obs["__group_x_cs"]` among rows
whose descriptors carry the marker, without further checks; for example
`squidpy.gr.spatial_neighbors(adata, library_key="__group_x_cs")`. Rows without the marker are
handled by the full specification.[^simple-profile]

```python
adata.obs["__group_x_cs"]               # "s1_672819045673821" for all cells of sample s1
adata.uns["__props"]["483920175538201"] = {
    "spec": S, "cs": "672819045673821", "ndim": 2, "transforms_as": "point",
    "unit": "micrometer", "group_keys": ["sample"],
    "extensions": {"spatialdata-spec.scverse.org":
                   "https://spatialdata-spec.scverse.org/spatial-anndata-simple/0.1"}}
```

The profile relies on two rules of RFC 6: software deriving a new descriptor drops extensions it
does not recognize, so the marker disappears from rows whose `obs["__group_x_cs"]` may be stale;
and unit `"pixel"` for a full-dimensional measure in a pixel coordinate system means a count of
that system's pixels, such as an area in pixels.

## Related work

- squidpy's `library_key` keeps neighbour graphs within the values of one `obs` column; the profile
  provides such a column that also separates coordinate systems.
- {doc}`RFC 6 <0006-spatial-anndata>`, the full specification, which the profile restricts.

## Implementation

- A test builds two objects following the profile, one in micrometres and one in pixels, and
  concatenates them with `anndata.concat(..., uns_merge="unique")` in memory and after h5ad and
  Zarr round trips (anndata 0.14.0): every row's descriptor resolves, every `obsm["spatial"]`
  descriptor keeps the marker, and `obs["__group_x_cs"]` stays distinct per sample.
- Prototypes of RFC 6 in spatialdata and squidpy; not yet published.

## Discussion

In the pull request of this RFC. Open questions: whether a single convenience column is worth a
reserved `obs` name; whether to rely on the descriptor's `spec` URL instead of a profile version in
the marker.

## References

- {doc}`RFC 6: Spatial AnnData <0006-spatial-anndata>`
- [squidpy.gr.spatial_neighbors](https://squidpy.readthedocs.io/en/stable/api/squidpy.gr.spatial_neighbors.html)

## Notes

[^group-x-cs]: Groups are defined per descriptor and only within one coordinate system, while
    squidpy and similar tools take a single `obs` column for their library key. Including the CS ID
    keeps the values of independently written objects distinct after `anndata.concat`. The profile
    reserves the column name; RFC 6 otherwise reserves no keys starting with `__`.

[^simple-profile]: Consumers implementing only the profile treat everything outside it (other laws,
    3D, unknown fields, unmarked rows) as unknown ([consumer rules](https://spatialdata-spec.scverse.org/rfcs/0006-spatial-anndata.html#rfc6-consumer)): they may
    use such values as ordinary data, but not for spatial operations.
