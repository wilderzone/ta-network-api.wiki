Before the client can gain access to any information it must be authenticated with the server. Authenticating does not create an encrypted connection, it simply identifies the client to the server. This is a 7 step process:

## Step 1
**Client ➡️ Server**

Message: `1000bc0102009e04610b040189040c000000`

The first message from the client to the server requests a login portal by providing the server with the client's version number.

| Enumerator | Description      | Type  | Length |
|:----------:|:-----------------|:------|-------:|
| --         | `1000BC010200`   | Bytes | 6      |
| 049E       | Version Number   | Bytes | 4      |
| 0489       | `0C000000`       | Bytes | 4      |


## Step 2
**Client ⬅️ Server**

Message: `1600bc0103009e04610b040189040c000000190300000000`

If the client's version number is valid the server will respond with its own version number. *Since the game hasn't been updated since 2016, this number is always `610b0401` for both client and server.*

| Enumerator | Description      | Type  | Length |
|:----------:|:-----------------|:------|-------:|
| --         | `1600BC010300`   | Bytes | 6      |
| 049E       | Version Number   | Bytes | 4      |
| 0489       | `0C000000`       | Bytes | 4      |
| 0319       | `00000000`       | Bytes | 4      |


## Step 3
**Client ⬅️ Server**

Message: `2a00970103006406f15b0000e303--------------------------------e003000000000000000000000000`

| Enumerator | Description                | Type  | Length |
|:----------:|:---------------------------|:------|-------:|
| --         | `2A00`                     | Bytes | 2      |
| 0197       | `03006406F15B0000`         | Bytes | 8      |
| 03E3       | Salt                       | Bytes | 16     |
| 03E0       | `000000000000000000000000` | Bytes | 12     |


## Step 4
**Client ➡️ Server**

Message: `12003a0001009e04610b04010000000000000000`

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|
| --         | `1200`             | Bytes | 2      |
| 003A       | `0100`             | Bytes | 2      |
| 049E       | Version Number     | Bytes | 4      |
| --         | `0000000000000000` | Bytes | 8      |


## Step 5
**Client ⬅️ Server**

Message: 

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|


## Step 6
**Client ➡️ Server**

Message: 

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|


## Step 7
**Client ⬅️ Server**

This final step provides the result of the login attempt. There are 4 possible messages that the server can send to the client at this step:

### Login Attempt Succeeded
Message: 

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|

### Login Attempt Failed
Message: `42003d000800420400fc024849000019020c0c1900190000000000230600000000d60500e303--------------------------------ba00ac5d00000200000000000000`

After a login attempt fails the server will respond with the above message. This also resends the salt so that the client may try to submit credentials again, if perhaps the salt was incorrectly handled the first time. *Although this does not seem to be used in practice by the game client.*

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|
| --         | `4200`             | Bytes | 2      |
| 003D       | `0800420400`       | Bytes | 5      |
| 02FC       | `48490000`         | Bytes | 4      |
| 0219       | `0C0C1900`         | Bytes | 4      |
| 0019       | `00000000`         | Bytes | 4      |
| 0623       | `00000000`         | Bytes | 4      |
| 05D6       | `00`               | Bytes | 1      |
| 03E3       | Salt               | Bytes | 16     |
| 00BA       | `AC5D0000`         | Bytes | 4      |
| --         | `0200000000000000` | Bytes | 8      |

### Login Service is Not Available
Message: 

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|

### New Account - Display EULA
Message: 

| Enumerator | Description        | Type  | Length |
|:----------:|:-------------------|:------|-------:|