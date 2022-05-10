## Outline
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

The [nestia](https://github.com/samchon/nestia) can build the `swagger.json` without any extra dedication.

With the [nestia](https://github.com/samchon/nestia) `swagger.json` builder, unlike the [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters) who requires DTO class with property decorator functions, you don't need to define any DTO class and any property decorator function. Just use the pure interface type.

To build the `swagger.json`, just run the `npx nestia swagger` command. If you want to know detailed configuration properties for the `swagger.json` building, read the [Configuration](Configuration) section.

```bash
npx nestia swagger "src/controllers" --out "public/swagger.json"
npx nestia swagger "src/**/*.controller.ts" --out "public"
```

## Demonstration
### DTO Interfaces
As I've explained, [nestia](https://github.com/samchon/nestia) doesn't require any type of the DTO decorator function.

Therefore, as the [nestia](https://github.com/samchon/nestia) can use the pure interface type directly, it's possible to defining a generic typed DTO interface with inheritance. Of course, using alis type or union typed DTO are also possibble, too. Beside, [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters) never can construct such generic typed DTO and union typed DTO.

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

Look at the below code and feel how the [nestia](https://gitub.com/samchon/nestia) is powerful. I repeat that, [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters) never can construct such generic or union typed controller classes, either.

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

### `swagger.json`
Looking at the `simple.swagger.json` file, generated by the [nestia](https://github.com/samchon/nestia), it seems perfect.

Exact route method, path and parameters are constructed and DTO structures are exactly same with the pure interace type `ISaleArticleComment`. Also, comments written on the controller class method, DTO interface `ISaleArticleComment` and its properties are exactly revied on the `description` fields in the `swagger.json`.

Looking at the another file `generic.swagger.json`, you can find that there isn't any problem even when the generic typed DTO interfaces or controller classes come. Furthermore, traveling the `description` properties of the `generic.swagger.json`, comments written on the generic interfaces and controllers are exactly revived in each route functions and schema definitions.

> If you want to see those `swagger.json` files through the Swagger Editor, copy the `swagger.json` content and paste it into the https://editor.swagger.io

  - [simple/swagger.json](https://github.com/samchon/nestia/tree/master/demo/simple/swagger.json)
  - [generic/swagger.json](https://github.com/samchon/nestia/tree/master/demo/generic/swagger.json)
  - [union/swagger.json](https://github.com/samchon/nestia/tree/master/demo/union/swagger.json)

![Swagger Editor - Comments](images/swagger-editor-comment.png)

![Swagger Editor - Comment Components](images/swagger-editor-comment-components.png)