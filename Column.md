Customizing columns
===================

Custom column title
-------------------
By default it fetches from the I18n column translation by the following method,

```Ruby
Model.human_attribute_name(column_name)
```

You can override that with *as* option. 

```ruby
reporter(Invoice.scoped) do
  column :title, as: t('views.labels.title')
  column :invoiced_on, as: "Invoiced on"
end
```

Columns to display only on web
------------------------------
Some of the table columns you might not want to share in the PDF or CSV, as they might be containing action links, which are not relevant in the PDF.
With *only_on_web* option column will only be visible in the HTML view only.

```ruby
reporter(Invoice.scoped) do
  column :title
  column :invoiced_on
  column :total_paid
  column :total_charged
  column :received_by_id, only_on_web: true do |invoice|
    link_to_user(invoice.user)
  end
end
```

Calculate total in the footer
-----------------------------
Set true to calculate total for that column. It will render the total in the footer.

```ruby
reporter(Invoice.scoped) do
  column :invoiced_to_name
  column :invoice_title
  column :amount, show_total: true
  column :paid, show_total: true
end
```

It will render the table as follows,

| Name   | Invoice   | Amount | Paid |
|:-------|:---------:|:------:|-----:|
| Ashraf | Invoice 1 | 50     | 50   |
| Ashraf | Invoice 2 | 100    | 10   |
| Zahid  | Invoice 3 | 100    |      |
||           *Total* | 250    |      |