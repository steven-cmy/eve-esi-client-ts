# CharactersOnline


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_login** | **string** | When the character last logged in | [optional] [default to undefined]
**last_logout** | **string** | When the character last logged out | [optional] [default to undefined]
**logins** | **number** | Total logins (all-time) | [optional] [default to undefined]
**online** | **boolean** | Whether the character is online | [default to undefined]

## Example

```typescript
import { CharactersOnline } from 'eve-esi-client-ts';

const instance: CharactersOnline = {
    last_login,
    last_logout,
    logins,
    online,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
