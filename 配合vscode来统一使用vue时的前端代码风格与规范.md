# vscode 
## 插件
1、EditorConfig for VS Code

2、ESLint

3、Prettier

4、Vetur

## .editorconfig

root = true

[*]
indent_style = space
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false

[*.js]
indent_size = 2

[*.vue]
indent_size = 2

[*.css]
indent_size = 2

[Makefile]
indent_style = tab

## .prettierrc
``` javascript
{
  "singleQuote": true,
  "printWidth": 100
}
```

## setting.json

``` javascript
{
  "sync.forceUpload": false,
  "sync.autoDownload": true,
  "sync.autoUpload": true,
  "files.autoSave": "onFocusChange",
  "editor.tabSize": 2,
  // 保存时自动格式化
  "editor.formatOnSave": true,
  "workbench.iconTheme": "vscode-icons",
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "vue-html"
  ],
  "eslint.options": {
    "extensions": [
      ".js",
      ".vue"
    ]
  },
  "eslint.alwaysShowStatus": true,
  "vetur.format.defaultFormatter.html": "prettyhtml",
  "vetur.format.defaultFormatterOptions": {
    "prettyhtml": {
      "wrapAttributes": true
    }
  },
 "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "todo-tree.tree.showScanModeButton": false
}
```

# Eslint

相关规则npm包 `eslint-config-airbnb-base` `eslint-plugin-import` `eslint-config-prettier` `eslint-plugin-vue`

## .eslintrc
env 与 globals 根据项目调整
``` javascript
module.exports = {
  root: true,
  env: {
    node: true,
  },
  globals: {
    uni: true,
    plus: true,
  },
  extends: ['airbnb-base', 'prettier', 'plugin:vue/recommended', 'prettier/vue'],
  rules: {
    'no-new': 0,
    'no-shadow': 0,
    camelcase: 1,
    'no-bitwise': 0,
    'func-names': 0,
    'no-plusplus': 0,
    'arrow-parens': 0,
    'comma-dangle': 0,
    'default-case': 0,
    'prefer-template': 0,
    'consistent-return': 0,
    'no-param-reassign': 0,
    'no-nested-ternary': 0,
    'operator-linebreak': 0,
    'object-curly-newline': 0,
    'no-underscore-dangle': 1,
    'no-unused-expressions': 0,
    'no-restricted-globals': 0,
    'function-paren-newline': 0,
    'class-methods-use-this': 0,
    'implicit-arrow-linebreak': 0,
    'space-before-function-paren': 0,
    'max-len': ['error', { code: 150 }],
    'prefer-destructuring': ['error', { object: true, array: false }],
    'import/order': 0,
    'import/no-unresolved': 0,
    'import/prefer-default-export': 0,
    'import/no-extraneous-dependencies': 0,
    'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'off',
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
  },
  parserOptions: {
    parser: 'babel-eslint',
  },
};
```

# 待尝试的功能

使用 `husky` 和 `lint-staged` 在git提交前做eslint校验

`stylelint` 样式代码风格统一