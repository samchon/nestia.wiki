For transformation, you need to select one compiler of below:

  - [`ttypescript`](https://github.com/cevek/ttypescript)
  - [`ts-patch`](https://github.com/nonara/ts-patch)

When you adapt `ttypescript` compiler, you have to use `ttsc` command instead of `tsc`.

Otherwise you select `ts-patch`, you can use pure(?) TypeScript compiler command `tsc`. However, it modifies JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some unexpected problem when you update typescript version after the setup process.

## Boilerplate
```bash
npx nestia start <directory>
```

Just run above command, then boilerplate would be automatically constructed.




## Setup Wizard
```bash
npx nestia setup
    --compiler (ttypescript|ts-patch)
    --manager (npm|pnpm|yarn)
    --project {tsconfig.json file path}
```

### `ttypescript`
Just type `npx nestia setup`, that's all.

Also, you can specify package manager or target tsconfig.json file like below:

```bash
npx nestia setup --manager npm
npx nestia setup --manager pnpm
npx nestia setup --manager yarn

npx nestia setup --project tsconfig.json
npx nestia setup --project tsconfig.test.json
```

After the setup, you can compile `nestia` utilized code by using `ttsc` ([`ttypescript`](https://github.com/cevek/ttypescript)) command. If you want to run your TypeScript file directly through `ts-node`, add `-C ttypescript` argument like below:

```bash
# COMPILE THROUGH TTYPESCRIPT
npx ttsc

# RUN TS-NODE WITH TTYPESCRIPT
npx ts-node -C ttypescript src/index.ts
```

### `ts-patch`
If you want to use only `tsc` command, you can choose another option: [`ts-patch`](https://github.com/nonara/ts-patch). 

Set it up through `npx nestia setup ts-patch` command and compile your project with pure(?) TypeScript compiler (`tsc`). When you want to run your TypeScript file directly, just use the pure `ts-node`, too. 

However, note that, the `ts-patch` will modify JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some problems when you update typescript version after the `setup` process, until running `npm run prepare` command.

```bash
# SETUP
npx nestia setup --compiler ts-patch

#COMPILE
npx tsc
npx ts-node src/index.ts

# AFTER UPDATE, HAVE TO RUN PREPARE COMMAND
npm install --save-dev typescript@latest
npm run prepare
```




## NPM Packages
### `ttypescript`
At first, install `nestia` by the `npm install` command. 

Also, you need additional `devDependencies` to compile the TypeScript code with transformation. Therefore, install those all libraries `typescript`, `ttypescript` and `ts-node`. Inform that, `ttypescript` is not mis-writing. Do not forget to install the `ttypescript`.

```bash
npm install --save @nestia/core
npm install --save-dev @nestia/sdk

# ENSURE THOSE PACKAGES ARE INSTALLED
npm install --save-dev typescript
npm install --save-dev ttypescript
npm install --save-dev ts-node
```

### `ts-patch`
If you've adopted `ts-patch` instead of `ttypescript`, you need to run `npx ts-patch install` command after the installation of dependencies.

```bash
npm install --save @nestia/core
npm install --save-dev @nestia/sdk

# COMPILERS
npm install --save-dev typescript
npm install --save-dev ts-patch

# ADDITIONAL COMMAND REQUIRED
npx ts-patch install
```

Also, open `package.json` and add a `prepare` script that ensuring the `npx ts-patch install` command would be automatically runned whenever install the 

```json
{
  "scripts": {
    "prepare": "ts-patch install"
  }
}
```




## `tsconfig.json`
After the installation, you've to configure `tsconfig.json` file like below. 

Add a property `transform` and its value as `@nestia/core/lib/transform` into `compilerOptions.plugins` array. Also, you have to turn on `strict` mode for exact type validation. And if you want to generate SDK or Swagger Documents through `@nestia/sdk`, you have to adapt `CommonJS` module.

For reference, you can configure additional properties `validate` and `stringify`. Property `validate` specifies which validation function would be used in [TypedBody](Core-Library#typedbody) decorator and property `stringify` means which stringify function would be used in [TypedRoute](Core-Library#typedroute) decorator. 

If you want to know more about it, read [Core Library - Configuration](Core-Library#configuration) section.

```typescript
{
  "compilerOptions": {
    "strict": true,
    "module": "CommonJS",
    "plugins": [
      {
        "transform": "@nestia/core/lib/transform",
        // "validate": "assert", // "assert", "is", "validate"
        // "stringify": "is" // "stringify", "assert", "is", "validate", null
      },
      { "transform": "nestia" }
    ]
  }
}
```

### `ttypescript`
After the `tsconfig.json` definition, you can compile `nestia` utilization code by using `ttypescript`. If you want to run your TypeScript file through `ts-node`, use `-C ttypescript` argument like below.

```bash
# COMPILE
npx ttsc

# WITH TS-NODE
npx ts-node -C ttypescript src/index.ts
```

### `ts-patch`
Otherwise you've adapted `ts-patch`, just use the `npx tsc` and `npx ts-node` command.

```bash
# COMPILE
npx tsc

# RUN TS-NODE
npx ts-node src/index.ts
```




## webpack
If you're using `webpack` with `ts-loader`, configure the `webpack.config.js` file like below.

```javascript
const nestia = require("@nestia/core/lib/transform").default;
const typia = require("typia/lib/transform").default;

const transform = (program, options) => nestia(typia(program), options ?? {});

module.exports = {
    // I am hiding the rest of the webpack config
    module: {
        rules: [
            {
                test: /\.(ts|tsx)$/,
                exclude: /node_modules/,
                loader: 'ts-loader',
                options: {
                    getCustomTransformers: program => ({
                        before: [transform(program)]
                        // before: [
                        //     transform(program, {
                        //         validate: "assert"",
                        //         stringify: "is"
                        // })
                        // ]
                    })
                }
            }
        ]
    }
};
```

<!-- For transformation, you need to select one compiler of below:

  - [`ttypescript`](https://github.com/cevek/ttypescript)
  - [`ts-patch`](https://github.com/nonara/ts-patch)

When you adapt `ttypescript` compiler, you have to use `ttsc` command instead of `tsc`.

Otherwise you select `ts-patch`, you can use pure(?) TypeScript compiler command `tsc`. However, it modifies JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some unexpected problem when you update typescript version after the setup process.



## Setup Wizard
```bash
npx nestia setup
    --compiler (ttypescript|ts-patch)
    --manager (npm|pnpm|yarn)
    --project {tsconfig.json file path}
```

### `ttypescript`
Just type `npx nestia setup`, that's all.

Also, you can specify package manager or target `tsconfig.json` file like below:

```bash
npx nestia setup --manager npm
npx nestia setup --manager pnpm
npx nestia setup --manager yarn

npx nestia setup --project tsconfig.json
npx nestia setup --project tsconfig.test.json
```

After the setup, you can compile `nestia` utilized code by using `ttsc` ([`ttypescript`](https://github.com/cevek/ttypescript)) command. If you want to run your TypeScript file directly through `ts-node`, add `-C ttypescript` argument like below:

```bash
# COMPILE THROUGH TTYPESCRIPT
npx ttsc

# RUN TS-NODE WITH TTYPESCRIPT
npx ts-node -C ttypescript src/index.ts
```

### `ts-patch`
If you want to use only `tsc` command, you can choose another option: [`ts-patch`](https://github.com/nonara/ts-patch). 

Set it up through `npx nestia setup ts-patch` command and compile your project with pure(?) TypeScript compiler (`tsc`). When you want to run your TypeScript file directly, just use the pure `ts-node`, too. 

However, note that, the `ts-patch` will modify JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some problems when you update typescript version after the `setup` process, until running `npm run prepare` command.

```bash
# SETUP
npx nestia setup --compiler ts-patch

#COMPILE
npx tsc
npx ts-node src/index.ts

# AFTER UPDATE, HAVE TO RUN PREPARE COMMAND
npm install --save-dev typescript@latest
npm run prepare
``` -->