<p align="right">
  <img height="300" src="https://raw.githubusercontent.com/yanjustino/ellis/master/assets/image.png">
</p>

# Welcome to the ellis wiki!
Ellis is a simple secret encrypter. It uses de concept of public-key cryptography to produces encrypted data json (JWK) file to using in application settings file.

## Getting started

### Download ellis 
Download a [version](https://github.com/yanjustino/ellis/releases) of ellis on your computer and register it in the environment variables.

### Using ellis 

|Actor     |Action   |Command   |Results   |
|:--------:|---------|----------|----------|
| 👩 | Creating encryption keys   |  `ellis keys -g <label>` | [🔑] **private key** (PEM) - {🔑} **public key** (JWK File) |
| 👩 | Send private key to 👨 | *** | receive {🔑} **public** key |
| 👨 | Set a secret | `ellis set -k [jwk-file.json] "key" "value"` | receive {🔑} **public** key |

```
> ellis keys -g alice 
```
