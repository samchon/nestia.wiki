## Typia
> https://github.com/samchon/typia
> 
> `@nestia/core` is wrapping `typia` and the `typia` is:

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/typia/blob/master/LICENSE)
[![npm version](https://img.shields.io/npm/v/typia.svg)](https://www.npmjs.com/package/typia)
[![Downloads](https://img.shields.io/npm/dm/typia.svg)](https://www.npmjs.com/package/typia)
[![Build Status](https://github.com/samchon/typia/workflows/build/badge.svg)](https://github.com/samchon/typia/actions?query=workflow%3Abuild)
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/typia/wiki)

```typescript
// RUNTIME VALIDATORS
export function is<T>(input: unknown | T): input is T; // returns boolean
export function assert<T>(input: unknown | T): T; // throws TypeGuardError
export function validate<T>(input: unknown | T): IValidation<T>; // detailed

// STRICT VALIDATORS
export function equals<T>(input: unknown | T): input is T;
export function assertEquals<T>(input: unknown | T): T;
export function validateEquals<T>(input: unknown | T): IValidation<T>;

// JSON
export function application<T>(): IJsonApplication; // JSON schema
export function assertParse<T>(input: string): T; // type safe parser
export function assertStringify<T>(input: T): string; // safe and faster
    // +) isParse, validateParse 
    // +) stringify, isStringify, validateStringify
```

`typia` is a transformer library of TypeScript, supporting below features:

  - Super-fast Runtime Validators
  - Safe JSON parse and fast stringify functions
  - JSON schema generator

All functions in `typia` require **only one line**. You don't need any extra dedication like JSON schema definitions or decorator function calls. Just call `typia` function with only one line like `typia.assert<T>(input)`.

Also, as `typia` performs AOT (Ahead of Time) compilation skill, its performance is much faster than other competitive libaries. For an example, when comparing validate function `is()` with other competitive libraries, `typia` is maximum **15,000x times faster** than `class-validator`.

## Reactia
> https://github.com/samchon/reactia
>
> Not published yet, but soon

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/reactia/blob/master/LICENSE)
[![Build Status](https://github.com/samchon/reactia/workflows/build/badge.svg)](https://github.com/samchon/reactia/actions?query=workflow%3Abuild)
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/reactia/wiki)

Reactia is an automatic React components generator, just by analyzing TypeScript type.

  - `@reactia/core`: Core Library analyzing TypeScript type
  - `@reactia/mui`: Material UI Theme for `core` and `nest`
  - `@reactia/nest`: Automatic Frontend Application Builder for `NestJS`
  <!-- - `reactia`: Just CLI tool -->

![Sample](https://user-images.githubusercontent.com/13158709/199074008-46b2dd67-02be-40b1-aa0f-74ac41f3e0a7.png)

When you want to automate an individual component, just use `@reactia/core`.

```tsx
import ReactDOM from "react-dom";

import typia from "typia";
import { ReactiaComponent } from "@reactia/core";
import { MuiInputTheme } from "@reactia/mui";

const RequestInput = ReactiaComponent<IRequestDto>(MuiInputTheme());
const input: IRequestDto = { ... };

ReactDOM.render(
    <RequestInput input={input} />,
    document.body
);
```

Otherwise, you can fully automate frontend application development through `@reactia/nest`.

```tsx
import React from "react";
import ReactDOM from "react-dom";

import { ISwagger } "@nestia/swagger";
import { MuiApplicationTheme } from "@reactia/mui";
import { ReactiaApplication } from "@reactia/nest";

const swagger: ISwagger = await import("./swagger.json");
const App: React.FC = ReactiaApplication(MuiApplicationTheme())(swagger);

ReactDOM.render(
    <App />,
    document.body
);
```

<!-- ## Template Repository
https://github.com/samchon/backend

I support template backend project using this `nestia` library, `samchon/backend`.

Reading README content of the `samchon/backend` template repository, you can find lots of example backend projects who've been generated from the `samchon/backend`. Furthermore, those example projects guide how to generate SDK library from the `nestia` and how to distribute the SDK library thorugh the NPM module.

Therefore, if you're planning to compose your own backend project using this `nestia`, I recommend you to create the repository and learn from the `samchon/backend` template project.




## TypeScript-JSON
![TypeScript-JSON Benchmark](images/typescript-json-v3.png)

https://github.com/samchon/typescript-json

2x faster `JSON.stringify()` function with only one line.

`typescript-json` is my another library which can boost up JSON string conversion speed about two times faster. If you configure `IConfiguration.json` value of the [`nestia.config.ts`](Appendix#nestiaconfigts) file to be `true`, all of the SDK functions would utilize the `typescript-json` on their request body, to boost up JSON string conversion speed.

However, note that, the `typescript-json` is a type of transformer library using the TypeScript Compiler API. Therefore, if you've configured `IConfiguration.json` option to be `true`, you've to configure the `tsconfig.api.json` file like below.

> #### `nestia.config.ts`
> ```typescript
> import nestia from "nestia";
>
> const NESTIA_CONFIG: nestia.IConfiguration = {
>     input: "src/controllers",
>     output: "src/api",
>     json: true
> };
> export default NESTIA_CONFIG;
> ```
>
> #### `tsconfig.api.json`
> ```json
> {
>   "plugins": {
>      { "transform": "typescript-json/lib/transform" }
>   }    
> }
> ```


```typescript
/**
 * @packageDocumentation
 * @module api.functional.consumers.sales.reviews
 * @nestia Generated by Nestia - https://github.com/samchon/nestia 
 */
//================================================================
import { Fetcher, Primitive } from "nestia-fetcher";
import type { IConnection } from "nestia-fetcher";
import { createStringifier } from "typescript-json";

import type { ISaleReview } from "./../../../../structures/ISaleReview";
import type { ISaleInquiry } from "./../../../../structures/ISaleInquiry";

/**
 * Store a new inquiry.
 * 
 * Write a new article inquirying about a sale.
 * 
 * @param connection connection Information of the remote HTTP(s) server with headers (+encryption password)
 * @param request Instance of the Express.Request
 * @param section Code of the target section
 * @param saleId ID of the target sale
 * @param input Content to archive
 * @return Newly archived inquiry
 * @throw 400 bad request error when type of the input data is not valid
 * @throw 401 unauthorized error when you've not logged in yet
 * 
 * @controller ConsumerSaleReviewsController.store()
 * @path POST /consumers/:section/sales/:saleId/reviews
 * @nestia Generated by Nestia - https://github.com/samchon/nestia
 */
export function store
    (
        connection: IConnection,
        section: string,
        saleId: string,
        input: Primitive<store.Input>
    ): Promise<store.Output>
{
    return Fetcher.fetch
    (
        connection,
        store.ENCRYPTED,
        store.METHOD,
        store.path(section, saleId),
        input,
        store.stringify
    );
}
export namespace store
{
    export type Input = Primitive<ISaleReview.IStore>;
    export type Output = Primitive<ISaleInquiry<ISaleReview.IContent>>;

    export const METHOD = "POST" as const;
    export const PATH: string = "/consumers/:section/sales/:saleId/reviews";
    export const ENCRYPTED: Fetcher.IEncrypted = {
        request: false,
        response: false,
    };

    export function path(section: string, saleId: string): string
    {
        return `/consumers/${section}/sales/${saleId}/reviews`;
    }
    export const stringify = createStringifier<Input>();
}
```




## Nestia-Helper
https://github.com/samchon/nestia-helper

Boost up `JSON.stringify()` function in the server side.

You can boost up JSON string conversion speed of the SDK library, by configuring the `IConfiguration.json` option to be `true`, through the `typescript-json`. With `nestia-helper` deocrators, you can boost up your NestJS backend server, too. JSON string conversion speed of the API response data would be two times faster.

To boost up your NestJS backend server, configure your `tsconfig.json` file and utilize the `nestia-helper` decorators like below.

> #### `tsconfig.api.json`
> ```json
> {
>   "plugins": {
>      { "transform": "nestia-helper/lib/transform" }
>   }    
> }
> ```

```typescript
import helper from "nestia-helper";
import * as nest from "@nestjs/common";

@nest.Controller("bbs/articles")
export class BbsArticlesController
{
    // JSON.stringify for IPage<IBbsArticle.ISummary> would be 2 times faster 
    @helper.TypedRoute.Get()
    public get(): Promise<IPage<IBbsArticle.ISummary>>;
}
```

If you've defined an abstract controller class, wrap the abstract class into a function and let subtype classes to specify the JSON string conversion function as a parameter. For reference, the manual JSON string conversion must be placed as the last parameter.

Otherwise, you don't specify the JSON string conversion function, `nestia-helper` would give up boosting the JSON conversion speed and just use native `JSON.stringify()` function.

```typescript
export function SaleInquiriesController<
        Content extends ISaleInquiry.IContent,
        Store extends ISaleInquiry.IStore,
        Json extends ISaleInquiry<Content>>
    (stringify: (input: Json) => string) 
{
    class SaleInquiriesController 
    {
        @helper.TypedRoute.Post(stringify)
        public async store
            (
                @nest.Request() request: express.Request,
                @helper.TypedParam("section", "string") section: string,
                @helper.TypedParam("saleId", "string") saleId: string,
                @nest.Body() input: Store
            ): Promise<Json>;

        @helper.TypedRoute.Put(":id", stringify)
        public async update
            (
                @nest.Request() request: express.Request,
                @helper.TypedParam("section", "string") section: string,
                @helper.TypedParam("saleId", "string") saleId: string,
                @helper.TypedParam("id", "string") id: string,
                @nest.Body() input: Store,
            ): Promise<Json>
    }
    return SaleInquiriesController;
}

@nest.Controller("consumers/:section/sales/:saleId/reviews")
export class ConsumerSaleReviewsController 
    extends SaleInquiriesController<
        ISaleReview.IContent,
        ISaleReview.IStore,
        ISaleReview>
    (TSON.createStringifier<ISaleReview>()) 
{
}
``` -->