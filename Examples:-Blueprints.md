**Store a single reference to a File from another Page**

```yaml
download:
  label: File from Download
  type: select
  options: query
  query:
    fetch: page("downloads").files
    text: "{{ file.filename }}"
    value: "{{ file.autoid }}"
```

**Store multiple references to child Pages**

```yaml
special:
  label: Special Child
  type: checkboxes
  options: query
  query:
    fetch: page.children.filterBy("template", "special")
    text: "{{ page.title }}"
    value: "{{ page.autoid }}"
```

**Store multiple references to StructureObjects from a different Field from another Page**

**Page 'a'**
```yaml
categories:
  label: Define Categories
  type: structure
  translate: false
  fields:
    title:
      type: text
    autoid:
      type: hidden
      translate: false
```

**Page 'b'**
```yaml
category:
  label: Select Categories
  type: checkboxes
  options: query
  query:
    fetch: page('a').categories.toStructure
    text: "{{ structureItem.title }}"
    value: "{{ structureItem.autoid }}"
```

> TIP: This works from structures defined in the site blueprint as well (since v2.2.0).