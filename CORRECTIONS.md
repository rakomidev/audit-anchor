# Corrections to published anchor files

This file lists the anchor files of this repository that were replaced or removed after their first publication, why, and what to check for each.

## Correction of 2026-12-05

On the dates listed below, the files at `anchors/` and `billing-anchors/` were not the production anchors of those days. A non-production environment of Rakomi published them to this repository and signed them with the production signing key (kid `agent-anchor-signer-001`), before the configuration of that environment was corrected on 2026-10-15.

On 2026-12-05, one commit per anchor family:

- copied each original `{date}.json`, `.sig` and `.ots` without any change to `superseded/2026-12-05/{original path}`;
- put the production manifest of the date, its detached signature and its OpenTimestamps file at the original path. A date marked "no replacement" has no production anchor: its original files were moved to `superseded/` and nothing was put in their place.

The replacement signatures were created on 2026-12-05. The signed text carries no signing time, so a signature alone does not show when it was made; the time of the commit does. For a replaced date, `batch_date` is a label. A replacement `.ots` shows that the `chain_head_root` of its manifest existed no later than the time of the Bitcoin block it names, which is stated for each date below. It does not show that the root existed on the batch date.

## Dates

### anchors/2026/2026-07-20

- original chain_head_root: `793c3044c627c1704fa41d0a35af9026b029189919257e0ff4556c385d4848f9`
- replacement: none (no replacement)
- `2026-07-20.json`: sha256 of the original 63d6d2a0e0a7767300ad214548aa41744ce78c3857122ce9cb36acac757275a5; sha256 of the replacement none (no replacement)
- `2026-07-20.sig`: sha256 of the original 5229e3ec885714bdec1ba09bf3d1d1a24c4c4b19a0c575a147f5413f11b32aa8; sha256 of the replacement none (no replacement)
- `2026-07-20.ots`: sha256 of the original a08ac105c5d8eb91e2457c54d7e2b3222bd9b50fcd77a835eb331f6988ef389a; sha256 of the replacement none (no replacement)

### anchors/2026/2026-07-21

- original chain_head_root: `9ae65c4443dbbae007983f64dcdaa9b44537970be437addc91bbad6a4efeb540`
- replacement: none (no replacement)
- `2026-07-21.json`: sha256 of the original 199b8aaff3c8e4e4db8374ed8c7afa103d86d80cb1afcfd7c957e5887b42efd9; sha256 of the replacement none (no replacement)
- `2026-07-21.sig`: sha256 of the original fac30fce1255954cb3b6c11142dfe04f084dcc61f4c4775096ba4e75627b5618; sha256 of the replacement none (no replacement)
- `2026-07-21.ots`: sha256 of the original 0a86a6aa3c08cdfb73da1715eac30eedef48e912a6392cb6fcf9379121d39fe8; sha256 of the replacement none (no replacement)

### anchors/2026/2026-07-22

- original chain_head_root: `170bf95a541f3615df9ddd06866d18d037373869d76f039dce81453bda4db7b8`
- replacement: none (no replacement)
- `2026-07-22.json`: sha256 of the original df0187fce07cf812bb8c1717b7ce42343086f8a3342f3fcb271415ce499e108f; sha256 of the replacement none (no replacement)
- `2026-07-22.sig`: sha256 of the original cd49415449c5040e16b12afecbe6b33c33aef44d9bcc7a6ad1749274224d997b; sha256 of the replacement none (no replacement)
- `2026-07-22.ots`: sha256 of the original 98beb9400f2589034822ebec6f4ded5e25313c9056f4312d9b51cb4c33413da7; sha256 of the replacement none (no replacement)

### anchors/2026/2026-07-23

- original chain_head_root: `170bf95a541f3615df9ddd06866d18d037373869d76f039dce81453bda4db7b8`
- replacement: none (no replacement)
- `2026-07-23.json`: sha256 of the original fec352c1cb16b0e7f6ffdd8b3d76cea35cf7cea22efe858871252dfeed01698e; sha256 of the replacement none (no replacement)
- `2026-07-23.sig`: sha256 of the original 97a10c35f9138a6d6bd32a3e709ab5099dbe3415936922666393a749f398f477; sha256 of the replacement none (no replacement)
- `2026-07-23.ots`: sha256 of the original 5aba7ea0e5b8399e381cb5fc2cad8ee9ba12513a35e6e2a6cacfe9fec2626120; sha256 of the replacement none (no replacement)

### anchors/2026/2026-10-06

- original chain_head_root: `a4a9bd5623ad10c3a71a1d2fbee1741ca5270e73398755621c767cbd3459da6b`
- replacement chain_head_root: `fb73d331e81203db26c1478d07e2cc4f6721e3a1535adda82bdf7d516acc3043`
- `2026-10-06.json`: sha256 of the original 525e8d88481d34d669cc541d6c63e822e2fc89d6ed7a1cb0d1720c970129e1ac; sha256 of the replacement b9f552c13e3f5abd12ca3fe15d7bf561d0fdab431d0dfa6495e3466b01bb6140
- `2026-10-06.sig`: sha256 of the original 1eea97833b142c43b403470d9423b817de5e15b830cd55beae0b1e586bd12ea2; sha256 of the replacement ae0ef5953e976dd04581503b0ed362b6fd708cc4efa6505f75a7eee92368b56e
- `2026-10-06.ots`: sha256 of the original 019b153135db63ee5b6019b66fe94bad1090555ea5a55098b72c2b580cd25bf9; sha256 of the replacement 0d234d2108994e0c83c4ea794a29e49c5ff0c6711e84ab35a0a48e4725e8f8cf
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-07

- original chain_head_root: `1a5ca621d69c9dc43c2142d633fe21fc62821fe88585e287171343f3fca48462`
- replacement chain_head_root: `9081125145e53a83bdf60382581fabf6f7c08427e66cb5b8c3953be125efd93e`
- `2026-10-07.json`: sha256 of the original f441524a4150221cab404268242a0e5fb36d85c43cc541fdd13f7ca9dc0787d0; sha256 of the replacement 60b1d2e9e6b5cd345a5c8fe1d262dad48a2d15de362e0712d8146d8935a5d5d5
- `2026-10-07.sig`: sha256 of the original 961b424b826c1c64a2f9f952dc7c1a00b8967448e8eebf32eb65a10e40345aa9; sha256 of the replacement 08e605eabd53e55ae221dfa83e4fb48d2f86f194bbab4c37ab2542098cd22092
- `2026-10-07.ots`: sha256 of the original ef26005fc231c676b34db531a288429a6339f34cec1744f2fc3627ebae6d890b; sha256 of the replacement 98bff36fe2e78d39417427c3acbee7640ff6624e22572fb784ed295bf4886a06
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-09

- original chain_head_root: `20933c4eb258c5dad7a488ddab5e1af2ce7281fc73c97659c35923f9d5de4bbc`
- replacement chain_head_root: `01e01b65928e117d897a1159667ce82e1b160a1bbf23e663647c1d580a1ef307`
- `2026-10-09.json`: sha256 of the original 8feafcdab9208fd5fe10f733bd18bb73a22b8d01359d56ec5630b710e41bef17; sha256 of the replacement 59268e12c7080cabfae6ffba3a6779a181d54d6d2c04651596fc03b8261c8bb3
- `2026-10-09.sig`: sha256 of the original 1181e144dd4319d4f78b7dece6c380b6eeac4216844191ddbee0cd37b2da2a28; sha256 of the replacement ed1dfaa36ffe67d23dade9b2293c3cd451e5d6767e64c9777b7e01e4e66a540b
- `2026-10-09.ots`: sha256 of the original 7ba24416d8b77944b32ded78caaecd5e1451f87965f39e8042e51c1831e190d8; sha256 of the replacement 1077040cecac68082f1009c19094a1878785372d39076162f109ef7c849fd57b
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-10

- original chain_head_root: `d35162e2b7d6ae0c5fa47941ba18c86cef19d66c07dfd6ef34d091266479e18f`
- replacement chain_head_root: `2902a107a3683b09af3e1314ee96a6ef2e64e268b476a19b6deeb49b424f0bed`
- `2026-10-10.json`: sha256 of the original 31c40b63847fd0618f0aa53d116d339a168b0dbf3c223d056a8ce18daee94f8a; sha256 of the replacement 4cebe5a8f66595affc2c2a745880c595b041793829d841601e18b9065c4988bf
- `2026-10-10.sig`: sha256 of the original 3b4eb997cc20a317542826f5ee45af677554ee486c1bb69424c1c7d7383678f4; sha256 of the replacement 1a3b3018b3d3f5fad832d43f492655b8a37af85219e2e99cbe3d2ad40df2b741
- `2026-10-10.ots`: sha256 of the original 2eaf3fd5aeb1256f3cdc7a052feaf8f67dec919d7dec5ce0b07e70315cc05be7; sha256 of the replacement 096904f903c91f304460e7a1d86c07d624e3f6d7eb37dd8977c250b42aea931f
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-11

- original chain_head_root: `3b8259f0007037b4f66ddc441e206f4586388bbba5a2b1bd692f07ce29db4806`
- replacement chain_head_root: `15f54925da27babcfc3db0c25c18a3bcc55d9ac938f06f06de870ee90f7c17ed`
- `2026-10-11.json`: sha256 of the original 6690c7c393ca30d8717b4c2ef418da52d8a63433b8a87502d97e86c666c351b3; sha256 of the replacement 18da85ef7a7b485397f9c90390430a5bd2561632b6b57dd950b048203e675893
- `2026-10-11.sig`: sha256 of the original fc3d83260f3e1000f8131735cc8e744b4e05b03bfaa5e9ab899725259e2da585; sha256 of the replacement 0a0a475c3c71fe492a408a7a199cf8c584154f58f7386bb3b1e292c73dd81b2f
- `2026-10-11.ots`: sha256 of the original 53f1dbf6ed3d54f1ce430c368dd87029ef628cbd858f2fed9f6605f8f947a017; sha256 of the replacement 2c21fa7f59932869ae8832fb94a19b62f86ab48a9864267326182999b4f723b5
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-12

- original chain_head_root: `c33e68441e051642d085f936d1aeefb820a47bef1e3d8dd517c287fcc485b381`
- replacement chain_head_root: `9ca7923d8f1f98feb6e62134156dd85bae0845f3cd189e0e318cacf9a6106cfe`
- `2026-10-12.json`: sha256 of the original 82eae1afc5afd90c7efc9ccd7604ccaa741e5462d2fb225004e3c1a3595372d6; sha256 of the replacement 94eb3482eb3b0bc707b58a5f8dd276b22a22faadfabeebafbffee3ef92be00fa
- `2026-10-12.sig`: sha256 of the original d5641bc4d1cc97e1132a445cc8e1c72a0167149be73fd7e44cb6fce9a979967b; sha256 of the replacement d1aa27f125a5607e24fe58f339a1b5f8f953b93dfc5dc2123c5d3cf164adbe56
- `2026-10-12.ots`: sha256 of the original 4a5755621e8b9acfd0a22d35f713f4bb268c403ca6fcd98147d2f2c623157c8e; sha256 of the replacement d15c76b06205ca2b5abaef2cfebcb788d85451a9065aa197a39f394597c8e860
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-13

- original chain_head_root: `d1166f1dfa4d209440cb544dd025717fb0900ea43ded90aae5e6292efe6dd032`
- replacement chain_head_root: `9f28e4067f726b37f74083c45965c36dc57d30223d7ee92406f0ea0d242ed87f`
- `2026-10-13.json`: sha256 of the original 233fb391b83527580320e103a84d83942dff4f7c7282006dd2676dcc644d62e8; sha256 of the replacement d6a63f15443fa91449b0003df9d6b8d1997fc932649a8e509182a41c952a13e8
- `2026-10-13.sig`: sha256 of the original 7591f5c13d0b992d97841a796dc390268afa00c53d9d0467790c83edc3af2806; sha256 of the replacement 44d2c7a5c565fb54d07207613cc8f95ec21731d3834d758b3307f2e90ddd39c4
- `2026-10-13.ots`: sha256 of the original 0c89a64c2a6bcfc262412bec5317c012c6a4e79f535b5f6826135e91bd0c9161; sha256 of the replacement fb83b2b4b743ccc08fa168a8942d1583de2442de38eaf81445269febb2736852
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### anchors/2026/2026-10-14

- original chain_head_root: `8cd254496dd3ac8ee1c0dcbeefff76b8a69fd81cf941dbf0d2b507e6d70e999b`
- replacement chain_head_root: `5397a75439db4c298402e7f910fb800dc46ef8d20e8397ac30d5264eda330f0e`
- `2026-10-14.json`: sha256 of the original 573330bea8e549df354474319559d6da5915476aa8968a78113b2de316504a73; sha256 of the replacement de15a81cdf3d04dc77858d12af1393565df7ad9f51b19a8044232562de19da6c
- `2026-10-14.sig`: sha256 of the original 22b5342f368391f8cb5a5eb1be2147fea11668819b24cdf1abc04b5ba599c7fc; sha256 of the replacement cc07c1ad579eee2761f0056becca254af956da054b8a37fd35f1427c9f7e0575
- `2026-10-14.ots`: sha256 of the original a37e0da55e15de50d9aca6212e108105a1947a97163d8551166e868917a9afa5; sha256 of the replacement 055b1a29e53651b807508e9711eee59e5a8614e9e089185f53b4c12a8987062f
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-21

- original chain_head_root: `e220d7da8a82b3b1a893816c0bb4952f47ca571f7cb3ebe6b588e279f794369f`
- replacement chain_head_root: `c13ce7b7fd7fc5ea448bc5b9c3fe5e4a7cbecf5c6aeb59701863250941355ef8`
- `2026-09-21.json`: sha256 of the original 2046ef444af49a7cf01b37069922fa353e2a3feb15c8fb91d4d695cabe267bd3; sha256 of the replacement 1d2864f587540755a895282d066ab542ddb08d7bf4d5598722c6027ec66e4ca1
- `2026-09-21.sig`: sha256 of the original 22570814f1d637251d95128f200bc84944536aca7da194a7ed795a64bfbdf2ab; sha256 of the replacement 00a6eb86bdab30864f87d8352645c950f3e6fdca292fd53407f0fea09690d06f
- `2026-09-21.ots`: sha256 of the original 3715afdb19c0ff7b60e85757e6ce8c8a2ad54665290fd833df7bbfa856b31a85; sha256 of the replacement cd0fa5f1880076bf509c7b1ff8c423415b5fce5ef26a7b79d65b410b78173668
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-22

- original chain_head_root: `b98378c03ec4490b197693177f0f94e650bcb8ccf09fdf57c900e988d5a5852e`
- replacement chain_head_root: `091588279a2f55e0cc42d8b9ea15d63550ca0e2df6ee69092bfc6437effe871b`
- `2026-09-22.json`: sha256 of the original 0cdd6fbcde8ede81d4ae8a2b670de42bb211a73146c9f9320e4aac652a9b8a80; sha256 of the replacement a3b77df89f88b6ec7eba43490bf220a6b1cf4d35fe7150a907af69dac7dae498
- `2026-09-22.sig`: sha256 of the original 081b57d61599c9816e31959476ff98d825551830d45fb11bceb756b22c8036aa; sha256 of the replacement 3386847d6e6a49bd851dda8ff97297e3fa341cd63b494a6ecb24ff8957150ca0
- `2026-09-22.ots`: sha256 of the original d06030b8047c5f4b3ead4ff0e8ffb41396d5870b11dcdd5b92c19fa04afb941f; sha256 of the replacement 1212de775732a9a65bc71c358df03ac87ed900e16fe70b1d1da0734670ca7faa
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-23

- original chain_head_root: `ab6a4262d559b62faf501c0a7ca39be1badecce4d6d858a78cb8e36346ef1f05`
- replacement chain_head_root: `7252de6492bf76abfba9d42c9efc3e616c676b58f1aed15072b9fcb3f1b39a0a`
- `2026-09-23.json`: sha256 of the original 38ec11e9ba4e2e9da226fd6c08771f3d62ed1e522cc70ca8fb8c5ef43f9b04d1; sha256 of the replacement c7385a15bbf0bf1c51aee554eb016c62c5bfba1bfd1d8aff4c260de03474233b
- `2026-09-23.sig`: sha256 of the original 72499b8747ac519265b7a4cffb3b1151574258a46661e01c91a3ba4faca562b5; sha256 of the replacement 8064d560530c65779953f71c4378a8e45565ef239624fdcadd4d78fd6e0c974a
- `2026-09-23.ots`: sha256 of the original 23f3a19fb779b522156ad1c048f8bf51b95e0ba9ff95b977f8ba9d9f6a799ffe; sha256 of the replacement 7304b77bba2662e2889d8f12925f6dfa362981caa88eeb80dffb08933333ebdb
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-24

- original chain_head_root: `357989cebc263c092e39bf6ed4cb3d92d267d63f2abcfd7991df614972ddc2d0`
- replacement chain_head_root: `69ccf41ce36b8d9f185d9b28893ff4a21ea0604fb613b66cb4de0a2bfee6ae46`
- `2026-09-24.json`: sha256 of the original f654bdd70a4920bd4ad626aa39546e366c744dfffffaf0068287aa34dcd6d9ef; sha256 of the replacement 6dbfb2484666d8f61799ff4c22ef45f593f0257ed3b135f97315390dac9fcc60
- `2026-09-24.sig`: sha256 of the original 18cfc12291f1d1eff5c07774032fa16c36439d5bccd2ebfc19aed444926b74d8; sha256 of the replacement 5fa960c486f6390cb9a14538d2c6bc3e71a74402e51b17d6fa9c376eb6f5f6a2
- `2026-09-24.ots`: sha256 of the original d213dc5fafb389856372bbdacb576fabf4af893252a9d9cba4676d5b92424c52; sha256 of the replacement 2d7d2ad6c27e26bc570b2ac967b0ab4849c783238e6ce6e12ecab37ac001923a
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-26

- original chain_head_root: `9b9188c1ed20f299c4d78584712d26bc8ff9fa48d0502c0860b8dabbecb411c5`
- replacement chain_head_root: `fa6082e5cbc30e54745a388378ae063bc10b1a2dc372664161f2f1aaebb2f491`
- `2026-09-26.json`: sha256 of the original 347c5efb68331973dfa76285c7a7bb5d72e809b4675a02ae403c2f89a54970ce; sha256 of the replacement de7dce60bd7a8629c3a18456b69b1c6da983d4290b8b15fa10ce5308435ff5e1
- `2026-09-26.sig`: sha256 of the original 4b843fe00c7e170dc67e136ae754069171c54f66eb82389d30166484966097f9; sha256 of the replacement a9a81bb4e268151702a2ea125128b0f159c0fd9e683e899492c892b476f9a590
- `2026-09-26.ots`: sha256 of the original 860d3b7844a730060c47b01f78a4272a42c51c36a5e86f853fd67929162cce38; sha256 of the replacement d18c32cefb09b6f94919b39bcd1cb03cfaed6be430742403ec4a2615d19d63b5
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-27

- original chain_head_root: `0a74509e35cd749b026851a25189634a06c74ad0c396d043cc03ad6f58f1d51b`
- replacement chain_head_root: `361b01e1ad24370b1523c8dbff43031f7b2815106ab0a23fb79d1878a4a770e4`
- `2026-09-27.json`: sha256 of the original 0de714d59f370adfa387b8ad39402ee6cbbd038552ecb89e3a27c71df92ad558; sha256 of the replacement 30b8c293bdd8281876da8a0c8f6fb934630624af55a4dbeda519cc5881dad212
- `2026-09-27.sig`: sha256 of the original 9398c7a7d300b45cbc3361daefcb50b0632ab3936e64cc17f94dd07f0feb8d28; sha256 of the replacement ace7cfac7f55195fde32f86a742f67e0f89d67e9d6d89a24ae1168c026dcd62a
- `2026-09-27.ots`: sha256 of the original dac4264d4f07faacfe79351b6a62e2beae7369e09e262661db360f3a71576527; sha256 of the replacement 8c5e7b3cc4bf37cf8aa30947c7436d4cb5053ede88e54f4e4b7106fe2748d6a5
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-28

- original chain_head_root: `98b644faf6ade476db8fb7e0a6d8fc5e8f8518c3d67f3c5dff124ed84744765f`
- replacement chain_head_root: `0af1fcd20e29189f79d2307a16a863a0970ac46c5667087cde1bb5f947de8759`
- `2026-09-28.json`: sha256 of the original b08a384a8e6c67692a0fc9d6791a2347c05d61f978dd1360b15394505e687e5f; sha256 of the replacement d69dfd31d047b15c90121678c9c49e90d2eca8a63af52417d4231ebeed83062f
- `2026-09-28.sig`: sha256 of the original b291b1723d03cdadfb1e235a0c8adb67d2ae7e40cbae67b0e015e943839b5c41; sha256 of the replacement eefcb41274be24e6cfa1cb9cf0aaaef915299e68cce3107bade43750d735fefc
- `2026-09-28.ots`: sha256 of the original 1c3f6435957a852e25963378b5136524a0fe05605f300e0e747d0c1c10f8330a; sha256 of the replacement 797b9a545f70878cf38b4d2f460402b1a5358fa474a2feb71bb306ad649cf3a4
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-09-29

- original chain_head_root: `92dd85480169603f2ac6cb242a0b55dd5832947dc53a7bbbe9d99465585cb939`
- replacement chain_head_root: `3667c8ae7c7c1ccce1bfe6a3bca5ecf50af13b1461b8494fa3ea0ec8b32b84d0`
- `2026-09-29.json`: sha256 of the original f023e974a9abec986ec563f39c772c30c4e165ee1e14eaea08b4f7006af6bad6; sha256 of the replacement cdfa56e2318d9768dadb03265993120381095693532cbe3a9596c7169dbcd1d7
- `2026-09-29.sig`: sha256 of the original d005907b8d3a22b5e4f18633263b43340d6ed0d0250d9fdf9cddfd492a102d10; sha256 of the replacement cfb59e9ed4da10f1db1debffc1c7f093b23a9613ab6b7fa4edab9672bc97a34f
- `2026-09-29.ots`: sha256 of the original ba151e9836498c0702e9a4faef6b63dba0eecddd934097584167d2c55f91d775; sha256 of the replacement 700a2e8f7f385276c359b94044937017f06a554d4c14fe665302a96b1e05be42
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-01

- original chain_head_root: `dbf2ce5348985d058104f091629a91e148b040a6351bbab0e435f158687459e1`
- replacement chain_head_root: `3174b3fb30c5014e32d2288511df2f84eb0be5c4b59e6f7a7e13c5b2eda10a4f`
- `2026-10-01.json`: sha256 of the original 6b920455a2509350d650c93d48e964b14571170bc3a38d85be7055fe6ae8a47d; sha256 of the replacement 5fb163ba200eb962ff52dd357552318590ecd20e1ed2e61b308f3e4761601e75
- `2026-10-01.sig`: sha256 of the original 8d0c0d1c000106dd98ccc0f6e06e2b4ff060f6960ec49e8ccecfb1bb08690249; sha256 of the replacement b51bb5c5dfc28115e9cdd40cef5a30ec0fccac455092590a9b6fa70cc6716bc7
- `2026-10-01.ots`: sha256 of the original d6627fbcf55188bf9b08d5921307274cea1991868b56373e4316a756e090f1b5; sha256 of the replacement a945e6ab59ab085f5bd0fd13b7e5ab56dbe053e2ecbb2f87bf7ffd7481ab0693
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-02

- original chain_head_root: `d4640c726e423baaeeb01edba4b93e48256c4961ae35a9a01f7146ca940142db`
- replacement chain_head_root: `8b5196ecf7c2a2d9b3f941ffc3447fd3b10622b6b8e43fd93816bc36f1ea041a`
- `2026-10-02.json`: sha256 of the original bb51dcd7002227591399de9548de048c049ca921a92d1503792c56f89a599fb9; sha256 of the replacement 51634d57a4b8ccfd100ea640325c8590ea96b1a73b1dabfe8fc20457b4195301
- `2026-10-02.sig`: sha256 of the original 098c8c56b4e8c86fffd0f5ce999d1c3afd634620f25e8490fad5bc4e7666cf4a; sha256 of the replacement 638e272526dd32242cfcce1470e18972fd2c9fd7ea9024f70e1a3f7f69bf0ebc
- `2026-10-02.ots`: sha256 of the original e02a5651c93d3806f52064bf84bcb346632fceb0e3b1384ca949eeeb9a688e05; sha256 of the replacement 6bd851ba562088732f8bbd2c9b636e4a67577fbc0e581983b1e50bece6b141f5
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-03

- original chain_head_root: `0001e98222f7df4b8cf0b8c9bd1b10cd0773908bbeaeb199a0d124d7a26545cb`
- replacement chain_head_root: `b2d5d0d4e179be90ba3c6c063ea9b2d3cc503db7485cde30fd4947ade4f595e3`
- `2026-10-03.json`: sha256 of the original 6f6ce8a435abc05bcdb7049f3d06bc25062f9ae1842df9d3eccca4f42f9ed266; sha256 of the replacement 0f80ceec80800782ac3c5111745e3b10998736aeb39169ab9c4ba9811dcab136
- `2026-10-03.sig`: sha256 of the original 43e0141e4917aebc4c8c1c7de1c6bd7119bd4f5bb182eabbbc13a942f0932019; sha256 of the replacement 329f2d0273638cc68f15c2163ac8cb99b116f0b78f2e3a443af6e0a123c6adea
- `2026-10-03.ots`: sha256 of the original 168c18a652968c06dbf9bc3c45e9d19b911b06735d254a6a8d581bfb705ca2a2; sha256 of the replacement 78a0155439515018f3fd9b8375dc2ff751de6e14ffe485efb2fc0123cdc56cc2
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-04

- original chain_head_root: `8069f7fd0d4833461d35c85f9c115f6328425ae8e8adbbfcdeb5369545d93863`
- replacement chain_head_root: `45f3a49a266de7ceec5cb484d5d67f99e84a9f2fc31a909c2da4e2b9ad58a196`
- `2026-10-04.json`: sha256 of the original 1849432918bfb1c8d457d9785f27437faafd4dbf85e60a5c11fc7b0ddec579cf; sha256 of the replacement 157e6bb4d5282fd4bdfcbecf060324e9c3ad53bcc712d2b7935579b97f878bbd
- `2026-10-04.sig`: sha256 of the original 6e95dffb8f7394fc4ff791d0a75ceed46ddb4b80ab3594e824d97a3de81591cc; sha256 of the replacement afb913bd01b65b654ac91156aa3cc97e02291832c7701625d481299eca6b0da3
- `2026-10-04.ots`: sha256 of the original ad36d9fcb7823b54b82fabee2c203fb555a6cd1af0464ff3a50e1a6ff1bdf9cc; sha256 of the replacement 0f205488e99fc9c391d5b693714ee0b82ce2576dbc93c668e3935185f63161fc
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-05

- original chain_head_root: `e690fa6e928967bd23f83f9d3adabc22793977c98de9566db00903ba91b9097f`
- replacement: none (no replacement)
- `2026-10-05.json`: sha256 of the original 32622daf25b2026d96094330649d0d2f04511d190dcbc0ac226c0410d04f92a1; sha256 of the replacement none (no replacement)
- `2026-10-05.sig`: sha256 of the original 554ac0f0467ac48ae025d4a66cd1d801087c800bdb28a3f955311c9f36595587; sha256 of the replacement none (no replacement)
- `2026-10-05.ots`: sha256 of the original 971063d3239af09cac2793b1c51dfbb26449a21964f8954fa426ac4f4218d197; sha256 of the replacement none (no replacement)

### billing-anchors/2026/2026-10-09

- original chain_head_root: `fb232d3b1895f4e0b95c73ef7c484af8b252ba7d92b72021db04d57dddda5fbc`
- replacement chain_head_root: `cde1c905ff1cd93a88923625306901a5536f802de48458ff93b29d541eff3a7e`
- `2026-10-09.json`: sha256 of the original 16ff701c38989af466a32bba18834520b7dcf576ba4a5375c8867dae087e31f9; sha256 of the replacement 46e39e5955b0fced529039c4932714ab8768b5915ac4262737d0650336e719d8
- `2026-10-09.sig`: sha256 of the original 67e9251e03a2fbbf7309d750b9e763b360a2e4fa24017970d402b6ef46592b3a; sha256 of the replacement 1407b0bd8f956de33a739158b3c33c2db8f5e1b21ba137fb7c40e576717dc14e
- `2026-10-09.ots`: sha256 of the original d23773cd9d3e5e9d7a4b47d37e81c1460d0b8d90561465b2bd51ff67e00d9470; sha256 of the replacement 036c2c2c2a8f3bda1282a1235162bd4b5b8cbd85dca283bb8458047b6a438a9c
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-11

- original chain_head_root: `3873d5488c2d112a9e543dc875f2b109b2bd505b87d0e749ee91ab37d2d59762`
- replacement chain_head_root: `3feeeb68b6441896f9485370cbda2b352a47771c408510c94cdd7b96303b12b8`
- `2026-10-11.json`: sha256 of the original 2ee9a14a47685d73e2ee9ca4605e5435c678193b826229d1e6fab77d2aeca0c6; sha256 of the replacement 1653d815f8b0c7cbb2a3fadd2e9d08e72ea5796bd9b134b93434ae0da71b160d
- `2026-10-11.sig`: sha256 of the original 3ff1b61c1cd1c31cfbac9bd856f44082e533e5c24dce179fdeb5b620226542c0; sha256 of the replacement 6c6f42da5a0c6cb9fe0366d283852ffa9b017f3904c0de3d2c198a5f59c01e16
- `2026-10-11.ots`: sha256 of the original cb11fe617b37879fdfb5e868242dff88fd4e0873a24e797fd511c0f826d40856; sha256 of the replacement f99bd1c1fb0233e8c2236d25633a88ef4e2dc3b52a77713f4e8e659483634357
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-13

- original chain_head_root: `bab3803ca8ea6420d9a25776b2cf04bb0c2146b6c2262d1df8471f2d341331d4`
- replacement chain_head_root: `a9d639aab159fbf2733fe0d7538b97dd81a301f744814dd8157e2e5f20c4a664`
- `2026-10-13.json`: sha256 of the original d515e209e6d60bf5d78ab96104a5d620463163153e6c22cf930b79273b559a17; sha256 of the replacement 8d48aa66e7f0e8605e119a9fcef4ede39962eaecd5d1d0ad3c2a13e9d939fb02
- `2026-10-13.sig`: sha256 of the original 0cd3c5c52f165388cf2a47afdf5dac3026ca5ab85d02ca0ab2ebf6f16a98fff3; sha256 of the replacement 1594e74ce74e0768fbc1e3b8e23c753d40d5d9e8ee7672b9bf488ad12cf70d49
- `2026-10-13.ots`: sha256 of the original b1e9bc892a309c3b9e63ecb4b3c03c3b7f61312207a7863344187bce66e6fdba; sha256 of the replacement bd991212d23f265985a945aae345d0e471f8c0d111d5216309090be7a4e85266
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-14

- original chain_head_root: `fba92972f3810cf2556b1a8bd8b67ad6c2d89198a203ef1415b88fbcb32fadb7`
- replacement chain_head_root: `83516f6c1160be974706d672ddc832b094aaf0664d5c139d1c87bef436c93f83`
- `2026-10-14.json`: sha256 of the original 4a78a452b9e017c479d76208917194a52dc49cb60b6047d15704e91cf0171f40; sha256 of the replacement 5c041f60d0ec5cbe937db794d6305e15e666208c40f82f1f605abb1cc6c83a97
- `2026-10-14.sig`: sha256 of the original b942b1372d6ce141db8f1668dc652c5ca74d6c388021993cf5ccdc7208b6e691; sha256 of the replacement a2ce8c423a3cbd3c294830108dea11cc5038e6b55ac1055b65c9254fc22eb7d3
- `2026-10-14.ots`: sha256 of the original 4cd74869da6dffb1bd4b608fa575c777edd75f863e105f25c48ea8132a599769; sha256 of the replacement 4041f75faba984f83ae822d8865d2992171053c0196bac39f0c781c81076962e
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z

### billing-anchors/2026/2026-10-15

- original chain_head_root: `f3d4a263f1b969c06c6780164dcc9f33790177b61cdd88d6f34e54c6a9359af3`
- replacement chain_head_root: `e2de72fd5c536fa0afc74c9619b8dcf78a62e79198d1b3a372404da10c22b55f`
- `2026-10-15.json`: sha256 of the original b01b048fa486628266e4dfb5073e5550c38313f468122a01582130c31a534db2; sha256 of the replacement e667fc7ca8e5d18e6d3c9f3745d53564d1e64df3f8c00999e69327b7a1cc9adf
- `2026-10-15.sig`: sha256 of the original 4ad38ce3c549ee29c61e745d2eb5a1606e80cdc7ccc5683762616c1739b686e1; sha256 of the replacement 9eb91581a3116b51c6623657d2eff5ea8576d34555073e53a8e404cf356d590c
- `2026-10-15.ots`: sha256 of the original 359d219ef4cd0c427283bc4e2ff9467619b3ad2dd5f9b7638809aa295ad79b4d; sha256 of the replacement f39ee4eb884274c85e7229de688304e07fbd91f7f3d14f2b334a5b911bbc9716
- replacement `.ots`: shows existence of the replacement root no later than the time of Bitcoin block 978307 (earliest attestation of 2), 2026-12-01T08:52:09.000Z
