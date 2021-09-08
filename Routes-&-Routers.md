## Creating Routes

To start, create a new typescript file in `./src/routes`. For this example we will be using `myRouter.ts`.

Then import the `Router` function from express and initialize the router:
```ts
  import { Router } from 'express'

  const MyRouter = Router()
```

## Exporting Routes

Now we can choose to export this router in a couple of ways:
1. Use DRL w/ object metadata
2. Use DRL w/ export
3. Be boring and export directly to `./src/index.ts`

_**Note**: DRL stands for "Dynamic Route Loading"_

***
### DRL w/ object metadata _(Recommended)_

First we'll start off with the two more standard methods using DRL.

To export with metadata you simply define a property on `MyRouter`, and export it as default:
```ts
  const MyRouter = Object.defineProperty(Router(), "hook", {value: "/myRoute"})

  export default MyRouter
```
This will hook the router you created to `/myRoute`.

_**Note**: Routers can be exported as `router` rather than default:_
```ts
  export const router = MyRouter
```

***
### DRL w/ export

As an alternative still using DRL, you can export the hook separately from the router:
```ts
  const MyRouter = Router()

  export default MyRouter
  export const hook = '/myRoute'
```

***
### Export without DRL _(Not Recommended)_

Lastly you can be boring and export directly to `./src/index.ts`.

_**Note**: This method is not recommended and is here purely for reference.
You will most likely be asked to change to another method if you submit a pull request with it._

`./src/routes/myRouter.ts`:
```ts
  const MyRouter = Router()

  export default MyRouter
```

`./src/routes/index.ts`:
```ts
  import MyRouter from './myRouter'

  export {
    MyRouter
  }
```

`./src/index.ts`:
```ts
  import {
    MyRouter
  } from './routes/index'

  ...

  app.use("/myRouter", MyRouter)
```