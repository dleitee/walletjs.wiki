- `constructor`
- `init`
- `fromString`

- `add`
- `subtract`

- `toCurrency`
- `toString`

***

## `constructor`
Create a new Wallet object with the initial value.

### Parameters

#### value (required)
*{number}* 

The value to put on wallet

#### locale
*{number} [default=en]* 

The locale for this wallet

#### currency 
*{number} [default=USD]* 

The currency to use in currency formatting.

#### currencyFractionals
*{number} [default=2]* 

The currency fractionals to use in currency formatting


```javascript
import { Money } from 'walletjs'
const amount = new Money(100, { locale: 'en', currency: 'USD', currencyFractionals: 2 })
```


