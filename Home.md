Welcome to the root-insurance-ruby wiki!

## Creating and instance of `Root::Insurance::Client`

A client is instantiated as follows:
```ruby
client = Root::Insurance::Client.new(<app_id>, <app_secret>, <environment>)
```

Valid options for environment are `:sandbox` and `:production`. The default is `:sandbox`.

## Getting started with issuing a policy

1) Generate a quote
```ruby
client.create_quote(
  type:       'root_gadgets',
  model_name: 'iPhone 6s 64GB LTE')
```

2) Create a policy holder
```ruby
client.create_policy_holder(
  id: {type: 'id', number: '6801015800084', country: 'ZA'},
  first_name: 'Erlich',
  last_name:  'Bachman',
  email:      'louw+erlich@root.co.za')
```

3) Create an application
```ruby
client.create_application(
  policyholder_id:  "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  quote_package_id: "f4397823-db4a-4d6a-a06b-08e1a2a3172c",
  monthly_premium:  50000,
  serial_number:    "1234567890")
```

4) Issue the policy
```ruby
client.issue_policy(application_id: "bf1ada91-eecb-4f47-9bfa-1258bb1e0055")
```

5) Add beneficiaries (not applicable to for gadget policies)
```ruby
client.add_policy_beneficiary(
  policy_id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e",
  id: {type: 'id', number: '8704094800082', country: 'ZA'}
  first_name: "Jared",
  last_name:  "Dunn")
```