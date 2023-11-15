Asset calls were made in reference to the [LunchMoney Developer documentation for Assets](https://lunchmoney.dev/#assets).

## Assets Object
The [LunchMoney::Asset Object](https://github.com/halorrr/lunchmoney-ruby/blob/main/lib/lunchmoney/assets/asset.rb) is implemented with a few validations based on the developer documentation.

1. `type_name` must be one of the [valid type names](https://lunchmoney.dev/#assets-object) for this field
2. `subtype_name` must be one of the [valid subtype names](https://lunchmoney.dev/#assets-object) for this field
3. `balance_as_of` must be in ISO 8601 extended format
4. `created_at ` must be in ISO 8601 extended format

Like all `LunchMoney::DataObject` descendants, this class can be serialized into a hash with the `.serialize` method, and optionally have the keys symbolized with `.serialize(symbolize_keys: true)`.

## Get All Assets

You can get all assets using the `assets` method:

```Ruby
api = LunchMoney::Api.new
api.assets
```

Unless there are errors returned this will return an array of `LunchMoney::Asset`. 

## Create Asset

You can create an asset using the `create_asset` method, passing the required `type_name`, `name`, and `balance` attributes, as well as any optional attributes you might want to create the asset with:

```Ruby
api = LunchMoney::Api.new
api.create_asset(type_name: "cash", name: "Test Asset", balance: "1234.5678")
```

```Ruby
api = LunchMoney::Api.new
api.create_asset(
  type_name: "cash",
  subtype_name: "retirement",
  name: "Test Asset",
  balance: "1234.5678",
  currency: "cad",
  institution_name: "Bank of Me",
  exclude_transactions: false,
)
```

This will return a `LunchMoney::Asset`.

## Update Asset

You can create an update using the `update_asset` method, passing the required `asset_id` attribute, as well as any attributes you want to update on the asset:

```Ruby
api = LunchMoney::Api.new
api.update_asset(
  asset_id: 1
  type_name: "other asset",
  subtype_name: nil,
  name: "Test Asset Updated",
  balance: "8765.4321",
  currency: "usd",
  institution_name: "Piggy Bank",
  exclude_transactions: true,
)
```

Unless there are errors returned this will return a `LunchMoney::Asset`.