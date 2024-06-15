## Sample

```json
{
    "vscode-super-jump.configs": [
        {
            "targetLanguages": [
                "php",
            ],
            "regex": "(foo|FOO)_(bar|BAR).txt",
            "searchFileName": "$1/$2",
            "searchFileNameConvertRules": [
                "pascalCase"
            ],
            "searchDirectories": [
                "path/to"
            ],
            "searchFileExtension": ".txt"
        }
    ]
}
```

## BEAR.Sunday App Resource
- `app://self/foo/bar` => `src/Resource/App/Foo/Bar.php`

```json
        {
            "targetLanguages": [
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
        }
```

## BEAR.Sunday Page Resource
- `page://self/foo/bar` => `src/Resource/Page/Foo/Bar.php`
```json
           {
            "targetLanguages": [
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
        }
```

## JsonSchema schema
- `#[JsonSchema(schema: 'article.get.json')]` => `var/json_schema/article.get.json`
```json
    {
      "targetLanguages": [
        "php"
      ],
      "regex": "#\\[JsonSchema\\(.*?schema\\s?:\\s?'([^']*)'.*?\\)\\]",
      "searchDirectories": [
        "var/json_schema"
      ],
      "searchFileName": "$1",
    }
```

## JsonSchema params
- `#[JsonSchema(schema: 'article.post.json', params: 'article.post.json')]` => `var/json_validate/article.post.json`
```json
    {
      "targetLanguages": [
        "php"
      ],
      "regex": "#\\[JsonSchema\\(.*?params\\s?:\\s?'([^']*)'.*?\\)\\]",
      "searchDirectories": [
        "var/json_validate"
      ],
      "searchFileName": "$1",
    }
```

## Ray.MediaQuery
- `#[DbQuery(id:'foo')` => `var/db/sql/foo.sql`
```json
    {
      "targetLanguages": [
        "php"
      ],
      "regex": "DbQuery\\(id:'([^']*)'",
      "searchDirectories": [
        "var/db/sql"
      ],
      "searchFileName": "$1",
      "searchFileExtension": ".sql",
    }
```
