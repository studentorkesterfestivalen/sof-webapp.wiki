There are a couple of special functions that can be utilised in order to ease specific tasks that are commonly needed.

# sof-webbapp

# sof-dbapp
## CSVExport
Provides a simple base for exporting different data to csv files compatible with Microsoft Excel.

## FaultReport
Used to report more critical faults to the server administrators. Errors will be reported to a preconfigured e-mail address.

### Usage
```ruby
FaultReport.send('Custom error message')
```

### Configuration
#### Recipients
Edit the `default to` e-mail in `app/mailers/fault_mailer.rb`. This can be an array of, or a single, string.

#### E-mail template
There exist one template for the text version and html version of the e-mail respectively. These are found in `app/views/fault_mailer/`

## Feature control
It is possible to disable features for the public by using custom functionality. This function also allows you to disable a feature at a specific date. **This function is only available in a controller including ViewPermissionConcern.**

### Usage
```ruby
class CustomController < ApplicationController
  include ViewPermissionConcern

  def custom_disabled_action
    disable_feature

    # Feature specific code
  end

  def custom_action_with_end_date
    disable_feature from: '2017-02-27'

    # Feature specific code
  end
end
```