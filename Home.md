<p align="right">
  <img height="300" src="https://raw.githubusercontent.com/yanjustino/ellis/master/assets/image.png">
</p>

# Welcome to the ellis wiki!
Ellis is a simple secret encrypter. It uses de concept of public-key cryptography to produces encrypted data json (JWK) file to using in application settings file.

## Getting started

### Download ellis 
Download a [version](https://github.com/yanjustino/ellis/releases) of ellis on your computer and register it in the environment variables.

### Using ellis 

#### Alice's Workflow 
|Actor     |Action   |Command   |Results   |
|:--------:|---------|----------|----------|
| 👩 | Creating encryption keys   |  `ellis keys -g <label>` | [🔑PEM] **private** - {🔑JWK} **public** |
| 👩 | Store [🔑PEM]  |
| 👩 | Send {🔑JWK} to 👨 |  |  |

#### Bob's Workflow 
|Actor     |Action   |Command   |Results   |
|:--------:|---------|----------|----------|
| 👨 | Recives {🔑JWK} from 👩 |  |  |
| 👨 | Set a secret | `ellis set -k [jwk-file] "key" "value"` | 🔢 storage [🔒 secret] |
| 👨 | List secrets | `ellis list -k [jwk-file]` | List of [🔒 secret]  |
| 👨 | preview settings | `ellis view -k [jwk-file]` | 📄 preview the <label>.settings.json file  |


```
> ellis keys -g alice 
```
