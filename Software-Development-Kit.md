## Outline
For the client developers, deliver SDK library instead of the `swagger.json` file.

Components | [nestia](https://github.com/samchon/nestia)\SDK | [nestia](https://github.com/samchon/nestia)\swagger | [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters)
-----------|---|---|---
Using pure interface | ✔ | ✔ | ❌
Using pure comments | ✔ | ✔ | ❌
Simple structure | ✔ | ✔ | ✔
Generic typed structure | ✔ | ✔ | ❌
Union typed structure | ✔ | ✔ | ❌
Conditional typed structure | ✔ | ❌ | ❌
Tree structure | ✔ | ❌ | ❌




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
export interface ISaleArticleComment
{
    id: number;
    parent_id: number | null;
    writer_type: "seller" | "consumer";
    writer_name: string | null;
    contents: ISaleArticleComment.IContent[];
    created_at: string;
}
export namespace ISaleArticleComment
{
    export interface IStore
    {
        body: string;
        annonymous: boolean;
    }
    export interface IContent
    {
        id: string;
        body: string;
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