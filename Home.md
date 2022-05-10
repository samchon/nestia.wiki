Automatic `SDK` and `swagger.json` generator for the NestJS.

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/nestia/blob/master/LICENSE)
[![npm version](https://badge.fury.io/js/nestia.svg)](https://www.npmjs.com/package/nestia)
[![Downloads](https://img.shields.io/npm/dm/nestia.svg)](https://www.npmjs.com/package/nestia)
[![Build Status](https://github.com/samchon/nestia/workflows/build/badge.svg)](https://github.com/samchon/nestia/actions?query=workflow%3Abuild)

```bash
# INSTALL NESTIA
npm install --save-dev nestia

# WHEN ALL OF THE CONTROLLRES ARE GATHERED INTO A DIRECTORY
npx nestia sdk "src/controller" --out "src/api"

# REGULAR NESTJS PATTERN
npx nestia sdk "src/**/*.controller.ts" --out "src/api"

# BUILDING SWAGGER.JSON IS ALSO POSSIBLE
npx nestia swagger "src/controller" -- out "swagger.json"
```

Components | [nestia](https://github.com/samchon/nestia)::SDK | [nestia](https://github.com/samchon/nestia)::swagger | [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters)
-----------|---|---|---
DTO with pure interface | ✔ | ✔ | ❌
descriptions by comments | ✔ | ✔ | ❌
Simple structure | ✔ | ✔ | ✔
Generic typed structure | ✔ | ✔ | ❌
Union typed structure | ✔ | ✔ | ❌
Intersection typed structure | ✔ | ✔ | ❌
Conditional typed structure | ✔ | ❌ | ❌
Auto completion | ✔ | ❌ | ❌
Type hints | ✔ | ❌ | ❌
2x faster `JSON.stringify()` | ✔ | ❌ | ❌
Ensure type safety | ✔ | ❌ | ❌

Don't write any `swagger` comment and DTO decorator. Just run the **Nestia** up.

  - No swagger comment/decorator
  - No DTO comment/decorator
  - Only pure `interface` is required

When you're developing a backend server using the `NestJS`, you don't need any extra dedication, for delivering the Rest API to the client developers, like writing the `swagger` comments or DTO decorators. 

You just run this **Nestia** up, then **Nestia** would generate the SDK automatically, by analyzing your controller classes in the compliation and runtime level. With the automatically generated SDK through this **Nestia**, client developer also does not need any extra work, like reading `swagger` and writing the duplicated interaction code. Client developer only needs to import the SDK and calls matched function with the `await` symbol.

> Even generating the `swagger.json` is also possible. 
>
> When generating the `swagger.json`, use only the pure `interface` types, too.

```typescript
import api from "@samchon/bbs-api";
import { IBbsArticle } from "@samchon/bbs-api/lib/structures/bbs/IBbsArticle";
import { IPage } from "@samchon/bbs-api/lib/structures/common/IPage";

export async function test_article_read(connection: api.IConnection): Promise<void>
{
    // LIST UP ARTICLE SUMMARIES
    const index: IPage<IBbsArticle.ISummary> = await api.functional.bbs.articles.index
    (
        connection,
        "free",
        { limit: 100, page: 1 }
    );

    // READ AN ARTICLE DETAILY
    const article: IBbsArticle = await api.functional.bbs.articles.at
    (
        connection,
        "free",
        index.data[0].id
    );
    console.log(article.title, aritlce.body, article.files);
}
```