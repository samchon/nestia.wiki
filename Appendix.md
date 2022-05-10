## Template Repository
https://github.com/samchon/backend

I support template backend project using this [nestia](https://github.com/samchon/nestia) library, [backend](https://github.com/samchon/backend).

Reading the README content of the [backend](https://github.com/samchon/backend) template repository, you can find lots of example backend projects who've been generated from the [backend](https://github.com/samchon/backend). Furthermore, those example projects guide how to generate SDK library from the [nestia](https://github.com/samchon/nestia) and how to distribute the SDK library thorugh the NPM module.

Therefore, if you're planning to compose your own backend project using this [nestia](https://github.com/samchon/nestia), I recommend you to create the repository and learn from the [backend](https://github.com/samchon/backend) template project.




## Encryption
You can encrypt entire body content of the request and response.

> Someone may ask me that, why encrypt the entire body content manually instead of using the `https` protocol. My answer is, the Korean government legulates the financial services to enhance their security by utilizing the  multiple encryptions. Therefore, I use both `https` protocol and entire body encryption at the same time (in fact, use something more).

To encrypt the entire body content, install the [nestia-helper](https://github.com/samchon/nestia-helper) library and use its decorator functions like `@EncryptedBody()` or `@EncryptedRoute.Post()` instead of the original decorator functions of the nestia, `@Body` or `@Post()`. Look at the below example code, then you may understand how to encrypt the entire body content through another my library, [nestia-helper](https://github.com/samchon/nestia-helper).

```typescript
import * as express from "express";
import * as nest from "@nestjs/common";
import helper from "nestia-helper";

import { ISeller } from "api/structures/ISeller";

@nest.Controller("sellers/authenticate")
export class SellerAuthenticateController
{
    @helper.EncryptedRoute.Get()
    public get
        (
            @express.Request() request: express.Request
        ): Promise<ISeller>;

    @helper.EncryptedRoute.Post("join")
    public join
        (
            @express.Request() request: express.Request,
            @helper.EncryptedBody() input: ISeller.IJoin
        ): Promise<ISeller>;

    @helper.EncryptedRoute.Post("login")
    public login
        (
            @express.Request() request: express.Request,
            @helper.EncryptedBody() input: ISeller.IJoin
        ): Promise<ISeller>;
}
```

After adjusting such encryption, just build the SDK library through this [nestia](https://github.com/samchon/nestia). The [nestia](https://github.com/samchon/nestia) will automatically encrypt and decrypt the entire request and response body data, by itself. Of course, configuring the encryption password must be done yourself.

```typescript
import api from "@samchon/shopping-api";
import { ISeller } from "@samchon/shopping-api/lib/structures/ISeller";

export async function join_seller(input: ISeller.IJoin): Promise<ISeller>
{
    // CONNECTION WITH ENCRYPTION PASSWORD
    const connection: api.IConnection = {
        host: "http://127.0.0.1:8001",
        encryption: ({ headers, body }) => ({
            key: "the_aes_pkcs5_cbc_encryption_key" // 16 or 32 words
            iv: ... // 16 words, assign constant value or get from the headers
        })
    };

    // DO JOIN
    const seller: ISeller = await api.functional.sellers.authenticate.join
    (
        connection,
        input
    );
    return seller;
}
```

However, note that, the `swagger.json` does not support such entire body encryption. Therefore, if you build a `swagger.json` file through this [nestia](https://github.com/samchon/nestia), all of the encryted route functions would have the tag `@deprecated`. It means that, seeing metadata through the [Swagger Editor](https://editor.swagger.io) is possible, but calling the API is not possible.

![Decrypted swagger.json route function by the entire body encryption](images/swagger-editor-deprecated.png)




## JSON Schema Generator
Components | [nestia](https://github.com/samchon/nestia) | [typescript-json-schema](https://github.com/YousefED/typescript-json-schema)
------------------|----|----
Annotations       | ❌ | ✔
Generic type      | ✔ | ❌
Union type        | ✔ | ❌
Intersection type | ✔ | ❌

If you import this [nestia](https://github.com/samchon/nestia) as a library, you can generate a JSON schema from a [TypeScript](https://github.com/microsoft/TypeScript) type.

Comparing the JSON schema generator between this [nestia](https://github.com/samchon/nestia) and another famous JSON schema generator library [typescript-json-schema](https://github.com/YousefED/typescript-json-schema), typescript-json-schema provides annotation features like `@default` or `@TJS-format` that [nestia](https://github.com/samchon/nestia) is not supporting. However, the [typescript-json-schema](https://github.com/YousefED/typescript-json-schema) does not support the union and generic types, which are being fully supported by this [nestia](https://github.com/samchon/nestia).

```typescript
import ts from "typescript";
import { MetadataFactory } from "nestia/lib/factories/MetadataFactory";
import { SchemaFactory } from "nestia/lib/factories/SchemaFactory";

function generate_json_schema(checker: ts.TypeChecker, types: ts.Type[])
{
    const collection = new MetadataFactory(false);
    const entities = types.map(t => MetadataFactory.generate(checker, t, collection));
    
    const schemas = entities.map(e => SchemaFactory.schema(e));
    const components = SchemaFactory.components(collection.storage());

    return [ schemas, components ];
}
```