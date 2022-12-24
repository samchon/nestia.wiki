For transformation, you need to select one compiler of below:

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
```