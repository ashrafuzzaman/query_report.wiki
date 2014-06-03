In your gemfile add,

```
gem 'query_report'
```

In you application controller add,

```ruby
require 'query_report/helper'

class ApplicationController < ActionController::Base
  include QueryReport::Helper
  ...
end
```

Now lets create a basic query report and see how it looks.

```ruby
def index
  reporter(Invoice.scoped) do
    column :title
    column :invoiced_on
    column :total_paid
    column :total_charged
    column :received_by_id do |invoice|
      link_to_user(invoice.user)
    end
  end
end
```

You can have a look [here](http://query-report-demo.herokuapp.com/invoices).
No go ahead and customize [columns](Column) and [filters](Filter).