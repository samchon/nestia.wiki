Automatic `SDK` and `swagger.json` generator for the NestJS.

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/nestia/blob/master/LICENSE)
[![npm version](https://badge.fury.io/js/nestia.svg)](https://www.npmjs.com/package/nestia)
[![Downloads](https://img.shields.io/npm/dm/nestia.svg)](https://www.npmjs.com/package/nestia)
[![Build Status](https://github.com/samchon/nestia/workflows/build/badge.svg)](https://github.com/samchon/nestia/actions?query=workflow%3Abuild)

```bash
# INSTALL NESTIA
npm install --save-dev nestia

# BUILDING SDK LIBRARY
npx nestia sdk "src/controller" --out "src/api"
npx nestia sdk "src/**/*.controller.ts" --out "src/api"
npx nestia sdk "src/controller" \ 
    --exclude "src/controller/test" \
    --out "src/api"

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
import api from "@samchon/shopping-api";
import { IPage } from "@samchon/shopping-api/lib/structures/IPage";
import { ISale } from "@samchon/shopping-api/lib/structures/ISale";
import { ISaleArticleComment } from "@samchon/shopping-api/lib/structures/ISaleArticleComment";
import { ISaleQuestion } from "@samchon/shopping-api/lib/structures/ISaleQuestion";

export async function trace_sale_question_and_comment
    (connection: api.IConnection): Promise<void>
{
    // LIST UP SALE SUMMARIES
    const index: IPage<ISale.ISummary> = await api.functional.shoppings.sales.index
    (
        connection,
        "general",
        { limit: 100, page: 1 }
    );

    // PICK A SALE
    const sale: ISale = await api.functional.shoppings.sales.at
    (
        connection, 
        index.data[0].id
    );
    console.log("sale", sale);

    // WRITE A QUESTION
    const question: ISaleQuestion = await api.functional.shoppings.sales.questions.store
    (
        connection,
        "general",
        sale.id,
        {
            title: "How to use this product?",
            body: "The description is not fully enough. Can you introduce me more?",
            files: []
        }
    );
    console.log("question", question);

    // WRITE A COMMENT
    const comment: ISaleArticleComment = await api.functional.shoppings.sales.comments.store
    (
        connection,
        "general",
        sale.id,
        question.id,
        {
            body: "p.s) Can you send me a detailed catalogue?",
            anonymous: false
        }
    );
    console.log("comment", comment);
}
```