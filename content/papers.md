---
title: "papers."
layout: "page"
url: "/papers"
summary: "Selected papers by Brendan Griffen in biotechnology and astrophysics."
disableShare: true
showtoc: false
hidemeta: true
comments: false
ShowPostNavLinks: false
ShowBreadCrumbs: false
---

A selection of my published papers. The full list is on [Google Scholar](https://scholar.google.com/citations?user=ndwtPccAAAAJ).

### Biotechnology

<script id="pub-template-biotech" type="x-tmpl-mustache">
{{#pubsother}}
<li>
    {{authorsFormat}}, {{year}}, <a href="{{url}}"><i>{{title}}</i></a>, {{pub}}.
    {{#link}}<br><small>[<a href="{{url}}">{{label}}</a>]</small>{{/link}}
</li>
{{/pubsother}}
{{^pubsother}}
Unable to load publication list.
{{/pubsother}}
</script>

<ul id="publist-biotech"></ul>

### Astrophysics


<script id="pub-template-astro" type="x-tmpl-mustache">
{{#pubs}}
<li>
    {{authorsFormat}}, {{year}}, <a href="{{url}}"><i>{{title}}</i></a>, {{pub}}.
    {{#link}}<br><small>[<a href="{{url}}">{{label}}</a>]</small>{{/link}}
</li>
{{/pubs}}
{{^pubs}}
Unable to load publication list.
{{/pubs}}
</script>

<ul id="publist-astro"></ul>

{{< citations >}}

<script src="/js/mustache-4.2.0.min.js"></script>
<script>
  // Extra links shown under a paper, matched by DOI
  var linkMap = {
    "10.1016/j.stem.2026.07.004": { label: "interactive atlas", url: "https://atlas.dynomics.com/" }
  };

  function formatAuthors(authors) {
    const me = authors.findIndex(author => author.startsWith("Griffen"));
    authors = authors.map(author => {
      var tokens = author.split(", ");
      if (tokens.length != 2) return author;
      return tokens[1][0] + ". " + tokens[0];
    });
    if (authors.length == 1) {
      return authors[0];
    } else if (authors.length >= 5 && me >= 4) {
      // Always show Griffen, even when further down the list
      return authors.slice(0, 3).join(", ") + ", ... " + authors[me] + (me < authors.length - 1 ? ", et al." : "");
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

        // Newest first
        data.sort((a, b) => b.year - a.year);

        // Format authors
        data = data.map(value => {
          value.authorsFormat = formatAuthors(value.authors);
          value.link = linkMap[value.doi];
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

        // Newest first
        data.sort((a, b) => b.year - a.year);

        // Format authors
        data = data.map(value => {
          value.authorsFormat = formatAuthors(value.authors);
          value.link = linkMap[value.doi];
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