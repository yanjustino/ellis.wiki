<p align="right">
  <img width="33%" src="https://raw.githubusercontent.com/yanjustino/ellis/master/assets/image.png">
</p>

# Welcome to the ellis wiki!
Ellis is a simple secret encrypter. It uses de concept of public-key cryptography to produces encrypted data json (JWK) file to using in application settings file.

## Getting started

### Download ellis 
Download a [version](https://github.com/yanjustino/ellis/releases) of ellis on your computer and register it in the environment variables.

### Using ellis 

#### Alice's Workflow 
<table>
    <thead>
        <tr>
            <th>Actor</th>
            <th>Action</th>
            <th>Command</th>
            <th>Result</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align='center'> 👩 </td>
            <td>Creating encryption keys</td>
            <td> <code><strong>ellis keys -g [label]</strong></code> </td>
            <td>🔑[PEM] and 🔑{JWK}</td>
        </tr>
        <tr>
            <td align='center'> 👩 </td>
            <td colspan='3'>Store 🔑[PEM]</td>
        </tr>
        <tr>
            <td align='center'> 👩 </td>
            <td colspan='3'>Send 🔑{JWK} to 👨</td>
        </tr>
        <tr>
            <td width='25%' align='center' colspan='4'> 👨 Bob's workflow </td>
        </tr>
        <tr>
            <td align='center'> 👩 </td>
            <td colspan='3'>Recives settings file 📄[JSON] from 👨 </td>
        </tr>
    </tbody>
</table>



#### Bob's Workflow 
<table>
    <thead>
        <tr>
            <th>Actor</th>
            <th>Action</th>
            <th>Command</th>
            <th>Result</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td width='25%' align='center' colspan='4'> 👩 Alice´s workflow </td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td colspan='3'>Recives 🔑{JWK} from 👩</td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td>Set a secret</td>
            <td> <code><strong>ellis set -k [jwk-file] "key" "value"</strong></code> </td>
            <td>store the [🔒 secret]</td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td>List secrets ⚠️ </td>
            <td> <code><strong>ellis list -k [jwk-file]</strong></code> </td>
            <td>list of [🔒 secret]</td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td>Preview secrets ⚠️ </td>
            <td> <code><strong>ellis view -k [jwk-file]</strong></code> </td>
            <td>preview [label].settings.json 📄[JSON] </td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td>Create settings file</td>
            <td> <code><strong>ellis eject -k [jwk-file]</strong></code> </td>
            <td>creates [label].settings.json 📄[JSON] </td>
        </tr>
        <tr>
            <td align='center'> 👨 </td>
            <td colspan='3'>Send settings file 📄[JSON] to 👩</td>
        </tr>
        <tr>
            <td width='25%' align='center' colspan='4'> 👩 Alice´s workflow </td>
        </tr>
    </tbody>
</table>

⚠️ optional command
