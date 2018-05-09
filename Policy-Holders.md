#### `create_policy_holder(id:, first_name:, last_name:, email: nil, date_of_birth: nil, cellphone: nil)`

See https://app.root.co.za/docs/insurance/api#create-a-policyholder

Example:
```ruby
client.create_policy_holder(
  id: {type: 'id', number: '6801015800084', country: 'ZA'},
  first_name: 'Erlich',
  last_name:  'Bachman',
  email:      'louw+erlich@root.co.za')
```

#### `list_policy_holders`

See https://app.root.co.za/docs/insurance/api#list-all-policyholders

Example:
```ruby
client.list_policy_holders
```

#### `get_policy_holder(id:)`

See https://app.root.co.za/docs/insurance/api#retrieve-a-policyholder

Example:
```ruby
client.get_policy_holder(id: "bf1ada91-eecb-4f47-9bfa-1258bb1e0055")
```

#### `update_policy_holder(id:, email: nil, cellphone: nil)`

See https://app.root.co.za/docs/insurance/api#retrieve-a-policyholder

Example:
```ruby
client.update_policy_holder(
  email:     "erlich@piedpiper.com",
  cellphone: "+27741011337")
```

#### `list_policy_holder_events(id:)`

See https://app.root.co.za/docs/insurance/api#retrieve-policyholder-events

Example:
```ruby
client.list_policy_holder_events(id: "bf1ada91-eecb-4f47-9bfa-1258bb1e0055")
```