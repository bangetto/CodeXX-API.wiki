On this page you'll learn how you can interact with this API.

***

## `GET` /list
This will return all the configured languages and information about their compilers along the version of the API.

<details>
<summary>Example response</summary>

```json
{
  "timeStamp": 1672440064864,
  "status": 200,
  "version" 0.1,
  "supportedLanguages": [
    {
      "language": "java",
      "info": "openjdk 11.0.17 2022-10-18\nOpenJDK Runtime Environment (build 11.0.17+8-post-Ubuntu-1ubuntu218.04)\nOpenJDK 64-Bit Server VM (build 11.0.17+8-post-Ubuntu-1ubuntu218.04, mixed mode, sharing)\n"
    },
    {
      "language": "cpp",
      "info": "g++ (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0\nCopyright (C) 2017 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.\n\n"
    },
    {
      "language": "py",
      "info": "Python 3.6.9\n"
    },
    {
      "language": "c",
      "info": "gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0\nCopyright (C) 2017 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.\n\n"
    },
    {
      "language": "js",
      "info": "v16.13.2\n"
    },
    {
      "language": "go",
      "info": "go version go1.10.4 linux/amd64\n"
    },
    {
      "language": "cs",
      "info": "Mono C# compiler version 4.6.2.0\n"
    }
  ]
}
```
</details>


## `GET` /status
This will return the status-code `200` if the API is up and running.

Example response:
```json
{
  "timeStamp": 1749921537282,
  "status": 200
}
```


## `POST` /
This is the main endpoint of CodeXX, this where you can actually execute code. First let cover the expected inputs.
<details>
<summary>Example Payload</summary>

```json
{
  "code": "#include<iostream>\nusing namespace std;\nint main() {\n\tint n;\n\tcin>>n;\n\tcout<<n+5;\n}",
  "language": "cpp",
  "input": "",
  "tests": [
    {
      "input": "5",
      "output": "10"
    }
  ]
}
```

</details>