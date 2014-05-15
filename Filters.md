Filters are these things:

![Screenshot of filters](https://dl.dropbox.com/s/d12i1to2dowbdje/Screenshot%202014-05-15%2013.59.08.png)

They are comprised of the following areas:

- List class: `lib/list.js` contains the parsing of the filters in the request, utilised by the view
- List view: `routes/views/list.js` contains the backend view that renders the template
- List template: `templates/views/list.jade` contains the template that is rendered initially via the view
- List script: `public/js/views/list.js` contains the frontend javascript that interacts with the template

The process roughly works like so:

1. The view is hit
  2. It receives `req.query.q`
  3. It gives the template `{filters: eq.list.processFilters(req.query.q), list: req.list}`
    4. `req.list` is an instance of the list class applied to the request
1. The template is hit
  1. It cycles through the `list.fields` to then do `var ops = filters[field.path] || {}`
    1. For each field, it is rendered with the appropriate filters
1. The template is sent to the user
1. The script is executed, adding interaction to the fields
1. The form is submitted by the user, the script then concatenates the values of the filter inputs into `req.query.q`, not actually directly sending the input values to the client

To add your own custom filters:

- todo

Todos:

- Add guide for adding custom filters
- Explain how the concatenation works
- Explain how the filter bootstrap hacks work
- Explain why inputs have names but aren't used