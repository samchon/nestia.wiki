## Decorators
### TypedRoute
```typescript
import { Controller } from "@nestjs/common";
import { TypedBody, TypedParam, TypedRoute, TypedQuery } from "@nestia/core";

import type { IBbsArticle } from "@bbs-api/structures/IBbsArticle";

@Controller("bbs/articles")
export class BbsArticlesController {
    @TypedRoute.Post(":id") // 50x faster and safer JSON.stringify()
    public async update(
        @TypedParam("id", "uuid") id: strig, // type-safe parameter
        @TypedBody() input: IBbsArticle.IUpdate // super-fast validator
    ): Promise<IBbsArticle>; 
        // do not need DTO class definition, 
        // just fine with interface

    @TypedRoute.Get() // 50x faster
    public async index(
        @TypedQuery() input: IBbsArticle.IPageRequest // type-safe query
    ): Promise<IPage<IBbsArticle.ISummary>>; // just fine with interface
}
```

Type safe and 50x faster router decorators.

  - `TypedRoute.Get()`
  - `TypedRoute.Post()`
  - `TypedRoute.Patch()`
  - `TypedRoute.Put()`
  - `TypedRoute.Delete()`

`TypedRoute` is a namespaced module containing router decorators. Those decorators are almost same with original `NestJS`, but `TypedRoute` can boost up JSON conversion speed about 50x times faster than `class-transformer`. Furthermore, such faster JSON conversion is even type safe through `typia.isStringify()` function.

If returned value is different with its type, 500 internal server error would be thrown.

### TypedBody
Superfast body decorator.

`TypedBody()` is a decorator parsing `application/json` typed request body. It is almost same with original `Body()` decorator of `NestJS`, but validation speed of `TypedBody()` is maximum 15,000x times faster.

Furthremore, `TypedBody()` can use pure interface typed DTO. It does not require any extra dedication like defining JSON schema (`@nestjs/swagger`), or class definition with decorator function calls (`class-validator`).

If request body data is different with its type, 400 bad request error would be thrown.

### TypedQuery
Type safe URL query parser.

`TypedQuery()` is a decorator who can parse URL query string. It is almost same with original `NestJS`, but it can automatically cast property type following its DTO definition. Also, `TypedQuery()` performs type validation like `TypedBody()`.

If query parameters are different with their type, 400 bad request error would be thrown.

```typescript
export namespace IBbsArticle {
    export interface IPageRequest {
        page: number;
        limit: number;
        showDeleted?: boolean;

        /**
         * @format uuid
         */
        section?: string;
    }
}
```

### TypedParam
Type safe path parameter.

`TypedParam()` is a decorator who can parse path parameter. It is almost same with original `NestJS`, but it can specify parameter type like below. When path parameter value is different with its type, 400 bad request error would be thrown.

```typescript
@Controller("shoppings/:section/sales/:id/reviews")
export class ShoppingSaleReviewCommentsController {
    @TypedRoute.Get(":reviewId/comments/:alive")
    public specialize(
        @TypedParam("section", "string")
        @TypedParam("id", "uuid")
        @TypedParam("reviewId", "number")
        @TypedParam("alive", "boolean")
    ): Promise<IPage<IShoppingSaleReviewComment>>;
}
```




## Enhancements
### Comment Tags
You can enhance DTO type validation by writing comment tags.

If you want to know about it detaily, visit [Guide Documents of typia](https://github.com/samchon/typia/wiki/Runtime-Validators#comment-tags).

```typescript
export interface IBbsArticle {
    /**
     * @format uuid
     */
    id: string;

    writer: IBbsArticle.IWriter;

    /**
     * @minItems 1
     */
    contents: IBbsArticle.IContent[];
}
export namespace IBbsArticle {
    export interface IWriter {
        /**
         * @minLength 3
         */
        name: string;

        /**
         * @format email
         */
        email: string;

        /**
         * @pattern ^0[0-9]{7,16}
         */
        mobile: string;

        /**
         * @minimum 18
         */
        age: number;
    }
}
```

### Configuration
```typescript
{
  "strict": true,
  "compilerOptions": {
    "plugins": {
      {
        "transform": "@nestia/core/lib/transform",
        "validate": "assert", // "assert", "is", "validate"
        "stringify": "is" // "stringify", "assert", "is", "validate", null
      }
    }
  }
}
```

You can change validate function of [TypedBody](#typedbody) and stringify function of [TypedRoute](#typedroute) by configuring `tsconfig.json` file like above. All of those validate and stringify functions are provided by [typia](https://github.com/samchon/typia), therefore, it would better to read README documents to know what they are:

  - [Runtime Validators](https://github.com/samchon/typia#runtime-validators)
  - [Enhanced JSON](https://github.com/samchon/typia#enhanced-json)

When you change validate function of [TypedBody](#typedbody), level of detail of type error reporting would be different. Default `assert()` function only reports the 1st type error. Besides, `validate()` function reports every type errors. If you choose `is()` function, only you can know is whether the input is valid or not, but you can not know any detailed reason.

  - `assert`: only reports the 1st type error
  - `validate`: reports every type errors
  - `is`: no reason why

Otherwise you configure stringify function of [TypedRoute](#typedroute), you can change JSON serialization function. About response data validation, same story is waiting for you. However, there's a different function `stringify()` which never validates the response data type.




## Advanced Usage
### DynamicModule
`DynamicModule` is a convenient function loading controller classes dynamically by directory path.

```typescript
import { INestApplication } from "@nestjs/common";
import { NestFactory } from "@nestjs/core";

import { DynamicModule } from "@nestia/core";

async function open(port: number): Promise<INestApplication> {
    const app = await NestFactory.create(
        await DynamicModule.mount(__dirname + "/controllers")
    );
    await app.listen(port);
    return app;
}
```

### Encryption
`@nestia/core` supports request/response body encryption components.

  - AES-128/256
  - CBC mode
  - PKCS #5 Padding
  - Base64 Encoding

```typescript
import { Controller } from "@nestjs/common";
import { TypedBody, TypedParam, TypedRoute, TypedQuery } from "@nestia/core";

import type { IBbsArticle } from "@bbs-api/structures/IBbsArticle";

@Controller("bbs/articles")
export class BbsArticlesController {
    @TypedRoute.Post(":id") // 10x faster and safer JSON.stringify()
    public async update(
        @TypedParam("id", "uuid") id: strig, // type-safe parameter
        @TypedBody() input: IBbsArticle.IUpdate // super-fast validator
    ): Promise<IBbsArticle>; 
        // do not need DTO class definition, 
        // just fine with interface

    @TypedRoute.Get() // 10x faster
    public async index(
        @TypedQuery() input: IBbsArticle.IPageRequest // type-safe query
    ): Promise<IPage<IBbsArticle.ISummary>>;
}
```

 Normal         | Encryption
----------------|-------------
`TypedRoute`    | `EncryptedRoute`
`TypedBody`     | `EncryptedBody`
`Controller`    | `EncryptedController`
`DynamicModule` | `EncryptedModule`

### Inheritance
```typescript
//----
// SUPERTYPE CONTROLLER
//----
export function BbsArticlesController<
    Article extends IBbsArticle,
    Store extends IBbsArticle.IStore>
    (trait: BbsArticlesController.ITrait<Article, Store>) {
    abstract class BbsArticlesController {
        @TypedRoute.Post({
            type: "is",
            stringify: trait.stringify
        })
        public store(
            @TypedBody({
                type: "assert",
                assert: trait.assert
            }) input: Store
        ): Promise<Article>;
    }
}
export namespace BbsArticlesController {
    export interface ITrait<
        Article extends IBbsArticle,
        Store extends IBbsArticle.IStore> {
        assert: (input: Store) => Store;
        stringify: (input: Store) => string | null;
    }
}

//----
// SUBTYPE CONTROLLER WITH SPECIALIZATION
//----
export class BbsReviewArticlesController extends BbsArticlesController<
    IBbsReviewArticle,
    IBbsReviewArticle.IStore
>({
    assert: (input) => typia.assert(input),
    stringify: (input) => typia.isStringify(input)
}) {}
````