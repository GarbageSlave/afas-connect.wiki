## 2.0.1
* Minor change to handling responses to be less prone to throwing errors

## 2.0.0
First breaking change
- Changed apiKey -> token
Since its not exactly an API key and more of a token

From
```js
const AfasService = new Profit({
  apiKey: '<YOUR_API_KEY_HERE>',
  env: '12345',
  envType: 'production'
})
```

To
```js
const AfasService = new Profit({
  token: '<YOUR_TOKEN_HERE>',
  env: '12345',
  envType: 'production'
})
```
+ Added the **InsiteConnector**
With this new connector you can get a users profile and request OTPs

## 1.2.0
+ Added the **SoapConnector**
With this new connector you can make use of SOAP capabilities

* Minor script changes

## 1.1.1
* Fixes to classes
* Optimized the code a little bit

## 1.0.0
Released