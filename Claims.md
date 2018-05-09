#### `list_claims(status: nil, approval: nil)`

See https://app.root.co.za/docs/insurance/api#list-all-claims

Example:
```ruby
client.list_claims(status: :open)
```

#### `get_claim(id:)`

See https://app.root.co.za/docs/insurance/api#retrieve-a-claim

Example:
```ruby
client.get_claim(id: "d3d13c48-4dc3-4816-8d01-de3215878225")
```

#### `open_claim(policy_id: nil, policy_holder_id: nil)`

See https://app.root.co.za/docs/insurance/api#opening-a-claim

Example:
```ruby
client.open_claim(policy_id: "8349345c-a6c5-4bf9-8ebb-6bbfc1628715")
```

#### `link_policy_to_claim(claim_id:, policy_id:)`

See https://app.root.co.za/docs/insurance/api#claim-link-policy

Example:
```ruby
client.link_policy_to_claim(
  claim_id:  "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  policy_id: "8349345c-a6c5-4bf9-8ebb-6bbfc1628715")
```

#### `link_policyholder_to_claim(claim_id:, policyholder_id:)`

See https://app.root.co.za/docs/insurance/api#claim-link-policyholder

Example:
```ruby
client.link_policyholder_to_claim(
  claim_id:        "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  policyholder_id: "808f75dc-cb8a-4808-93e9-e13f8eea84de")
```

#### `list_claim_events(id:)`

See https://app.root.co.za/docs/insurance/api#retrieve-claim-events

Example:
```ruby
client.list_claim_events(id: "bf1ada91-eecb-4f47-9bfa-1258bb1e0055")
```

#### create_claim_attachment

##### With a file path
```ruby
client.create_claim_attachment(
  claim_id:    "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  path:        "path/to/file.png",
  description: "A description")
```
The file type is optional

##### With a file object
```ruby
client.create_claim_attachment(
  claim_id:    "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  file:        File.open("path/to/file.png", "rb"),
  description: "A description")
```

The file type is optional

##### With a string of bytes
```ruby
client.create_claim_attachment(
  claim_id:    "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  bytes:        File.open("path/to/file.png", "rb").read,
  file_name:    "file_name.png",
  description:  "A description")
```

Note that the file name is required when passing a byte string.
The file type is optional

##### With a string of bytes
```ruby
client.create_claim_attachment(
  claim_id:     "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  bytes:        File.open("path/to/file.png", "rb").read,
  file_name:    "file_name.png",
  file_type:   "image/png",
  description:  "A description")
```
The file name is required
The file type is optional

##### With a base 64 encoded string
```ruby
client.create_claim_attachment(
  claim_id:    "bf1ada91-eecb-4f47-9bfa-1258bb1e0055",
  base64:      Base64.encode64(File.open("path/to/file.png", "rb").read),
  file_name:   "file_name.png",
  file_type:   "image/png",
  description: "A description")
```

The file name and file type is required