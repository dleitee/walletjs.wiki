- [Wallet](https://github.com/dleitee/walletjs/wiki/API-Reference#money)
  - [`constructor`](https://github.com/dleitee/walletjs/wiki/API-Reference#constructor)
  - [`init`](https://github.com/dleitee/walletjs/wiki/API-Reference#init)
  - [`getAmount`](https://github.com/dleitee/walletjs/wiki/API-Reference#getamount)
  - [`add`](https://github.com/dleitee/walletjs/wiki/API-Reference#add)
  - [`subtract`](https://github.com/dleitee/walletjs/wiki/API-Reference#subtract)
  - [`convertCurrency`](https://github.com/dleitee/walletjs/wiki/API-Reference#convertcurrency)

- [Money](https://github.com/dleitee/walletjs/wiki/API-Reference#money-2)
  - [`constructor`](https://github.com/dleitee/walletjs/wiki/API-Reference#constructor-1)
  - [`init`](https://github.com/dleitee/walletjs/wiki/API-Reference#init-1)
  - [`fromString`](https://github.com/dleitee/walletjs/wiki/API-Reference#fromstring)
  - [`add`](https://github.com/dleitee/walletjs/wiki/API-Reference#add-1)
  - [`subtract`](https://github.com/dleitee/walletjs/wiki/API-Reference#subtract-1)
  - [`multiplyBy`](https://github.com/dleitee/walletjs/wiki/API-Reference#multiplyby)
  - [`divideBy`](https://github.com/dleitee/walletjs/wiki/API-Reference#divideby)
  - [`getValue`](https://github.com/dleitee/walletjs/wiki/API-Reference#getvalue)
  - [`getLocale`](https://github.com/dleitee/walletjs/wiki/API-Reference#getlocale)
  - [`toCurrency`](https://github.com/dleitee/walletjs/wiki/API-Reference#tocurrency)
  - [`toString`](https://github.com/dleitee/walletjs/wiki/API-Reference#tostring)

***

# Wallet

## `constructor`
Create a new Wallet object.

### Parameters

#### amount
`{Map}`

A `key/value Map` with currency/value

```javascript
import Wallet from 'walletjs'
const wallet = new Wallet()
```

## `init`
Returns a new Wallet with initial money.

### Parameters

#### arrayOfMoney
`{Money []}`

An array of money.

```javascript
import Wallet, { Money } from 'walletjs'
const money1 = Money.init(100)
const money2 = Money.init(100)
const wallet1 = Wallet.init(money1, money2)
const wallet2 = Wallet.init.apply(this, [money1, money2])
```

## `getAmount`
Returns an amount by currency.

### Parameters

#### currency
`{string}`

A money currency.

```javascript
import Wallet, { Money } from 'walletjs'
const money1 = Money.init(100)
const money2 = Money.init(100)
const wallet = Wallet.init(money1, money2)
wallet.getAmount('USD')
wallet.getAmount(money1.currency)
```

## `add`
Return a new Wallet with added Money.

### Parameters

#### money
`{Money}`

The money that will be added.

```javascript
import Wallet, { Money } from 'walletjs'
const money = Money.init(100)
const wallet = Wallet.init()
wallet.add(money)
```

## `subtract`
Return a new Wallet with subtracted Money.

### Parameters

#### money
`{Money}`

The money that will be subtracted.

```javascript
import Wallet, { Money } from 'walletjs'
const money = Money.init(100)
const wallet = Wallet.init()
wallet.subtract(money)
```

## `convertCurrency`
Return a new Wallet with new currencies.

### Parameters

#### from
`{currency}`

#### to
`{currency}`

#### exchangeRate
`{number}`

```javascript
import Wallet, { Money } from 'walletjs'
const money = Money.init(100)
const wallet = Wallet.init()
wallet.convertCurrency('USD', 'BRL', 0.39)
```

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

## `multiplyBy`
Multiply your money by value. Returns a Money.

### Parameters

#### value (required)
`{number}`

The value to multiply your money

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
const newAmount = amount.multiplyBy(2)
```

## `divideBy`
Divide your money by value. Returns a Money.

### Parameters

#### value (required)
`{number}`

The value to divide your money

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
const newAmount = amount.divideBy(2)
```

## `getValue`
Return the current value on Money

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100)
console.log(amount.getValue())
```

## `getLocale`
Return Money locale

```javascript
import { Money } from 'walletjs'
const amount = Money.init(100, { locale: 'pt-BR' } )
console.log(amount.getLocale()) => 'pt-BR'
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
