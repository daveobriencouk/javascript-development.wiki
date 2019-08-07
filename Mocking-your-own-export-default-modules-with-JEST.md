Look at this: [Testing with Jest](bear://x-callback-url/open-note?id=99A6E6C8-BB42-4D37-84B8-3A37C27A6D5A-3628-000001BC1C30744F)

So I searched high and low for the answer to this. I could easily mock a third-part module, spying on route changes and mobx reactions was easy. But I couldn’t mock my own module. There wasn’t a hell of a lot guidance in the docs, and it didn’t seem like there was a huge amount of tutorials out there either. Turns out the problems were multiple, and the answers laid in what to return in Jest’s mock function (and in a co-worker’s project). 

Import the module into the test file:

```
import getProductPromos from '@server/api/getProductPromos'
```

Then call `jest.mock` - and pass the module name through as the first param, then the implementation as the second param.

```
jest.mock('@/server/api/getProductPromos', () => {
  return () => {
    return {
      message: '',
      isDayValid: true,
      isMonthValid: true,
      isYearValid: false,
    }
  }
})

jest.mock(‘@/server/api/getProductPromos’)
```

This needs to be a function, and in turn return a function that returns an object in the same way as the actual function. 

This is where I was going wrong, I was returning the straight out of the 

```
jest.mock('@/server/api/getProductPromos', () => {
    return {
      message: '',
      isDayValid: true,
      isMonthValid: true,
      isYearValid: false,
    }
})

```

FIND OUT MORE ABOUT WHAT IS RETURNED FROM THE module export default

I realised I could also call a mockImplementaion so that I change the mock values per test

```
import getProductPromos from '@server/api/getProductPromos'

jest.mock('@/server/api/getProductPromos')


```

```
    getProductPromos.mockImplementation(() => {
      return { 1: ‘double’, 2: ‘triple’, 3: ‘triple’ }
    })
```

Then call `jest.mock` - and pass the module name through as a param



SEE THIS BELOW:




# Testing with Jest
/Have added this to VOXI wiki/

::Delete once my blog post is written::

#!DMZ/life-wheel/work/voxi

## Mocking
Specifically mocking our own modules. If we want to mock a module called within another module (ie, the module we’re testing) then we:

1. Import the module into the test file:

```
import getProductPromos from '@server/api/getProductPromos'
```

2. Call `jest.mock` passing the module name and the mock implementation (note the slash in the path):

```
jest.mock('@/server/api/getProductPromos', () => {
  return () => {
    return { 1: 'triple', 2: 'triple', 3: 'triple' }
  }
})
```

Note the structure of the factory… as we’re exporting a function from the modules, we need to return a function. This in turn returns the mocked values.

If we want a different implementation per test, then we should call `jest.mock` without the optional factory parameter:

```
jest.mock('@/server/api/getProductPromos')
```

And then apply a `mockImplementation` within the test:

```
it('should return a list of double plan ids', () => {
  getProductPromos.mockImplementation(() => {
    return { 1: 'double', 2: 'double', 3: 'double' }
  })

  ... 

})

``` 


[Testing with Jest](bear://x-callback-url/open-note?id=99A6E6C8-BB42-4D37-84B8-3A37C27A6D5A-3628-000001BC1C30744F)

[The Jest Object · Jest](https://jestjs.io/docs/en/jest-object#jestmockmodulename-factory-options)
return { 1: 'double', 2: 'double', 3: 'double' }


    getProductPromos.mockImplementation(() => {
      return { 1: ‘double’, 2: ‘double’, 3: ‘double’ }
    })

