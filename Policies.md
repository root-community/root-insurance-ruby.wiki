#### `issue_policy(application_id:)`

See https://app.root.co.za/docs/insurance/api#issue-the-policy

Example:
```ruby
client.issue_policy(application_id: "bf1ada91-eecb-4f47-9bfa-1258bb1e0055")
```

#### `add_policy_beneficiary(policy_id:, id:, first_name:, last_name:, percentage:)`

See https://app.root.co.za/docs/insurance/api#update-beneficiaries

Example:
```ruby
client.add_policy_beneficiary(
  policy_id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e",
  id: {type: 'id', number: '8704094800082', country: 'ZA'},
  first_name: "Jared",
  last_name:  "Dunn",
  percentage: 100)
```

#### `list_policies`

See https://app.root.co.za/docs/insurance/api#list-all-policies

Example:
```ruby
client.list_policies
```

#### `get_policy`

See https://app.root.co.za/docs/insurance/api#retrieve-a-policy

Example:
```ruby
client.get_policy(id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e")
```

#### `cancel_policy(id:, reason:)`

See https://app.root.co.za/docs/insurance/api#cancel-policy

Example:
```ruby
client.cancel_policy(id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e", reason: "No longer needed")
```

#### `replace_policy(id:, quote_package_id:)`

See https://app.root.co.za/docs/insurance/api#replace-policy

Example:
```ruby
client.replace_policy(
  id:               "35819183-1576-478f-9795-9d69b7c969c5",
  quote_package_id: "8b922b9d-e874-4b06-87d0-e1f16a2d57db")
```

#### `update_policy_billing_amount(id:, billing_amount:)`

See https://app.root.co.za/docs/insurance/api#update-billing-amount

Example:
```ruby
client.update_policy_billing_amount(
  id:             "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e",
  billing_amount: 45000)
```

#### `list_policy_beneficiaries(id:)`

See https://app.root.co.za/docs/insurance/api#fetch-beneficiaries

Example:
```ruby
client.list_policy_beneficiaries(id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e")
```

#### `list_policy_events(id:)`

See https://app.root.co.za/docs/insurance/api#retrieve-policy-events

Example:
```ruby
client.list_policy_events(id: "128ba0c0-3f6a-4f8b-9b40-e2066b02b59e")
```