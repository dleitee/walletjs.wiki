# "Mo money, No problems" - walletjs

Now you can handle money without headaches!

## Install

```
npm install --save walletjs
```

## Usage

```javascript
import walletjs from 'walletjs'

const wallet = walletjs.init(100)
console.log(wallet.toString()) => '100,00'
console.log(wallet.currency()) => '$100,00'
