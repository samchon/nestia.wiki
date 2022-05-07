## Outline
You can configure the nestia builder options by two ways: [configuration file](#nestiaconfigts) or [CLI](#command-line-interface).

## `nestia.config.ts`
```bash
# WHEN CONFIGURATION FILE EXISTS
# DETAILED PARAMETERS NEVER REQUIRED
npx nestia sdk
npx nestia swagger
```

You can configure the nestia builder options by a configuration file, `nestia.config.ts`. 

I recommend you to choose this way rather than using the [command line interface](#command-line-interface), because the configured options can be ensured its type safety by the `IConfiguration` interface. Of course, the configurable options are much more detailed than the [CLI](#command-line-interface).

Anyway, instead of decribing configurable properties of the `nestia.config.ts` file and their detailed stories, I wanna show you the `IConfiguration` interface. All of the detailed properties are listed up in the `IConfiguration` and their detailed specs are written as the comments. Therefore, reading the `IConfiguration` properties and their comments, you may understand how to configure the `nestia.config.ts`.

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

When you've completed to reading the `IConfiguration` interface, let's make the `nestia.config.ts` file directly. At first, move to your project directory. Note that the project directory means the top level directory of your project, where configuration files like `package.json` or `tsconfig.json` are placed in. After the movement, make the new `nestia` configuration file and write some script like below:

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

> Configuring the `nestia.config.ts` file with direct `export` statement is also possible. However, I do not recommend this way because it can't be assured its type safety from the `IConfiguration` interface. If you've take a mistake like miswriting, unexepceted error can be occured.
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

## Command Line Interface