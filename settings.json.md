```json
{
    "vscode-super-jump.configs": [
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
        },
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
        },
        {
            "targetLanguages": [
                "php"
            ],
            "regex": "schema\\s?:\\s?'([^']*\\.json)'",
            "searchFileName": "$1",
            "searchDirectories": [
                "var/json_schema"
            ]
        },
        {
            "targetLanguages": [
                "php"
            ],
            "regex": "params\\s?:\\s?'([^']*\\.json)'",
            "searchFileName": "$1",
            "searchDirectories": [
                "var/json_validate"
            ]
        }
    ]
}
```