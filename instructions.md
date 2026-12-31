---
title: Instructions
layout: default
date: 2026-01-01
summary: How to build this collection from a spreadsheet or add to it by hand, and what each front matter field does.
---

{% include nav/scrollspy-toc.html %}

# Adding to the Collection

{: .lede}
Everything in this collection is a folder with a page in it, whether it is an
object or an essay about several. Objects can come from a spreadsheet, one page
for each row, or be written by hand, and a collection can mix the two. Nothing
else on the site needs editing — the grid, the table, the gallery, the map, and
search all read from the pages themselves.

## If this is a class project

The steps for working on a shared site are the same for every class, so they are
written down once. [Add Your Work to a Class Site]({{ site.baseurl }}/docs/teaching/students)
takes a student from making their own copy of the site to handing in the
finished page. [Run a Class Project]({{ site.baseurl }}/docs/teaching/) is for
the instructor.

What differs from class to class goes here. Instructor: replace each prompt in
*italics* with your own answer. If the collection is not a class project, delete
this section and the two class links in `_data/nav-top.yml`.

- **What to make:** *how many objects each student adds, and whether they also
  write an essay.*
- **The class repository:** *its address on GitHub, which is where the files are
  kept. It is not the address of the website.*
- **The folder to copy:** *which sample to start from, and how to name the copy.*
- **Fields that must be typed a fixed way:** *the exact choices for `collection`,
  `tags`, or a field of your own.*
- **Images:** *what a caption and a credit must say, and where images may come
  from.*
- **Using AI:** *your policy for this assignment.*
- **Due:** *the date, and where to hand in the address of the finished page.*
- **Help:** *who to ask, and where.*

---

## Adding objects

### From a spreadsheet

A spreadsheet is the quick way to make the pages. If your objects are rows in
a Google Sheet, or soon will be, the import reads the sheet and writes a page
for each row. The sample collection was made this way, from the file
`collection.csv` at the top of the site.

The sheet is only read when you run the import. What it makes is saved in your
site as ordinary files: the pages, and a copy of every picture, recording and
PDF the sheet links to. The site is then built from those files alone. Stop
sharing the sheet, or delete it, and the site is exactly as it was.

1. Open `collection.csv` to see the columns: a title, a date, a place, a
   picture, and so on. Keep the ones you want, add your own, and replace the
   sample rows with yours. Work in Google Sheets or Excel, whichever you
   already use.
2. Tell the site where the sheet is. For a Google Sheet, share it so that
   anyone with the link can view it, then paste the link into `_config.yml` on
   the `collection_sheet` line. For a file, save it as `collection.csv` in
   place of the sample.
3. On GitHub, open the **Actions** tab, choose **Import Collection**, and click
   **Run workflow**. The first run changes nothing. It reports the pages it
   would make and anything in the sheet it could not make sense of. When the
   report looks right, run it again with **Actually change the files** ticked.

Each row becomes a folder under `objects/` with a page in it. The facts at the
top of that page come from the sheet. Everything you write underneath is
yours, and the import never touches it.

After the first import you can carry on either way. Keep using the sheet:
correct a date there, import again, and the pages are brought up to date. Or
leave the sheet behind and edit the pages, which are ordinary pages like any
other. Choose one for any given fact, because an import puts back whatever
the sheet says.

For a class, the sheet divides the work cleanly: one sheet holds the facts for
everyone's objects, and each student writes on the page for their own.

[Collections from a Spreadsheet]({{ site.baseurl }}/docs/reference/collection-from-a-spreadsheet)
lists every column the import understands, what it does with a column it does
not, and how pictures, recordings and documents get from the sheet to the
site.

### By hand

1. Copy the `cosmetic-jar` folder under `objects/` and give the copy a new name.
   It is the sample that was written by hand.
2. Put your images in its `images/` folder.
3. Open `index.md` in the copy and change the front matter and the text.
4. Commit. The object appears on the [objects page]({{ site.baseurl }}/objects)
   and in the [gallery]({{ site.baseurl }}/gallery), and, if it has coordinates,
   on the [map]({{ site.baseurl }}/map).

The folder name becomes the object's web address, so use lowercase words joined
by hyphens: `bowl-with-dragons`, not `Bowl With Dragons (final).md`.

### What each front matter field does

The block at the top of an object page, between the `---` lines, is where the
catalog facts live. The import writes them from the sheet; on a page made by
hand you type them. Either way they are written once and appear everywhere.

| Field | What it does |
|-------|--------------|
| `title` | Required. The object's name, used on the page, the grid, the table, and the map |
| `layout` | Required. `record`, which builds the picture and the list of facts at the top of the page |
| `summary` | One or two sentences. Appears under the title, on the grid, and in the map popup |
| `thumbnail` | The object's picture, on its own page and on every tile. A path inside this folder, e.g. `images/bowl.jpg` |
| `alt-text` | What the picture shows, for readers who cannot see it |
| `image-credit` | A line under the picture: whose image it is, and on what terms |
| `media` | A recording, a video or a PDF to go with the object, shown under the picture: a file such as `media/interview.mp3`, or a YouTube or Vimeo link |
| `media-caption` | A line under the player |
| `category` | What sort of thing it is. Listed beside the picture, like the six fields below it here |
| `object-date` | The date as you would put it on a label |
| `maker` | Who made it |
| `medium` | What it is made of |
| `dimensions` | How big it is |
| `collection` | Who holds it |
| `accession` | Its number where it is held |
| `year` | A plain number, such as `1210` or `-300`. The table sorts its Date column by it, so "4th century" comes before "1210 CE" |
| `geo` | `[latitude, longitude]`. Add it and the object appears on the map; leave it out and it does not |
| `placename` | Where the object is from, shown beside the picture and in the map popup |
| `record-url` | The web address of the object's record at the museum or archive that holds it |
| `facts` | Anything else, as a list of `label:` and `value:` pairs. The import makes one for every column it does not recognize |
| `tags` | A list. Objects that share a tag can be found together |
| `author` | Who wrote the entry |

In the sheet, a column you invent yourself needs no setting up: head it
*Provenance* or *Excavation season* and it appears on each object's page under
that name.

---

## Adding an essay

An object page describes one thing. An essay follows something through several
of them, and lives in exactly the same shape: a folder under `essays/` with an
`index.md` inside it. Copy one of the two samples and change what is in it.

Essays use `title`, `summary`, `thumbnail`, `tags`, and the `header-` fields the
same way objects do. Two fields are theirs alone:

| Field | Required | What it does |
|-------|----------|--------------|
| `position` | no | A number. Fixes the order the essays appear in on the essays page; without it the order is whatever Jekyll happened to find |
| `objects` | no | The objects the essay argues from, each with a `slug` (the object's folder name) and an optional `label` |

The `objects` block is what builds the strip of thumbnails inside an essay:

```yaml
objects:
  - slug: buddha-head
    label: Gandhara, 4th–5th century
  - slug: bowl-with-dragons
    label: Iran, 1210
```

```liquid
{% raw %}{% include layout/picks.html
  items=page.objects
  collection="objects"
  variant="strip"
  columns=2
  kicker="Objects in this essay"
  title="Two things that borrowed a shape."
%}{% endraw %}
```

Each object's picture, title, and link come from its own page, so the strip
never needs updating when an object does. Name a slug that does not exist and
the page prints a visible warning rather than quietly dropping it.

Link the objects in the prose as well as in the strip — a reader partway through
a paragraph should be able to go and look at the thing being described. An essay
does not own the objects it cites: several essays can argue from the same object,
and deleting an essay leaves the objects untouched.

An essay borrows the objects' images by default, with a site-root path:

```liquid
{% raw %}{% include images/figure.html
  image-path="/objects/buddha-head/images/buddha-head-back.jpg"
  alt-text="The reverse of the stucco head"
%}{% endraw %}
```

When an essay needs pictures of its own — a map, a diagram, a comparison from
outside the collection — give it an `images/` folder next to its `index.md` and
write the shorter relative path, exactly as the objects do.

---

## Images

Keep an object's images in its own folder, next to its page. Then a path like
`images/bowl.jpg` works, and moving the folder moves everything with it. When
the sheet gives a web address for a picture, the import downloads it into that
folder for you, once. A recording, a video file or a PDF is kept the same way,
in a `media/` folder beside the page.

The object's picture is seen small in the grid and large on its own page. Crop
it so the object fills the frame. The objects page squares it; the gallery and
the object's page keep whatever proportions you give it.

Images larger than about 2000 pixels on the long side make pages slow to load
without looking any better. The **Optimize Images** job in the Actions tab
resizes them for you: type `objects` in its **Folder** box, since that is where
the pictures are.

---

## Writing the entry

The sample objects show the shape: a paragraph saying what the reader is looking
at, then sections that make an argument about it. Use the
[Component Library]({{ site.baseurl }}/docs/reference/component-library) for
figures, asides, pull quotes, and carousels.

Two habits worth keeping:

**Say why the object is in the collection.** The front matter already says what
it is. The page should say what it lets a reader see.

**Credit the image.** If it comes from a museum's open-access collection, name
the museum and link the record. Captions are the right place.

---

## Removing the samples

The sample objects and the two sample essays are stand-ins. Most of the objects
are rows in `collection.csv` and nothing more, so replacing the sheet replaces
them: put your own rows in, and run **Import Collection** with **Also remove
pages whose rows are gone** ticked. It deletes the sample pages nobody has
written on.

Three samples have writing on them, and the import never deletes writing:
`bowl-with-dragons`, `buddha-head`, and `cosmetic-jar`. Delete those folders
yourself, then edit `index.md` at the top level — the hero text, the three
featured objects, and the closing links all name them.

Delete the essays and nothing else breaks: the objects they cite carry on
without them, and the essays page simply shows no cards. If your collection has
no use for essays at all, remove the `essays/` folder and its line in
`_data/nav-top.yml`.
