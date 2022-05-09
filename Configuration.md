## Outline
Components                   | [`nestia.config.ts`](#nestiaconfigts) | [CLI](#command-line-interface) | [@nestjs/swagger](https://docs.nestjs.com/openapi/types-and-parameters)
-----------------------------|-----|--------------------|----------------
Swagger Generation           | ✔  | ✔  | ✔
SDK Generation               | ✔  | ✔  | ❌
2x faster `JSON.stringify()` | ✔  | ❌ | ❌
Type check in runtime        | ✔  | ❌ | ❌
Custom compiler options      | ✔  | ❌ | ❌

You can configure the nestia builder options by two ways: [CLI](#command-line-interface) or [configuration file](#nestiaconfigts).

The CLI (Command Line Interface) is easy to use, because it does not require any type of configuration file wrinting. However, it's not safe thing that repeating the same command whenever generating the SDK or `swagger.json` through the CLI, because command miswriting can be happened.

Otherwise, configuration file [`nestia.config.ts`](#nestiaconfigts) may hard to construct and the construction would be annoying and inconvenient, such configuration would be useful within framework of the reusability. Also, the configuration file [`nestia.config.ts`](#nestiaconfigts) use much detailed options than the [CLI](#command-line-interface) and its content can be ensured its safety by TypeScript compiler through the `IConfigruation` interface type.





## Command Line Interface
### Build `swagger.json`
```bash
# BASIC COMMAND
npx nestia swagger <source_directories_or_patterns> \
    --exclude <exclude_directory_or_pattern> \
    --out <output_directory_or_file>

# EXAMPLES
npx nestia swagger "src/controllers" --out "./"
npx nestia swagger "src/**/*.controller.ts" -- out "swagger.json"
npx nestia swagger "src/main/controllers" "src/sub/controllers" \
    --exclude "src/main/test" \
    --out "composite.swagger.json"

# ONLY WHEN NESTIA.CONFIG.TS EXISTS
npx nestia swagger
```

At first, you can build the `swagger.json` through the `npx nestia swagger` command.

When building the `swagger.json`, you can specialize multiple input source directories. Specializing the input source files as glob pattern are also possible. Furthermore, you can exclude some source files using the `--exclude` argument. The `--exclude` argument also can be both directory path and glob pattern.

After specifying the input source files, you can specify the output path of the `swagger.json` that would be newly generated. If you've configured the output path as directory, the file name would be the `swagger.json`. Otherwise you configure the output path with file name and extension, the `swagger.json` would be renamed like that.

### Build SDK Library
```bash
# BASIC COMMAND
npx nestia sdk <source_directories_or_patterns> \
    --exclude <exclude_directory_or_pattern>
    --out <output_directory>

# EXAMPLES
npx nestia sdk "src/controllers" --out "src/api"
npx nestia sdk "src/**/*.controller.ts" -- out "src/api"
npx nestia sdk "src/main/controllers" "src/sub/controllers" \
    --exclude "src/main/test" \
    --out "src/api"

# ONLY WHEN NESTIA.CONFIG.TS EXISTS
npx nestia sdk
```

At second, you can build the SDK library through the `npx nestia sdk` comamand, too.

However, as you've chosen this CLI, you can't specify detailed compiler options for the SDK generation. Only your `tsconfig.json` or default compiler options (ES5 + strict) would be utilized. Also, some add-ons like `JSON.stringify()` function booster or runtime type checker can't be chosen, either.

### Install dependencies of the SDK
```bash
npx nestia install
```

At last, you can install dependencies for the SDK library through the `npx nestia install` command. 

After building the SDK library and you're planning to publish it as an npm module, move to the distribution directory and run the `npx nestia install` command. Then, dependencies for the SDK library would be automatically installed and those information would be enrolled to the `dependencies` property of the `package.json`.




## `nestia.config.ts`
```bash
# WHEN CONFIGURATION FILE EXISTS
# DETAILED PARAMETERS NEVER REQUIRED
npx nestia sdk
npx nestia swagger
```

You can configure the nestia builder options by a configuration file, `nestia.config.ts`. 

I recommend you to choose this way rather than using the [command line interface](#command-line-interface), because the configured options can be ensured its type safety by the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) interface. Of course, the configurable options are much more detailed than the [CLI](#command-line-interface).

Anyway, instead of decribing configurable properties of the `nestia.config.ts` file and their detailed stories, I wanna show you the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) interface. All of the detailed properties are listed up in the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) and their detailed specs are written as the comments. Therefore, reading the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) properties and their comments, you may understand how to configure the `nestia.config.ts`.

```typescript
/**
 * Definition for the `nestia.config.ts` file.
 * 
 * @author Jeongho Nam - https://github.com/samchon
 */
export interface IConfiguration
{
    /**
     * List of files or directories containing the NestJS controller classes.
     */
    input: string | string[] | IConfiguration.IInput;

    /**
     * Output directory that SDK would be placed in.
     * 
     * If not configured, you can't build the SDK library.
     */
    output?: string;

    /**
     * Compiler options for the TypeScript.
     * 
     * If you've omitted this property or the assigned property cannot fully cover the
     * `tsconfig.json`, the properties from the `tsconfig.json` would be assigned to here.
     * Otherwise, this property has been configured and it's detailed values are different 
     * with the `tsconfig.json`, this property values would be overwritten.
     * 
     * ```typescript
     * import ts from "typescript";
     * 
     * const tsconfig: ts.TsConfig;
     * const nestiaConfig: IConfiguration;
     * 
     * const compilerOptions: ts.CompilerOptions = {
     *     ...tsconfig.compilerOptions,
     *     ...(nestiaConfig.compilerOptions || {})
     * }
     * ```
     */
    compilerOptions?: ts.CompilerOptions;

    /**
     * Whether to assert parameter types or not.
     * 
     * If you configure this property to be `true`, all of the function parameters would be
     * checked through the [typescript-is](https://github.com/woutervh-/typescript-is). This
     * option would make your SDK library slower, but would be much safer in the type level
     * even in the runtime environment.
     */
    assert?: boolean;

    /**
     * Whether to optimize JSON string conversion 2x faster or not.
     * 
     * If you configure this property to be `true`, the SDK library would utilize the
     * [typescript-json](https://github.com/samchon/typescript-json) and the JSON string
     * conversion speed really be 2x faster.
     */
    json?: boolean;

    /**
     * Building `swagger.json` is also possible.
     * 
     * If not specified, you can't build the `swagger.json`.
     */
    swagger?: IConfiguration.ISwagger;
}
export namespace IConfiguration
{
    /**
     * List of files or directories to include or exclude to specifying the NestJS 
     * controllers.
     */
    export interface IInput
    {
        /**
         * List of files or directories containing the NestJS controller classes.
         */
        include: string[];

        /**
         * List of files or directories to be excluded.
         */
        exclude?: string[];
    }

    /**
     * Building `swagger.json` is also possible.
     */
    export interface ISwagger
    {
        /**
         * Output path of the `swagger.json`.
         * 
         * If you've configured only directory, the file name would be the `swagger.json`. 
         * Otherwise you've configured the full path with file name and extension, the 
         * `swagger.json` file would be renamed to it.
         */
        output: string;
    }
}
```

When you've completed to reading the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) interface, let's make the `nestia.config.ts` file directly. At first, move to your project directory. Note that the project directory means the top level directory of your project, where configuration files like `package.json` or `tsconfig.json` are placed in. After the movement, make the new `nestia` configuration file and write some script like below:

```typescript
import type nestia from "nestia";
// import { IConfiguration } from "nestia";

export const NESTIA_CONFIG: nestia.IConfiguration = {
    input: "./src/controllers",
    output: "./src/api",
    json: true,
    swagger: {
        output: "./public/swagger.json"
    }
};
export default NESTIA_CONFIG;
```

> Configuring the `nestia.config.ts` file with direct `export` statement is also possible. However, I do not recommend this way because it can't be assured its type safety from the [`IConfiguration`](https://github.com/samchon/nestia/blob/master/src/IConfiguration.ts) interface. If you've take a mistake like miswriting, unexepceted error can be occured.
> 
> ```typescript
>
> export = {
>     input: "./src/**/*.controllers.ts",
>     output: "./src/api   
> }
> ```

If you've completed to make the `nestia.config.ts` and write the upper script, all of the configuration has been finished. Now, just run the nestia up and generates your own SDK library or `swagger.json`.

```bash
# GENERATE SDK LIBRARY
npx nestia sdk

# GENERATE SWAGGER.JSON
npx nestia swagger
```