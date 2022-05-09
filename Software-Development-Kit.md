## Outline
Components | [nestia](https://github.com/samchon/nestia)::SDK | [nestia](https://github.com/samchon/nestia)::swagger | [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters)
-----------|---|---|---
Using pure interface | ✔ | ✔ | ❌
Using pure comments | ✔ | ✔ | ❌
Simple structure | ✔ | ✔ | ✔
Generic typed structure | ✔ | ✔ | ❌
Union typed structure | ✔ | ✔ | ❌
Conditional typed structure | ✔ | ❌ | ❌
Auto completion | ✔ | ❌ | ❌
Type hints | ✔ | ❌ | ❌
2x faster `JSON.stringify()` | ✔ | ❌ | ❌
Ensure type safety | ✔ | ❌ | ❌

No `swagger.json`, but SDK (Software Development Kit).

The [nestia](https://github.com/samchon/nestia) can build the SDK (Software Development Kit) library for the client developers. Through the SDK library, client developers never need any extra dedication like reading `swagger` documents, writing duplicated DTO interfaces and interaction functions. They just only need to import the SDK library and call route functions with the `await` symbol.

Of course, to build the SDK library, backend developer also does not require any dedication work like writing swagger comment or defining DTO class with property decorator function. Just use the pure interface type and native NestJS code.

> To build the SDK library, just run the `npx nestia sdk` command. If you want to know detailed configuration properties for the SDK generation, read the [Configuration](Configuration) section.
>
> ```bash
> npx nestia sdk "src/controllers" --out "src/api"
> npx nestia sdk "src/**/*.controller.ts" --out "src/api"
> ```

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




## Demonstration
### DTO Interfaces
As I've explained, [nestia](https://github.com/samchon/nestia) doesn't require any type of the DTO decorator function.

Therefore, as the [nestia](https://github.com/samchon/nestia) can use the pure interface type directly, it's possible to defining a generic typed DTO interface with inheritance. Of course, using alis type or union typed DTO are also possibble, too.

Enjoy the pure interface type and feel how powerful it is:

  - Simple [`ISaleArticleComment`](https://github.com/samchon/nestia/tree/master/demo/simple/src/api/structures/ISaleArticleComment.ts)
  - Generic interfaces
    - grand parent interface, [`ISaleArticle<Content>`](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/structures/ISaleArticle.ts)
    - parent interface, [`ISaleInquiry<Content>`](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/structures/ISaleInquiry.ts)
    - 1st sub-type interface, [`ISaleQuestion`](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/structures/ISaleQuestion.ts)
    - 2nd sub-type interface, [`ISaleReview`](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/structures/ISaleReview.ts)
  - Union alias type [`ISaleEntireArticle`](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/structures/ISaleArticle.ts)

```typescript
/**
 * Comment wrote on a sale related article.
 * 
 * When an article of a sale has been enrolled, all of the participants like consumers and
 * sellers can write a comment on that article. However, when the writer is a consumer, the
 * consumer can hide its name through the annoymous option. 
 * 
 * Also, writing a reply comment for a specific comment is possible and in that case, the 
 * {@link ISaleArticleComment.parent_id} property would be activated.
 * 
 * @author Jeongho Nam - https://github.com/samchon
 */
export interface ISaleArticleComment
{
    /**
     * Primary Key.
     */
    id: number;

    /**
     * Parent comment ID.
     * 
     * Only When this comment has been written as a reply.
     */
    parent_id: number | null;

    /**
     * Type of the writer.
     */
    writer_type: "seller" | "consumer";

    /**
     * Name of the writer.
     * 
     * When this is a type of anonymous comment, writer name would be hidden.
     */
    writer_name: string | null;

    /**
     * Contents of the comments.
     * 
     * When the comment writer tries to modify content, it would not modify the comment
     * content but would be accumulated. Therefore, all of the people can read how
     * the content has been changed.
     */
    contents: ISaleArticleComment.IContent[];

    /**
     * Creation time.
     */
    created_at: string;
}

export namespace ISaleArticleComment
{
    /**
     * Store info.
     */
    export interface IStore
    {
        /**
         * Body of the content.
         */
        body: string;

        /**
         * Whether to hide the writer name or not.
         */
        annonymous: boolean;
    }

    /**
     * Content info.
     */
    export interface IContent
    {
        /**
         * Primary Key.
         */
        id: string;

        /**
         * Body of the content.
         */
        body: string;

        /**
         * Creation time.
         */
        created_at: string;
    }
}
```

### Controller Classes
Controller also can use the generic arguments.

In the previous [DTO Interfaces](#dto-interfaces) corner, we've learned that [nestia](https://gitub.com/samchon/nestia) can use the pure interface type as the DTO. Also, we've learned that using the pure interface type as DTO means that making generic typed interface or alias typed interface as the DTO are also possible, too.

In the Controller case, it's same with the upper interface story. In the [nestia](https://gitub.com/samchon/nestia), as using generic typed interface as DTO was possible, defining generic typed controller class is also possible, too. By defining the generic typed controller class as the super type class, you can extremely reduce both duplicated code and duplicated description comments.

Look at the below code and feel how the [nestia](https://gitub.com/samchon/nestia) is powerful.

  - Simple [`CustomerSaleArticleCommentsController`](https://github.com/samchon/nestia/blob/master/demo/simple/src/controllers/ConsumerSaleArticleCommentsController.ts)
  - Generic controllers
    - abstract controller, [`SaleInquiriesController<Content, Store, Json>`](https://github.com/samchon/nestia/tree/master/demo/generic/src/controllers/SaleInquiriesController.ts)
    - 1st sub-type controller, [`ConsumerSaleQuestionsController`](https://github.com/samchon/nestia/tree/master/demo/generic/src/controllers/ConsumerSaleQuestionsController.ts)
    - 2nd sub-type controller, [`ConsumerSaleQuestionsController`](https://github.com/samchon/nestia/tree/master/demo/generic/src/controllers/ConsumerSaleQuestionsController.ts)
  - Union controller, [`ConsumerSaleEntireArticlesController`](https://github.com/samchon/nestia/tree/master/demo/union/src/controllers/ConsumerSaleEntireArticlesController.ts)

```typescript
@nest.Controller("consumers/:section/sales/:saleId/articles/:articleId/comments")
export class ConsumerSaleArticleCommentsController
{
    /**
     * Store a new comment.
     * 
     * @param request Instance of the Express.Request
     * @param section Code of the target section
     * @param saleId ID of the target sale
     * @param articleId ID of the target article
     * @param body Content to write
     * @return Newly archived comment
     * 
     * @throw 400 bad request error when type of the input data is not valid
     * @throw 401 unauthorized error when you've not logged in yet
     * @throw 403 forbidden error when you're a seller and the sale is not yours
     * @throw 404 not found error when unable to find the matched record
     */
    @nest.Post()
    public store
        (
            @nest.Request() request: express.Request,
            @helper.TypedParam("section", "string") section: string, 
            @helper.TypedParam("saleId", "number") saleId: number, 
            @helper.TypedParam("articleId", "number") articleId: number,
            @nest.Body() body: ISaleArticleComment.IStore
        ): Promise<ISaleArticleComment>;
}
```

### SDK Library
Looking at the SDK library file, generated by the [nestia](https://github.com/samchon/nestia), it seems perfect.

Exact route method, path and parameters are constructed and DTO structures are perfectly imported. Also, comments written on the controller class method, DTO interface `ISaleArticleComment` and its properties are exactly revied in the SDK library.

  - [simple/.../comments/index.ts](https://github.com/samchon/nestia/blob/master/demo/simple/src/api/functional/consumers/sales/articles/comments/index.ts)
  - [generic/.../questions/index.ts](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/functional/consumers/sales/questions/index.ts)
  - [generic/.../reviews/index.ts](https://github.com/samchon/nestia/tree/master/demo/generic/src/api/functional/consumers/sales/reviews/index.ts)
  - [union/.../entire_articles/index.ts](https://github.com/samchon/nestia/tree/master/demo/union/src/api/functional/consumers/sales/entire_articles/index.ts)

```typescript
/**
 * Store a new comment.
 * 
 * @param connection connection Information of the remote HTTP(s) server with headers (+encryption password)
 * @param request Instance of the Express.Request
 * @param section Code of the target section
 * @param saleId ID of the target sale
 * @param articleId ID of the target article
 * @param body Content to write
 * @return Newly archived comment
 * @throw 400 bad request error when type of the input data is not valid
 * @throw 401 unauthorized error when you've not logged in yet
 * @throw 403 forbidden error when you're a seller and the sale is not yours
 * @throw 404 not found error when unable to find the matched record
 * 
 * @controller ConsumerSaleCommentsController.store()
 * @path POST /consumers/:section/sales/:saleId/articles/:articleId/comments
 * @nestia Generated by Nestia - https://github.com/samchon/nestia
 */
export function store
    (
        connection: IConnection,
        section: string,
        saleId: number,
        articleId: number,
        body: Primitive<store.Input>
    ): Promise<store.Output>
{
    return Fetcher.fetch
    (
        connection,
        store.ENCRYPTED,
        store.METHOD,
        store.path(section, saleId, articleId),
        body
    );
}
export namespace store
{
    export type Input = Primitive<ISaleComment.IStore>;
    export type Output = Primitive<ISaleComment>;

    export const METHOD = "POST" as const;
    export const PATH: string = "/consumers/:section/sales/:saleId/articles/:articleId/comments";
    export const ENCRYPTED: Fetcher.IEncrypted = {
        request: false,
        response: false,
    };

    export function path(section: string, saleId: number, articleId: number): string
    {
        return `/consumers/${section}/sales/${saleId}/articles/${articleId}/comments`;
    }
}
```

### Utilization Code
```typescript
function store_sale_comment
    (
        connection: api.IConnection,
        input: ISaleArticleComment.IStore
    ): Promise<ISaleArticleComment>
{
    const comment: ISaleArticleComment = await api.functional.consumers.sales.articles.comments.store
    (
        connection,
        {
            body: "some comment content",
            anonymous: false
        }
    );
    return assertType<ISaleArticleComment>(comment);
}
```




## Distribution
To distribute the SDK library, you should configure a new `package.json` only for the SDK library and publish it as a new npm module. For the distribution, you'd better to create a new `tsconfig.json` file only for the SDK library, too. 

To create heterogeneous `package.json` and `tsconfig.json` files who are different with the backend project's, I recommend you make the new `tsconfig.json` file as `tsconfig.api.json` and let the `tsconfig.api.json` to build output directory to a new directory "packages/api" only for the SDK library. Also, the new `package.json` should be placed in the new directory.

After those constructions, move to the new directory and run the `npx nestia install` command. When you run the command, dependencies for the SDK library would be automatically installed and `dependencies` properties of the new `package.json` would be automatically configured, too.

  - **packages/api**: for the SDK distribution
    - **package.json**: heterogeneous `package.json` file for the SDK library
    - lib/: output directory of the SDK library (configured in the `tsconfig.api.json`)
  - src/
  - package.json
  - tsconfig.json
  - **tsconfig.api.json**: heterogeneous `tsconfig.json` file for the SDK library

For someone who feels difficulty from my description, I've prepared a template repository for the NestJS backend server who distributes the nestia generated SDK library. Traveling the repository, you may understand how to configure and distribute the SDK library.

  - https://github.com/samchon/backend