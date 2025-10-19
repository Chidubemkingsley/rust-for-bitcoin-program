# 🪙 Week 1 — Bitcoin Fundamentals

# 1. Bitcoin Node Is Running In Regtest mode.
- Here I ran the command and i got the output log below.
```bash
bitcoin-cli getblockchaininfo
```

```text
{
  "chain": "regtest",
  "blocks": 0,
  "headers": 0,
  "bestblockhash": "0f9188f13cb7b2c71f2a335e3a4fc328bf5beb436012afca590b1a11466e2206",
  "bits": "207fffff",
  "target": "7fffff0000000000000000000000000000000000000000000000000000000000",
  "difficulty": 4.656542373906925e-10,
  "time": 1296688602,
  "mediantime": 1296688602,
  "verificationprogress": 2.15475630898803e-06,
  "initialblockdownload": true,
  "chainwork": "0000000000000000000000000000000000000000000000000000000000000002",
  "size_on_disk": 293,
  "pruned": false,
  "warnings": [
  ]
}
```
# 2.Generate Blocks

```bash
bitcoin-cli getnewaddress "testwallet"
```
- My bitcoin wallet address
```bash
bcrt1qemn73purc8spee0f2xp5xa6vt7m6nsjqafryvw
```
- Generate 101 blocks
```bash
bitcoin-cli -regtest --generate 101 "bcrt1qemn73purc8spee0f2xp5xa6vt7m6nsjqafryvw"
```
``bash
[
  "1e0d8abc55bb654ef039405284570088d57dc387854061780e004ea3f46aa6bf",
  "2744a85bc6bde701241686e83c173249d9e74f1fe3cbcf3e100061ca570775b7",
  "5f777d15dacfa77a888c2ed96b3ca265cc580913837a6861fa2f36aa42e7d519",
  "5446c8fae00dea377776ade44059879d473937cae919f06706250a6116070680",
  "17807992a11ca4d8ddabaeffb073b1b905673726d97a7c6e8315946d595df836",
  "33838028cbe9f3bfbb60f53b43797c3ec13a55eba939d9e2ac4d4e36186bd274",
  "2b92b81a7528971d4ea6c2805dc0bbc7e84d2123e9dd2f1848a672a480829890",
  "470a855b50f401570d970f919cd454bff88d514a4615784ab0d055ffb9be888c",
  "65a7e579fcda22e3adf2576db319bf8b6c125e5a9e3f103577683ab511de4f18",
  "27357ffa6345b4d7241129711e0280822641f5a009a9e84ee4bd78332ff354c1",
  "3b81183ed68c1cf6d316937101dd0c66a7adff3269d321ef91da0fb16839e0f8",
  "4579462acdccc7f5c56aa2be90bd4c38c2a859cec93214d73a5f968d03f96a42",
  "785ce114368cd8958345cae050aad5c21d774b0973c860e343cc162a5f2c54e8",
  "072001cd434a4835a360c3ef06eac95616cd34e955d47ea3bf334b477ca3fcb1",
  "06d6e243173cf1d0b4d2a197d4dde5033067c55925888100340e0ca623f186e3",
  "3ca5835990b9aa949025d833841fd963d91b8315e65e8168c1f7cfe4821d5c19",
  "45449cbaa9505202a296df9e47654da979beed8ff271ff57c92ebc797a2c5e5b",
  "6cf3d0d8b2f34e7e0e16edacb268184b2e14bb9f3c3d5b524770911beb613c09",
  "78b7d52c41f71572a8c7a417604edf46f6a7bff4e1973875f705fb4414d51590",
  "281d00133e82b36f4569d5765accff96c37d29ee999919e6468a05eb6b7db3f4",
  "315874787419b2c7a81380965c0ba08fcaa3bf0742801f795bd7107701f5819c",
  "616a73d83196ed25e0fb864821abb6dcf459138c6fd07706380ce423c24ce388",
  "14560aa726e33bb5e58530c448f11e63ef1949244f812706c4e10ff2fea0b50d",
  "669b4cfa5c02e2a8ad098521c61a3302cfbf82f46744372e21ed0f8a52cbb104",
  "320dfb1140e77de55974243fa88ca10789d7eaced3d628d590d082afe1e412ca",
  "56b51277ff99e2d499139d1108feebe3a2a1bb40fb45615366591242dd9db5a3",
  "0e0a0172f2427907d29041b4c08e6f5cfbf87d66903632d141ccdd5f36e54282",
  "5790637d751f92f466b00e67c02e32624f59343e21f3820656fb0ff1984d9efd",
  "6a04da136ebe5560f461bf736c2b4b2124d7fedcd6a7cc5f101a45e0113f2e2b",
  "7441b17c7ca2e688af6466e70aa55d8cf0d6dfff32cf6a3abe8a72ed6f2b8408",
  "48b60f286b77cb098d799b373d6e805324541c407859118d801268e4955b63d0",
  "27f4551577d3635096bfb0e6a684e6a593f6fa2eff02de3725ba82714baa97a5",
  "529b0e86059489a5ba9c84e7afcaf971723f4fd9818cdf224d89fbf0dd1bb77e",
  "56848fa9ad418193945513f82f86f7d90eaafb3c323d31854ccfa18de9ca5c62",
  "762b0f406eb72d3ebbb073d0e94a1ad3949afe63c9b971673d5f45d435a76b73",
  "45bf02f1d59dbbe56dd7bb99b94703ef9a7f0336170a45a823da80282730e63c",
  "2fba53cbc952471e618f4edceae2e601fd03dc1e6b1dbf753d68326989ac458f",
  "3e588bf6d9b51037f6059244c246702253c9f9754c458b54673632b866e9575d",
  "188bb0e7d5c612596324980368bd60837d4e4e860693291067dff7c97ee80e19",
  "09e750aa85ef5e66b1efa9fface1c67fec2dc615085e3eeddf6c52ba8138536e",
  "1742909fc09b116ab98526013ec2cf84cde329be2460fbd0da9f5966658c9ce7",
  "56cd4eb7fa64b1451e32743d42af3a4ec4a5497c2e04b0cb945a2af4c139b4c8",
  "1940455a4250631c72d695cd7a2191bfbb951d667292fce808870d9bcfb01ec2",
  "29e56be4f72b47e1e2c0ce2fe63413c5ca3c1f9603d88553c6a38f743c259e1d",
  "169917947d9f7387564e297ae38381b77fae92d86e9ffa6c30757f8119f26a10",
  "30f73cb931c4cbc32149d893217d8853f9ccf28eb647a7811e4edecb85b0aa4c",
  "52c2b5511b91c4bd35ecd6f40472fcfe8a4d17d843f739bf5810208334db667f",
  "190c03b185c7a53d99b3e127304fc17f801877af92c4203fb3368392249a254f",
  "48b608ea1922e0510418d2f072e86e6b0f4198debeed91614531ca3a989f6e50",
  "126e394cf3e92d4a5dc29527d8485e64f23745d56177dba01065fa7d8dc41f4c",
  "49e8b4ecca68cc6f100f2ec17c012d7dd0d3bd8aa52ea3a6717b92fe3ad947cb",
  "4da2b394ee4c78cc6e7ba971c679b1871dde4010c6e477094ac0c8f8af0ffb74",
  "3f54dfeb0149361226200b9a66fbafafef29ef1be0e8ef0c7b0957944943e843",
  "05ff7da406b31f776b9da9a35d7b2bf37549e5e8834230b0236f640d2299b638",
  "397ae11de193e9b2a94ad6241de4d890e5788bc241f12aed39c26f8b3681fc0c",
  "17afa0e824477c9138425a61304709b62b8ee07f1085a356e63dfe2dc02a31d3",
  "72cb5e067b788db69cb33a7816b37032eb4583db1a38cc11e2c0b86ddc321a35",
  "47923161105b349f06cd8916abaeea2ec43e0b81562f75a317f5a041a8908738",
  "5b72dffbc706be456ede3bd70020f5fe5752d1a539f9223d24d8a79adb6a09d7",
  "1dda3fd5a8debd0090a01bd8ecbeb16b3df1bf71c1d115e43cd66de4e0fd934c",
  "39fbe9d64295a0a61fe8df3f41ed2b55cbe15e3a9b6083f67b9b79f0bdb3dbc5",
  "25a29d1e02aac01da23e196326175c47fc83d23fdd734e5819d41f5bc1632c32",
  "603d690731dcbafcb6a6b95ff792699723b048fc875b575c520acc52ff03568c",
  "1681df95292c0131666c191744e313558f988009cd0bde1d4820a564d0675db0",
  "7ca21850b7aae11b005edf125b0c2f96deda79d3c125ef58495a0b7b71b94f32",
  "141dfc3488b0e128113f885cd067d154ea2e1ff51908ce207ff2492063b2cd5b",
  "5db55c329e3ae73878cd4612a18540b07eff77886e66b0e617b4ea0e2a7c1ac0",
  "09bb27284a0d2038eb51557a0f0cae304eff55e93e4fe9a794553e0be73eecc4",
  "19a4af8c4ac39f480926b520cf3f2d8c5f7797ef2d8e2107c6c6396d9e198d61",
  "2462f858f2d190aa94346567563dec7909dff42c902bdfaf7e3a2b5c71faf806",
  "3a6cf8d5ff67f2593cb71de55a69092836e888e307cca32ffd1b2062c3235db2",
  "46618e0db6376b0a5a4840c5bc1b936afa6a53c8908ccf5b9e558312812ec40b",
  "635a7a120003f3a85fd8a9af18c8ce63f11d4c4a2f19e75b830ecaf5cf259ea7",
  "7ea2a5a81c6c63b5e12211db099a834b59953fc184b8112850bc9610905a2bb5",
  "37e7015860713b7b32aadd4318ada68274a1f4cb5ac6d008552023fb3e23c0ad",
  "19e7eca84b8b80a3c7f0d0c2a0659a8435a9cd22b2164bca1d8caa0c8c6216d6",
  "5d9f72479530ab2cb9c5b69a50e46cb0c363d95e48cb0f837112d7d8273b175b",
  "604d56cc4afb06344e5dcbee7044ed2948dfa8f40f31965ac12ffebbbc9aad2e",
  "4db014559586dfd1660328fd3887cced149b58043dc2b426a4594d67879065a4",
  "6ec8310bfeeb0c782b6c65046d2aa67ec536ddaeff2edab8b16f19a0210e27bf",
  "7610a057c8fefd0c690ca68bf83987334ac44acecfa66307f608184667075bce",
  "4e9247cc3dd7677843671a5db61a9798aa27f6ea594a43783076e5be82c79473",
  "770fb1805bddfd31e7a174177218ccf33957c7da82b047ff32aae2b71185eb7d",
  "085eb1fbb9daaa51d11fe307cbefbaa144a6b21ff7f0f083ea4975dd38c1c217",
  "5c84c0408d7297d4dc6559eae661763ef560e0446f89258413b1beaa26560597",
  "4455ddbfc413664174d09cdb9932ccc6c0c12acc591997e551b1f2708137cf50",
  "30f4b13ce8e511f5918e659dee14160d1f6434689899220be324ebee42639b67",
  "2708295bcf3031d41cb3152b097d16a0fe9e55575c67d57ccc650a44901e187f",
  "65964a9159a3a85bbdaf084f5819acff72f24a145659af02833ddde5221aa0d7",
  "39eb56b777a93b94e402d2d86d404c62af407f3d57128dd6940b6d375be6e920",
  "3a73ad77ddfdf8d8334e4103cf2afd5e6f7a3705205f333af1d3c5aff8b801ea",
  "5b308247c8788c8f730bffac2ddcc001e8bd25a974b5adbe56c93befe3ba672a",
  "102ec7c11c9efe916a7716dc409d176dd167a49c53b6faa5696f82b595342b3a",
  "594c3ea76e148009bde0fbb04a173ffa281abb39226f0b802dff472ba45ce227",
  "7d316bdd440bf3012c519915cb7aa289ceeb13467f905026c785a4c1f9917797",
  "2b1b52ef7222bb1ab7c2e21cffdeaf99bc0c15afa8bbcff418dfe480f8c074be",
  "66969380e8b734121ede47d84a2430665ea4623076e4a51673059824eed4d307",
  "3c756dc9912ba43e341f95c57de6a6febf1ecf0e50fcf4fd67558a1c80f26fbb",
  "65d0f9b214a03998a7cf012036c4c4a99e4b9fcef42563cf6f433d7f93a35d90",
  "3dd35bea33b3897e1e665fcf3d62cba6e71232de1c92f6d76c56932cc97e2276",
  "7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658"
]
```
- Verify the new block height with getblockcount
```bash
bitcoin-cli -regtest getblockcount
```
```text
202
```
# 3. Exploring the blockchain/Inspecting the chain

```bash
bitcoin-cli -regtest getbestblockhash
```
- Output
```text
7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658
```

```bash
bitcoin-cli -regtest getbestblockhash
7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658
```

- Output

```text
{
  "hash": "7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658",
  "confirmations": 1,
  "height": 202,
  "version": 805306368,
  "versionHex": "30000000",
  "merkleroot": "6433c2fdce91f9cbf5870e4cf8c3ec445c86cb000709762b1c41e97906d38ae5",
  "time": 1760778916,
  "mediantime": 1760778915,
  "nonce": 0,
  "bits": "207fffff",
  "target": "7fffff0000000000000000000000000000000000000000000000000000000000",
  "difficulty": 4.656542373906925e-10,
  "chainwork": "0000000000000000000000000000000000000000000000000000000000000196",
  "nTx": 1,
  "previousblockhash": "3dd35bea33b3897e1e665fcf3d62cba6e71232de1c92f6d76c56932cc97e2276",
  "strippedsize": 214,
  "size": 250,
  "weight": 892,
  "tx": [
    "6433c2fdce91f9cbf5870e4cf8c3ec445c86cb000709762b1c41e97906d38ae5"
  ]
}
```

```bash
bitcoin-cli -regtest getblockheader 7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658```
- Output

```text
{
  "hash": "7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658",
  "confirmations": 1,
  "height": 202,
  "version": 805306368,
  "versionHex": "30000000",
  "merkleroot": "6433c2fdce91f9cbf5870e4cf8c3ec445c86cb000709762b1c41e97906d38ae5",
  "time": 1760778916,
  "mediantime": 1760778915,
  "nonce": 0,
  "bits": "207fffff",
  "target": "7fffff0000000000000000000000000000000000000000000000000000000000",
  "difficulty": 4.656542373906925e-10,
  "chainwork": "0000000000000000000000000000000000000000000000000000000000000196",
  "nTx": 1,
  "previousblockhash": "3dd35bea33b3897e1e665fcf3d62cba6e71232de1c92f6d76c56932cc97e2276"
}
```

# 4. Work with wallet / Generating few new addresses and Listing them

```bash
bitcoin-cli -regtest createwallet "testwallet"
```
- Output
```text
bcrt1qemn73purc8spee0f2xp5xa6vt7m6nsjqafryvw
```
- Generate few addresses and list them

- firstwallet

```text
bcrt1qnccm0z03egkvwcp0arem7p0v29mvu0q5geg7aw
```

- secondwallet

```text
bcrt1qqqw64k78kz79hewxcngej22k25zesz3eax9t6c
```

- thirdwallet

```text
bcrt1q3cr44yf3z5k3qrjxdm60aaj638dlhmttsz9mg5
```

- fourthwallet

```text
bcrt1qcazkkz8suu2ad5gnddlmmwx7rl4gxs0uyk686y
```

- fifthwallet

```text
bcrt1qutnuhe0v7hry2y5ucpat0p6r39apxe3aqqsazj
```

- sixthwallet

```text
bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8
```

# 5.Send and track transaction

- Send test coin to a new address .

```bash
bitcoin-cli -regtest -named sendtoaddress bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8 amount=20.0 fee_rate=2
```

```text
11fde4dee191bfc82e0aab5910fe9590f43b6b7f8c40d7dc7c1bdc620f6727c6
```
- Retrieve the transaction

```bash
bitcoin-cli -regtest gettransaction 11fde4dee191bfc82e0aab5910fe9590f43b6b7f8c40d7dc7c1bdc620f6727c 
```

- Output

```text
{
  "amount": 0.00000000,
    "fee": -0.00000282,
      "confirmations": 0,
        "trusted": true,
          "txid": "11fde4dee191bfc82e0aab5910fe9590f43b6b7f8c40d7dc7c1bdc620f6727c6",
            "wtxid": "da98ccfa842ef409c1e65f48b396451cef0b68171967d07188fb3a93fd3ea126",
              "walletconflicts": [
                ],
                  "mempoolconflicts": [
                    ],
                      "time": 1760785784,
                        "timereceived": 1760785784,
                          "bip125-replaceable": "yes",
                            "details": [
                                {
                                      "address": "bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8",
                                            "category": "send",
                                                  "amount": -20.00000000,
                                                        "label": "",
                                                              "vout": 1,
                                                                    "fee": -0.00000282,
                                                                          "abandoned": false
                                                                              },
                                                                                  {
                                                                                        "address": "bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8",
                                                                                              "parent_descs": [
                                                                                                      "wpkh([252baf91/84h/1h/0h]tpubDDPZvDrZwTRiQVK6GEkFtoKFhuaJ1bPFvkGwRkZRiLAB7ckHuZa4QFFdCmVKTS7e3hqcicfMajEo599yB7M4cWP7pgNHNDLgeYFTJgXheXH/0/*)#nlgp38m8"
                                                                                                            ],
                                                                                                                  "category": "receive",
                                                                                                                        "amount": 20.00000000,
                                                                                                                              "label": "",
                                                                                                                                    "vout": 1,
                                                                                                                                          "abandoned": false
                                                                                                                                              }
                                                                                                                                                ],
                                                                                                                                                  "hex": "020000000001017cbae4854eaf937b90d4991b51cd5c7e46c643886f65cf6a385a1b51d8d4bbe70000000000fdffffff02e65cd0b200000000160014ecb88313592ed634f62e4c5b06ca715a0ca70ef10094357700000000160014074fd5343427f9a14d6840ec8813e3a8ea6401f10247304402206da04e8d6431bf95be4c3b3abac2102dd4d4ab7778b193f33442321d85fc256e02206145e7e32b6edcbad1bb8193c30d57e63b61831004209186ac65cb1d5783dfa8012102907b1efc2027d774e3834d87b53fe379c1986e013d563820586a92036d39f07eca000000",
                                                                                                                                                    "lastprocessedblock": {
                                                                                                                                                        "hash": "7a6fefd99aa64c6180b6deb010b8f934f1103d85f85036b009ef75141098c658",
                                                                                                                                                            "height": 202
                                                                                                                                                              }
                                                                                                                                                    

}
```

# 6. Inspect UTXOS. Use listunspent to view my spendable outputs

```bash
bitcoin-cli -regtest listunspent
```

- Output

```text
```

# 7.Fetch a transaction with getransaction

```bash
bitcoin-cli -regtest getrawtransaction 11fde4dee191bfc82e0aab5910fe9590f43b6b7f8c40d7dc7c1bdc620f6727c6 true
```

- Output

```text
{
  "txid": "11fde4dee191bfc82e0aab5910fe9590f43b6b7f8c40d7dc7c1bdc620f6727c6",
    "hash": "da98ccfa842ef409c1e65f48b396451cef0b68171967d07188fb3a93fd3ea126",
      "version": 2,
        "size": 222,
          "vsize": 141,
            "weight": 561,
              "locktime": 202,
                "vin": [
                    {
                          "txid": "e7bbd4d8511b5a386acf656f8843c6467e5ccd511b99d4907b93af4e85e4ba7c",
                                "vout": 0,
                                      "scriptSig": {
                                              "asm": "",
                                                      "hex": ""
                                                            },
                                                                  "txinwitness": [
                                                                          "304402206da04e8d6431bf95be4c3b3abac2102dd4d4ab7778b193f33442321d85fc256e02206145e7e32b6edcbad1bb8193c30d57e63b61831004209186ac65cb1d5783dfa801",
                                                                                  "02907b1efc2027d774e3834d87b53fe379c1986e013d563820586a92036d39f07e"
                                                                                        ],
                                                                                              "sequence": 4294967293
                                                                                                  }
                                                                                                    ],
                                                                                                      "vout": [
                                                                                                          {
                                                                                                                "value": 29.99999718,
                                                                                                                      "n": 0,
                                                                                                                            "scriptPubKey": {
                                                                                                                                    "asm": "0 ecb88313592ed634f62e4c5b06ca715a0ca70ef1",
                                                                                                                                            "desc": "addr(bcrt1qajugxy6e9mtrfa3wf3dsdjn3tgx2wrh3cu8ypd)#cuex9par",
                                                                                                                                                    "hex": "0014ecb88313592ed634f62e4c5b06ca715a0ca70ef1",
                                                                                                                                                            "address": "bcrt1qajugxy6e9mtrfa3wf3dsdjn3tgx2wrh3cu8ypd",
                                                                                                                                                                    "type": "witness_v0_keyhash"
                                                                                                                                                                          }
                                                                                                                                                                              },
                                                                                                                                                                                  {
                                                                                                                                                                                        "value": 20.00000000,
                                                                                                                                                                                              "n": 1,
                                                                                                                                                                                                    "scriptPubKey": {
                                                                                                                                                                                                            "asm": "0 074fd5343427f9a14d6840ec8813e3a8ea6401f1",
                                                                                                                                                                                                                    "desc": "addr(bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8)#ptr8x8hd",
                                                                                                                                                                                                                            "hex": "0014074fd5343427f9a14d6840ec8813e3a8ea6401f1",
                                                                                                                                                                                                                                    "address": "bcrt1qqa8a2dp5ylu6zntggrkgsylr4r4xgq03u4wmw8",
                                                                                                                                                                                                                                            "type": "witness_v0_keyhash"
                                                                                                                                                                                                                                                  }
                                                                                                                                                                                                                                                      }
                                                                                                                                                                                                                                                        ],
                                                                                                                                                                                                                                                          "hex": "020000000001017cbae4854eaf937b90d4991b51cd5c7e46c643886f65cf6a385a1b51d8d4bbe70000000000fdffffff02e65cd0b200000000160014ecb88313592ed634f62e4c5b06ca715a0ca70ef10094357700000000160014074fd5343427f9a14d6840ec8813e3a8ea6401f10247304402206da04e8d6431bf95be4c3b3abac2102dd4d4ab7778b193f33442321d85fc256e02206145e7e32b6edcbad1bb8193c30d57e63b61831004209186ac65cb1d5783dfa8012102907b1efc2027d774e3834d87b53fe379c1986e013d563820586a92036d39f07eca000000"
                                                                                                                                                                                                                                                          }
```
# 8. Simulate a payment flow.

- Create two wallets: Sender And Receiver

```bash
```

- Sender wallet

```text
```
- Receiver wallet

```text
```

- Send BTC one to another and confirm the transaction by mining a block

```bash
```

- Output

```text
```
