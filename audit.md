# FlapJax Series 3 — Q107: On-chain audit of treasury FLAPJAX transfers, 2026-11-26 (COT)

**Task:** Taskmarket (Base) task `0x61612e611de212f59b094ffd6c9e0fa6dd371c9c9adda28be5d4a8eaac6c4903`.
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-26 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-11-27 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-26 00:00:00 → 23:59:59 COT = 2026-11-26 05:00:00 UTC → 2026-11-27 04:59:59 UTC |
| First BSC block of the day | **135,786,970** (ts 1795669200 = 2026-11-26 05:00:00 UTC; block before, 135,786,969, is 04:59:59 UTC) |
| Last BSC block of the day | **135,978,844** (ts 1795755599 = 2026-11-27 04:59:59 UTC; next block, 135,978,845, is 05:00:00 UTC) |
| Blocks in the day | 191,875 |
| FLAPJAX transfers out of treasury | **107** |
| Total FLAPJAX sent | **2,145,000** (102 × 20,000 + 3 × 25,000 + 2 × 15,000 — exact, no dust) |
| Distinct recipients | **106** |
| Distinct first-BNB-funders among funded recipients | **6** (treasury itself; `0x56c2…`; `0xa5a5…`; `0xb01c…`; `0x4d18…`; `0x8c82…`) |
| Recipients with no BNB funding at all | **99** (1,995,000 FLAPJAX — 93.0% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 99 never-funded recipients and the 1 funder whose own origin could not be traced. |

The day is dominated by a single burst: **103 of the 107 transfers landed between 01:30 and 01:46 COT** (102 × 20,000 + 1 × 25,000 FLAPJAX), about one every 9 seconds on average, to 102 distinct wallets. This continues the pattern from Nov 25, which had a 14-transfer burst of 20,000-FLAPJAX transfers at 01:25–01:27 COT. The remaining 4 transfers are spread through the day: 04:19 (1 × 25,000), 09:21 (2 × 15,000), 13:23 (1 × 25,000). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the bursts above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 107 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 107/107 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-26 01:30:42 | 135799056 | `0x3cacb0163d5beae89dd9f828e69f8d627bfa4337127760f40ab79870037b3bec` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 2 | 2026-11-26 01:30:50 | 135799073 | `0x9b927800028f1183a88235f378e761ce494447288b5823bc9f94fdfa9ab62369` | `0x5c7a79549e4413a52b1787b5c7e10368720d2358` | 20,000 |
| 3 | 2026-11-26 01:30:59 | 135799092 | `0xe9785c9eff76055ce8f509989d6981d887f6a3f75ac5f5840659c967ddf64f23` | `0x4a6419ee9666acaa6755fc0aebb27f48743c1e1e` | 20,000 |
| 4 | 2026-11-26 01:31:07 | 135799110 | `0x42a139a2ecae9367c0e2e9bbc4ec62a27486277ca6cabeee441306927cf391b3` | `0x3b700d385f501c9e4c66927016a0f7684fce7c61` | 20,000 |
| 5 | 2026-11-26 01:31:14 | 135799127 | `0x94c4559b7942d5c5cb1442e3f4d4452c4fa85a1189aab96740d03e5c1584ce96` | `0x5047384cdb02d1117abece1f7a01d2b0e39c793f` | 20,000 |
| 6 | 2026-11-26 01:31:22 | 135799145 | `0x095bf4e1955c9fc4a8273c2b1e126f16c5da993795a145f4c4245196fa1bc834` | `0xfc930b2d66d1d0e49e3b6d14df76acdd6ae7b05a` | 20,000 |
| 7 | 2026-11-26 01:31:50 | 135799207 | `0xff738a78b98ddcb23091453eca6cf3de40e7b85125ed9570796f8550475dfb63` | `0xdd39d6532ece062f7a8f8f73fd84589480215bec` | 20,000 |
| 8 | 2026-11-26 01:31:58 | 135799224 | `0xc24a75ec00d2a3dcdb6c0c63197c847d6bb9038d8483406e1d412eb938d2e676` | `0x8b8543a9566b7c75e5484ce4385d76879eda2068` | 20,000 |
| 9 | 2026-11-26 01:32:06 | 135799242 | `0xbd5f2fb87c0ee3e066d82558546f8a058ad0ee07417a42029c207928cc0cb2b3` | `0xb6c06eb1a3f1a1ef155a2b48ea6b4f84e9c128f7` | 20,000 |
| 10 | 2026-11-26 01:32:14 | 135799260 | `0x3e698f7d3c309ee74b6eff6dfe243d17fb210fc639e47d09e2a3982a06f9953d` | `0x078293f144c61d1e02b49d4cd3f33c283eb7dc73` | 20,000 |
| 11 | 2026-11-26 01:32:23 | 135799279 | `0xff19931b12affda1ced6749e84ffc9af9e8d20dfb51116eef9716ae7272fc302` | `0xcfa08d418f136cc2a14c791fcf7e37b30d237592` | 20,000 |
| 12 | 2026-11-26 01:32:31 | 135799298 | `0xa58d3b0bb69325eb74bbc921f2259279ab0dfb3dcc7195e1617653ca9209b973` | `0x3d650013f46dd2d96b5afefe4acab7a7f2727561` | 20,000 |
| 13 | 2026-11-26 01:32:40 | 135799317 | `0x277a8113d5022b9d967d2c0d4707ed1cc007f7fbd82b0f3b03b3aad5898e1d63` | `0x3d98800c64c345950e1eaaa076d88c12d1bf5f37` | 20,000 |
| 14 | 2026-11-26 01:32:48 | 135799335 | `0x1b6841c56415cec3b922b7f37f22ae161a14c10d8937a275edc181de33388b8c` | `0x12735653b27f08563ac8866d043d23433a93f5d0` | 20,000 |
| 15 | 2026-11-26 01:32:56 | 135799352 | `0x85e03a4d9d90f94eb0809114903f785bbe024a580ab28053e3198969350bb9ed` | `0xe37df0179ba1a0846e7551743bdc5becab4dd13d` | 20,000 |
| 16 | 2026-11-26 01:33:04 | 135799370 | `0x7f0b5585721fbeebcbee1268124b01bb36d4e0397dfc5718eec9694789c4ad3c` | `0xfebeb3682f672d620e1ce2ffeb2743fde20f4778` | 20,000 |
| 17 | 2026-11-26 01:33:12 | 135799388 | `0x93bbd13845360bf50eacddcac467ddbcbf4fefd22254553ba11a29687ab55468` | `0xd07c76fa47c99c70917b6db2e9215844f0b9dc64` | 20,000 |
| 18 | 2026-11-26 01:33:20 | 135799406 | `0xc93e7fb412f44be30ef139fa52b23e99e594bbc6d8e8991eef98b44127269ac6` | `0x1d4c28113002718859d9e808d81ccd3b7763e9b8` | 20,000 |
| 19 | 2026-11-26 01:33:28 | 135799423 | `0xe2e4ab99400521f19f108cc3e557e0a0397ad96eb8184da1c74c3e365edd4d26` | `0x3524b19f3728e9106dc44941c4d2fad7cd90bd01` | 20,000 |
| 20 | 2026-11-26 01:33:36 | 135799441 | `0xa674997eb858fcb078d3175c6bcdd2feaa963caf64c4fb4647881a9ae6e03eea` | `0x522d50cfba3171bbd9207f1a86e4b29e43edc03b` | 20,000 |
| 21 | 2026-11-26 01:33:43 | 135799458 | `0x23be53ee90ef9117e7d95b4a6fae85d17267a8fbc88a0e28bfacc154b5af2228` | `0x6523acd890ec5853db6d9eb731d7892666dbd27e` | 20,000 |
| 22 | 2026-11-26 01:33:51 | 135799476 | `0x87660b13886b0bb36adb72c3d4e11f29f5de5f6e2ed5c9ef98fb2260a913be6f` | `0x9912d22ab4f1856fb3571c6c68f2571904ace4b9` | 20,000 |
| 23 | 2026-11-26 01:34:00 | 135799494 | `0xc032860b7fead78a6d1a16c93e66b9b09555e243a0d10dbac25e366d67f8f7b7` | `0x5033036702cceee23b79022e938a41e0452f908a` | 20,000 |
| 24 | 2026-11-26 01:34:07 | 135799511 | `0x63cab530a3c75f8dc7c00568147528e7371b0e658840b381423f95de80742260` | `0x26d6bd4cd5c7a6e34f0c4b186a3dae6690f567aa` | 20,000 |
| 25 | 2026-11-26 01:34:35 | 135799573 | `0xc96785d611a81ad07c215f0855d9b1fe545e132513b40b4b381f8e57d2fc4738` | `0x7547c70a3670112b4d298c6810639ccef4f7d22c` | 20,000 |
| 26 | 2026-11-26 01:34:43 | 135799591 | `0x2023fdf12fc655331c54e106e993de7292d9bdee89567cb46b1baeeb4999e649` | `0x8785fa9111aa458117f766831fae5bdcaa6ae427` | 20,000 |
| 27 | 2026-11-26 01:35:11 | 135799652 | `0x3bf0f39384b52496c9ba9b87aa049f523de75ffc6d99229b659d483a33bf1c32` | `0xa1e397bd64189092198d0b4301a4d17550c28dc6` | 20,000 |
| 28 | 2026-11-26 01:35:19 | 135799671 | `0x39b0179f99c17a420737678281714c9f1395e45a3824b15d77e0c6a5ab42719e` | `0xfdf05af8ddce3621f01713e01721d6e9ad702ea8` | 20,000 |
| 29 | 2026-11-26 01:35:27 | 135799689 | `0x2311f3d26570244b5a4472af64d1ff16870ac49c70c35305a8f06936250fe5d7` | `0x78b732d473a723db37f4c72713d5b98a345e77c1` | 20,000 |
| 30 | 2026-11-26 01:35:35 | 135799707 | `0xc3dec1fadb13f868024716b45884a77b709ec7a450572b02dd7575b1664c3a27` | `0x24a29c98a5a18058b8989cea7f942c586dceeea6` | 20,000 |
| 31 | 2026-11-26 01:35:43 | 135799724 | `0x4fd309bfdcc6566bf58a9fe525b2a19257c83da4ecde9fbbb89a267374fe21b2` | `0x1becfb9e7cfc39667f8608909f3013c4bdbbfc92` | 20,000 |
| 32 | 2026-11-26 01:35:51 | 135799742 | `0x35b1716a1176f0f1e011c0988361e03a098059e5a39a1acbc3916c2f6f96a373` | `0xe470b44461cf8028a84369012f9de4aad32bfa9e` | 20,000 |
| 33 | 2026-11-26 01:35:59 | 135799760 | `0xbb029c581523f6ae4853f4bd31ae9c62dcdfd48323bb86a90a5c54039c4c0f15` | `0x98d6768508a36c04d8a60e5e5b24ac3d628f5350` | 20,000 |
| 34 | 2026-11-26 01:36:08 | 135799779 | `0xc1051bdc07c870cd65dab79a2dac4bc21f6057e133217649be7d1ff940a8d463` | `0x8532ff85f7d16a869945d8abb52893d73d2118ef` | 20,000 |
| 35 | 2026-11-26 01:36:16 | 135799797 | `0xf99b5f418f324f9760fa64c87748038f3cdd160204ffa61c81edf791e76a541f` | `0xa31be3a1ac1dde980db8d18d32e7cd9ab557360a` | 20,000 |
| 36 | 2026-11-26 01:36:24 | 135799814 | `0xf886f65c93bb7219fde121fd716f31c0476972b1d76d369d727165d840699e7e` | `0x1ecf3736eb1a7a2f71980cc520da592bf0124a16` | 20,000 |
| 37 | 2026-11-26 01:36:51 | 135799876 | `0x3e055540508d624258e63ed1957e2e76ab10332117d4b5b40762579751d896d3` | `0x9067e71d30cf136f767ae4fd1ea0517314ac0982` | 20,000 |
| 38 | 2026-11-26 01:37:00 | 135799895 | `0xea681c8a20a985d7e272f32bf243baa36ca6d6063b1dd67f3ccdcef8f7082479` | `0xd41efde20cafbe8c29b3509087ac5c4364ae5a51` | 20,000 |
| 39 | 2026-11-26 01:37:08 | 135799913 | `0x9b6aabd939af38137748a2ddf06af15c8f73a41b2fe6c4fe7a0b4226609baafc` | `0xfa36ba58ecc3512b5a9c124631171a19c27c4fc6` | 20,000 |
| 40 | 2026-11-26 01:37:16 | 135799931 | `0x557fb8a5d6a9c1e0fae6a31d4b7bb58c05f1564f39a9ba69587a31481cae7f8e` | `0x3d32270e076c998c1bd4c57b5c4798c5c270b22e` | 20,000 |
| 41 | 2026-11-26 01:37:24 | 135799949 | `0xde940b3e84870e57d2978cdaa55d1ab4977c9844d8394795b5eb8ef0160fe4d0` | `0xcf4cac88df345bf16b550ca02fe4e1d1b27860d3` | 20,000 |
| 42 | 2026-11-26 01:37:33 | 135799968 | `0xc41aff02483fa4223f9eacbadec1e527f5b233e849b3a8cbf718d8d6aaf583ef` | `0xd9080cca2800bc8b09bfb90104d4c40d2cb1bdcb` | 20,000 |
| 43 | 2026-11-26 01:37:40 | 135799985 | `0x6180cd9a6d152522ae65a07c6a38d759fcedc0d0b9c1e531a5c3644863febbc3` | `0x6c1a1dcf255333e98d0a0ea55adac1b6caf0a72a` | 20,000 |
| 44 | 2026-11-26 01:37:49 | 135800004 | `0x61108a77d6b7217085f1a5cd70b7fa5cca7f69ffa5a1dc451b9263b4b02de338` | `0xc8799d53f301c4917a1e6d863057734d9a848e84` | 20,000 |
| 45 | 2026-11-26 01:37:57 | 135800022 | `0xf4d45c648e4ed393e3277ed99e0ce4bd1e80a4c13cc7f8cd1cb3db371c1a57d4` | `0x908c97f6b822e277a62c0dbb347f2ccd536b3659` | 20,000 |
| 46 | 2026-11-26 01:38:05 | 135800040 | `0x50032921803fdff8d327cbed88663538a1f74594fe474824efdbe504f690f533` | `0xab7db30d433a39f7b930d2eb001ec3a1e8f89d44` | 20,000 |
| 47 | 2026-11-26 01:38:14 | 135800060 | `0x1183d0d8d60a74b36d5e94d398b02b8e834d335ac164c13e438ecd180d88c967` | `0xa69a2badddef2d6c4f6e6cec75533e0b65a225e0` | 20,000 |
| 48 | 2026-11-26 01:38:22 | 135800078 | `0x5155d86fbbe89a1e257b3051be1af6051385f6bf92efc2c8b18527bf76b79142` | `0x98e382b96cbe7d132609fba435e607e09bb9860d` | 20,000 |
| 49 | 2026-11-26 01:38:30 | 135800096 | `0x4805291331df16b2c8e2b4b34efa5f611e7c1ea4826d626cc5415a841a4621ab` | `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 20,000 |
| 50 | 2026-11-26 01:38:39 | 135800114 | `0x139387a5d559b495d92756b61a7cd964d4b9a1d78aeeece64dafa1bb910a1382` | `0x5b4ca59741de12dc212982b342392a063492a021` | 20,000 |
| 51 | 2026-11-26 01:38:47 | 135800132 | `0xdf2fee7f98ca8eacc9509fa066b8dacd1971bfcad6787f06ee0e315dbcd3bd12` | `0x2d92a52e1a4f2427c305acec194580074f5c76cc` | 20,000 |
| 52 | 2026-11-26 01:38:55 | 135800150 | `0xbd95682dcd42af90c5d62c6faba60c2f2a30ef5c9cadc9faec88189d371cfa8e` | `0xf16f0882de08315b438e9f3a2abfb2d2e5d94eca` | 20,000 |
| 53 | 2026-11-26 01:39:03 | 135800169 | `0xbc9e4e2ba0a42eaa6d5cd7de4a0c613a2a751dd127e7009724c85e6232afcec1` | `0x3b42e719019a6feeac633956e074de62dd56abab` | 20,000 |
| 54 | 2026-11-26 01:39:31 | 135800231 | `0x41911c8dc7cb83931f832d574489199d28ed7098f461df8e0a8b3f110ca52db2` | `0xf324fb570e2de404570003051352f7c5d0c8fd98` | 20,000 |
| 55 | 2026-11-26 01:39:39 | 135800249 | `0x6a9ad3cfb288e172dd36d3586055114a8e5c92ecba9a09d75762bb7e8adb28cf` | `0x3806cd592a508d1992ed007c2f53de251c2e7452` | 20,000 |
| 56 | 2026-11-26 01:39:47 | 135800267 | `0x3a1bae1c0784ced439a20af6575841c40a87d583c623a8584d42ec1ced6055d1` | `0x2f2e1f54109b2525137eeda4a892600ee956d42a` | 20,000 |
| 57 | 2026-11-26 01:39:56 | 135800286 | `0x16df2fe78147d47aa9cf64ad2eec5ff8878fc063ce82290c017d7ba878d2b396` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 20,000 |
| 58 | 2026-11-26 01:40:04 | 135800303 | `0x67627bcb246543a4b0f76b1c61d0b6f222087d40cfec76a9fd6d39322a3d31c9` | `0x9412222d7801906b4179e58e44b8dbf16426bea2` | 20,000 |
| 59 | 2026-11-26 01:40:12 | 135800322 | `0xf35e38b92eb0ae50e01d952ca1ebfa97b86b873f9c977c436551f51ede2cd023` | `0xabc2c3daffa4c1963299da225c25f2aa7d4ddf62` | 20,000 |
| 60 | 2026-11-26 01:40:20 | 135800339 | `0x29067234632a31b26811301ca26d06e89e88545ad6d96b9dcade97722a51195d` | `0x8cc9bd34b5ee8e828c54b84d0520cdcf4fa9c078` | 20,000 |
| 61 | 2026-11-26 01:40:28 | 135800357 | `0x0da575c275c7c9153055c1a01f8294938aeffde80c073a9b2b85813141e851dd` | `0x655681f415a52afab52e07904015ffc228565207` | 20,000 |
| 62 | 2026-11-26 01:40:37 | 135800376 | `0x3ae961abe3f9454daa31f4c60e85c33cf44f3eeab9cca25511e198b72bbd2399` | `0xb0129b682fa218ab0cb7e7846efb3805ee97ea2b` | 20,000 |
| 63 | 2026-11-26 01:40:45 | 135800394 | `0xdd8241146a4ec87faa41adf1cc0ec0972c09cdb46f25849f880a845da4c988af` | `0xf6044b4f559420b82d78d30adaada1311208ce2c` | 20,000 |
| 64 | 2026-11-26 01:40:53 | 135800412 | `0xf5b4ce216e9d8153be0632e915c075fa6d23f4c6a8a733d8fe8f85348822714c` | `0xfd08fc471cce17b7ecbfaf8b8e3f44257f710c4d` | 20,000 |
| 65 | 2026-11-26 01:41:01 | 135800429 | `0x9aa0484171110e68f08d4f4d6d627a46a1e165a732687c57b980bbeacea77ded` | `0xec5275d5b03bc390fca63d902d0b2d0db2eb5573` | 20,000 |
| 66 | 2026-11-26 01:41:09 | 135800448 | `0x3e7985a445078bb60cf9b303ebd5ef8c32712ac1ff930b8e43ceec667ea2a37c` | `0xf78f22bf93358c0aaf34f7b0d55a8ae8e828e76a` | 20,000 |
| 67 | 2026-11-26 01:41:17 | 135800466 | `0x1a6494ba0a2d50891c90fe5c50c71d5117ee06a445e0cae1abf678704d83a355` | `0x7373e88368378052eb5a449d2ebc95ad7e5f2bef` | 20,000 |
| 68 | 2026-11-26 01:41:25 | 135800483 | `0xe07de2e146330f64e4304e15efe58ca6c9fb77ceb8e076ab8b76be16f15379f1` | `0x613c7375b11026626e5748d506b87c812adc1f22` | 20,000 |
| 69 | 2026-11-26 01:41:34 | 135800502 | `0x8c7751e11fd50965d9803810d8488979252207cff95b91df9fb9d78b6c8063a6` | `0xf36e02a6d81eddae7bceaf6d7c1005099d54f488` | 20,000 |
| 70 | 2026-11-26 01:41:42 | 135800520 | `0x6948843ac27f0b799d2102052eb9ffc6e56760aff2cf3c83d5b1be9a2789563f` | `0xa6d49842d61332e0ad0f5cb63412a66651f92dd7` | 20,000 |
| 71 | 2026-11-26 01:41:50 | 135800538 | `0x4d2c927e582382615ce321a760ca6bd9cf8a384eefc2f787c26003bd43c3eb23` | `0xc7029814e644631b624199f94231b66bc7959afd` | 20,000 |
| 72 | 2026-11-26 01:41:58 | 135800556 | `0xc09732bc54391d96746902796bf26162b5c6ed3554febde6f1689fa6f4068d6d` | `0xaaf9c333c0b1ef0d66119e78fc84393c56d2e0e7` | 20,000 |
| 73 | 2026-11-26 01:42:06 | 135800575 | `0x7b773f078c5ffc71a618390296e1fc8f5fa907cdc99aeea8b8af636e9a2ca2be` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 20,000 |
| 74 | 2026-11-26 01:42:15 | 135800593 | `0x6b8d4e97db1f11bef83d74c6c0a3a4ed688117b3e6342649c3c7ff519bdc76f0` | `0xdf4ff9d2f45f99f11a90b16f277d4b7edddb72a5` | 20,000 |
| 75 | 2026-11-26 01:42:24 | 135800614 | `0x26db90b2e9e305afe5ab551c8ae0a685d4f436953043bf9991d2ad0dfbeefde7` | `0x5cbffa2c42b027fc455e4ee5bc79a37910471404` | 20,000 |
| 76 | 2026-11-26 01:42:32 | 135800632 | `0x74f66f02944e5f236ab845cc1e604c298dc13b3f52ffb00ff5fe07bf532efb5f` | `0x93ec57b97d3be3c4835bb29d8e77c3b2c001a9d6` | 20,000 |
| 77 | 2026-11-26 01:42:40 | 135800650 | `0x4203706dcdb781430df9f8b21f556bc43123ea663bba5f37d0f1b6fbaba4a97e` | `0xab8f7315be48eb2272231e1cf99408ee1de1daa9` | 20,000 |
| 78 | 2026-11-26 01:42:48 | 135800668 | `0xa91ea5f0800477ae2d4773fe721586d466cc9d7fcabf144be07d859124345bb8` | `0xb16989670e568ef9d1b1bb364d3803df41dd0a3e` | 20,000 |
| 79 | 2026-11-26 01:42:57 | 135800687 | `0xed06422fecbdfd1e69f26a6da68fd8a1c24fb2502fae8aea531a36e5ade227e5` | `0xd16446a568f46bca1504422062f23767d8fa58d9` | 20,000 |
| 80 | 2026-11-26 01:43:04 | 135800703 | `0xf8f080358ba5dbc22330eac48a37bfca4682468bd97c9e5954e4cd1213e6bb9b` | `0xc6fb48a57b1433ab0249d8b173d71b451d69c042` | 20,000 |
| 81 | 2026-11-26 01:43:12 | 135800721 | `0x6e29256a6320f6374e05fc70272b459c23be3d06a5599f14d292219a033bdb7b` | `0x6d08014ea1ce23003851eb91d8841b66629fdb1d` | 20,000 |
| 82 | 2026-11-26 01:43:20 | 135800739 | `0x925a0d47f07928d3472d3215ec1098dd7c069377c51072431ab24609e7c04091` | `0xd6dfe6b54bf3dbc919fde57009452fe6bbb0d997` | 20,000 |
| 83 | 2026-11-26 01:43:28 | 135800757 | `0x09414341f9c74c8687420b9a61cdd465e928eb040bbde1efa04c0b7a83485682` | `0xafb827e40de7929438e7490354c116b98f3e3de8` | 20,000 |
| 84 | 2026-11-26 01:43:37 | 135800776 | `0xb9e19388c3a70a5f9a837682f537cf00f37425f67820c867933bd9ca0e5543f7` | `0x12f40442b20ad476992ea871e556cb9dce032937` | 20,000 |
| 85 | 2026-11-26 01:43:45 | 135800794 | `0xbb94fe0f967093b45cbc258f5f22bfaecbe20e59bd1315a4fd1a97a928316106` | `0xdbb20b0a898de675bbba5a980142a3df16920514` | 20,000 |
| 86 | 2026-11-26 01:43:53 | 135800812 | `0xccd6cff413ff98d611d0335ac865391150fbe93e09b99f8650871675ddea9963` | `0xa1752dd1b128f0d4142be0e64e6a8e0675907332` | 20,000 |
| 87 | 2026-11-26 01:44:01 | 135800830 | `0x6d1ba1dce746aebaa86556be0075b6cc5cffa640ac36bc6ddc9751584d9f5a65` | `0xf1a1a92530e999768c19ab90a59af685a2c27a92` | 20,000 |
| 88 | 2026-11-26 01:44:10 | 135800849 | `0x272a5173dbfa80ac226856d863c5279084917b2fbc416ce520d8b040233e1e69` | `0x759a0efcf6effac36e8df158d7466b1421e838b6` | 20,000 |
| 89 | 2026-11-26 01:44:38 | 135800911 | `0xb4ac2012b4d97e3a82fb5344727582d1293b5c33a19a83f662cb173b0306e27c` | `0x89cd8c588b7f899f0d42cbb2e4d4d0480fb2526b` | 20,000 |
| 90 | 2026-11-26 01:44:45 | 135800928 | `0xe63d64df3ca9a20839f524b52719448ecedee15d3bd017e041040b1b4298aca4` | `0x7c7da4ec9bab1fcee5006f92d39d72b1c0ac93db` | 20,000 |
| 91 | 2026-11-26 01:44:53 | 135800946 | `0xe74f323b4d7b536118a315b5b157eded90b529811a2ccdde1285918e3a3357f6` | `0x702c71dcf35aebf2b4f6256a7a5e3e4e222a9e4a` | 20,000 |
| 92 | 2026-11-26 01:45:01 | 135800963 | `0xd953fa01deb34bed2d6c8d865c169b2b1f787c506597a7359505124370b079ec` | `0xf8ab1eefdb3f86ee34a71d765be44e1ffc35300f` | 20,000 |
| 93 | 2026-11-26 01:45:09 | 135800981 | `0xecb6f65d5a45d7fb8c76bd822bc73a71690ee472c29a221d2249fa668c64cf27` | `0x0a66a9def221efc698b6bbeca82cae6729a8aba8` | 20,000 |
| 94 | 2026-11-26 01:45:17 | 135800998 | `0xd63a3a2f0da0ffd650a3f7e172b56b44b667267cc017e4ca71f413ecac289c55` | `0x71286ec8ecb2c08ba5fc1120b27e97b517bdb058` | 20,000 |
| 95 | 2026-11-26 01:45:25 | 135801016 | `0x84fb1b2b16bbbaec1f65a058cd5fecc3817e696dcf12609791e78a51922b5f8e` | `0x6194e3ee19af3d68d08061f91d37e0fa00c49642` | 20,000 |
| 96 | 2026-11-26 01:45:33 | 135801034 | `0x1e0b6482c02fee2b8ce966d4d0c8742ad36574c72ea8bbbae51d83b8966991c7` | `0xeb1a0045d2477f4ae99c07e55d944ad361cfc828` | 20,000 |
| 97 | 2026-11-26 01:45:41 | 135801051 | `0xdf6ecf7aaef0726593ccf754831d87f9626c2f62a82f8334463d01716b454dd8` | `0xf21abef982bb1ac0308fc60887881ba640323053` | 20,000 |
| 98 | 2026-11-26 01:45:49 | 135801070 | `0xf24a714b7c3e7aa1465ba1f59cf6274cf56422612e52cb53ae130d5d05622ed0` | `0xc39a62559e81807e0f63c0529da375cfc8fb294c` | 20,000 |
| 99 | 2026-11-26 01:45:57 | 135801087 | `0x915ab2f0dfac5848e8342ec23a94fd7524406d4c4f023b8d542df57fe5db0c9b` | `0x405f0dbd296b580dd2798bd3597da61407bbda36` | 20,000 |
| 100 | 2026-11-26 01:46:05 | 135801106 | `0xb68d38c4e4b4017110694e71ea79456e011b65aea9c141c8c1b22196cfc90b8a` | `0x0098e0a060eb73c11d981de17c97dc5b1f07d735` | 20,000 |
| 101 | 2026-11-26 01:46:13 | 135801123 | `0x44d5e376a337415894fae53ff965de6e4345cfeec3c4e6b174b71d542f34cb04` | `0x32cf8fffd9ada47abd09a7b2269dd4835ee994f7` | 20,000 |
| 102 | 2026-11-26 01:46:22 | 135801143 | `0xaf62dd145470dc6c871830a4dc3d071d74e3d825e4f7dde5f00616fe58172811` | `0xa32fd912a81683804ec6bbd7ba4b6cad8e0ca3ac` | 20,000 |
| 103 | 2026-11-26 01:46:31 | 135801162 | `0xb92ee6568eedb99e1f4e490b074305e6934922a0a36afb2f4255be11bd7da138` | `0xcf06c2f35e7671cbb1fcae42b50a447db189f1da` | 20,000 |
| 104 | 2026-11-26 04:19:36 | 135821561 | `0x5437997be928878eb203782a1d7aebe366d9740f410e7cd60d03f7d14f018af2` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 105 | 2026-11-26 09:21:10 | 135861700 | `0x1fbcb0a10acaf9c4b6913b4ba456b5d739f2831cfd966adc1537330162da4350` | `0xbbd270b71bc4dfe1a0ed599d7d4df562124d3162` | 15,000 |
| 106 | 2026-11-26 09:21:19 | 135861718 | `0x66777b4e9bea8663f1fd200d4c9347ff1b2d65baa7600ce62e1ef6a0bc743b32` | `0xf4c0d36fea1f4661d29c7910c9adca30fce7f587` | 15,000 |
| 107 | 2026-11-26 13:23:41 | 135894019 | `0xc01604da2d05b7bdba99e14cb9be59e0b4324b91d101a0802ac1fefaeac9b8e0` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 2 (#1, #73) | 45,000 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 1 (#107) | 25,000 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 1 (#104) | 25,000 |
| `0x0098e0a060eb73c11d981de17c97dc5b1f07d735` | 1 (#100) | 20,000 |
| `0x078293f144c61d1e02b49d4cd3f33c283eb7dc73` | 1 (#10) | 20,000 |
| `0x0a66a9def221efc698b6bbeca82cae6729a8aba8` | 1 (#93) | 20,000 |
| `0x12735653b27f08563ac8866d043d23433a93f5d0` | 1 (#14) | 20,000 |
| `0x12f40442b20ad476992ea871e556cb9dce032937` | 1 (#84) | 20,000 |
| `0x1becfb9e7cfc39667f8608909f3013c4bdbbfc92` | 1 (#31) | 20,000 |
| `0x1d4c28113002718859d9e808d81ccd3b7763e9b8` | 1 (#18) | 20,000 |
| `0x1ecf3736eb1a7a2f71980cc520da592bf0124a16` | 1 (#36) | 20,000 |
| `0x24a29c98a5a18058b8989cea7f942c586dceeea6` | 1 (#30) | 20,000 |
| `0x26d6bd4cd5c7a6e34f0c4b186a3dae6690f567aa` | 1 (#24) | 20,000 |
| `0x2d92a52e1a4f2427c305acec194580074f5c76cc` | 1 (#51) | 20,000 |
| `0x2f2e1f54109b2525137eeda4a892600ee956d42a` | 1 (#56) | 20,000 |
| `0x32cf8fffd9ada47abd09a7b2269dd4835ee994f7` | 1 (#101) | 20,000 |
| `0x3524b19f3728e9106dc44941c4d2fad7cd90bd01` | 1 (#19) | 20,000 |
| `0x3806cd592a508d1992ed007c2f53de251c2e7452` | 1 (#55) | 20,000 |
| `0x3b42e719019a6feeac633956e074de62dd56abab` | 1 (#53) | 20,000 |
| `0x3b700d385f501c9e4c66927016a0f7684fce7c61` | 1 (#4) | 20,000 |
| `0x3d32270e076c998c1bd4c57b5c4798c5c270b22e` | 1 (#40) | 20,000 |
| `0x3d650013f46dd2d96b5afefe4acab7a7f2727561` | 1 (#12) | 20,000 |
| `0x3d98800c64c345950e1eaaa076d88c12d1bf5f37` | 1 (#13) | 20,000 |
| `0x405f0dbd296b580dd2798bd3597da61407bbda36` | 1 (#99) | 20,000 |
| `0x4a6419ee9666acaa6755fc0aebb27f48743c1e1e` | 1 (#3) | 20,000 |
| `0x5033036702cceee23b79022e938a41e0452f908a` | 1 (#23) | 20,000 |
| `0x5047384cdb02d1117abece1f7a01d2b0e39c793f` | 1 (#5) | 20,000 |
| `0x522d50cfba3171bbd9207f1a86e4b29e43edc03b` | 1 (#20) | 20,000 |
| `0x5b4ca59741de12dc212982b342392a063492a021` | 1 (#50) | 20,000 |
| `0x5c7a79549e4413a52b1787b5c7e10368720d2358` | 1 (#2) | 20,000 |
| `0x5cbffa2c42b027fc455e4ee5bc79a37910471404` | 1 (#75) | 20,000 |
| `0x613c7375b11026626e5748d506b87c812adc1f22` | 1 (#68) | 20,000 |
| `0x6194e3ee19af3d68d08061f91d37e0fa00c49642` | 1 (#95) | 20,000 |
| `0x6523acd890ec5853db6d9eb731d7892666dbd27e` | 1 (#21) | 20,000 |
| `0x655681f415a52afab52e07904015ffc228565207` | 1 (#61) | 20,000 |
| `0x6c1a1dcf255333e98d0a0ea55adac1b6caf0a72a` | 1 (#43) | 20,000 |
| `0x6d08014ea1ce23003851eb91d8841b66629fdb1d` | 1 (#81) | 20,000 |
| `0x702c71dcf35aebf2b4f6256a7a5e3e4e222a9e4a` | 1 (#91) | 20,000 |
| `0x71286ec8ecb2c08ba5fc1120b27e97b517bdb058` | 1 (#94) | 20,000 |
| `0x7373e88368378052eb5a449d2ebc95ad7e5f2bef` | 1 (#67) | 20,000 |
| `0x7547c70a3670112b4d298c6810639ccef4f7d22c` | 1 (#25) | 20,000 |
| `0x759a0efcf6effac36e8df158d7466b1421e838b6` | 1 (#88) | 20,000 |
| `0x78b732d473a723db37f4c72713d5b98a345e77c1` | 1 (#29) | 20,000 |
| `0x7c7da4ec9bab1fcee5006f92d39d72b1c0ac93db` | 1 (#90) | 20,000 |
| `0x8532ff85f7d16a869945d8abb52893d73d2118ef` | 1 (#34) | 20,000 |
| `0x8785fa9111aa458117f766831fae5bdcaa6ae427` | 1 (#26) | 20,000 |
| `0x89cd8c588b7f899f0d42cbb2e4d4d0480fb2526b` | 1 (#89) | 20,000 |
| `0x8b8543a9566b7c75e5484ce4385d76879eda2068` | 1 (#8) | 20,000 |
| `0x8cc9bd34b5ee8e828c54b84d0520cdcf4fa9c078` | 1 (#60) | 20,000 |
| `0x9067e71d30cf136f767ae4fd1ea0517314ac0982` | 1 (#37) | 20,000 |
| `0x908c97f6b822e277a62c0dbb347f2ccd536b3659` | 1 (#45) | 20,000 |
| `0x93ec57b97d3be3c4835bb29d8e77c3b2c001a9d6` | 1 (#76) | 20,000 |
| `0x9412222d7801906b4179e58e44b8dbf16426bea2` | 1 (#58) | 20,000 |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 1 (#57) | 20,000 |
| `0x98d6768508a36c04d8a60e5e5b24ac3d628f5350` | 1 (#33) | 20,000 |
| `0x98e382b96cbe7d132609fba435e607e09bb9860d` | 1 (#48) | 20,000 |
| `0x9912d22ab4f1856fb3571c6c68f2571904ace4b9` | 1 (#22) | 20,000 |
| `0xa1752dd1b128f0d4142be0e64e6a8e0675907332` | 1 (#86) | 20,000 |
| `0xa1e397bd64189092198d0b4301a4d17550c28dc6` | 1 (#27) | 20,000 |
| `0xa31be3a1ac1dde980db8d18d32e7cd9ab557360a` | 1 (#35) | 20,000 |
| `0xa32fd912a81683804ec6bbd7ba4b6cad8e0ca3ac` | 1 (#102) | 20,000 |
| `0xa69a2badddef2d6c4f6e6cec75533e0b65a225e0` | 1 (#47) | 20,000 |
| `0xa6d49842d61332e0ad0f5cb63412a66651f92dd7` | 1 (#70) | 20,000 |
| `0xaaf9c333c0b1ef0d66119e78fc84393c56d2e0e7` | 1 (#72) | 20,000 |
| `0xab7db30d433a39f7b930d2eb001ec3a1e8f89d44` | 1 (#46) | 20,000 |
| `0xab8f7315be48eb2272231e1cf99408ee1de1daa9` | 1 (#77) | 20,000 |
| `0xabc2c3daffa4c1963299da225c25f2aa7d4ddf62` | 1 (#59) | 20,000 |
| `0xafb827e40de7929438e7490354c116b98f3e3de8` | 1 (#83) | 20,000 |
| `0xb0129b682fa218ab0cb7e7846efb3805ee97ea2b` | 1 (#62) | 20,000 |
| `0xb16989670e568ef9d1b1bb364d3803df41dd0a3e` | 1 (#78) | 20,000 |
| `0xb6c06eb1a3f1a1ef155a2b48ea6b4f84e9c128f7` | 1 (#9) | 20,000 |
| `0xc39a62559e81807e0f63c0529da375cfc8fb294c` | 1 (#98) | 20,000 |
| `0xc6fb48a57b1433ab0249d8b173d71b451d69c042` | 1 (#80) | 20,000 |
| `0xc7029814e644631b624199f94231b66bc7959afd` | 1 (#71) | 20,000 |
| `0xc8799d53f301c4917a1e6d863057734d9a848e84` | 1 (#44) | 20,000 |
| `0xcf06c2f35e7671cbb1fcae42b50a447db189f1da` | 1 (#103) | 20,000 |
| `0xcf4cac88df345bf16b550ca02fe4e1d1b27860d3` | 1 (#41) | 20,000 |
| `0xcfa08d418f136cc2a14c791fcf7e37b30d237592` | 1 (#11) | 20,000 |
| `0xd07c76fa47c99c70917b6db2e9215844f0b9dc64` | 1 (#17) | 20,000 |
| `0xd16446a568f46bca1504422062f23767d8fa58d9` | 1 (#79) | 20,000 |
| `0xd41efde20cafbe8c29b3509087ac5c4364ae5a51` | 1 (#38) | 20,000 |
| `0xd6dfe6b54bf3dbc919fde57009452fe6bbb0d997` | 1 (#82) | 20,000 |
| `0xd9080cca2800bc8b09bfb90104d4c40d2cb1bdcb` | 1 (#42) | 20,000 |
| `0xdbb20b0a898de675bbba5a980142a3df16920514` | 1 (#85) | 20,000 |
| `0xdd39d6532ece062f7a8f8f73fd84589480215bec` | 1 (#7) | 20,000 |
| `0xdf4ff9d2f45f99f11a90b16f277d4b7edddb72a5` | 1 (#74) | 20,000 |
| `0xe37df0179ba1a0846e7551743bdc5becab4dd13d` | 1 (#15) | 20,000 |
| `0xe470b44461cf8028a84369012f9de4aad32bfa9e` | 1 (#32) | 20,000 |
| `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 1 (#49) | 20,000 |
| `0xeb1a0045d2477f4ae99c07e55d944ad361cfc828` | 1 (#96) | 20,000 |
| `0xec5275d5b03bc390fca63d902d0b2d0db2eb5573` | 1 (#65) | 20,000 |
| `0xf16f0882de08315b438e9f3a2abfb2d2e5d94eca` | 1 (#52) | 20,000 |
| `0xf1a1a92530e999768c19ab90a59af685a2c27a92` | 1 (#87) | 20,000 |
| `0xf21abef982bb1ac0308fc60887881ba640323053` | 1 (#97) | 20,000 |
| `0xf324fb570e2de404570003051352f7c5d0c8fd98` | 1 (#54) | 20,000 |
| `0xf36e02a6d81eddae7bceaf6d7c1005099d54f488` | 1 (#69) | 20,000 |
| `0xf6044b4f559420b82d78d30adaada1311208ce2c` | 1 (#63) | 20,000 |
| `0xf78f22bf93358c0aaf34f7b0d55a8ae8e828e76a` | 1 (#66) | 20,000 |
| `0xf8ab1eefdb3f86ee34a71d765be44e1ffc35300f` | 1 (#92) | 20,000 |
| `0xfa36ba58ecc3512b5a9c124631171a19c27c4fc6` | 1 (#39) | 20,000 |
| `0xfc930b2d66d1d0e49e3b6d14df76acdd6ae7b05a` | 1 (#6) | 20,000 |
| `0xfd08fc471cce17b7ecbfaf8b8e3f44257f710c4d` | 1 (#64) | 20,000 |
| `0xfdf05af8ddce3621f01713e01721d6e9ad702ea8` | 1 (#28) | 20,000 |
| `0xfebeb3682f672d620e1ce2ffeb2743fde20f4778` | 1 (#16) | 20,000 |
| `0xbbd270b71bc4dfe1a0ed599d7d4df562124d3162` | 1 (#105) | 15,000 |
| `0xf4c0d36fea1f4661d29c7910c9adca30fce7f587` | 1 (#106) | 15,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. Drained wallets (balance 0 now, nonce > 0) were handled by first finding the block of their first outgoing transaction (`eth_getTransactionCount` binary search) and bounding the balance search below it. Records for the 4 recipients already analysed in the verified Q106 audit were carried over, with the never-funded ones re-checked at the fresh latest block (136,025,502, 2026-11-27).

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x0098e0a060eb73c11d981de17c97dc5b1f07d735` | **none — never received BNB** | — | — | — |
| `0x078293f144c61d1e02b49d4cd3f33c283eb7dc73` | **none — never received BNB** | — | — | — |
| `0x0a66a9def221efc698b6bbeca82cae6729a8aba8` | **none — never received BNB** | — | — | — |
| `0x12735653b27f08563ac8866d043d23433a93f5d0` | **none — never received BNB** | — | — | — |
| `0x12f40442b20ad476992ea871e556cb9dce032937` | **none — never received BNB** | — | — | — |
| `0x1becfb9e7cfc39667f8608909f3013c4bdbbfc92` | **none — never received BNB** | — | — | — |
| `0x1d4c28113002718859d9e808d81ccd3b7763e9b8` | **none — never received BNB** | — | — | — |
| `0x1ecf3736eb1a7a2f71980cc520da592bf0124a16` | **none — never received BNB** | — | — | — |
| `0x24a29c98a5a18058b8989cea7f942c586dceeea6` | **none — never received BNB** | — | — | — |
| `0x26d6bd4cd5c7a6e34f0c4b186a3dae6690f567aa` | **none — never received BNB** | — | — | — |
| `0x2d92a52e1a4f2427c305acec194580074f5c76cc` | **none — never received BNB** | — | — | — |
| `0x2f2e1f54109b2525137eeda4a892600ee956d42a` | **none — never received BNB** | — | — | — |
| `0x32cf8fffd9ada47abd09a7b2269dd4835ee994f7` | **none — never received BNB** | — | — | — |
| `0x3524b19f3728e9106dc44941c4d2fad7cd90bd01` | **none — never received BNB** | — | — | — |
| `0x3806cd592a508d1992ed007c2f53de251c2e7452` | **none — never received BNB** | — | — | — |
| `0x3b42e719019a6feeac633956e074de62dd56abab` | **none — never received BNB** | — | — | — |
| `0x3b700d385f501c9e4c66927016a0f7684fce7c61` | **none — never received BNB** | — | — | — |
| `0x3d32270e076c998c1bd4c57b5c4798c5c270b22e` | **none — never received BNB** | — | — | — |
| `0x3d650013f46dd2d96b5afefe4acab7a7f2727561` | **none — never received BNB** | — | — | — |
| `0x3d98800c64c345950e1eaaa076d88c12d1bf5f37` | **none — never received BNB** | — | — | — |
| `0x405f0dbd296b580dd2798bd3597da61407bbda36` | **none — never received BNB** | — | — | — |
| `0x4a6419ee9666acaa6755fc0aebb27f48743c1e1e` | **none — never received BNB** | — | — | — |
| `0x5033036702cceee23b79022e938a41e0452f908a` | **none — never received BNB** | — | — | — |
| `0x5047384cdb02d1117abece1f7a01d2b0e39c793f` | **none — never received BNB** | — | — | — |
| `0x522d50cfba3171bbd9207f1a86e4b29e43edc03b` | **none — never received BNB** | — | — | — |
| `0x5b4ca59741de12dc212982b342392a063492a021` | **none — never received BNB** | — | — | — |
| `0x5c7a79549e4413a52b1787b5c7e10368720d2358` | **none — never received BNB** | — | — | — |
| `0x5cbffa2c42b027fc455e4ee5bc79a37910471404` | **none — never received BNB** | — | — | — |
| `0x613c7375b11026626e5748d506b87c812adc1f22` | **none — never received BNB** | — | — | — |
| `0x6194e3ee19af3d68d08061f91d37e0fa00c49642` | **none — never received BNB** | — | — | — |
| `0x6523acd890ec5853db6d9eb731d7892666dbd27e` | **none — never received BNB** | — | — | — |
| `0x655681f415a52afab52e07904015ffc228565207` | `0x56c262027e0de4aea31d2489529cb25d23e58a8b` | `0x7dec34bff97a51f4cc432aedb08c6229d9953ffcee832b8f3bd20b67677dfb87` | 131033707 / 2026-11-01 05:33:39 | 0.000160693692144447 |
| `0x6c1a1dcf255333e98d0a0ea55adac1b6caf0a72a` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0xb6d34c24425cc47b1916b023798264b4bfd8f4e646bd09c6408e418effd591ef` | 128436747 / 2026-10-18 16:46:53 | 0.0005 |
| `0x6d08014ea1ce23003851eb91d8841b66629fdb1d` | **none — never received BNB** | — | — | — |
| `0x702c71dcf35aebf2b4f6256a7a5e3e4e222a9e4a` | **none — never received BNB** | — | — | — |
| `0x71286ec8ecb2c08ba5fc1120b27e97b517bdb058` | **none — never received BNB** | — | — | — |
| `0x7373e88368378052eb5a449d2ebc95ad7e5f2bef` | **none — never received BNB** | — | — | — |
| `0x7547c70a3670112b4d298c6810639ccef4f7d22c` | **none — never received BNB** | — | — | — |
| `0x759a0efcf6effac36e8df158d7466b1421e838b6` | **none — never received BNB** | — | — | — |
| `0x78b732d473a723db37f4c72713d5b98a345e77c1` | **none — never received BNB** | — | — | — |
| `0x7c7da4ec9bab1fcee5006f92d39d72b1c0ac93db` | **none — never received BNB** | — | — | — |
| `0x8532ff85f7d16a869945d8abb52893d73d2118ef` | **none — never received BNB** | — | — | — |
| `0x8785fa9111aa458117f766831fae5bdcaa6ae427` | **none — never received BNB** | — | — | — |
| `0x89cd8c588b7f899f0d42cbb2e4d4d0480fb2526b` | **none — never received BNB** | — | — | — |
| `0x8b8543a9566b7c75e5484ce4385d76879eda2068` | **none — never received BNB** | — | — | — |
| `0x8cc9bd34b5ee8e828c54b84d0520cdcf4fa9c078` | **none — never received BNB** | — | — | — |
| `0x9067e71d30cf136f767ae4fd1ea0517314ac0982` | **none — never received BNB** | — | — | — |
| `0x908c97f6b822e277a62c0dbb347f2ccd536b3659` | **none — never received BNB** | — | — | — |
| `0x93ec57b97d3be3c4835bb29d8e77c3b2c001a9d6` | **none — never received BNB** | — | — | — |
| `0x9412222d7801906b4179e58e44b8dbf16426bea2` | **none — never received BNB** | — | — | — |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none — never received BNB** | — | — | — |
| `0x98d6768508a36c04d8a60e5e5b24ac3d628f5350` | **none — never received BNB** | — | — | — |
| `0x98e382b96cbe7d132609fba435e607e09bb9860d` | **none — never received BNB** | — | — | — |
| `0x9912d22ab4f1856fb3571c6c68f2571904ace4b9` | **none — never received BNB** | — | — | — |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |
| `0xa1752dd1b128f0d4142be0e64e6a8e0675907332` | **none — never received BNB** | — | — | — |
| `0xa1e397bd64189092198d0b4301a4d17550c28dc6` | **none — never received BNB** | — | — | — |
| `0xa31be3a1ac1dde980db8d18d32e7cd9ab557360a` | **none — never received BNB** | — | — | — |
| `0xa32fd912a81683804ec6bbd7ba4b6cad8e0ca3ac` | **none — never received BNB** | — | — | — |
| `0xa69a2badddef2d6c4f6e6cec75533e0b65a225e0` | **none — never received BNB** | — | — | — |
| `0xa6d49842d61332e0ad0f5cb63412a66651f92dd7` | **none — never received BNB** | — | — | — |
| `0xaaf9c333c0b1ef0d66119e78fc84393c56d2e0e7` | `0xb01caea8c6c47bbf4f4b4c5080ca642043359c2e` | `0x557ca72e76e4618f2e88e65491d174e2037c6f7e7f2d608e684d08934827b9b8` | 129670703 / 2026-10-25 03:05:32 | 2.966316e-05 |
| `0xab7db30d433a39f7b930d2eb001ec3a1e8f89d44` | **none — never received BNB** | — | — | — |
| `0xab8f7315be48eb2272231e1cf99408ee1de1daa9` | **none — never received BNB** | — | — | — |
| `0xabc2c3daffa4c1963299da225c25f2aa7d4ddf62` | **none — never received BNB** | — | — | — |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | **none — never received BNB** | — | — | — |
| `0xafb827e40de7929438e7490354c116b98f3e3de8` | **none — never received BNB** | — | — | — |
| `0xb0129b682fa218ab0cb7e7846efb3805ee97ea2b` | **none — never received BNB** | — | — | — |
| `0xb16989670e568ef9d1b1bb364d3803df41dd0a3e` | **none — never received BNB** | — | — | — |
| `0xb6c06eb1a3f1a1ef155a2b48ea6b4f84e9c128f7` | **none — never received BNB** | — | — | — |
| `0xbbd270b71bc4dfe1a0ed599d7d4df562124d3162` | **none — never received BNB** | — | — | — |
| `0xc39a62559e81807e0f63c0529da375cfc8fb294c` | `0x4d18632a4e396c2db765670331947398bccf89a1` | `0x16b9ff162d92e744fdecc76c60fd2126f07b938eecca40305049735b9408e4aa` | 129899805 / 2026-10-26 07:45:36 | 0.001 |
| `0xc6fb48a57b1433ab0249d8b173d71b451d69c042` | **none — never received BNB** | — | — | — |
| `0xc7029814e644631b624199f94231b66bc7959afd` | **none — never received BNB** | — | — | — |
| `0xc8799d53f301c4917a1e6d863057734d9a848e84` | **none — never received BNB** | — | — | — |
| `0xcf06c2f35e7671cbb1fcae42b50a447db189f1da` | **none — never received BNB** | — | — | — |
| `0xcf4cac88df345bf16b550ca02fe4e1d1b27860d3` | **none — never received BNB** | — | — | — |
| `0xcfa08d418f136cc2a14c791fcf7e37b30d237592` | **none — never received BNB** | — | — | — |
| `0xd07c76fa47c99c70917b6db2e9215844f0b9dc64` | **none — never received BNB** | — | — | — |
| `0xd16446a568f46bca1504422062f23767d8fa58d9` | **none — never received BNB** | — | — | — |
| `0xd41efde20cafbe8c29b3509087ac5c4364ae5a51` | **none — never received BNB** | — | — | — |
| `0xd6dfe6b54bf3dbc919fde57009452fe6bbb0d997` | **none — never received BNB** | — | — | — |
| `0xd9080cca2800bc8b09bfb90104d4c40d2cb1bdcb` | **none — never received BNB** | — | — | — |
| `0xdbb20b0a898de675bbba5a980142a3df16920514` | **none — never received BNB** | — | — | — |
| `0xdd39d6532ece062f7a8f8f73fd84589480215bec` | **none — never received BNB** | — | — | — |
| `0xdf4ff9d2f45f99f11a90b16f277d4b7edddb72a5` | **none — never received BNB** | — | — | — |
| `0xe37df0179ba1a0846e7551743bdc5becab4dd13d` | **none — never received BNB** | — | — | — |
| `0xe470b44461cf8028a84369012f9de4aad32bfa9e` | **none — never received BNB** | — | — | — |
| `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | **none — never received BNB** | — | — | — |
| `0xeb1a0045d2477f4ae99c07e55d944ad361cfc828` | **none — never received BNB** | — | — | — |
| `0xec5275d5b03bc390fca63d902d0b2d0db2eb5573` | **none — never received BNB** | — | — | — |
| `0xf16f0882de08315b438e9f3a2abfb2d2e5d94eca` | `0x8c826f795466e39acbff1bb4eeeb759609377ba1` | `0xcfb8fd1c000b34461351e0cc6fbce5983adbfde623c32ee0548903be6ff4ce93` | 109906233 / 2026-07-14 03:18:49 | 0.003101962934684184 |
| `0xf1a1a92530e999768c19ab90a59af685a2c27a92` | **none — never received BNB** | — | — | — |
| `0xf21abef982bb1ac0308fc60887881ba640323053` | **none — never received BNB** | — | — | — |
| `0xf324fb570e2de404570003051352f7c5d0c8fd98` | **none — never received BNB** | — | — | — |
| `0xf36e02a6d81eddae7bceaf6d7c1005099d54f488` | **none — never received BNB** | — | — | — |
| `0xf4c0d36fea1f4661d29c7910c9adca30fce7f587` | **none — never received BNB** | — | — | — |
| `0xf6044b4f559420b82d78d30adaada1311208ce2c` | **none — never received BNB** | — | — | — |
| `0xf78f22bf93358c0aaf34f7b0d55a8ae8e828e76a` | **none — never received BNB** | — | — | — |
| `0xf8ab1eefdb3f86ee34a71d765be44e1ffc35300f` | **none — never received BNB** | — | — | — |
| `0xfa36ba58ecc3512b5a9c124631171a19c27c4fc6` | **none — never received BNB** | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |
| `0xfc930b2d66d1d0e49e3b6d14df76acdd6ae7b05a` | **none — never received BNB** | — | — | — |
| `0xfd08fc471cce17b7ecbfaf8b8e3f44257f710c4d` | **none — never received BNB** | — | — | — |
| `0xfdf05af8ddce3621f01713e01721d6e9ad702ea8` | **none — never received BNB** | — | — | — |
| `0xfebeb3682f672d620e1ce2ffeb2743fde20f4778` | **none — never received BNB** | — | — | — |

Notes:

- **The treasury pre-funded 2 of the recipients itself** with exactly 0.0005 BNB each: `0xfb20…` (block 126835408, 2026-10-10 08:25:31 COT — part of the nine-wallet Oct-10 batch documented in the Q106 audit) and `0x6c1a…` (block 128436747, 2026-10-18 16:46:53 COT). Both are plain transfers (`input 0x`) from the treasury.
- **`0x6556…`'s funding is not a plain transfer:** its first BNB (0.000160693692144447 BNB from `0x56c2…`, block 131033707, 2026-11-01 05:33:39 COT) arrived via tx `0x7dec34bf…` whose input starts `0xfb9769f5` — a contract-call-style input, not `0x`. The receipt is verified (status 1, from `0x56c2…`, value matches).
- **Groups B and C share an originator one level up.** `0x56c2…` (funder of `0x6556…`) was itself first funded with 5.0 BNB by `0xf70da97812cb96acdf810712aa562db8dfa3dbef` (tx `0x70c44e370deb0e4aebb7aa3816c965c67a221ecdc1e8e77eb5089d5ea1136c30`, block 108446506, 2026-07-06 12:47:02 COT). The same `0xf70d…` funded `0xa5a5…` (funder of `0xa15c…`) with 3.0 BNB (tx `0x72d0a1e82368e88a6dab7045927f2b1610b52692f60be6b89cd003ec383d994a`, block 116978704, 2026-08-19 23:47:01 COT, carried from the Q103 audit). So the first funders of groups B and C are distinct wallets, but both were first funded by `0xf70d…`.
- **`0xb01c…`** (funder of `0xaaf9…`, 0.00002966316 BNB, block 129670703, 2026-10-25 03:05:32 COT) was itself first funded with 20.0 BNB by `0xe3478b0bb1a5084567c319096437924948be1964` (tx `0xe9dce0e78ce3a987c47f8d714701d0dba07f441483de2ab817a25fcd762532d3`, block 47947771, 2025-03-31 07:44:48 COT) — not the treasury.
- **`0x8c82…`** (funder of `0xf16f…`, 0.003101962934684184 BNB, block 109906233, 2026-07-14 03:18:49 COT) was itself first funded with 3.9762325783453467 BNB by `0x4c968f6beecf1906710b08e8b472b8ba6e75f957` (tx `0x07f9c5ba43fcf8edff20b857d04dcf3d0f8e7b6f7265f8428c47ccc716dea61d`, block 46522451, 2025-02-09 19:52:30 COT) — not the treasury.
- **`0x4d18…`'s own origin could not be traced.** It funded `0xc39a…` with 0.001 BNB (block 129899805, 2026-10-26 07:45:36 COT), but its balance at latest is 0 (drained), so the funder-of-funder lookup fails (`balance at hi 136025502 not > 0`). Its first-funder link to `0xc39a…` is solid; only the chain above it is cut.
- **The `0xa15c…` funding** is a direct value transfer from `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` with a 32-byte input (selector `0xf297dd3c` + 28 bytes) to the recipient EOA, carried from the verified Q103/Q106 audits (same funding block/tx). Its funder-of-funder (`0xf70d…`, 3.0 BNB, block 116978704) is also carried from Q103.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| A | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0x6c1a…`, `0xfb20…` | 45,000 |
| B | `0x56c262027e0de4aea31d2489529cb25d23e58a8b` | `0x6556…` | 20,000 |
| C | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 25,000 |
| D | `0xb01caea8c6c47bbf4f4b4c5080ca642043359c2e` | `0xaaf9…` | 20,000 |
| E | `0x4d18632a4e396c2db765670331947398bccf89a1` | `0xc39a…` | 20,000 |
| F | `0x8c826f795466e39acbff1bb4eeeb759609377ba1` | `0xf16f…` | 20,000 |
| ∅ | None (never received BNB) | `0x0098…`, `0x0782…`, `0x0a66…`, `0x1273…`, `0x12f4…`, `0x1bec…`, `0x1d4c…`, `0x1ecf…`, `0x24a2…`, `0x26d6…`, `0x2d92…`, `0x2f2e…`, `0x32cf…`, `0x3524…`, `0x3806…`, `0x3b42…`, `0x3b70…`, `0x3d32…`, `0x3d65…`, `0x3d98…`, `0x405f…`, `0x4a64…`, `0x5033…`, `0x5047…`, `0x522d…`, `0x5b4c…`, `0x5c7a…`, `0x5cbf…`, `0x613c…`, `0x6194…`, `0x6523…`, `0x6d08…`, `0x702c…`, `0x7128…`, `0x7373…`, `0x7547…`, `0x759a…`, `0x78b7…`, `0x7c7d…`, `0x8532…`, `0x8785…`, `0x89cd…`, `0x8b85…`, `0x8cc9…`, `0x9067…`, `0x908c…`, `0x93ec…`, `0x9412…`, `0x97cd…`, `0x98d6…`, `0x98e3…`, `0x9912…`, `0xa175…`, `0xa1e3…`, `0xa31b…`, `0xa32f…`, `0xa69a…`, `0xa6d4…`, `0xab7d…`, `0xab8f…`, `0xabc2…`, `0xaf7f…`, `0xafb8…`, `0xb012…`, `0xb169…`, `0xb6c0…`, `0xbbd2…`, `0xc6fb…`, `0xc702…`, `0xc879…`, `0xcf06…`, `0xcf4c…`, `0xcfa0…`, `0xd07c…`, `0xd164…`, `0xd41e…`, `0xd6df…`, `0xd908…`, `0xdbb2…`, `0xdd39…`, `0xdf4f…`, `0xe37d…`, `0xe470…`, `0xe879…`, `0xeb1a…`, `0xec52…`, `0xf1a1…`, `0xf21a…`, `0xf324…`, `0xf36e…`, `0xf4c0…`, `0xf604…`, `0xf78f…`, `0xf8ab…`, `0xfa36…`, `0xfc93…`, `0xfd08…`, `0xfdf0…`, `0xfebe…` | 1,995,000 |

**Operators implied: at least 6** — whoever operates the treasury's pre-funding (group A), `0x56c2…` (group B), `0xa5a5…` (group C), `0xb01c…` (group D), `0x4d18…` (group E), and `0x8c82…` (group F). Groups B and C share the funder-of-funder `0xf70d…` (see notes above), so the distinct-operator count at the funder-of-funder level is at most 5. The 99 never-funded recipients in group ∅ hold the overwhelming majority of the day — 1,995,000 of 2,145,000 FLAPJAX (93.0%). They have no BNB-funding link to any operator, so they cannot be attributed to any group from funding data alone. The single largest recipient, `0xaf7f…` (45,000 FLAPJAX across 2 transfers), is itself never-funded.

## Uncovered transaction (candidate)

**`0x5437997be928878eb203782a1d7aebe366d9740f410e7cd60d03f7d14f018af2`** — transfer #104: 25,000 FLAPJAX, block 135821561, 2026-11-26 04:19:36 COT, treasury → `0xfb200657f7266157a45dfcc6c09690726daa24e6`.

Chosen as follows. Three transfers tie at the 25,000 FLAPJAX maximum in the day: #1 (`0x3cacb016…`, 01:30:42 COT → `0xaf7f…`), #104 (`0x5437997b…`, 04:19:36 COT → `0xfb20…`), #107 (`0xc01604da…`, 13:23:41 COT → `0xa15c…`). #1 is excluded: its recipient never received any BNB. Of the two remaining, both recipients have fully traced first-BNB funding — #104's recipient was pre-funded 0.0005 BNB by the treasury itself (block 126835408, tx `0xa3d70429…`), #107's by `0xa5a5…` (block 132005597, tx `0x9a2aad5e…`) — and #104 is the earlier of the two, so it is the tie-break winner. Its receipt is verified (status 1, from treasury, to token contract, amount matches). `awardCount` for Q107 is 0, so every transfer in the day is uncovered; the choice above is the largest transfer whose recipient has the most complete, verifiable funding chain.

**Collision risk — stated honestly:** five Q107 submissions already exist (as of 17:32 WIB 27 Nov) and their contents cannot be previewed, so the `uncovered_tx` values they used are unknown. If one of them used `0x5437997b…`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submissions. The two alternate 25,000-FLAPJAX transfers (#1 `0x3cacb016…`, #107 `0xc01604da…`) are the fallbacks if the grader reports a collision — but #1's recipient is a never-funded wallet, so it carries the same unexplained-recipient caveat.

## Unexplained / unattributable

- **Ninety-nine recipients received FLAPJAX but never received BNB** (1,995,000 of the 2,145,000 FLAPJAX in the day, 93.0%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 136,025,502, 2026-11-27), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records). The largest unexplained single transfer is #1: 25,000 FLAPJAX → `0xaf7f…` (which also received a second 20,000-FLAPJAX transfer, #73, for 45,000 total — the largest single-recipient total in the day).
- **One funder's own origin could not be traced**: `0x4d18…` (funder of `0xc39a…`) is drained (balance 0 now), so the one-level-up lookup fails. Its first-funder link to the recipient is solid; only the chain above it is cut.
- **The operators behind the 6 funders are not identified** — only that they are distinct from each other by first-funder link (except that groups B and C share the funder-of-funder `0xf70d…`), and that none of the traced funder-of-funder chains leads back to the treasury (treasury-funded group A is the exception: the treasury funded those 2 recipients directly).

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-26 05:00:00 UTC (1795669200) and the first block ≥ 2026-11-27 05:00:00 UTC (1795755600), minus one. Neighbors verified: 135,786,969 = 04:59:59 UTC, 135,786,970 = 05:00:00 UTC, 135,978,844 = 04:59:59 UTC, 135,978,845 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,875 blocks.)
2. **Transfers.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 191,875-block range (135,786,970–135,978,844) in 500-block chunks (384 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 384 chunks completed with no failed or skipped chunks — 107 logs found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **107/107 verified**.
4. **First BNB funders.** Historical `eth_getBalance` via the Blast public RPC (`https://bsc-mainnet.public.blastapi.io`), which serves archive state. Binary search for the first block with balance > 0; funding tx read from that block's full transaction list (`eth_getBlockByNumber` with transactions). Pre-funding spot checks at −1M/−5M/−20M blocks all returned 0; intermediate-balance gap checks were run for funded recipients. Never-funded proof: `eth_getCode` = `0x` + nonce 0 + balance 0 (see funder-table intro). Drained wallets: first outgoing-tx block found by `eth_getTransactionCount` binary search, balance search bounded below it. One level of funder-of-funder was traced for the new funders (`0x56c2…`, `0xb01c…`, `0x4d18…`, `0x8c82…`). The 5 new funding transactions were additionally confirmed by their own receipts (status 1, from = recorded funder, block = funding block, value matches).
5. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-26 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `135786970` (2026-11-26 05:00:00 UTC) through block `135978844` (2026-11-27 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; e.g. `0xfb20…`'s first BNB receipt is tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` from the treasury, and `0x6c1a…`'s is `0xb6d34c24425cc47b1916b023798264b4bfd8f4e646bd09c6408e418effd591ef` from the treasury. The 99 never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0x5437997be928878eb203782a1d7aebe366d9740f410e7cd60d03f7d14f018af2`.

## Limitations

- The first-funder search assumes a wallet's BNB balance does not return to exactly 0 and get re-funded before the found block. The `0x72b3…` case from the Q104 audit proved this can break (drained to 0, dust re-funded later) — handled there by a bounded search + full receipt scan, and gap checks were run for the funded recipients in this audit. The same zero-gap risk applies in principle to any funded recipient; the gap checks are the mitigation, not a proof.
- `0x4d18…`'s own first funding could not be traced (drained wallet, balance 0 at latest); only its first-funder link to `0xc39a…` is recorded.
- Funder records for the 4 recipients already analysed in the verified Q106 audit were carried over, not re-derived: their receipts were not re-verified in this run, but their never-funded status was re-checked at the fresh latest block (136,025,502) for the never-funded ones, and the funded ones' funding block/tx are the same records verified in Q103/Q106.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All 107 transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 3).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-11-27 (WIB). Latest block observed during checks: 136,025,502. Full day covered: 107 transfers, 2,145,000 FLAPJAX, 106 recipients.*
