---
title: Objects
layout: default
date: 2026-01-01
summary: Every object in the collection, as a grid of pictures and as a table that sorts and filters, both built from whatever is in objects/.
---

# Objects

{: .lede}
Every object in the collection, twice over. First as pictures, squared off so
they line up; then as a table you can sort by any column and narrow by typing.
Neither is maintained by hand: both are assembled from whatever folders exist
under `objects/`, so a new object appears in each. The
[gallery]({{ site.baseurl }}/gallery) shows the same objects at their own
proportions, for looking rather than finding.

{% assign objects = site.pages
   | where_exp: "p", "p.path contains 'objects/'"
   | where_exp: "p", "p.path != 'objects.md'" %}

{% include nav/gallery-grid.html
  items=objects
  variant="uniform"
  min-width="200px"
  show-summary=true
  class="gallery-grid--wide"
%}

{% include nav/collection-table.html
  folder="objects"
  columns="object-date,placename,medium"
  heading="The same objects, as a list"
  intro="Sort by a column, or type a word to narrow the rows: *ceramics*, *Iran*, *glass*. The data behind the collection is one file, and it is yours to download."
  download="/collection.csv"
  class="collection-table--wide"
%}
