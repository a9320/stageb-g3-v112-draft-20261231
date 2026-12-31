# CHUNKS_MANIFEST · givegpt.rar · base64 分块（10 块）

**目标文件**：`givegpt.rar`，57973 字节，SHA-256 `c6eed24d57f2f7b7f6b51baf005d144db595dc04a2ce9d3f2b45ea98474a0f3e`。
**拼法**：按 part01 → part10 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 77300 个字符的 base64 串；`base64.b64decode(...)` 后应为 57973 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `f7961ea65e9e4de434dceaac16ef3ebbc3fb0cc00af7e87e68a9c3ddf8dd9514` | 6000 | `23408f9a862de518d827b2743e7771b0f7b675894fb9f925ff7bf98c63fcbba6` |
| `part02.txt` | 8000 | `6b4cf3ea6708d34640880b32de817298bbadc30a779e0224c8895dc77ee34fe9` | 6000 | `6f76ea8a214a33efe615b2d6443b571e73b78ea546006484d0d0deb7fa808399` |
| `part03.txt` | 8000 | `4ac654a6f627836a73ea05d23e2ebe28cb56bb3db37e8a5cc7174e434ce8b8cc` | 6000 | `d47fd585d69743d93b7d1998eb86dcb2f25e52a602a1f527a90de31105160ffe` |
| `part04.txt` | 8000 | `bf354cf59d20026efb89580536865a969a366341b16cbef494ed240ebc1e4747` | 6000 | `1fe8f6bd94762d5bed04e51721381b20fbe2b9bbdc6f7d2ce5debe58620a76fa` |
| `part05.txt` | 8000 | `be9f85275c9f5d11956f046906390801fbdb8e59ab3befe341471159e35134bf` | 6000 | `da00d9f84dfe79c6d8ab32b0fe071ec9e7a35bd687ba6a75f1293fdb43af1243` |
| `part06.txt` | 8000 | `bf170f6235b56b82f49fb77428c5f4c3e5d39359162dfd9cb0b026a219e245d6` | 6000 | `6c83bfb9babd39f469c5894720d11df9ba41525beca95412e92f18482c050c7b` |
| `part07.txt` | 8000 | `64877cb7bacc567b4406559cd7ec58a3fa638bebc096f35252ff8ca10c799030` | 6000 | `0c15d0f9726e9f9197738035671b03e5c2958e39a3e28fb16450995995cd8dd6` |
| `part08.txt` | 8000 | `fd512bc7b7b6c5b816bb7cf7a5cd1a9d759bc6fc492ce984ca72a3dfbc771879` | 6000 | `3001e5a472e011ce1406e63e80738b478aed7f579ac9a5929743a0aa7670f227` |
| `part09.txt` | 8000 | `f402456eb4782f1abb94ef00cef86083f7df58735796918449b6d87a1dc2568f` | 6000 | `b7ce7409a285103bd539783d68c657cadc4938d7313cd65f01094484256e3d07` |
| `part10.txt` | 5300 | `815abe005dea285a5456921e53710129a1737ab9800e1e489d8c3cc96ed798a1` | 3973 | `4b9e6b3c4f608afda267df1d98221db78fadb8e79796c7472457d54b2ecc7663` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "f7961ea65e9e4de434dceaac16ef3ebbc3fb0cc00af7e87e68a9c3ddf8dd9514", "decoded_bytes": 6000, "decoded_sha256": "23408f9a862de518d827b2743e7771b0f7b675894fb9f925ff7bf98c63fcbba6"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "6b4cf3ea6708d34640880b32de817298bbadc30a779e0224c8895dc77ee34fe9", "decoded_bytes": 6000, "decoded_sha256": "6f76ea8a214a33efe615b2d6443b571e73b78ea546006484d0d0deb7fa808399"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "4ac654a6f627836a73ea05d23e2ebe28cb56bb3db37e8a5cc7174e434ce8b8cc", "decoded_bytes": 6000, "decoded_sha256": "d47fd585d69743d93b7d1998eb86dcb2f25e52a602a1f527a90de31105160ffe"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "bf354cf59d20026efb89580536865a969a366341b16cbef494ed240ebc1e4747", "decoded_bytes": 6000, "decoded_sha256": "1fe8f6bd94762d5bed04e51721381b20fbe2b9bbdc6f7d2ce5debe58620a76fa"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "be9f85275c9f5d11956f046906390801fbdb8e59ab3befe341471159e35134bf", "decoded_bytes": 6000, "decoded_sha256": "da00d9f84dfe79c6d8ab32b0fe071ec9e7a35bd687ba6a75f1293fdb43af1243"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "bf170f6235b56b82f49fb77428c5f4c3e5d39359162dfd9cb0b026a219e245d6", "decoded_bytes": 6000, "decoded_sha256": "6c83bfb9babd39f469c5894720d11df9ba41525beca95412e92f18482c050c7b"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "64877cb7bacc567b4406559cd7ec58a3fa638bebc096f35252ff8ca10c799030", "decoded_bytes": 6000, "decoded_sha256": "0c15d0f9726e9f9197738035671b03e5c2958e39a3e28fb16450995995cd8dd6"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "fd512bc7b7b6c5b816bb7cf7a5cd1a9d759bc6fc492ce984ca72a3dfbc771879", "decoded_bytes": 6000, "decoded_sha256": "3001e5a472e011ce1406e63e80738b478aed7f579ac9a5929743a0aa7670f227"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "f402456eb4782f1abb94ef00cef86083f7df58735796918449b6d87a1dc2568f", "decoded_bytes": 6000, "decoded_sha256": "b7ce7409a285103bd539783d68c657cadc4938d7313cd65f01094484256e3d07"}, {"part": "part10.txt", "chars": 5300, "text_sha256": "815abe005dea285a5456921e53710129a1737ab9800e1e489d8c3cc96ed798a1", "decoded_bytes": 3973, "decoded_sha256": "4b9e6b3c4f608afda267df1d98221db78fadb8e79796c7472457d54b2ecc7663"}]
```

