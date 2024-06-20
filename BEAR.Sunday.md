## TODO
- Auth(redirect: '/my-page/')] => src/Resource/Page/Content/MyPage.php
- Link(rel: 'article', href: '/api/article{?ulid}'] => src/Resource/Page/Admin/Api/Article.php
- #[Named('getFoo')] => var/db/sql/getFoo.sql
- #[Sql('getFoo')] => var/db/sql/getFoo.sql
- $this->query['getFoo'] => var/db/sql/getFoo.sql
- #[Refresh(uri: 'app://self/foo{?id}')]
- #[Route('/foo/bar')]
- #[SurrogateKey(vary: ['id'], uri: ['app://self/blogger{?id}'])]
- #[RefreshBy(['app://self/foo', 'app://self/bar'])]
- $this->router->generate('/foo/bar')
- render('/foo/bar')

## BEAR.Sunday settings.json

```jsonc
{
  "vscode-super-jump.configs": [
    // app://self/foo/bar => src/Resource/App/Foo/Bar.php
    {
      "triggerLanguages": [
        "php",
        "twig",
        "shellscript"
      ],
      "regex": "app:\\/\\/self\\/([^'\"\\{\\?#]*)",
      "searchFileName": "$1",
      "searchFileNameConvertRules": [
        "pascalCase"
      ],
      "searchDirectories": [
        "src/Resource/App"
      ],
      "searchFileExtension": ".php"
    },
    // page://self/foo/bar => src/Resource/Page/Foo/Bar.php
    {
      "triggerLanguages": [
        "php",
        "twig",
        "shellscript"
      ],
      "regex": "page:\\/\\/self\\/([^'\"\\{\\?#]*)",
      "searchFileName": "$1",
      "searchFileNameConvertRules": [
        "pascalCase"
      ],
      "searchDirectories": [
        "src/Resource/Page",
        "src/Resource/Page/Admin",
        "src/Resource/Page/Cli",
        "src/Resource/Page/Content"
      ],
      "searchFileExtension": ".php"
    },
    // #[JsonSchema(schema: 'article.get.json')] => var/json_schema/article.get.json
    {
      "triggerLanguages": [
        "php"
      ],
      "regex": "#\\[JsonSchema\\(.*?schema\\s?:\\s?'([^']*)'.*?\\)\\]",
      "searchDirectories": [
        "var/json_schema"
      ],
      "searchFileName": "$1",
    },
    // #[JsonSchema(schema: 'article.post.json', params: 'article.post.json')] => var/json_validate/article.post.json
    {
      "triggerLanguages": [
        "php"
      ],
      "regex": "#\\[JsonSchema\\(.*?params\\s?:\\s?'([^']*)'.*?\\)\\]",
      "searchDirectories": [
        "var/json_validate"
      ],
      "searchFileName": "$1",
    },
    // #[DbQuery(id:'foo') => var/db/sql/foo.sql
    {
      "triggerLanguages": [
        "php"
      ],
      "regex": "DbQuery\\(id\\s?:\\s?'([^']*)'",
      "searchDirectories": [
        "var/db/sql"
      ],
      "searchFileName": "$1",
      "searchFileExtension": ".sql",
    },
    // $map->get('/category', '/path/to') => src/Resource/Page/Category.php
    {
      "triggerLanguages": [
        "php"
      ],
      "regex": "(route|get|delete|head|options|patch|post|put)\\(['\"]([^'\"]*?)['\"]",
      "searchFileName": "$2",
      "searchFileNameConvertRules": [
        "pascalCase"
      ],
      "searchDirectories": [
        "src/Resource/Page",
        "src/Resource/Page/Content"
      ],
      "searchFileExtension": ".php",
    },
    // WebQuery('foo') => var/web_query.json
    {
      "triggerLanguages": [
        "php"
      ],
      "regex": "WebQuery\\('[^']*'",
      "searchDirectories": [
        "var"
      ],
      "searchFileName": "web_query",
      "searchFileExtension": ".json",
    },
    // TODO
    // Auth(redirect: '/my-page/')] => src/Resource/Page/Content/MyPage.php
    // Link(rel: 'article', href: '/api/article{?ulid}'] => src/Resource/Page/Admin/Api/Article.php
    // #[Named('getFoo')] => var/db/sql/getFoo.sql
    // #[Sql('getFoo')] => var/db/sql/getFoo.sql
    // $this->query['getFoo'] => var/db/sql/getFoo.sql
    // #[Refresh(uri: 'app://self/foo{?id}')]
    // #[Route('/foo/bar')]
    // #[SurrogateKey(vary: ['id'], uri: ['app://self/blogger{?id}'])]
    // #[RefreshBy(['app://self/foo', 'app://self/bar'])]
    // $this->router->generate('/foo/bar')
    // render('/foo/bar')
  ]
}
```


