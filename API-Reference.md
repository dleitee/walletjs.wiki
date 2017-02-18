- [Money](https://github.com/dleitee/walletjs/wiki/API-Reference#money)
  - [`constructor`](https://github.com/dleitee/walletjs/wiki/API-Reference#constructor)
  - [`init`](https://github.com/dleitee/walletjs/wiki/API-Reference#init)
  - [`fromString`](https://github.com/dleitee/walletjs/wiki/API-Reference#fromstring)

  - [`add`](https://github.com/dleitee/walletjs/wiki/API-Reference#add)
  - [`subtract`](https://github.com/dleitee/walletjs/wiki/API-Reference#subtract)

  - [`toCurrency`](https://github.com/dleitee/walletjs/wiki/API-Reference#tocurrency)
  - [`toString`](https://github.com/dleitee/walletjs/wiki/API-Reference#tostring)

***

# Money

## `constructor`
Create a new Money object with the initial value.

### Parameters

#### value (required)
`{number}`

The value to put on wallet

#### locale
`{number} [default=en]`

The locale for this money

#### currency 
`{number} [default=USD]`

The currency to use in currency formatting.

#### currencyFractionals
`{number} [default=2]`

The currency fractionals to use in currency formatting


```javascript
import { Money } from 'walletjs'
const amount = new Money(100, { 
  locale: 'en', 
  currency: 'USD', 
  currencyFractionals: 2,
})
```

## `init`
A `static` method to generate a new Money object with the initial value.

### Parameters

#### value (required)
`{number}`

The value to put on wallet

#### locale
`{number} [default=en]`

The locale for this money

#### currency 
`{number} [default=USD]`

The currency to use in currency formatting.

#### currencyFractionals
`{number} [default=2]`

The currency fractionals to use in currency formatting

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100, { 
  locale: 'en', 
  currency: 'USD', 
  currencyFractionals: 2,
})
```

## `fromString`
A `static` method to generate a new Money object from String.

### Parameters

#### value (required)
`{string}`

The value to put on wallet

#### locale
`{number} [default=en]`

The locale for this money

#### currency 
`{number} [default=USD]` 

The currency to use in currency formatting.

#### currencyFractionals
`{number} [default=2]`

The currency fractionals to use in currency formatting

```javascript
import { Money } from 'walletjs'
const amount = Money.fromString('100', { 
  locale: 'en', 
  currency: 'USD', 
  currencyFractionals: 2,
})
```

## `add`
Adds a value to money entity. Returns a Money.

### Parameters

#### value (required)
`{number}`

The value to put on wallet

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
const newAmount = amount.add(100)
```

## `subtract`
Subtract a value from money entity. Returns a Money.

### Parameters

#### value (required)
`{number}`

The value to remove from wallet

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
const newAmount = amount.subtract(100)
```

## `toCurrency`
Return a formatted currency of Money

### Parameters

#### currencyDisplay
`{string} [default=symbol]`

How to display the value in currency formatting. Available formats: [symbol, code, name]

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
console.log(amount.toCurrency())
```

## `toString`
Return a formatted value of Money

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
console.log(amount.toString())
```
