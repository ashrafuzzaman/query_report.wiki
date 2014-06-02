Create a report in Rails
------------------------

You would have to do the following tasks to create a report in rails,

- Create a route
- Create an action with following logic
    - Logic for filters
    - Logic for pagination
- Create a view
    - Write code to show HTML
    - Write code to generate Graph
- Generate PDF with prawn pdf and graph
- Logic to send that PDF file as email

Create a report with query report
---------------------------------

- Create a route
- Create an action with following logic
    - ~~Logic for filters~~
    - ~~Logic for pagination~~
- ~~Create a view~~
    - ~~Write code to show HTML~~
    - ~~Write code to generate Graph~~
- ~~Generate PDF with prawn pdf and graph~~
- ~~Logic to send that PDF file as email~~

For email, you have to implement the popup once.

Features
--------

- Allow to use and reuse filters using [ransack](https://github.com/activerecord-hackery/ransack), and also with custom query
- Paginates [kaminari](https://github.com/amatsuda/kaminari)
- Supports ajax out of box 
- Exports to PDF [prawn](https://github.com/prawnpdf/prawn), csv, json
- Supports to send report pdf as email
- Supports I18N

For installing the gem please follow, [Implementation](../Implementation).
