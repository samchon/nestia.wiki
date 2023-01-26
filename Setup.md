## Boilerplate
```bash
npx nestia start <directory>
```

Just run above command, then boilerplate would be automatically constructed.

## Setup Wizard
```bash
npx nestia setup
```

When you want to use `nestia` in orindary project, just type above command.

All installation and configuration processes would be automatically done.

Also, you can specify package manager or target `tsconfig.json` file like below:

```bash
npx nestia setup --manager npm
npx nestia setup --manager pnpm
npx nestia setup --manager yarn

npx nestia setup --compiler ttypescript
npx nestia setup --compiler ts-patch

npx nestia setup --project tsconfig.json
npx nestia setup --project tsconfig.test.json
```

## NPM Packages
```bash
npm install --save @nestia/core
npm install --save-dev @nestia/sdk

npm install --save-dev typescript
npm install --save-dev ts-node
npm install --save-dev ttypescript
```

## tsconfig.json
After the installation, you've to configure `tsconfig.json` file like below. 

Add a property `transform` and its value as `@nestia/core/lib/transform` into `compilerOptions.plugins` array. When configuring, I recommend you to use the `strict` option, to enforce developers to distinguish whether each property is nullable or undefindable.

```typescript
{
  "compilerOptions": {
    "strict": true,
    "plugins": [
      {
        "transform": "@nestia/core/lib/transform",
        // "validate": "assert",
        // "stringify": "is"
      },
      { "transform": "typia" }
    ]
  }
}
```

## webpack
If you're using `webpack` with `ts-loader`, configure the `webpack.config.js` file like below.

```javascript
const nestia = require("@nestia/core/lib/transform").default;
const typia = require("typia/lib/transform").default;

const transform = (program, options) => nestia(typia(program), options);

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
npx typia setup
    --compiler (ttypescript|ts-patch)
    --manager (npm|pnpm|yarn)
    --project {tsconfig.json file path}
```

### `ttypescript`
Just type `npx typia setup`, that's all.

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