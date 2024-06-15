In most of the times if you want to modify/add a feature on `Core` it requires testing it many times in various situations with `Apiato` itself.
To do so, we suggest to clone both `Apiato` and your fork of `Core` repositories and add `Core` as a **local dependency** in `Apiato`s composer.

### Steps:
1. Clone [`Apiato`](https://github.com/apiato/apiato)
2. Fork and clone [`Core`](https://github.com/apiato/core)
3. Open `{your_apiato_clone}/app/ship/composer.josn` file
4. Replace
```
"repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/apiato/core"
    }
],
```
with
```
"repositories": [
    {
        "type": "path",
        "url": "../../../apiato-core"
    }
],
```
_Note: Replace `../../../apiato-core` with the directory address where you have cloned `Core`_

5. In this section
```
"require": {
    "apiato/core": "8.x-dev"
},
```
Replace `8.x-dev` with `{any branch name}-dev` (Usually the latest branch or `master)

### Benefits:
* Changes on core are tracked by git
* Your changes on local `Core` are immediate and can be tested on local `Apiato` in real time (no need to push or change any version during development)

---
### Support and Community
For free community support, join our [Discord server](https://discord.gg/ryPcV4KM5k).