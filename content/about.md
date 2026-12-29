---
title: "about."
layout: "page"
url: "/about"
summary: "About"
disableShare: true
showtoc: false
hidemeta: true
comments: false
ShowPostNavLinks: false
ShowBreadCrumbs: false
---

Hi, I'm Brendan. 

I build platform tech at the intersection of biology, engineering and computer science.

In a past life I studied cosmology and galaxy formation at the Kavli Institute at MIT, leading the [Caterpillar Project](https://www.caterpillarproject.org/), and was a contributor to the [Illustris Project](https://www.illustris-project.org/) at the Center for Astrophysics at Harvard University.

I am based between San Francisco and Brisbane, Australia.

### Interests

- Computational Biology
- Systems & DBTL Engineering
- Astrophysics & Cosmology
- AI & Machine Learning
- Augmenting Healthcare
- Privacy
- Deep Tech
- National Parks

### Experience

* <span style="float:right; margin-left:1em;">2026 - <i>present</i></span>GM AI & Engineering @ [Magentus](https://www.magentus.com/)
* <span style="float:right; margin-left:1em;">2025 - 2026</span>Head of AI @ [Magentus](https://www.magentus.com/)
* <span style="float:right; margin-left:1em;">2021 - <i>present</i></span>CTO & co-founder @ [Dynomics Inc.](https://dynomics.com)
* <span style="float:right; margin-left:1em;">2017 - 2020</span>CTO & co-founder @ Scaled Biolabs Inc.
* <span style="float:right; margin-left:1em;">2013 - 2017</span>Postdoctoral Scholar, Massachusetts Institute of Technology

San Francisco accelerators:

* [Boost VC (Tribe 13)](https://www.boost.vc/) &mdash; backing sci-fi founders.
* [Indie Bio (Batch 4)](https://indiebio.co/) &mdash; the world's largest biotech investor.

### Education

* <span style="float:right; margin-left:1em;">2008 - 2012</span>Ph.D. (computational astrophysics), University of Queensland
* <span style="float:right; margin-left:1em;">2003 - 2007</span>Bachelor of Science (+Hons.), University of Queensland

### Publications

My full list of publications is available on [Google Scholar](https://scholar.google.com.au/citations?user=ndwtPccAAAAJ&hl=en).

#### Biotechnology

<script id="pub-template-biotech" type="x-tmpl-mustache">
{{#pubsother}}
<li>
    {{authorsFormat}}, {{year}}, <a href="{{url}}"><i>{{title}}</i></a>, {{pub}}.
    {{#codeLink}}<br><small>[<a href="{{codeLink}}">code</a>]</small>{{/codeLink}}
</li>
{{/pubsother}}
{{^pubsother}}
Unable to load publication list.
{{/pubsother}}
</script>

<ul id="publist-biotech"></ul>

#### Astrophysics


<script id="pub-template-astro" type="x-tmpl-mustache">
{{#pubs}}
<li>
    {{authorsFormat}}, {{year}}, <a href="{{url}}"><i>{{title}}</i></a>, {{pub}}.
    {{#codeLink}}<br><small>[<a href="{{codeLink}}">code</a>]</small>{{/codeLink}}
</li>
{{/pubs}}
{{^pubs}}
Unable to load publication list.
{{/pubs}}
</script>

<ul id="publist-astro"></ul>

<script src="/js/mustache-4.2.0.min.js"></script>
<script>
  var codeMap = {
  };

  function formatAuthors(authors) {
    authors = authors.map(author => {
      var tokens = author.split(", ");
      if (tokens.length != 2) return author;
      return tokens[1][0] + ". " + tokens[0];
    });
    if (authors.length == 1) {
      return authors[0];
    } else if (authors.length >= 5) {
      return authors.slice(0, 4).join(", ") + ", et al.";
    }
    return authors.slice(0, authors.length - 1).join(", ") + ", and " + authors[authors.length - 1];
  }

  (() => {
    var pubTemplateastro = document.getElementById("pub-template-astro").innerHTML;
    fetch("https://raw.githubusercontent.com/bgriffen/cv/main/data/pubs.json")
      .then(response => response.json())
      .then(data => {
        // Only first author
        data = data.filter(value => {
          return value.authors[0].startsWith("Griffen") && value.doctype == "article";
        });

        // Format authors
        data = data.map(value => {
          value.authorsFormat = formatAuthors(value.authors);
          value.codeLink = codeMap[value.doi];
          return value;
        });

        var rendered = Mustache.render(pubTemplateastro, { pubs: data });
        document.getElementById("publist-astro").innerHTML = rendered;
      })
      .catch(() => {
        var rendered = Mustache.render(pubTemplateastro, { pubs: [] });
        document.getElementById("publist-astro").innerHTML = rendered;
      });

    var pubTemplatebiotech = document.getElementById("pub-template-biotech").innerHTML;
    fetch("https://raw.githubusercontent.com/bgriffen/cv/main/data/other_pubs.json")
      .then(response => response.json())
      .then(data => {
        // other_pubs.json is hand-curated, so no author filter is needed
        data = data.filter(value => {
          return value.doctype == "article";
        });

        // Format authors
        data = data.map(value => {
          value.authorsFormat = formatAuthors(value.authors);
          value.codeLink = codeMap[value.doi];
          return value;
        });

        var rendered = Mustache.render(pubTemplatebiotech, { pubsother: data });
        document.getElementById("publist-biotech").innerHTML = rendered;
      })
      .catch(() => {
        var rendered = Mustache.render(pubTemplatebiotech, { pubsother: [] });
        document.getElementById("publist-biotech").innerHTML = rendered;
      });
  })();
</script>