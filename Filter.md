Customizing Filters
===================
Please view for filters which are supported out of box, [view demo](http://query-report-demo.herokuapp.com/invoices).

By default query report supports 3 types of filters.
- text
- date
- boolean

For these 3 types of filters views will be automatically populated(which can be overwritten).

Custom filter type
------------------

```ruby
reporter(Invoice.scoped) do
  filter :invoiced_to_id, type: :user
  
  column :invoiced_to_name
  column :invoice_title
  column :invoice_date
end

```

In a helper file define the following method,

```ruby
def query_report_user_filter(name, user_id, options={})
  user = User.find(user_id)
  concat hidden_field_tag name, user_id, options
  text_field_tag "#{name}", user.name, class: 'user_search' #implement the filter, it can be autocomplete
end
```

If a new filter type is added as *user*, then to render the filter query report will search for a method name *query_report_user_filter*.