[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/nestia/blob/master/LICENSE)
[![Build Status](https://github.com/samchon/typia/workflows/build/badge.svg)](https://github.com/samchon/nestia/actions?query=workflow%3Abuild)
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/nestia/wiki)

Nestia is a set of helper libraries for NestJS, supporting below features:

  - [`@nestia/core`](Core-Library): **15,000x times faster** validation decorator
  - [`@nestia/sdk`](SDK-Generator): evolved **SDK** and **Swagger** generator
    - SDK (Software Development Kit)
       - interaction library for client developers
      - almost same with [tRPC](https://github.com/trpc/trpc)
  - `nestia`: just CLI (command line interface) tool

```typescript
import { Controller } from "@nestjs/common";
import { TypedBody, TypedRoute } from "@nestia/core";

import type { IBbsArticle } from "@bbs-api/structures/IBbsArticle";

@Controller("bbs/articles")
export class BbsArticlesController {
    /** 
     * Store a new article.
     * 
     * @param inupt Content to store
     * @returns Newly archived article
     */
    @TypedRoute.Post() // 10x faster and safer JSON.stringify()
    public async store(
        @TypedParam("section", "string") section: string, // type safe
        @TypedBody() input: IBbsArticle.IStore // super-fast validator
    ): Promise<IBbsArticle>; 
        // do not need DTO class definition, 
        // just fine with interface

    /**
     * Update article.
     *
     * @param section Target section
     * @param id Target articles id
     * @param input Content to update
     * @returns Newly created content info
     */
    @core.TypedRoute.Put(":id")
    public update(
        @core.TypedParam("section", "string") section: string,
        @core.TypedParam("id", "uuid") id: string,
        @core.TypedBody() input: IBbsArticle.IUpdate,
    ): Promise<IBbsArticle.IContent>
}
```

![nestia-sdk-demo](https://user-images.githubusercontent.com/13158709/215004990-368c589d-7101-404e-b81b-fbc936382f05.gif)




## Sponsors
Thanks for your support.

Your donation would encourage `nestia` development.

[![Backers](https://opencollective.com/nestia/backers.svg?width=1000)](https://opencollective.com/nestia)