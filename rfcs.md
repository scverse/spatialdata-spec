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

Statuses: *idea* (not yet written up) · *planned* (agreed to be written) · *draft* (being written)
· *under review* (discussed and revised) · *accepted* (design agreed) · *specified* (in the draft of
the next version) · *released* (in a released version) · *rejected* · *withdrawn* (by its authors).

Each RFC has one pull request, opened when it is first listed (*idea* or *planned*) and merged when
it is decided (*accepted*, *rejected* or *withdrawn*). Until then, the table lists the RFC from its
pull request, links the pull request and the preview it deploys, and shows the status the RFC has
there. The process, with a figure, is in {ref}`the contributing guide <contributing-rfcs>`.

```{toctree}
:hidden: true
:glob:

rfcs/0*
RFC template <rfcs/template>
```
