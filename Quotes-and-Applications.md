#### `create_quote(opts={})`

See https://app.root.co.za/docs/insurance/api#generate-a-quote

##### Gadgets

Example:
```ruby
client.create_quote(type: :root_gadgets, model_name: 'iPhone 6s 64GB LTE')
```

##### Funeral Cover

Example:
```ruby
client.create_quote(
  type:                 :root_funeral,
  cover_amount:         20_000_00,
  has_spouse:           true,
  number_of_children:   2,
  extended_family_ages: [21, 30])
```

##### Term Life
Example:
```ruby
client.create_quote(
  type:                   :root_term,
  cover_amount:           1_000_000_00,
  cover_period:           :1_year,
  basic_income_per_month: 50_000_00,
  education_status:       :undergraduate_degree,
  smoker:                 false,
  gender:                 :female,
  age:                    27)
```

#### `list_gadget_models`

Example:
```ruby
client.list_gadget_models
```

#### `create_application(policyholder_id:, quote_package_id:, monthly_premium:, serial_number: nil)`

See https://app.root.co.za/docs/insurance/api#create-an-application

Example:
```ruby
client.create_application(
  policyholder_id:  "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  quote_package_id: "f4397823-db4a-4d6a-a06b-08e1a2a3172c",
  monthly_premium:  50000,
  serial_number:    "1234567890")
```
