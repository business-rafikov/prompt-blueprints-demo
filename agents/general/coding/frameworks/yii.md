# Yii

The rules in `coding/php` apply too. **MUST:** follow for Yii 2 the [guide](https://www.yiiframework.com/doc/guide/2.0/en) and [core code style](https://github.com/yiisoft/yii2/blob/master/docs/internals/core-code-style.md), for Yii 3 its [documentation](https://yiisoft.github.io/docs/).

- **State the generation:** Yii 2 and Yii 3 are different frameworks. Yii 3 consists of packages with dependency injection and PSR interfaces, and has no `Yii::$app`. **NEVER** mix examples of the two. New applications use Yii 3 or, with a reason, Yii 2; Yii 1.1 is not for new code.
- **Yii 2, code:** generated with Gii as the start; validation in `rules()` with scenarios; components in the configuration instead of own global objects; Active Record or Query Builder with bound values; `with()` against queries in loops.
- **Yii 2, security:** rights with `AccessControl` and RBAC; in views `Html::encode()` for text and `HtmlPurifier` for HTML; CSRF validation stays on. In production `YII_DEBUG` is off, and Gii and the debugger are not installed.
- **Yii 3:** dependencies through the constructor, configuration in the folders of the application template, middleware as in PSR-15, small services instead of large controllers.
