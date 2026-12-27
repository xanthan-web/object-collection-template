# Object Collection Template

A website template for collections built around things — artefacts, sites,
specimens, images, places — built on the [Xanthan](https://github.com/xanthan-web/xanthan-web.github.io)
framework and hosted on GitHub Pages.

**[Live demo](https://xanthan-web.github.io/object-collection-template)** · **[Xanthan docs](https://xanthan-web.github.io/docs/)**

---

## What This Is

Each object gets its own folder holding its page and its images. The catalogue
facts live in that page's front matter, so they are written once and read
everywhere: an image-first grid assembles the directory, a table sorts and
filters it, a map plots whatever carries coordinates, and search indexes the lot.

A spreadsheet is the quick way to make the pages. Keep one row for each object
in a Google Sheet or a CSV file, run **Import Collection** from the Actions
tab, and the site makes a page for each row. The import saves everything it
reads as files in the repository: the pages, and a copy of each picture,
recording or PDF the sheet links to. The site builds from those files alone
and never reads the sheet again unless you run the import again. When you do,
the facts on each page are brought up to date; what you wrote about the object
underneath is never touched.

Choose this over the Essay Collection template when the object *is* the entry
and the writing supports it — a digital exhibit, a material-culture course, a
site survey, a collection catalogue.

A finished example: [Material Objects of the Silk Road](https://amaranth.unm.edu/silk-road/)

---

## Structure

```
collection.csv      ← the collection's spreadsheet, one row for each object
objects/
  bowl-with-dragons/
    index.md        ← the entry: facts from the sheet on top, your writing below
    images/         ← that object's images, kept beside it
essays/
  borrowed-forms/
    index.md        ← a thematic essay, citing objects by slug
index.md            ← homepage: hero, featured objects, links
objects.md          ← the grid and the sortable table, assembled from objects/
gallery.md          ← the same objects as a full-width wall of pictures
essays/index.md     ← the essays, assembled from essays/
map.md              ← every object with geo coordinates
about.md            ← what the collection is and who made it
instructions.md     ← how to add an object
docs/               ← full Xanthan documentation (synced from the framework)
```

Nothing indexes objects by hand. The grid is a Liquid query over the folder:

```liquid
{% assign objects = site.pages | where_exp: "p", "p.path contains 'objects/'" %}
```

So adding a folder adds a tile, and deleting one removes it.

Essays work the same way and sit alongside rather than above. An object page
describes one thing; an essay follows a motif, a material, or a gap in the
record through several of them, naming the objects it argues from by slug so
their pictures and links assemble themselves. Objects stay independent of the
essays that cite them, so an argument can be added or withdrawn without
disturbing the collection underneath it.

---

## Getting Started

1. Click **Use this template** on GitHub to make your own copy.
2. In `_config.yml`, set `title` and `baseurl` to match your repository name.
3. Replace the rows in `collection.csv` with your own objects, or paste the
   link to a Google Sheet into `_config.yml` on the `collection_sheet` line.
4. In the **Actions** tab, run **Import Collection**. It previews first, and
   makes the pages when you tick **Actually change the files**.
5. Write about each object on its page. To add one by hand instead, copy the
   `cosmetic-jar` folder under `objects/`, rename it, and replace what is inside.

`instructions.md` covers the front matter fields in full, and ships as a page on
the site so contributors can read it without opening the repository.

If the collection is a class project, that page has a section for the class's
own details. The steps every class shares are in the bundled docs:
`docs/teaching/` for the instructor, and `docs/teaching/students` for students
who have never used GitHub.

---

## The Samples

Twenty-six sample objects and two sample essays are included as stand-ins so
the site looks like a working collection before you add anything. Twenty-five
of the objects are rows in `collection.csv`; one was written by hand, to show
that the two can sit side by side. The essays deliberately
overlap — one object is read in both — to show that an object is not used up by
the first argument made about it. The images and the catalogue facts come from
[The Metropolitan Museum of Art](https://www.metmuseum.org/)'s open-access
collection; the text is placeholder written for this template.
