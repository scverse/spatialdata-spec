---
rfc: 6
title: "Spatial AnnData"
authors: "Jan Gleixner ([@jan-glx](https://github.com/jan-glx))"
status: "draft"
type: "Spatial AnnData"
created: 2026-12-11
---

# RFC 6: Spatial AnnData

## Abstract

AnnData tables hold spatial values of observations, such as cell centroids, bounding boxes and
areas, but nothing in the table says how to read them: axis order, units, coordinate system and
which rows may be compared are left to tool-specific assumptions. Spatial AnnData is a convention
that fixes what needs no variation (axis order, pixel coordinates, where metadata lives) and
describes what legitimately varies (units, coordinate-system identity, grouping and how values
transform under an affine transformation), so that software can interpret spatial values without
guessing. It adds no new file format: every Spatial AnnData object is a valid AnnData object, and
ordinary operations such as `anndata.concat` keep the description correct. It is for everyone who
writes or reads spatial values in AnnData: SpatialData, squidpy, and readers of vendor formats.

## Description

### Motivation

**The problem.** Today a consumer of `obsm["spatial"]` has to guess:

- whether the columns are `x, y` or `y, x`, and whether they are pixels or micrometres (Visium
  tables are in full-resolution pixels, Xenium and MERSCOPE tables in micrometres, CosMx encodes
  the unit only in column names);
- whether two rows share a coordinate system: after concatenating two samples, distances and
  neighbour graphs silently span sections that never coexisted physically;
- what happens to derived values (areas, orientations, bounding boxes) after a registration: some
  transform exactly, some can be converted, some become stale.

**Use cases.** Concatenating tables from different samples or platforms without mixing coordinate
systems or units; neighbour graphs and spatial statistics that stay within a section unless the
user opts in; transforming a table into an aligned or atlas coordinate system, with each value
transformed by its own law and values that cannot be transformed kept in their original system;
round trips between SpatialData, squidpy and R.

### Overview

Spatial AnnData is a convention for representing and describing spatial properties of
observations in AnnData, such as locations, bounding boxes and areas. Its purpose is to enable
interoperability without relying on tool-specific assumptions.[^guessing]

The specification fixes conventions where differences are unnecessary, such as axis order, pixel
coordinates and the placement of metadata. It describes legitimate differences between datasets,
such as units, coordinate-system identity and how values transform, so that software can interpret
the values. It standardizes the representation and mathematical interpretation of spatial
properties, not their biological meaning, computation or provenance. Spatial objects and
transformations between coordinate systems are left to complementary specifications such as
SpatialData and OME-Zarr.

**Structural and semantic compatibility.** No new file format is introduced: every Spatial AnnData
object is a valid AnnData object, and ordinary AnnData operations work on it.[^no-new-format]
Software unaware of this specification may still misinterpret spatial values, for example when one
array holds values of several coordinate systems or units. This specification provides the
metadata to resolve such ambiguities; it cannot make unaware software use it.

```python
adata.obsm["spatial"]               # x, y coordinates
adata.obsm["__props"]["spatial"]    # property-descriptor ID of each row, e.g. 483920175538201
adata.uns["__props"] = {
    "483920175538201": {
        "spec": "https://spatialdata-spec.scverse.org/spatial-anndata/0.1",
        "cs": "672819045673821", "ndim": 2, "transforms_as": "point",
        "unit": "micrometer", "name": "cell_centroid", "group_keys": ["slide"],
    }
}
adata.uns["__cs"] = {"672819045673821": {"name": "aligned"}}
```

The introduction and "At a glance" are informative; the normative rules start with
{ref}`rfc6-reading`.

(rfc6-at-a-glance)=
### At a glance

```text
AnnData object with n_obs × n_vars = 12000 × 300
    obs: 'slide', 'cell_area'
    uns: '__props', '__cs'
    obsm: 'spatial', 'cell_bbox', '__props'
```

```python
>>> adata.obsm["__props"].head(2)          # one column per described key
      spatial          cell_bbox        cell_area
c1    483920175538201  518204937716630  730118254096187
c2    483920175538201  518204937716630  730118254096187
```

```python
adata.obsm["__props"]: DataFrame[float64]  # rows = observations, columns = described keys,
                                           # values = descriptor IDs
adata.uns["__props"]: dict[str, Descriptor]  # key = descriptor ID formatted "%.0f"
adata.uns["__cs"]: dict[str, CSEntry]        # key = CS ID formatted "%.0f"

class Descriptor:                            # immutable; see Property descriptors
    spec: str                                # required: ".../spatial-anndata/0.1"
    cs: str | None                           # CS ID; absent = unknown
    ndim: int | None                         # 2 (x, y) or 3 (x, y, z)
    transforms_as: Literal["point", "bbox", "direction", "tensor"] | None
    tensor_valence: list[int] | None         # [p, q]; only for "tensor"
    tensor_weight: float | None              # w; only for "tensor"
    unit: str | None                         # UDUNITS-2 or "pixel"
    name: str | None                         # free label
    group_keys: list[str] | None             # obs columns; [] = one group; absent = unknown
    extensions: dict | None                  # keyed by domain names

class CSEntry:                               # mutable
    name: str | None                         # free label, not an identity
    extensions: dict | None
```

| `transforms_as` | stored as | under `T(x) = A x + t` |
| --- | --- | --- |
| `point` | `obsm`: `x`, `y`[, `z`] | `x → A x + t` |
| `bbox` | `obsm`: `xmin`, `xmax`, `ymin`, `ymax`[, `zmin`, `zmax`]; enclosing | centre `→ A c + t`, half-extent `→ abs(A) h` |
| `direction` | `obs`: an angle (2D) | `θ → atan2` of `A (cos θ, sin θ)` |
| `tensor` | `obs` (valence (0, 0)) or `obsm` | `X → abs(det A)^w · A^⊗p · X · (A⁻ᵀ)^⊗q` |
| absent | either | not transformed; keeps its descriptor |

(rfc6-reading)=
### Reading this specification

- The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in
  [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) when, and only when, they appear in capitals
  ([RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)).
- A **producer** is any software that sets or changes a described array or its metadata; a
  **consumer** is any software that uses them. Software that transforms described arrays is both.
- Code examples use Python and the `anndata` API; the rules apply to any implementation and to the
  AnnData on-disk formats ([h5ad and zarr](https://anndata.readthedocs.io/en/stable/fileformat-prose.html)).

(rfc6-terms)=
### Terms

Observation
: A row of the AnnData object (`obs`).

Described array, described key
: An entry of `obsm` or a column of `obs` holding per-observation spatial values that are described
  by property descriptors. Its storage key is the described key.

Coordinate system (CS)
: A spatial reference frame: an origin, axes and a calibration. The difference of two coordinates
  is a physical displacement only if both are in the same coordinate system.[^cs-term] A
  coordinate system can be an abstract reference space shared by physically distinct entities, for
  example several sections registered into an atlas, or cells each centred on its own centroid.
  Sharing a reference frame is not the same as coexisting physically; the latter is expressed by
  groups.

CS ID
: The number identifying a coordinate system; key of its entry in `uns["__cs"]`.

Property descriptor, descriptor ID
: An immutable description of how values are interpreted: law, dimensionality, unit, coordinate
  system and grouping. Stored in `uns["__props"]` under its descriptor ID, and referenced per
  observation and described key from `obsm["__props"]`.

Group, group keys
: A group is a set of observations that coexist physically, such as one tissue section. The group
  keys of a descriptor are the `obs` columns whose combined values define the groups.

(rfc6-layout)=
### Layout

A Spatial AnnData object stores:

- **Described arrays** in `obsm` or `obs`.
- **Descriptor IDs** in `obsm["__props"]`: a float64 DataFrame with one row per observation and one
  column per described key, named by the key. Each value is the ID of the descriptor that applies
  to that observation's values in that array.[^ids-per-row]
- **Property descriptors** in `uns["__props"]`, keyed by descriptor ID.
- **Coordinate-system entries** in `uns["__cs"]`, keyed by CS ID.[^not-uns-spatial]
- Optionally, the `obs` columns named by `group_keys`.

The keys `obsm["__props"]`, `uns["__props"]` and `uns["__cs"]` are reserved for this
specification.[^reserved-key] `__props` MUST NOT itself be a described key. A described key MUST NOT
be both an `obsm` key and an `obs` column of the same object; if it is, its descriptors are
invalid.

Several described arrays MAY reference the same descriptor if their interpretation is identical;
identical descriptors need not share an ID. A descriptor MUST NOT contain the storage key of the
array it describes: the association is made by the column name in `obsm["__props"]`.

(rfc6-ids)=
### IDs

Descriptor IDs and CS IDs follow the same rules:

- An ID MUST be an integer in the range [10^14, 10^15), stored as float64 in `obsm["__props"]`.
  Producers MUST draw it at random from the operating system's entropy source, not from a seeded
  generator.[^id-range]
- As a key of `uns["__props"]` or `uns["__cs"]`, and as the value of `cs`, the ID is written as a
  decimal integer without fraction or exponent (`"%.0f"` in Python and R).[^id-format]
- A value in `obsm["__props"]` that is NaN, not an integer, out of range or without an entry in
  `uns["__props"]` means that the descriptor is unknown; so does a missing column or a missing
  `obsm["__props"]`.

(rfc6-descriptors)=
### Property descriptors

A descriptor is a mapping with the fields below. Absent optional fields mean *unknown*; producers
omit unknown fields rather than writing `None`, and consumers MAY treat `None` as absent.[^none]

`spec`
: MUST be present. The URL of the version of this specification the descriptor follows
  ({ref}`rfc6-versioning`).

`cs`
: MAY be present. The CS ID of the coordinate system the values are in. If absent, the coordinate
  system is unknown, while the other fields remain valid: a producer may know that a value is an
  area in square micrometres without knowing its coordinate system. Consumers MUST NOT assume that
  values with unknown coordinate systems share a reference frame with each other or with anything
  else. A `cs` without an entry in `uns["__cs"]` is still a valid identity.

`ndim`
: MUST be present if `transforms_as` is present; otherwise MAY be present. Consumers MUST NOT
  infer it from the array width. `2` means axes `x`, `y`; `3` means `x`, `y`, `z`. Descriptors of different
  dimensionality MAY reference the same coordinate system. Consumers MUST NOT assume `z = 0` for a
  2D value: a 3D transformation does not in general apply to a 2D property.

`transforms_as`
: MAY be present. One of the laws in {ref}`rfc6-laws`. If absent or unrecognized,
  consumers MUST NOT assume geometric transformation semantics; the only exception is
  `obsm["spatial"]` ({ref}`rfc6-spatial-key`).[^optional-law]

`tensor_valence`, `tensor_weight`
: MUST be present if `transforms_as` is `tensor`, and absent otherwise.

`unit`
: MAY be present. A [UDUNITS-2](https://docs.unidata.ucar.edu/udunits/current/) name or symbol
  expression, or `"pixel"`.[^unit] For `point` and `bbox` all axes share the unit, which MUST be a
  length unit or `"pixel"`; for `direction` it MUST be an angle unit. A tensor's unit MAY carry
  non-spatial dimensions, for example `"micrometer/s"` for a velocity or `"K/micrometer"` for a
  temperature gradient; its spatial scaling is fixed by the law, not by the unit.
  For a full-dimensional measure (`tensor`, valence `[0, 0]`, weight 1) in a pixel coordinate
  system, `"pixel"` means a count of pixels of that system's grid, such as an area in pixels.

`name`
: MAY be present. A free descriptive string such as `"cell_centroid"`, with no vocabulary and no
  computational meaning. Producers SHOULD set it when the described key is not descriptive, such as
  `"spatial"`.[^name]

`group_keys`
: MAY be present. See {ref}`rfc6-groups`.

`extensions`
: MAY be present. See {ref}`rfc6-extensions`.

Lists MAY be read back as one-dimensional arrays, and a list of one element as a plain string;
consumers MUST accept these forms.[^lists]

#### Immutability

Descriptors MUST be immutable in their entirety. Changing, adding or removing any field, including
`name`, `spec`, `group_keys` and `extensions`, requires a new descriptor ID. Changing the values of
a described array does not, as long as the descriptor still describes them correctly.[^immutable]

| Operation | New descriptor? | New CS ID? |
| --- | --- | --- |
| subset observations | no | no |
| recompute centroids in the same CS with unchanged meaning | no | no |
| convert micrometres to inches | yes | no |
| complete previously unknown metadata | yes | no |
| transform values into another coordinate system | yes, referencing the target CS | target's ID |
| create a genuinely new reference space | yes | yes |

(rfc6-cs-entries)=
### Coordinate-system entries

An entry of `uns["__cs"]` MAY contain a descriptive `name` and `extensions`. The name is mutable and
has no computational meaning: renaming a coordinate system requires neither a new CS ID nor new
descriptors, equal names do not make coordinate systems equal, and different names for one CS ID
are not a conflict.[^cs-name] Dimensionality, units, grouping and laws belong to descriptors, not
to the CS entry.

(rfc6-laws)=
### Transform laws

`transforms_as` states how values change under an affine transformation `T(x) = A x + t` of the
coordinate system, with `A` invertible. `d` is the `ndim` of the descriptor. The laws for `point`,
`direction` and `tensor` are exact for every such `T`. The `bbox` law guarantees enclosure, not
tightness: repeated transformations can make the box looser.[^laws]

| `transforms_as` | Stored in | Components | Under `T` |
| --- | --- | --- | --- |
| `point` | `obsm` | `x`, `y`, `z` | `x → A x + t` |
| `bbox` | `obsm` | `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax` | centre `c → A c + t`, half-extent `h → abs(A) h` |
| `direction` | `obs` | one angle; `d` MUST be 2 | `θ → atan2(a21 cos θ + a22 sin θ, a11 cos θ + a12 sin θ)` |
| `tensor`, p + q = 0 | `obs` | one value | `X → abs(det A)^w X` |
| `tensor`, p + q = 1 | `obsm` | `x`, `y`, `z` | `X → abs(det A)^w A X` (p = 1) or `abs(det A)^w A⁻ᵀ X` (q = 1) |
| `tensor`, p + q = 2 | `obsm` | `xx`, `xy`, `yx`, `yy`, `xz`, `yz`, `zx`, `zy`, `zz` | `X → abs(det A)^w · A^⊗p · X · (A⁻ᵀ)^⊗q` |

A value of dimensionality `d` uses the first components of its row in the table: 2, 3 or 4 of them
in 2D, and 3, 6 or 9 in 3D. A lower-dimensional representation is thus a prefix of the
higher-dimensional one.[^order]

`point`
: One location per observation.[^axis-order]

`bbox`
: An axis-aligned box that encloses the observation, as minimum and maximum per axis; it need not
  be the tightest such box.[^bbox] In pixel units, a box covering pixels 3 to 5 along an axis spans
  `[2.5, 5.5]` ({ref}`rfc6-pixels`).

`direction`
: The angle of a direction from the `x` axis towards `y`, for example of a fibre. The formula uses
  radians; consumers convert other angle units. The orientation of a cell's principal axis is not a
  direction in this sense: under a shear the principal axis of the transformed shape is not the
  transformed axis.

`tensor`
: A tensor density of valence `(p, q)` (also called its type) and weight `w`, given as
  `"tensor_valence": [p, q]` and `"tensor_weight": w`, transforms by the tensor transformation
  law.[^weight-sign] The rank-2 components are ordered by `(max(i, j), i, j)`, so a 3D tensor in
  row-major order is `values[:, [0, 1, 4, 2, 3, 5, 6, 7, 8]].reshape(-1, 3, 3)`. Common tensors
  (informative):

| Quantity | valence | weight |
| --- | --- | --- |
| area (2D), volume (3D), of the full dimensionality `d` | (0, 0) | 1 |
| density per area or volume | (0, 0) | −1 |
| equivalent diameter (from area or volume) | (0, 0) | 1/d |
| offset, displacement, straight length as a vector | (1, 0) | 0 |
| gradient | (0, 1) | 0 |
| shape tensor (second moments) | (2, 0) | 0 |
| oriented planar area (antisymmetric) | (2, 0) | 0 |
| invariant under any affine (solidity, Euler number) | (0, 0) | 0 |

The determinant law applies to measures of the full dimensionality `d` only. A surface area in 3D,
a perimeter, a Feret length, an eccentricity or a nearest-neighbour distance has no exact law and is
described without `transforms_as`. Producers that need eccentricity, orientation or axis lengths
SHOULD store the shape tensor and recompute them from it.[^store-tensor]

#### Storage

- Described arrays stored as DataFrames MUST use the component names above as column names and are
  interpreted by column name. Described arrays stored as NumPy arrays MUST follow the component
  order above and are interpreted by position.[^dataframe]
- Spatial values MUST be real-valued numeric data. Consumers MUST exclude values whose required
  components (the first components for the descriptor's `ndim` and law) are not finite from
  operations that need them.[^nan] Further columns beyond the required components are padding and
  MAY be NaN.
- One array MAY hold values of different dimensionalities, identified by their descriptors; for
  example, after an outer concatenation, 2D points have NaN in `z`. Validation uses the `ndim` of
  each row's descriptor, not the width of the array. If an array lacks components that a row's
  descriptor requires (for example after an inner concatenation), consumers MUST NOT use those
  values as spatial values.

(rfc6-spatial-key)=
#### The key `obsm["spatial"]`

`obsm["spatial"]` is the observation's default location: a spot centre, a vendor centroid or a
computed centroid.[^default-point] Its descriptors MUST have law `point`, which they MAY omit.
Further locations of the same observations SHOULD use their own described keys, such as
`nucleus_centroid`.[^spatial-key]

(rfc6-units)=
### Units

Units are stated per descriptor. Descriptors referencing the same coordinate system MAY use
different units; a shared CS ID does not imply a shared numerical scale, and consumers combining
several properties account for their units. Converting between physical units changes the
numerical representation, not the geometry: it is permitted for any value with a known unit,
including values without `transforms_as`, and needs a new descriptor. Converting pixels to physical
units needs a calibration and is a transformation into another coordinate system. This
specification does not define conversion algorithms.

A unit is a calibration estimate. Equal units in two coordinate systems do not mean that their
values are related by a rotation and translation; shrinkage and calibration errors can require a
scaling or a deformation.[^calibration]

(rfc6-pixels)=
### Pixel coordinates

If `unit` is `"pixel"`, coordinate `i` along an axis is the centre of pixel `i`: pixel `i` spans
`[i - 0.5, i + 0.5)`, as in OME-Zarr.[^pixel-centre]

A coordinate system has at most one pixel grid; unit `"pixel"` refers to that grid. Converting
pixels to a physical unit is a transformation into another coordinate system, not a unit
conversion. This specification does not store the calibration; producers MAY record it in
`extensions`.

(rfc6-groups)=
### Groups

The `group_keys` of a descriptor name `obs` columns whose combined values (as in a pandas `groupby`)
define the groups of its values, for example `["slide"]` for samples registered into one atlas, or
`["slide", "cell_id"]` for nucleus offsets in a shared cell-local coordinate system.[^groups]
Descriptors referencing the same coordinate system MAY have different `group_keys`.

- An empty list means one group.
- If `group_keys` is absent, grouping is unknown. If a listed column does not exist or is missing
  for an observation, consumers MUST NOT include that observation in proximity operations
  (neighbour graphs, co-occurrence, distance statistics); missing information never establishes
  physical coexistence.
- Proximity operations MUST stay within a group unless the user explicitly opts in to crossing
  groups.[^cross-groups]
- Groups need not hold one contiguous piece of tissue.[^pieces]
- Software that gives previously distinct coordinate systems one CS ID MUST keep their groups apart,
  for example by adding a column identifying the input to `group_keys` of the new descriptors.

When several properties with different grouping are used together, the consumer respects the
applicable rules and resolves ambiguities; this specification defines no reconciliation. Different
grouping does not make properties geometrically incompatible.

(rfc6-extensions)=
### Extensions

Descriptors and CS entries MAY have an `extensions` mapping:

```python
"extensions": {"spatialdata.scverse.org": {"element": "cell_labels"}}
```

- Extension keys SHOULD be domain names controlled by their authors; the domain need not resolve.
  No registry is needed.
- Values MAY be any AnnData-serializable metadata.
- Consumers MUST ignore extensions they do not recognize. Extensions MUST NOT override or change
  the meaning of standard fields.
- Software deriving a new descriptor from an existing one (for example when transforming or
  converting units) MUST drop extensions it does not recognize: their content may no longer hold.
- Changing a descriptor's extension requires a new descriptor. For CS-entry extensions, their
  authors define update and merge behaviour.

(rfc6-producer)=
### Producer rules

- A producer that creates or changes a described array MUST set its column in `obsm["__props"]` to
  the IDs of descriptors that describe the new values, in the same operation.
- A producer MUST NOT reference a descriptor for values whose law, unit, dimensionality or component
  order it does not match; it converts the values first (for example reorders `y`, `x` to `x`, `y`).
- A producer that knows the coordinate system, unit, law, dimensionality or grouping SHOULD record
  it.
- Unreferenced descriptors and CS entries MAY remain; removing them is optional.

(rfc6-transforming)=
#### Transforming described arrays

Software that transforms the values of some observations into another coordinate system:

- applies the law of each affected descriptor;
- references, for the transformed rows only, descriptors with `cs` set to the target CS (new ones,
  or existing ones that describe the result exactly);
- leaves other rows and their references unchanged, and never mutates a descriptor;
- leaves values without `transforms_as` unchanged: they keep their descriptor and remain valid in
  their original coordinate system;[^transforming]
- MUST raise an error for an unrecognized `transforms_as`, unless the user chose to drop that array.

(rfc6-consumer)=
### Consumer rules

**Spatial operations** are uses that depend on the spatial meaning of values: transforming them,
converting their unit, or using them as positions or extents (distances, neighbourhoods, drawing).

A consumer determines for each value whether its descriptor is:

- **unknown**: the descriptor, or a field the operation needs (such as `cs`, `ndim`, the law or the
  unit), is missing;
- **invalid**: it violates this specification, for example the array does not exist, its key is
  both in `obs` and `obsm`, or the array, its required components or its unit do not match the law;
- **unsupported**: its `spec` version or law is not implemented by the consumer. Before version 1.0
  any unknown version is unsupported, afterwards any unknown major version.

Consumers MUST NOT perform spatial operations that depend on unknown, invalid or unsupported
information. They MAY use the values as ordinary data.[^plain-data]

Operations that depend on a shared spatial reference frame (distances, neighbourhoods, overlays)
MUST respect coordinate-system identity and, where applicable, grouping. Other comparisons, such as
of cell areas across datasets, are not restricted by this specification; their statistical and
biological validity is the user's responsibility.

At the user's explicit request, a consumer that writes nothing back (plotting, a viewer) MAY use
values as positions although their descriptors do not license it, and SHOULD warn.[^display]

(rfc6-operations)=
### Subsetting and concatenation

Subsetting
: Selecting observations keeps all references valid; descriptors and CS entries without remaining
  references MAY stay.[^operations]

Concatenation
: `anndata.concat(..., uns_merge="unique")` is the recommended concatenation:

  ```python
  anndata.concat({"s1": a, "s2": b}, label="sample", uns_merge="unique", join="outer")
  ```

  Because descriptors are immutable and their IDs random, equal descriptor IDs in different inputs
  carry equal descriptors, which `"unique"` keeps once; distinct descriptors stay distinct, even if
  they reference the same coordinate system. A recursive merge therefore cannot fill a field of one
  input's descriptor from another input's.[^concat-tested] What is not preserved:

  - CS names or CS-entry extensions that differ between inputs may be dropped; this does not
    affect identities.
  - With `join="inner"`, described keys missing in some inputs are dropped (their descriptors stay,
    unreferenced), and arrays of different width are truncated; consumers detect the missing
    components ({ref}`rfc6-laws`).
  - With `join="outer"`, missing values become NaN: descriptor IDs are unknown for those rows, and
    narrower arrays are padded.
  - The default `uns_merge=None` drops `uns`, so all descriptors become unknown.
  - Descriptors of producers that violated immutability can lose fields.
  - Rows of different inputs keep their coordinate systems; nothing becomes comparable that was not
    comparable before.

Declaring coordinate systems comparable
: Giving the rows of different inputs one CS ID is a deliberate decision of the user, never a
  consequence of equal names. It creates new descriptors that keep the groups apart
  ({ref}`rfc6-groups`).

(rfc6-versioning)=
### Versioning

The version is part of the `spec` URL of each descriptor,
`https://spatialdata-spec.scverse.org/spatial-anndata/<major>.<minor>`.

- All descriptors referenced in a conforming object MUST have the same `spec`. Objects that mix
  versions, for example after concatenation, remain detectable through their descriptors.
- Migration to another version creates new descriptors.
- A minor version only adds optional fields or laws; a major version may change meanings. Until 1.0,
  minor versions may also change meanings.
- There is no object-level version marker, and CS entries carry no version.[^versioning]

(rfc6-legacy)=
### Legacy data

Objects written before this specification often carry `obsm["spatial"]` without descriptors.

- Consumers MAY interpret it as points in `x`, `y`[, `z`] order; this is a pragmatic assumption,
  not a guarantee of this specification.[^legacy-order]
- Consumers MUST NOT assume a unit or a coordinate system for such data in general.
- If `uns["spatial"]` has the layout written by Space Ranger readers (one entry per library with
  `images` and `scalefactors`), a consumer MAY interpret `obsm["spatial"]` as `x`, `y` in pixels of
  the full-resolution image, with one coordinate system per library.[^legacy-visium]
- This specification does not define `uns["spatial"]`; producers MAY keep it.

(rfc6-spatialdata)=
### Relation to SpatialData

This section is informative. Spatial AnnData is usable on its own and does not define how
SpatialData stores coordinate systems.

- A table of a SpatialData dataset MAY follow this specification. Its descriptors describe values
  stored in the table; they do not change how the table annotates elements and give the table no
  coordinate transformation.[^sd-tables]
- SpatialData could keep a persistent CS ID for each named and intrinsic coordinate system, so that
  independently computed tables reference the same frames. Renaming a coordinate system would keep
  its ID; a genuinely new reference space would get a new one. How these IDs are associated and
  stored belongs in the SpatialData data model and storage format.
- Label centroids computed by SpatialData (which put the corner of pixel `i` at `i`) differ from
  {ref}`rfc6-pixels` by half a pixel.[^sd-pixels]

(rfc6-helpers)=
### Reference helpers

This section is informative. A reference implementation (planned in spatialdata) offers:

- `resolve(adata, key)`: per row, the descriptor, CS ID, CS name, law, `ndim`, unit and group, with
  unknown, invalid and unsupported rows marked;
- `coordinate_systems(adata)`: the coordinate systems referenced, with names and the keys and rows
  in each;
- `with_descriptor(adata, key, rows, **changes)`: derives a new descriptor with a new ID and points
  the given rows to it, leaving the old descriptor untouched;
- `suggest_comparable` and `declare_comparable(adata, cs_ids, input_key)`: lists coordinate systems
  that may be the same space (equal names are a hint, not evidence), and applies the user's
  decision with new descriptors that add `input_key` to `group_keys`;
- `to_matrix` and `from_matrix`: convert flattened rank-2 tensors to and from `(n, d, d)` arrays.

(rfc6-examples)=
### Examples

`P_…` stands for a random descriptor ID, `CS_…` for a random CS ID, and `S` for
`"https://spatialdata-spec.scverse.org/spatial-anndata/0.1"`.

One Visium capture area:

```python
adata.obsm["spatial"]                       # full-resolution pixels, x, y
adata.obsm["__props"]["spatial"]            # P_spot for all spots
adata.uns["__props"] = {"P_spot": {"spec": S, "cs": "CS_A1", "ndim": 2, "transforms_as": "point",
                                   "unit": "pixel", "name": "spot_center", "group_keys": []}}
adata.uns["__cs"] = {"CS_A1": {"name": "slide1_A1"}}
```

Two Xenium slides concatenated with `label="slide"`; equal CS names, different coordinate systems;
areas in µm² and the vendor `cell_size` without a law:

```python
adata.obsm["__props"]       # spatial: P_c1 / P_c2; cell_area: P_a1 / P_a2; cell_size: P_s1 / P_s2
adata.uns["__props"] = {
    "P_c1": {"spec": S, "cs": "CS_1", "ndim": 2, "transforms_as": "point", "unit": "micrometer",
             "name": "cell_centroid", "group_keys": []},
    "P_a1": {"spec": S, "cs": "CS_1", "ndim": 2, "transforms_as": "tensor", "tensor_valence": [0, 0],
             "tensor_weight": 1, "unit": "micrometer^2", "group_keys": []},
    "P_s1": {"spec": S, "cs": "CS_1", "unit": "micrometer"},                 # no law
    # P_c2, P_a2, P_s2: the same with "cs": "CS_2"
}
adata.uns["__cs"] = {"CS_1": {"name": "global"}, "CS_2": {"name": "global"}}
```

One coordinate system, different units and grouping: cell centroids in micrometres grouped by
sample, and nucleus offsets in inches in a shared cell-local frame, one group per cell:

```python
adata.uns["__props"] = {
    "P_cell": {"spec": S, "cs": "CS_aligned", "ndim": 2, "transforms_as": "point",
               "unit": "micrometer", "group_keys": ["sample"]},
    "P_nuc":  {"spec": S, "cs": "CS_local", "ndim": 2, "transforms_as": "point",
               "unit": "inch", "group_keys": ["sample", "cell_id"]},
}
adata.uns["__cs"] = {"CS_aligned": {"name": "aligned"}, "CS_local": {"name": "cell-local"}}
```

Two arrays sharing one descriptor:

```python
adata.obsm["__props"][["cell_centroid", "nucleus_centroid"]]   # P_pt in both columns
```

Mixed dimensionality after an outer concatenation of a 2D and a 3D dataset:

```text
obsm["spatial"]               obsm["__props"]["spatial"]
x    y    z                   
10   20   NaN                 P_2d   ("ndim": 2; NaN is padding)
50   60   70                  P_3d   ("ndim": 3)
```

Partial transformation: rows of sample `s2` registered into the atlas of `s1`; the eccentricity
has no law and keeps its descriptor:

```python
# before: spatial: P_img1 (s1 rows), P_img2 (s2 rows); eccentricity: P_ecc2 for s2 rows
# after:  spatial: P_img1 (s1 rows), P_atlas2 (s2 rows, new, "cs": cs of P_img1,
#                  "group_keys": ["sample"]); eccentricity: P_ecc2 unchanged
# P_img2 stays in uns["__props"], unreferenced; removing it is optional.
```

Known metadata, unknown coordinate system:

```python
adata.uns["__props"]["P_area"] = {"spec": S, "ndim": 2, "transforms_as": "tensor",
                                  "tensor_valence": [0, 0], "tensor_weight": 1,
                                  "unit": "micrometer^2"}     # no "cs"
```

(rfc6-conformance)=
### Conformance

An object conforms to this version if `obsm["__props"]`, if present, is a float64 DataFrame whose
columns are described keys and whose values are valid IDs or NaN; every referenced descriptor
exists, has the same `spec`, and is valid ({ref}`rfc6-consumer`); every key of
`uns["__props"]` and `uns["__cs"]` is a valid ID; and `obsm["spatial"]`, if present, is numeric
with components `x`, `y`[, `z`].

## Related work

- The de-facto convention `obsm["spatial"]` (scanpy, squidpy) with platform metadata in
  `uns["spatial"]`: no axis order, unit or coordinate-system identity.
- SpatialData tables annotate elements via `region` and `instance_key`; coordinate systems and
  transformations belong to the elements, not to values stored in tables.
- The OME-NGFF tables proposal ([ome/ngff#64](https://github.com/ome/ngff/pull/64)) stalled, in
  part over implementability outside Python.
- Alternatives considered in the draft: one coordinate-system ID per row instead of descriptors;
  metadata nested in coordinate-system entries (fails under concatenation); a list of value kinds
  instead of transformation laws; per-object version markers (unsafe under concatenation).

## Implementation

- This pull request holds the draft specification; it is meant to sit on the specification site
  next to the data model and the storage format once accepted.
- Prototypes: spatialdata (descriptors for centroids and areas, persistent coordinate-system IDs,
  transforming tables), squidpy (neighbours and plotting respecting coordinate systems and
  groups), and a minimal transformer and reader; not yet published.
- The Simple Spatial AnnData profile, a restriction of this specification for the common case,
  is RFC 7.

Before adoption:

- A JSON schema for descriptors and CS entries, and a validator.
- Example files: Visium; Xenium in micrometres; several regions in intrinsic coordinates; 3D; mixed
  dimensionality; concatenated datasets; legacy data.
- A consumer and a producer in a second language (R).[^second-language]
- Review by maintainers of anndata, squidpy, harpy, sopa and spatialdata-io, and of the R
  converters (SpatialExperiment, SpatialFeatureExperiment, spatialdataR, anndataR, zellkonverter).
- Allowlisting of the reserved keys by CELLxGENE, whose schema reserves names starting with `__`.
- Report the anndata failure of outer concatenation with a multidimensional `obsm` key missing in
  one input upstream.

## Discussion

In [#122](https://github.com/scverse/spatialdata-spec/pull/122).

Open questions:

Deferred tensor details:

- formal restrictions on tensor rank and completeness of the framework;
- index order for mixed covariant and contravariant tensors;
- representation and constraints of `tensor_weight` (rational, float);
- qualifications for normalized central shape moments and dimension-specific axis-length formulas.

## References

- [AnnData on-disk format](https://anndata.readthedocs.io/en/latest/fileformat-prose.html)
- [UDUNITS-2](https://docs.unidata.ucar.edu/udunits/current/), for unit strings
- [OME-Zarr 0.6](https://github.com/ome/ngff-spec/blob/0.6/index.md), for the pixel-centre
  convention

## Notes

[^no-new-format]: The AnnData-based table proposal for OME-NGFF
    ([ome/ngff#64](https://github.com/ome/ngff/pull/64), closed unmerged in 2023) restated the
    whole AnnData encoding inside the image standard; reviewers objected that the standard would be
    "forever catching up to AnnData updates"
    ([comment](https://github.com/ome/ngff/pull/64#issuecomment-1708850295)). This specification
    only adds metadata on top of AnnData.

[^guessing]: Examples of tables read by guessing:
    - The CELLxGENE Census builder labels the Visium `obsm["spatial"]` columns `y`, `x`
      ([build_soma.py](https://github.com/chanzuckerberg/cellxgene-census/blob/2d356b05178dec539857982f6e8e3cb3ee58fd4b/tools/cellxgene_census_builder/src/cellxgene_census_builder/build_soma/build_soma.py)),
      while scanpy and squidpy write them as `x`, `y`
      ([scanpy reader](https://github.com/scverse/scanpy/blob/fa7be1ebdbe0702c705a84ef00a98c0cbfd0289a/src/scanpy/io/_read.py#L355-L509)).
    - The HuBMAP MuData validator expects `y`, `x`
      ([validator.py](https://github.com/hubmapconsortium/mudata-validator/blob/0ae2ebf45d932ac9bd7241b5565a63703c2d9f5c/src/mudata_validator/validator.py)).
    - Giotto negates `y` when it imports AnnData and SpatialData
      ([ad2g.py L173](https://github.com/giotto-suite/GiottoClass/blob/9f4e2f8f3ac9d02890442909b8d81233b015c119/inst/python/ad2g.py#L173)).
    - spatialdata-io's Xenium reader stores centroids in micrometres in `obsm["spatial"]`
      ([xenium.py L913–935](https://github.com/scverse/spatialdata-io/blob/6a2e69d6d1377e418afc3290b8857ce0ec29a947/src/spatialdata_io/readers/xenium.py#L913-L935)),
      while the table annotates the cell labels, whose intrinsic coordinates are pixels
      ([L402](https://github.com/scverse/spatialdata-io/blob/6a2e69d6d1377e418afc3290b8857ce0ec29a947/src/spatialdata_io/readers/xenium.py#L402)),
      a factor of about 4.7 apart.
    - squidpy's SpatialData path overwrites `obsm["spatial"]` with centroids computed in a
      coordinate system chosen per element, without recording it
      ([_build.py L350–411](https://github.com/scverse/squidpy/blob/b1c79ac045ca7245edfec865df802a2c936bdda7/src/squidpy/gr/_build.py#L350-L411)).

[^cs-term]: As in the [data model](https://spatialdata-spec.scverse.org/data-model/1.0/data-model.html#spec-coordinate-systems) and
    [OME-Zarr 0.6](https://github.com/ome/ngff-spec/blob/0.6/index.md). TileDB-SOMA calls this a
    "coordinate space"
    ([SOMA specification](https://github.com/single-cell-data/SOMA/blob/11b61b143f2013a55cf3fc20dfae45d025d4abb1/abstract_specification.md)).
    Cells centred on their centroids share one cell-local coordinate system: overlaying contours,
    estimating densities around cell centres or comparing intracellular localization across cells
    are legitimate operations in it, while groups keep cells apart for proximity.

[^ids-per-row]: Per-row IDs keep rows of different inputs apart under any `anndata.concat`,
    including calls by software unaware of this specification: names or `obs` values such as
    `"global"` or `slide == "slide1"` recur in unrelated datasets. One column per described key is
    needed because one row can have values in several coordinate systems (wide tables) and one
    column rows in several (long tables). The indirection through descriptors costs no extra
    per-row storage. IDs are numeric because R converters drop string `obsm` entries (anndataR's
    conversion to SingleCellExperiment) or turn them into character matrices (zellkonverter); a
    numeric DataFrame becomes a matrix with column names.

[^not-uns-spatial]: `uns["spatial"]` belongs to the legacy Visium convention,
    `uns["spatial"][library_id] = {images, scalefactors, metadata}`
    ([squidpy reader](https://github.com/scverse/squidpy/blob/b1c79ac045ca7245edfec865df802a2c936bdda7/src/squidpy/read/_read.py#L21-L107)).
    squidpy requires the categories of `obs[library_key]` to equal its keys
    ([constants](https://github.com/scverse/squidpy/blob/b1c79ac045ca7245edfec865df802a2c936bdda7/src/squidpy/_constants/_pkg_constants.py#L138-L190)),
    so further entries would look like extra libraries; the CELLxGENE schema forbids them
    ([schema 7.1.0](https://github.com/chanzuckerberg/single-cell-curation/blob/c843f93e8c93b36ae22374cbf950524ad0031c99/schema/7.1.0/schema.md)).

[^reserved-key]: Hardcoded keys keep parsing and merging simple. The prefix `__` avoids collisions
    with existing data: the CELLxGENE schema reserves such names, so adoption there needs an
    allowlist. Other keys starting with `__` are not reserved by this specification.

[^id-range]: Integers below 2^53 are exact in float64, so the IDs survive h5ad, zarr, JSON and R.
    The range gives every ID 15 digits, so that hand-written IDs such as `1` or `42` are invalid
    instead of colliding; with about 9 × 10^14 values (about 50 bits), independent IDs coincide with
    negligible probability. Shared abstract coordinate systems and groups avoid allocating IDs per
    cell. A seeded generator shared by pipelines would give different datasets the same IDs. Don't
    randomly pick 4 ([xkcd 221](https://xkcd.com/221/),
    [eMudhra](https://emudhra.we-have-a-problem.com/)).

[^id-format]: Python's `str(483920175538201.0)` gives `"483920175538201.0"` and R's
    `as.character()` gives `"4.83920175538201e+14"`; both miss the key, so the descriptor is
    unknown, which is safe.

[^none]: R and JSON represent `None` differently (`NULL`, `null`, `NA`); omitting a field is the
    same in all of them.

[^optional-law]: A producer may know a unit without knowing how a value was measured, for example a
    vendor `cell_size` in micrometres. Requiring a law would force a guess.

[^unit]: [OME-Zarr 0.6](https://github.com/ome/ngff-spec/blob/0.6/index.md) uses UDUNITS-2 names
    for axis units. Visium and image-based segmentations are in pixels, Xenium and MERSCOPE in
    micrometres. Few producers record it: TileDB-SOMA has an axis unit
    ([coordinates.py](https://github.com/single-cell-data/SOMA/blob/11b61b143f2013a55cf3fc20dfae45d025d4abb1/python-spec/src/somacore/coordinates.py)),
    HuBMAP writes `uns["X_spatial_units"]`
    ([add_spatial_coordinates.py](https://github.com/hubmapconsortium/salmon-rnaseq/blob/81e4484986251c48e3edbf5e1f141ab68677b8bd/bin/analysis/add_spatial_coordinates.py)).
    Consumers guess: novae asks users for a global `scale_to_microns`
    ([_validate.py](https://github.com/MICS-Lab/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/utils/_validate.py#L66-L74)).

[^name]: `name` lets a producer keep the storage key `obsm["spatial"]`, which squidpy and scanpy
    read, and still say what it holds. Descriptive information is kept in the name rather than in
    further fields in this version.

[^lists]: R may return a list of one element as a plain string. anndata reads lists in `uns` back
    from h5ad and zarr as NumPy arrays (an empty list as an empty float64 array).

[^immutable]: Recursive `uns_merge="unique"` merges mappings field by field. If a descriptor could
    be edited in place, a field present in one input and absent in another would be filled in
    during concatenation, assigning to values a meaning their producer never asserted. With
    immutable descriptors, equal IDs mean equal content, so the merge has nothing to mix.

[^cs-name]: Equal names are a hint that coordinate systems may be the same, not evidence; see
    {ref}`rfc6-helpers`. Losing a name in concatenation is harmless.

[^laws]: Existing tools tell such quantities apart only by storage key and shape (centroids in
    `obsm["spatial"]`, areas in `obs["area"]`), while TileDB-SOMA and SpatialFeatureExperiment name
    geometry types explicitly. The law describes what a consumer needs to change coordinate system
    or unit correctly: the tensor-density law of differential geometry, plus positions, boxes and
    directions. A value has an exact law when it carries enough information (a direction, a shape)
    to be transformed. Named laws rather than code keep files safe to read and identical across
    languages.

[^order]: Each added dimension appends its new components: for points `z`; for boxes `zmin`,
    `zmax`; for rank-2 tensors the new column and then the new row (`xz`, `yz`, `zx`, `zy`, `zz`).
    AnnData aligns NumPy arrays by position in an outer concatenation, so 2D values in a 3D array
    then keep their components in place. The bounding-box order is therefore interleaved rather than
    GeoJSON's minima-then-maxima, and 3D tensors are not in row-major order.

[^axis-order]: Existing data disagrees (see the introduction; harpy writes `z`, `y`, `x`). The order
    is fixed rather than recorded, as in GeoParquet.

[^bbox]: The box of the transformed box, `A c + t ± abs(A) h`, encloses the transformed
    observation; a tight box would have to be recomputed from the shape. An oriented box can be
    stored as a point and spanning vectors.

[^weight-sign]: The factor is `abs(det A)^w`, so an area has weight +1. Some authors use
    `det(A)^(−w)` or the signed determinant.

[^store-tensor]: The shape tensor `M` transforms exactly as `A M Aᵀ`; axis lengths, eccentricity and
    orientation follow from its eigen-decomposition after any affine transformation, which the
    numbers themselves do not.

[^dataframe]: AnnData aligns DataFrames in `obsm` by column name and NumPy arrays by position
    during concatenation; positional interpretation of named DataFrame columns would break under an
    outer join. Multidimensional `obsm` arrays such as `(n, 2, 2)` are not used for tensors because
    anndata cannot concatenate different trailing shapes; see
    [the tests in the pull request of this RFC](https://github.com/scverse/spatialdata-spec/pull/122).

[^nan]: Tables annotate instances that may be missing from their element, so a value cannot always
    be computed. h5ad, zarr and `anndata.concat` keep NaN. Some consumers reject non-finite
    coordinates (squidpy's graph builders; [squidpy#1313](https://github.com/scverse/squidpy/pull/1313)).

[^default-point]: `obsm["spatial"]` holds spot centres for Visium and Slide-seq, vendor centroids
    for Xenium, MERSCOPE and CosMx, and computed centroids from sopa and harpy.

[^spatial-key]: scanpy plots `basis="spatial"` from `obsm["spatial"]`, squidpy's default
    `spatial_key` is `"spatial"`, and the CELLxGENE schema requires spatial coordinates there
    ([schema 7.1.0](https://github.com/chanzuckerberg/single-cell-curation/blob/c843f93e8c93b36ae22374cbf950524ad0031c99/schema/7.1.0/schema.md)).

[^calibration]: A micrometre value rests on the instrument's pixel size and the state of the
    tissue: shrinkage differs between sections, and atlas coordinate systems have their own
    micrometres.

[^groups]: Grouping depends on the property: samples in one atlas are grouped by sample, while
    nucleus offsets in a shared cell-local frame need one group per cell, because all offsets lie
    around the origin.

[^cross-groups]: Crossing groups is legitimate after registration, for example to consider two
    specimens together in an atlas. It must not be a default: a global switch would also connect
    nuclei of different cells in a cell-local frame.

[^pieces]: A Delaunay graph over one group connects across the gaps between tissue microarray cores
    or sections on one capture area; consumers needing per-piece analysis add such a column to
    their grouping.

[^pixel-centre]: [OME-Zarr 0.6](https://github.com/ome/ngff-spec/blob/0.6/index.md) puts the origin
    at the pixel centre, and harpy records "integer indices are pixel centers"
    ([schema](https://github.com/saeyslab/harpy/blob/b05fcaccf5cc8f7784b7db45942bbf6e5ca01f18/src/harpy/table/canonical_centers/_schema.py#L23-L27)).
    SpatialData leaves the convention open ([scverse/spatialdata#165](https://github.com/scverse/spatialdata/issues/165)).

[^transforming]: An area copied unchanged into a scaled coordinate system would be wrong, and an
    eccentricity copied through a shear would describe a different shape. Values without a law stay
    true statements about their original coordinate system; nothing is overwritten or dropped.

[^plain-data]: A viewer can still show the numbers, and a model can use an area as a covariate.

[^display]: Plotting legacy tables remains possible; values written back would carry the
    assumption into other tools.

[^operations]: anndata does not filter `uns` when observations are selected, and `concat` with the
    default `uns_merge=None` drops all of `uns`
    ([merge.py](https://github.com/scverse/anndata/blob/f50632a8ae45c03635ce23ac73ee726216a0bb92/src/anndata/_core/merge.py#L492-L528)).

[^concat-tested]: Tested for the previous draft with anndata 0.13.5 for both joins; see also
    [the tests in the pull request of this RFC](https://github.com/scverse/spatialdata-spec/pull/122) for `obsm` shapes with anndata 0.14.0.

[^versioning]: A single object-level marker is unsafe under recursive merging: concatenating 0.1
    and 0.2 with `"unique"` drops the conflicting marker, and concatenating the result with another
    0.1 object restores 0.1 for metadata written under 0.2. A version in every immutable descriptor
    cannot be restored that way.

[^legacy-order]: Most producers write `x`, `y`. spatialdata-io's steinbock reader copies
    scikit-image's (row, column) centroids
    ([steinbock.py](https://github.com/scverse/spatialdata-io/blob/6a2e69d6d1377e418afc3290b8857ce0ec29a947/src/spatialdata_io/readers/steinbock.py#L112)),
    and squidpy's experimental `qc_image` writes `(y, x)`.

[^legacy-visium]: Layout of `scanpy.read_visium` and `squidpy.read.visium`; the CELLxGENE schema
    allows one library with `hires` only. Other producers put other content into `uns["spatial"]`
    (squidpy's Vizgen and NanoString readers, spatialdata-io's `to_legacy_anndata`), so the
    interpretation is permitted, not required.

[^sd-tables]: Table values are snapshots computed from elements at one point in time; element
    operations such as `transform` do not see the tables
    ([transform.py](https://github.com/scverse/spatialdata/blob/d1458f35544cddc76754fd757a81cb9ad88101a9/src/spatialdata/_core/operations/transform.py)).

[^sd-pixels]: `get_centroids` of a one-pixel label at `(0, 0)` gives `(0.5, 0.5)`; see the
    pixel-centre note of the
    [storage format](https://github.com/scverse/spatialdata-spec/blob/e17cf2ffcf65eb031cd263b0016be0b88c43979c/storage-format.md).

[^second-language]: The OME-NGFF table proposal stalled in part over implementability outside
    Python ([ome/ngff#178](https://github.com/ome/ngff/issues/178)).
