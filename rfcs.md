# RFCs

RFCs (requests for comments) are written proposals for large features or big breaking changes of
the SpatialData data model, the storage format, or several in-memory formats at once. When to write
one and the process are in {ref}`the RFC section of the contributing guide <contributing-rfcs>`;
new RFCs start from the {doc}`RFC template <rfcs/template>`.

% the table is written by build.py from the headers of the files in rfcs/
% begin rfc-table
% end rfc-table

Type: what the RFC changes, one or more of *data model* · *storage format* · *Spatial AnnData*;
*discussion* when it changes none of them, e.g. an RFC about implementations.

Statuses: *idea* (not yet written up) · *planned* (agreed to be written) · *draft* (being written,
in a pull request) · *under review* (in a pull request, discussed and revised there) · *accepted*
(design agreed; merged) · *specified* (in the draft of the next version) · *released* (in a released
version) · *rejected* · *withdrawn* (by its authors). An RFC stays in its pull request until it is
decided; until then, the table links the pull request and the preview it deploys, and shows the
status the RFC has there. The process, with a figure, is in
{ref}`the contributing guide <contributing-rfcs>`.

```{toctree}
:hidden: true
:glob:

rfcs/0*
RFC template <rfcs/template>
```
