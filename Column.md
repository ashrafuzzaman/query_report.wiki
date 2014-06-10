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

Sorting
-------
If you want to sort a column which is a column of the active record model that the query returns, then just set true to make the column sortable.
If the column is from another table then you have to specify the column name.

```ruby
reporter(Invoice.scoped.joins(:invoice_to)) do
  column :invoice_date, sortable: true
  column :invoice_to, sortable: 'users.name'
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

<table>
    <thead>
    <tr>
        <th align="left">Name</th>
        <th align="center">Invoice</th>
        <th align="center">Amount</th>
        <th align="right">Paid</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td align="left">Ashraf</td>
        <td align="center">Invoice 1</td>
        <td align="right">50</td>
        <td align="right">50</td>
    </tr>
    <tr>
        <td align="left">Ashraf</td>
        <td align="center">Invoice 2</td>
        <td align="right">100</td>
        <td align="right">10</td>
    </tr>
    <tr>
        <td align="left">Zahid</td>
        <td align="center">Invoice 3</td>
        <td align="right">100</td>
        <td align="right"></td>
    </tr>
    <tr>
        <td align="right" colspan="2"><b>Total</b></td>
        <td align="right">250</td>
        <td align="right">60</td>
    </tr>
    </tbody>
</table>


Rowspan to group data
---------------------

The rows with same values in the same column will span if set to true.


```ruby
reporter(Invoice.scoped) do
  column :invoiced_to_name, rowspan: true
  column :invoice_title
  column :invoice_date, rowspan: :invoiced_to_name
end
```

<table>
    <thead>
    <tr>
        <th>Name</th>
        <th>Invoice</th>
        <th>Invoiced on</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td rowspan="2">Ashraf</td>
        <td>Invoice 1</td>
        <td rowspan="2">2-2-2014</td>
    </tr>
    <tr>
        <td>Invoice 2</td>
    </tr>
    <tr>
        <td>Zahid</td>
        <td>Invoice 3</td>
        <td>2-2-2014</td>
    </tr>
    </tbody>
</table>

### Note
The Invoiced on column rowspan is broken when a different name came up. Because in the last line, rowspan is set with respect to *invoiced_to_name*.

Pdf options
-----------

Width
-----

To render column in pdf you can specify the width which will be delegated to PDF prawn.

```ruby
reporter(Invoice.scoped) do
  column :invoiced_to_name, pdf: { width: 100 }
  column :invoice_title
end
```