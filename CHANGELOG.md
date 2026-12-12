# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.0](https://github.com/smailliwniloc/mikro-orm-markdown/compare/v2.3.0...v3.0.0) (2026-12-12)


### ⚠ BREAKING CHANGES

* the minimum supported Node.js version is now 22.17.0

### Added

* add --description option and Nullable column ([299d0c1](https://github.com/smailliwniloc/mikro-orm-markdown/commit/299d0c15b4494cd62422b50f8d95fe5db15180e8))
* add a GitHub Pages showcase website ([#115](https://github.com/smailliwniloc/mikro-orm-markdown/issues/115)) ([6f78bea](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6f78bea483d220626036c523204af750565781c7))
* add cli ([6b65ed9](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6b65ed93676d5920070a85f8d6fb49035f48e465))
* add excludeColumns option to omit columns from generated output ([#142](https://github.com/smailliwniloc/mikro-orm-markdown/issues/142)) ([e635874](https://github.com/smailliwniloc/mikro-orm-markdown/commit/e63587430b2684dabc91878d612272cc1377cc81)), closes [#134](https://github.com/smailliwniloc/mikro-orm-markdown/issues/134)
* add Mermaid rendering options (layout and theme) ([6821cf5](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6821cf5f1a8b4b20a62ad51f88bb3298701cb540))
* add namespace TOC and declutter mermaid columns ([bc47140](https://github.com/smailliwniloc/mikro-orm-markdown/commit/bc471402068c9b078ec95aa7ce91cf5f11913538))
* assemble markdown document ([b4a16db](https://github.com/smailliwniloc/mikro-orm-markdown/commit/b4a16db24051d21ec4c7cd52435adc9e8a59f550))
* auto-derive JSDoc source paths, add [@at](https://github.com/at)LeastOne, clean up API ([a2b6d9a](https://github.com/smailliwniloc/mikro-orm-markdown/commit/a2b6d9afa432d408f3969392bf94b1085ff92bec))
* auto-use TsMorphMetadataProvider so type-omitted entities work ([5b2c7bf](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5b2c7bfd23aeeb1d3d350cf51f695104a0a3fd8c))
* bind JSDoc from exported schema declarations ([#113](https://github.com/smailliwniloc/mikro-orm-markdown/issues/113)) ([4eacb81](https://github.com/smailliwniloc/mikro-orm-markdown/commit/4eacb8118c7d729b021535275ddbd2ebb7f1a35f))
* default preferTs for .ts configs and add pack smoke coverage ([a8ebcc9](https://github.com/smailliwniloc/mikro-orm-markdown/commit/a8ebcc9c745658f6bdb2f8a3fc430664009278b8))
* explain how to fix a js config that imports ts entity files ([#181](https://github.com/smailliwniloc/mikro-orm-markdown/issues/181)) ([2bf5cf7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/2bf5cf7b96e2d180b9d07dc363256e75c14a277a)), closes [#178](https://github.com/smailliwniloc/mikro-orm-markdown/issues/178)
* fall back to the table comment for entity descriptions ([#143](https://github.com/smailliwniloc/mikro-orm-markdown/issues/143)) ([1dae9a4](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1dae9a4f136335aeda05e6c3af1c588f22cc304a)), closes [#135](https://github.com/smailliwniloc/mikro-orm-markdown/issues/135)
* load entity metadata ([83d4326](https://github.com/smailliwniloc/mikro-orm-markdown/commit/83d432615a5265741c771410ad67c8f6a8096dea))
* normalize column types to a fixed set of generic words ([#185](https://github.com/smailliwniloc/mikro-orm-markdown/issues/185)) ([eec1290](https://github.com/smailliwniloc/mikro-orm-markdown/commit/eec1290dc72f1c8320b00f0685b67426b72ab287)), closes [#165](https://github.com/smailliwniloc/mikro-orm-markdown/issues/165)
* parse jsdoc descriptions and tags ([d89f258](https://github.com/smailliwniloc/mikro-orm-markdown/commit/d89f258fc70f30c9eb871a9019912eefeb3df5a6))
* read property JSDoc from schema object literals for name-only schemas ([#123](https://github.com/smailliwniloc/mikro-orm-markdown/issues/123)) ([ae6d0ab](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ae6d0abbf8d0cfdb85cfd0e8da045497ca935f3c))
* remove STI extends edges from ERD diagram ([367c09c](https://github.com/smailliwniloc/mikro-orm-markdown/commit/367c09cddda8bcc92f6c97352b74fc861634d378))
* render long guidance warnings as structured sections in the CLI ([1f51f67](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1f51f67a54cb58775d1ec2374e24bd40d28319e5))
* render long guidance warnings as structured sections in the CLI ([923eb39](https://github.com/smailliwniloc/mikro-orm-markdown/commit/923eb39449a0ff409005f66681710f752c77e8d4)), closes [#18](https://github.com/smailliwniloc/mikro-orm-markdown/issues/18)
* render mermaid erd ([43137d8](https://github.com/smailliwniloc/mikro-orm-markdown/commit/43137d8e7bdba2aa24789705c6da80b9e96d5588))
* render schema-defined entities and warn about their unread JSDoc ([9000f03](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9000f0394b838f320c0cb2f11aae0d69539ec222))
* render schema-defined entities and warn about their unread JSDoc ([341806e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/341806e015bd06aa13a7935dbb0173d7a6b5c197)), closes [#106](https://github.com/smailliwniloc/mikro-orm-markdown/issues/106) [#107](https://github.com/smailliwniloc/mikro-orm-markdown/issues/107)
* render structured guidance errors as sections in the CLI ([1f8ee09](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1f8ee094227ab47d8060db0954ae37bb968720a1)), closes [#18](https://github.com/smailliwniloc/mikro-orm-markdown/issues/18)
* show column types as declared in the Mermaid ERD ([#193](https://github.com/smailliwniloc/mikro-orm-markdown/issues/193)) ([5a2d1b9](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5a2d1b9974ec8232fb265e6018cf82fbcc96a82e))
* show STI child discriminator value in the Extends note ([3b0f33a](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3b0f33a499949ee363c6e3958fc66f3026f1ef06))
* show the actual DB table name in each entity section ([7952dc2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7952dc220f810fd0decb478da8080e56405ce681))
* showcase schema-declaration JSDoc binding in the website ([#119](https://github.com/smailliwniloc/mikro-orm-markdown/issues/119)) ([98982e3](https://github.com/smailliwniloc/mikro-orm-markdown/commit/98982e35f05dcb934a1c2d92a3acf568b08bd1f8)), closes [#114](https://github.com/smailliwniloc/mikro-orm-markdown/issues/114)
* showcase schema-entity column descriptions via comment ([#120](https://github.com/smailliwniloc/mikro-orm-markdown/issues/120)) ([e580803](https://github.com/smailliwniloc/mikro-orm-markdown/commit/e580803222dd72473d8999e2067b34327ad0f331)), closes [#114](https://github.com/smailliwniloc/mikro-orm-markdown/issues/114)
* support MikroORM v7 alongside v6 ([1509f70](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1509f705102d6494adeaae5b6ab70ab145631900))
* support MikroORM v7 alongside v6 ([78ecbcb](https://github.com/smailliwniloc/mikro-orm-markdown/commit/78ecbcbb31696b045e218f3b2efa0491c42d3a68))
* surface @Enum allowed values in the column description ([96bd811](https://github.com/smailliwniloc/mikro-orm-markdown/commit/96bd8118b97d06121f27f216183b0acf26d4112d))
* visualize mikro-orm specific concepts ([69279f1](https://github.com/smailliwniloc/mikro-orm-markdown/commit/69279f112462b237690867fb733f869bb713c63e))
* **website:** replace the showcase with an EN/KO docs site ([#153](https://github.com/smailliwniloc/mikro-orm-markdown/issues/153)) ([b36e627](https://github.com/smailliwniloc/mikro-orm-markdown/commit/b36e627f8a3582ecf87470f66a5ae4d001998f68))


### Fixed

* address code review findings ([4d1aba7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/4d1aba77f23cf9d6edd64d093dbb198864f1c322))
* apply ts-morph provider in api ([11336cf](https://github.com/smailliwniloc/mikro-orm-markdown/commit/11336cfc397c498bdd6ad343d053374117b579f5))
* avoid database connection for metadata loading ([76cdc35](https://github.com/smailliwniloc/mikro-orm-markdown/commit/76cdc3509d08fd515ec6137d633ea3ace3fdfddf))
* bind JSDoc to source declarations ([bc8b17b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/bc8b17bf258985a43b3e6347a13122151f62d23e))
* bind JSDoc to source declarations ([0d277d3](https://github.com/smailliwniloc/mikro-orm-markdown/commit/0d277d391f96d93f8f3c0501cbfbd66f48e0e728)), closes [#46](https://github.com/smailliwniloc/mikro-orm-markdown/issues/46)
* clarify discovery error for reflection-based entities ([55e34b5](https://github.com/smailliwniloc/mikro-orm-markdown/commit/55e34b5505f4bfaa3a11dc0100efb5d486b59da1))
* classify non-abstract STI roots by absence of `extends` ([9b8e3ac](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9b8e3acefd756b30102fe79df13b3570190f87f2))
* clean up cli option handling ([fedb565](https://github.com/smailliwniloc/mikro-orm-markdown/commit/fedb56536305ee254818473843a85d7c966a3917))
* clean up cli option handling ([3637fa0](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3637fa034af4e65c5dc348eab6a634b3f33f947e))
* **cli:** clean up src option help ([766de7e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/766de7e544194ce33f2fb3d6978eecac4af4ef0d))
* coerce non-string @Formula return values to a string ([70e74b7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/70e74b743b782b4b9d07330b1a57a7f232b286c2))
* correct TOC anchors, formula rendering, and link escaping ([48ea6b9](https://github.com/smailliwniloc/mikro-orm-markdown/commit/48ea6b9b471b64611c788449ece21f8383800d80))
* detect EntitySchema entities discovered via glob/folder patterns ([0b61f45](https://github.com/smailliwniloc/mikro-orm-markdown/commit/0b61f45b9be6f79d91c1c959d632985a7f8bb04d))
* detect EntitySchema entities discovered via glob/folder patterns ([de05697](https://github.com/smailliwniloc/mikro-orm-markdown/commit/de05697936ba4f0b2393fc67572998b27102d2ca)), closes [#24](https://github.com/smailliwniloc/mikro-orm-markdown/issues/24)
* detect recursive FK type cycles ([ef28b61](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ef28b61a0fe6c27c4b5eb873056578374ba0749e))
* detect recursive FK type cycles ([2d7f553](https://github.com/smailliwniloc/mikro-orm-markdown/commit/2d7f553348747313dca84062439f1a3dfac0ceba)), closes [#45](https://github.com/smailliwniloc/mikro-orm-markdown/issues/45)
* distinguish missing and broken reflection peers ([7f0689f](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7f0689fb5110df32884e24d8e487b698fb14be03))
* distinguish missing and broken reflection peers ([17ce7ca](https://github.com/smailliwniloc/mikro-orm-markdown/commit/17ce7ca413593292ba7e542740a4f82aec75e5a8)), closes [#59](https://github.com/smailliwniloc/mikro-orm-markdown/issues/59)
* draw STI columns, relations and constraints on the owning class only ([#186](https://github.com/smailliwniloc/mikro-orm-markdown/issues/186)) ([dfabe92](https://github.com/smailliwniloc/mikro-orm-markdown/commit/dfabe926c51fd2d4f9e982c7d9d416a7c3c27d23)), closes [#144](https://github.com/smailliwniloc/mikro-orm-markdown/issues/144)
* drop FK columns that reference a [@hidden](https://github.com/hidden) entity ([00bff9a](https://github.com/smailliwniloc/mikro-orm-markdown/commit/00bff9a597d83c705ce5dcb84c15245b22787f2c))
* encode Mermaid quoted text safely ([e4ef377](https://github.com/smailliwniloc/mikro-orm-markdown/commit/e4ef37791860be16e9d736c303ef29ae064061d1))
* encode Mermaid quoted text safely ([c1a8fdf](https://github.com/smailliwniloc/mikro-orm-markdown/commit/c1a8fdfe34d5d01cf6b307ad45a7a8d2502579e7)), closes [#41](https://github.com/smailliwniloc/mikro-orm-markdown/issues/41)
* enforce the verified MikroORM major compatibility range ([46ae0d2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/46ae0d23ab34b2cce8c0b4666ef7b62498c3119f))
* enforce the verified MikroORM major compatibility range ([ab30acc](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ab30acce9b4c10434c136325b1852e84eef7dec3)), closes [#61](https://github.com/smailliwniloc/mikro-orm-markdown/issues/61)
* escape block-level and strikethrough Markdown in descriptions ([120b202](https://github.com/smailliwniloc/mikro-orm-markdown/commit/120b202599733d3fce4808c3455cd83283b96227))
* escape block-level and strikethrough Markdown in descriptions ([d55ac2b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/d55ac2bada2225c7d9b2001922e79e1d5d48ff07)), closes [#65](https://github.com/smailliwniloc/mikro-orm-markdown/issues/65)
* escape markdown and mermaid output ([221c6f2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/221c6f299c9441faf578af18ebc2865364e47600))
* escape markdown emphasis and link labels ([652de5d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/652de5d09884b80f69b1100de1f7803727b20a0e))
* escape markdown emphasis and link labels ([19a44ab](https://github.com/smailliwniloc/mikro-orm-markdown/commit/19a44ab663ddfd99d5fc2bb48513f835a27ea879))
* gate structured warning payload behind handler arity ([26358ea](https://github.com/smailliwniloc/mikro-orm-markdown/commit/26358ea35dcbc8309defb446b9b27d05453985d4)), closes [#18](https://github.com/smailliwniloc/mikro-orm-markdown/issues/18)
* guard unprotected prop.type / prop.fieldNames access ([0609b44](https://github.com/smailliwniloc/mikro-orm-markdown/commit/0609b447ef3316d488f56b9712b3f0c46abb270a))
* handle character and spaced tinyint aliases ([7b302e7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7b302e7d41e6dc8fd83d8f6887e59b76fb9584b8))
* harden cli config loading and output writes ([bd0a2ae](https://github.com/smailliwniloc/mikro-orm-markdown/commit/bd0a2aea9a287daaf6bf62b2d8d3cc16f2b65f46))
* harden metadata discovery fallback ([dd09867](https://github.com/smailliwniloc/mikro-orm-markdown/commit/dd09867953ac6ec80b433854720015c6047269aa))
* hide sti parent references for hidden entities ([3dbf7e1](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3dbf7e1bb571c9ec6486162f86c4445be98c4ba2))
* hide sti parent references for hidden entities ([cbaba6e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/cbaba6e077cb8bbb6cad24c230c6090b60c4fdb7))
* include explicit default namespace entities ([5874738](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5874738f98a7f09d908ec409153f33bb384ddcd5))
* include explicit default namespace entities ([3f008f2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3f008f23b9c7c853572804df25f4e7bf16263a65)), closes [#38](https://github.com/smailliwniloc/mikro-orm-markdown/issues/38)
* inherit STI property documentation ([ae4cb42](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ae4cb42eb4c7596a2072f932695e387cbd306b9e)), closes [#51](https://github.com/smailliwniloc/mikro-orm-markdown/issues/51)
* inherit STI property documentation in child tables ([6c8ec20](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6c8ec20d927733fc95c23804b03cbf3f5dce70f7))
* keep Mermaid identifiers collision-safe ([0565ceb](https://github.com/smailliwniloc/mikro-orm-markdown/commit/0565ceb86c488723f3f426274c8ad3f54a737055))
* keep Mermaid identifiers collision-safe ([7bedb4d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7bedb4d20b11a89e63978c0f8b4b9b6293a079e4)), closes [#49](https://github.com/smailliwniloc/mikro-orm-markdown/issues/49)
* keep non-extensible discovery errors primary ([54dbe29](https://github.com/smailliwniloc/mikro-orm-markdown/commit/54dbe2979cc347e1ac2bd6dc50d27c608564ce98)), closes [#60](https://github.com/smailliwniloc/mikro-orm-markdown/issues/60)
* let JSDoc be read from .ts sources when entities run from compiled JS ([55dcddf](https://github.com/smailliwniloc/mikro-orm-markdown/commit/55dcddfa0516ef2d099a8427e85913c782faf9ae))
* make loadJsDoc honor its "never throws" contract ([32bf19b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/32bf19b13b5fb7d4eb2d88046d8364b865c435c5))
* make one-to-one inverse participation optional ([5adc0e9](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5adc0e977b06734ac04263c60176f9a6aa6486c6))
* make one-to-one inverse participation optional ([3afddbd](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3afddbd2ec4a4fa793c7445a3f7f4828493350aa)), closes [#58](https://github.com/smailliwniloc/mikro-orm-markdown/issues/58)
* model composite one-to-one uniqueness ([957b8cb](https://github.com/smailliwniloc/mikro-orm-markdown/commit/957b8cb3f28345fe6a8477661e803344f50e688e)), closes [#53](https://github.com/smailliwniloc/mikro-orm-markdown/issues/53)
* model composite one-to-one uniqueness as one constraint ([58a8fc2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/58a8fc2493e3a9416e6bf68e2543be56711e53a7))
* name defineEntity() in the unsupported-definition error ([7e55081](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7e55081d17fbe39ec4b9001124c07e299c09e2f7))
* normalize parameterized and dialect-specific column types ([aa3fa4b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/aa3fa4ba968f2f567ecce6159f71afb8045bc2e4))
* normalize parameterized and dialect-specific column types ([67ec98d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/67ec98d8be13114d430ae3548074a0da38ae0f5b)), closes [#26](https://github.com/smailliwniloc/mikro-orm-markdown/issues/26)
* parse jsdoc on accessors and parameter properties ([5a5744a](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5a5744afbc8e3687d068f03d410184c5836cf8e8))
* parse jsdoc on accessors and parameter properties ([481d34b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/481d34bbafd038731c05009ad9d299eb4b76ed27))
* polish excludeColumns follow-ups ([#176](https://github.com/smailliwniloc/mikro-orm-markdown/issues/176)) ([1a356d3](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1a356d3092ff4671db4a0ed82e3df039100e09e3))
* preserve composite FK type alignment ([9293104](https://github.com/smailliwniloc/mikro-orm-markdown/commit/929310450f767e53bc95b4e2382e8134d62c3759))
* preserve composite FK type alignment ([e9871d3](https://github.com/smailliwniloc/mikro-orm-markdown/commit/e9871d3bfa908640a9f418cf619b3a7060bfe132)), closes [#47](https://github.com/smailliwniloc/mikro-orm-markdown/issues/47)
* preserve discovery errors during cleanup ([9c75b9e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9c75b9eb695328087cddaab02ba73a50860b9e39))
* preserve discovery errors during cleanup ([5eac75d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5eac75db4d51061db72c8ccef2897520e755a8bc)), closes [#60](https://github.com/smailliwniloc/mikro-orm-markdown/issues/60)
* preserve line breaks in multiline document descriptions ([268a75d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/268a75d249da7af48d3917596070d3891cbeaca5))
* preserve named property unique metadata ([fc62cba](https://github.com/smailliwniloc/mikro-orm-markdown/commit/fc62cbaad499a4cf78f9f7e201e5ee68bfe3f021)), closes [#57](https://github.com/smailliwniloc/mikro-orm-markdown/issues/57)
* preserve original column types in the markdown table ([2fd63b5](https://github.com/smailliwniloc/mikro-orm-markdown/commit/2fd63b568a6ad2fbb05d3d0ea0aa9b2ca6b1882c))
* preserve property-level index metadata ([bd14307](https://github.com/smailliwniloc/mikro-orm-markdown/commit/bd1430775b4030fb9067cddef999ebf89380ada2)), closes [#52](https://github.com/smailliwniloc/mikro-orm-markdown/issues/52)
* preserve property-level named index metadata ([d39e6cc](https://github.com/smailliwniloc/mikro-orm-markdown/commit/d39e6cc6219edb04cf2d6f4a0bded571283d6428))
* preserve property-level named unique metadata ([2cf8a5d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/2cf8a5d6f9ae56b8c48bae471db6f44477c32a1f))
* preserve rich jsdoc comments on parameter properties ([6edcb04](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6edcb04eae25e9eb3562a8c7ae28a69d5acb4f09))
* recommend pinning metadataProvider when schema entities trigger the TsMorph fallback ([#126](https://github.com/smailliwniloc/mikro-orm-markdown/issues/126)) ([f1b5a50](https://github.com/smailliwniloc/mikro-orm-markdown/commit/f1b5a5089dc0bf9b326b4be9f766d5c14fc919b1)), closes [#122](https://github.com/smailliwniloc/mikro-orm-markdown/issues/122)
* remove constraints for hidden FK columns ([67bb437](https://github.com/smailliwniloc/mikro-orm-markdown/commit/67bb4379a0bfa4214f218d8723e33a9f6f4b96fb)), closes [#50](https://github.com/smailliwniloc/mikro-orm-markdown/issues/50)
* remove constraints that reference hidden FK columns ([246ac3c](https://github.com/smailliwniloc/mikro-orm-markdown/commit/246ac3cf2d43952757d82d07c75097c8726dac1a))
* render expression index metadata ([447d3dc](https://github.com/smailliwniloc/mikro-orm-markdown/commit/447d3dc13ed8e5518d02a4b13bd3051254d1e622))
* render expression index metadata ([30d92db](https://github.com/smailliwniloc/mikro-orm-markdown/commit/30d92db059d3d9e4a012c522b4f6a0bbe83d34e1)), closes [#55](https://github.com/smailliwniloc/mikro-orm-markdown/issues/55)
* render object/array embedded as a single JSON column ([ea6dac7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ea6dac7bc8ee82657f835b777c3c7f2c0a4f0d91))
* render partial-index predicates ([fd914d4](https://github.com/smailliwniloc/mikro-orm-markdown/commit/fd914d4de20d6fe4866d30edc741c64c50776c55))
* render partial-index predicates ([8edc877](https://github.com/smailliwniloc/mikro-orm-markdown/commit/8edc8773fb6f9d2075ca585efc08b53e3e6f5f32)), closes [#56](https://github.com/smailliwniloc/mikro-orm-markdown/issues/56)
* **render:** skip already-used anchors when suffixing duplicate headings ([#171](https://github.com/smailliwniloc/mikro-orm-markdown/issues/171)) ([00e2f72](https://github.com/smailliwniloc/mikro-orm-markdown/commit/00e2f726b8c086ff00a4b242c9c335914f9bd142))
* resolve .ts config tsconfig relative to config file, not cwd ([6041d1e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/6041d1e055ccbec92a4a3c8ef0f8a5a0ff0695cd))
* resolve ERD scalar and namespace edge cases ([b6a3432](https://github.com/smailliwniloc/mikro-orm-markdown/commit/b6a3432768ac4c1aa6b31bb568db47597f33a52d))
* resolve formula callbacks with physical metadata ([0101fb2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/0101fb2ceb5097f486ef14d35462dde6e1b9f7a6))
* resolve formulas with physical metadata ([3d32dff](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3d32dffa49d8836626521aa14edfd22501b6f689)), closes [#54](https://github.com/smailliwniloc/mikro-orm-markdown/issues/54)
* show UK marker alongside FK for unique foreign key columns ([9c217a7](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9c217a76e26fb877d28d19d47b8affef84819986))
* show UK marker alongside FK for unique foreign key columns ([5c2d3f4](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5c2d3f428fa927afd6a7e9766b32fede312d735f)), closes [#27](https://github.com/smailliwniloc/mikro-orm-markdown/issues/27)
* skip persist:false scalar columns not marked as @Formula ([c432f88](https://github.com/smailliwniloc/mikro-orm-markdown/commit/c432f886a11a7897619b39b2149da4d87ea85943))
* skip persist:false scalar columns not marked as @Formula ([3cf293d](https://github.com/smailliwniloc/mikro-orm-markdown/commit/3cf293dff9307e9338d90b71083c12a4878b53b7)), closes [#20](https://github.com/smailliwniloc/mikro-orm-markdown/issues/20)
* skip relation edge for self-referencing owning 1:1 ([7ef8065](https://github.com/smailliwniloc/mikro-orm-markdown/commit/7ef80653216ecb9f9b250ea98ed7c7667a1ba946))
* skip relation edge for self-referencing owning 1:1 ([5fa6cc6](https://github.com/smailliwniloc/mikro-orm-markdown/commit/5fa6cc6756e965c25a83ea4b20a5b5c96f91c6a8)), closes [#22](https://github.com/smailliwniloc/mikro-orm-markdown/issues/22)
* support composite foreign key columns ([6921281](https://github.com/smailliwniloc/mikro-orm-markdown/commit/69212812caf47fb31b3e90064474c115122ecace))
* surface the EntitySchema rejection when TsMorph crashes on schema entities ([441b172](https://github.com/smailliwniloc/mikro-orm-markdown/commit/441b1727cf95403108fb7d6ae7931f601a9094f1))
* surface the EntitySchema rejection when TsMorph crashes on schema entities ([064df25](https://github.com/smailliwniloc/mikro-orm-markdown/commit/064df25183f0e72449308b247b2b552f50dddeb1))
* surface the underlying cause chain on discovery failures ([1d7d5b5](https://github.com/smailliwniloc/mikro-orm-markdown/commit/1d7d5b52a5c4825d70bb750ab6ab05a75e780f61))
* use structural metadata fallback detection ([db4394b](https://github.com/smailliwniloc/mikro-orm-markdown/commit/db4394b4087b392aa6165d19e196671558c10003))
* use structural metadata fallback detection ([9d1ba03](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9d1ba03b49438345bc869bf17036ff6853350fa4)), closes [#64](https://github.com/smailliwniloc/mikro-orm-markdown/issues/64)
* validate embeddable JSDoc source coverage ([ddff1dd](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ddff1dda2c0d65690283ef5918e94019c7ec7fb7))
* validate embeddable JSDoc source coverage ([74afbb3](https://github.com/smailliwniloc/mikro-orm-markdown/commit/74afbb3f701566bbfbe2831646f3091858f05cb4)), closes [#48](https://github.com/smailliwniloc/mikro-orm-markdown/issues/48)
* warn when [@at](https://github.com/at)LeastOne cannot be applied to any relation edge ([aee62b2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/aee62b2e36e0c075c16d5decd62bca7d95543d91))
* **website:** address [#153](https://github.com/smailliwniloc/mikro-orm-markdown/issues/153) review and link the docs site ([#156](https://github.com/smailliwniloc/mikro-orm-markdown/issues/156)) ([9a4dd4e](https://github.com/smailliwniloc/mikro-orm-markdown/commit/9a4dd4edfa2d66a15dd3df1e4dcbf902e231dce9))
* write CLI output atomically ([952287a](https://github.com/smailliwniloc/mikro-orm-markdown/commit/952287a25f61ee5cca55ac6e430529227cda75ac))
* write CLI output atomically ([d7b74a2](https://github.com/smailliwniloc/mikro-orm-markdown/commit/d7b74a2223c827001bb1333578286103a01309d5)), closes [#63](https://github.com/smailliwniloc/mikro-orm-markdown/issues/63)


### Build

* require Node &gt;=22.17.0 ([#131](https://github.com/smailliwniloc/mikro-orm-markdown/issues/131)) ([ba506f1](https://github.com/smailliwniloc/mikro-orm-markdown/commit/ba506f18790a9f9e9cf7fac41e8b3118dbf7c2f0))

## [2.3.0](https://github.com/iamkanguk97/mikro-orm-markdown/compare/v2.2.1...v2.3.0) (2026-12-09)


### Added

* show column types as declared in the Mermaid ERD ([#193](https://github.com/iamkanguk97/mikro-orm-markdown/issues/193)) ([5a2d1b9](https://github.com/iamkanguk97/mikro-orm-markdown/commit/5a2d1b9974ec8232fb265e6018cf82fbcc96a82e))

  A type that contains a comma or a dot, or that the ERD wraps in backticks (for example `geometry(Point,4326)` or `Map<string, number>`), needs Mermaid 11.16 or later. A tool with an older Mermaid shows a syntax error instead of the diagram — see [Troubleshooting](https://iamkanguk97.github.io/mikro-orm-markdown/troubleshooting/#the-erd-shows-a-syntax-error-instead-of-the-diagram).

## [2.2.1](https://github.com/iamkanguk97/mikro-orm-markdown/compare/v2.2.0...v2.2.1) (2026-11-17)


### Fixed

* draw STI columns, relations and constraints on the owning class only ([#186](https://github.com/iamkanguk97/mikro-orm-markdown/issues/186)) ([dfabe92](https://github.com/iamkanguk97/mikro-orm-markdown/commit/dfabe926c51fd2d4f9e982c7d9d416a7c3c27d23)), closes [#144](https://github.com/iamkanguk97/mikro-orm-markdown/issues/144)

## [2.2.0] - 2026-11-16

Column types now use one fixed vocabulary. Every recognized type renders as one of 11 generic words — `string`, `uuid`, `integer`, `float`, `decimal`, `boolean`, `datetime`, `date`, `time`, `json`, `binary` — in both the ERD and the column table, so the same entities read the same on PostgreSQL, MySQL, MariaDB, and SQLite ([#165](https://github.com/iamkanguk97/mikro-orm-markdown/issues/165)). **Regenerating an existing document shows a diff** for the columns listed under "Changed".

### Added

- CLI: when a config that is not a `.ts` file fails because it imports TypeScript entity files, the error now explains why and how to fix it — use a `.ts` config, or import the compiled `.js` entities and pass `--src` with the original TypeScript files. Node's own message is kept and the explanation follows it ([#178](https://github.com/iamkanguk97/mikro-orm-markdown/issues/178))
- Documentation site: a "Column types" guide in English and Korean that lists the generic words, how a declared type is matched to one, and the custom type naming limitation below

### Changed

- `uuid` columns render as `uuid` (was `string`)
- `decimal`, `numeric`, and `money` columns render as `decimal` (was `float`; `money` was passed through)
- `number` columns render as `integer` (was `number`), so an integer column no longer appears as `number` in one place and `integer` in another
- MikroORM's internal type class names no longer reach the output: `JsonType` → `json`, `DecimalType` → `decimal`, `DateType` → `date`, `BigIntType` → `integer`, `BlobType` → `binary`, `IntervalType` → `interval`, PostgreSQL's `FullTextType` → `tsvector`, `ArrayType` and `EnumArrayType` → `array`, and likewise for the rest of the built-in type classes (`StringType`, `IntegerType`, `BooleanType`, …)
- A `Date` property renders as `datetime` (was `Date`); a column declared as the SQL type `date` renders as `date`
- More dialect spellings are recognized instead of being passed through: `citext`, `inet`, `cidr`, `macaddr`, `xml`, `bpchar`, `nchar`, `nvarchar`, and `enum` → `string`; `int2`, `int4`, `int8`, `serial2`, `serial4`, `serial8`, `smallserial` → `integer`; `float4`, `float8` → `float`; `time`, `timetz`, `time with(out) time zone` → `time`; `timestamp with(out) time zone` → `datetime`; `blob`, `bytea`, `binary`, `varbinary`, `buffer`, and the `*blob` sizes → `binary`
- Unchanged: types with no clear generic word still pass through as written — `interval`, `geometry`, `tsvector`, `array`, arrays such as `string[]`, and custom types
- The package is now built with TypeScript 6 and tsup 9. The emitted JavaScript is byte-identical and `engines.node` stays `>=22.17.0`; only developing the package itself needs a newer Node (`^22.22.1 || ^24.11.0 || >=26.0.0`, see CONTRIBUTING) ([#168](https://github.com/iamkanguk97/mikro-orm-markdown/pull/168))

### Fixed

- Contents links no longer open the wrong section when a namespace name collides with a suffixed heading anchor, such as a namespace named `Foo-1` after a repeated `Foo` heading. Suffixes now skip anchors already in use, the way GitHub numbers them ([#155](https://github.com/iamkanguk97/mikro-orm-markdown/issues/155))
- The `excludeColumns` warning "Composite foreign key partially excluded" is reported once per key instead of once per single-table-inheritance subclass ([#157](https://github.com/iamkanguk97/mikro-orm-markdown/issues/157))

### Known limitations

- The generic word comes from the entity type (`type`), not the DB column type (`columnType`). A `number` property forced to a float column with `columnType: 'real'` therefore renders as `integer`, and an `EntitySchema` property that sets only `columnType` (which MikroORM's own types reject — `type` is required there) can render as `unknown`. Declare `type` to get the right word
- Types are matched by name only, ignoring case, so a custom type class named like a recognized type renders as that type's word instead of passing through: `Money` → `decimal`, `Time` → `time`, `Xml` → `string`. Give the class a name that is not a type name (for example `MoneyType`) to keep it in the output

## [2.1.0] - 2026-11-05

Columns can now be left out of the generated document. The new `excludeColumns` option (`--exclude-columns` on the CLI) takes DB column names — typically audit columns such as `created_at` / `updated_at` inherited from a shared base entity — and drops them from every ERD box and column table ([#134](https://github.com/iamkanguk97/mikro-orm-markdown/issues/134)). Contributed by [@smailliwniloc](https://github.com/smailliwniloc). The project also has a documentation site now: https://iamkanguk97.github.io/mikro-orm-markdown/

### Added

- `excludeColumns` option (`--exclude-columns <names...>`) that omits the listed DB column names from every entity. Names match the DB column name exactly, so flattened embedded columns such as `address_street` can be listed too. Excluding a foreign key column also removes its relation edge; a composite foreign key is excluded only when all of its columns are listed, otherwise it is left untouched and a warning is emitted. Index, unique, and check constraints are always kept
- English and Korean documentation site, replacing the scenario showcase ([#153](https://github.com/iamkanguk97/mikro-orm-markdown/pull/153))

### Changed

- `package.json` `homepage` points to the documentation site
- README and documentation examples corrected: the quick-start script quotes `--title` with double quotes (Windows `cmd.exe` ignores single quotes), declares `Author` before `Post` (required when compiled with `emitDecoratorMetadata`), and the JSDoc example gives its property an explicit `type` ([#156](https://github.com/iamkanguk97/mikro-orm-markdown/pull/156))

## [2.0.0] - 2026-11-04

Raises the minimum supported Node.js version from 18.19.0 to **22.17.0**. Node 18 (end of life April 2025) and Node 20 (end of life April 2026) are no longer maintained upstream, and `commander` 15 — a runtime dependency since July 2026 — already required Node >= 22.12, so the old floor had not held for some time. 22.17.0 is also MikroORM 7's floor, so one number now covers both supported MikroORM majors ([#131](https://github.com/iamkanguk97/mikro-orm-markdown/pull/131)). Nothing changes in the generated output or the API; projects already on Node 22.17 or newer can upgrade without any code changes.

### Changed

- **BREAKING:** `engines.node` is now `>=22.17.0` (was `>=18.19.0`). Node 18 and 20 are no longer supported
- The package smoke test always verifies both MikroORM v6 and v7 consumers (the "skip v7 below Node 22.17" branch is gone), and CI runs the consumer jobs on the exact floor (22.17.0) and the current LTS (24.x)
- `@types/node` follows the new floor major (`^22`)
- README (en/ko), CONTRIBUTING, AGENTS.md and the bug-report template state the new requirement

## [1.4.0] - 2026-11-04

Entity descriptions now fall back to the table comment. When an entity class has no JSDoc description, the `comment` option from `@Entity({ comment })` (or `comment` on an `EntitySchema`) is rendered as the entity description in the Markdown section, mirroring the column-level fallback from `@Property({ comment })` that already existed ([#135](https://github.com/iamkanguk97/mikro-orm-markdown/issues/135)). Contributed by [@smailliwniloc](https://github.com/smailliwniloc).

### Added

- Entity description falls back to the table comment (`@Entity({ comment })` / `EntitySchema` `comment`) when the class has no JSDoc description. JSDoc still wins when present, and tag-only JSDoc (for example a lone `@namespace`) falls through to the comment while the tag still applies. The Mermaid ERD does not render entity descriptions, so it is unchanged

## [1.3.0] - 2026-08-26

Closes the 1.2.0 caveat: JSDoc written on schema declarations is now read. Schema-defined entities — `EntitySchema`, and MikroORM 7's `defineEntity()` which builds on it — get their descriptions and tags (`@namespace`, `@erd`, `@describe`, `@hidden`) from the exported schema declaration, and name-only schemas additionally read property JSDoc from inside their `properties` object literal ([#106](https://github.com/iamkanguk97/mikro-orm-markdown/issues/106)). Decorator-based projects are unaffected.

### Added

- JSDoc binds from exported schema declarations (`new EntitySchema({...})` / `defineEntity({...})`). For a class-linked schema (`class:`), entity-level JSDoc merges field by field with the class winning conflicts, `@hidden` applies when either location has it, and property JSDoc comes from the class; for a name-only schema, the declaration is the sole documentation site
- Name-only schemas read property JSDoc from inside the `properties` object literal — MikroORM 7's `properties: (p) => ({...})` builder callback included. In the rendered column table it beats the `comment` property option, which stays the fallback
- A GitHub Pages showcase website renders every scenario end-to-end: https://iamkanguk97.github.io/mikro-orm-markdown/

### Changed

- The "JSDoc unavailable for schema-defined entities" warning now fires only for schema entities whose declaration could not be read — not found in the scanned sources, ambiguous, or found only in comment-stripped compiled JavaScript — instead of unconditionally

### Fixed

- The "TypeScript metadata source unavailable" warning no longer suggests `entitiesTs` when schema-defined entities triggered the fallback — following that advice makes MikroORM discover only the `entitiesTs` entries and silently drop everything in `entities`. It now recommends pinning `metadataProvider` explicitly ([#122](https://github.com/iamkanguk97/mikro-orm-markdown/issues/122))

## [1.2.0] - 2026-08-14

Schema-defined entities — `EntitySchema`, and MikroORM 7's `defineEntity()` which builds on it — are now rendered instead of rejected. One thing to know: JSDoc written on schema declarations (descriptions, `@namespace`, `@hidden`, …) is not read yet, so generation emits a warning naming those entities; JSDoc binding for them is tracked in [#106](https://github.com/iamkanguk97/mikro-orm-markdown/issues/106). Decorator-based projects are unaffected — their output is byte-for-byte unchanged.

### Added

- Schema-defined entities render their metadata-driven output (ERD and column tables) exactly like decorator entities, whether listed as instances in the config or discovered through `.ts`/`.js` globs
- A structured warning ("JSDoc unavailable for schema-defined entities") names every schema-defined entity in the project. It is emitted unconditionally — even when a class-linked schema's class contributed its own JSDoc — so a `@hidden` tag on a schema declaration can never be dropped silently ([#107](https://github.com/iamkanguk97/mikro-orm-markdown/issues/107))

### Changed

- The explicit `--src` coverage check no longer fails over schema-defined entities: they have no class declaration for `--src` to cover, and the warning above already reports the gap

## [1.1.0] - 2026-08-04

Adds MikroORM 7 support alongside MikroORM 6. Two things to know when moving a project to v7: MikroORM 7 moved the decorators out of `@mikro-orm/core` into `@mikro-orm/decorators/legacy` and `@mikro-orm/decorators/es`, so entities must import them from there; and MikroORM 7 requires Node.js >= 22.17, so on Node 18 and 20 only MikroORM 6 is installable. This package's own minimum stays at Node 18.19.0.

### Added

- MikroORM 7 support — the `@mikro-orm/core` and `@mikro-orm/reflection` peer ranges widen from `>=6.0.0 <7` to `>=6.0.0 <8`. Both majors are verified end-to-end against the packed tarball in CI, through the installed ESM API, CJS API, and CLI binary
- Generation adapts to the three metadata shapes MikroORM 7 changed: `MetadataStorage.getAll()` returns a `Map` rather than a plain object, `EntityMetadata.extends` holds the ancestor class rather than its class name, and `EntityMetadata.path` is a `file://` URL rather than a filesystem path. On MikroORM 6 the output is byte-for-byte unchanged

### Changed

- The unsupported-definition error now names `defineEntity()` explicitly. MikroORM 7 recommends `defineEntity()`, which returns an `EntitySchema` and is therefore rejected like any other `EntitySchema` entity — but such a project never mentions `EntitySchema` itself, so the previous message named a concept absent from the user's code. `EntitySchema` and `defineEntity()` remain unsupported; only decorator-based `@Entity()` classes are

## [1.0.0] - 2026-07-30

First major release. Identical in behavior to 0.2.0 — this release promotes the current, extensively hardened feature set to a stable 1.0 API.

### Changed

- The public API — `generateMarkdown()`, `resolveJsDocSources()`, the `mikro-orm-markdown` CLI and its options, and the supported JSDoc tags (`@namespace`, `@erd`, `@describe`, `@hidden`, `@atLeastOne`) — is now stable and covered by semantic versioning: breaking changes will only ship in future major versions

## [0.2.0] - 2026-07-29

### Added

- The CLI renders long guidance warnings and structured errors as readable multi-line sections with detail, impact, and fix lines

### Fixed

- CLI output is written atomically through a same-directory temporary file and rename, so a failed write can no longer truncate or delete an existing document
- Descriptions beginning with list markers or thematic-break lines, or containing `~`, now render as literal text instead of becoming Markdown lists, horizontal rules, or strikethrough
- Composite foreign-key column types stay aligned across multiple FK-as-PK hops, and recursive FK cycles resolve without the previous arbitrary recursion-depth fallback
- Mermaid quoted text encodes `"` and `#` safely, and Unicode or sanitized entity/column identifiers no longer collide in generated diagrams
- JSDoc metadata and explicit `src` coverage bind to source declarations (normalized path plus class identity), so an unrelated class sharing an entity's name can no longer satisfy coverage or leak its tags; embeddable sources are validated in explicit coverage
- Index and unique fidelity: property-level named indexes and uniques are preserved, expression and partial indexes render their metadata instead of empty column lists, and composite one-to-one uniqueness models as a single ordered constraint
- Constraints referencing FK columns of `@hidden` entities are removed from the rendered output
- STI child entities inherit parent property documentation, with child JSDoc overriding the parent's
- `@Formula` callbacks receive physical table and column metadata instead of empty names and TypeScript property keys
- Owning one-to-one relations render inverse participation as zero-or-one, matching the physical schema guarantee
- Entities tagged with an explicit `@namespace default` (or `@erd`/`@describe default`) are no longer dropped from generated documentation
- Metadata discovery errors survive cache-cleanup failures, including non-extensible errors, and cleanup-only failures surface as an `AggregateError`
- A missing `@mikro-orm/reflection` peer is distinguished from a broken transitive import, and the metadata-provider fallback no longer depends on English error text
- Structured warning payloads are gated behind warn-handler arity, so variadic loggers such as `console.warn` keep single-line output

### Changed

- `@mikro-orm/core` and `@mikro-orm/reflection` peer ranges are capped to `>=6.0.0 <7`; MikroORM 7 requires Node >= 22.17 and is tracked as a separate migration target
- The package smoke test now installs the packed tarball with explicit MikroORM v6 peers and generates a real document through the installed ESM API, CJS API, and CLI binary, and CI validates the artifact on Node 18/20/22 consumer jobs without repository dev dependencies
- Internal source and test refactor with no behavior change: shared error-chain/renderable/column-marker/default modules, decomposed diagram/document/CLI builders, and consolidated test helpers

## [0.1.2] - 2026-07-06

### Fixed

- Hidden STI parent entity names no longer leak into child entity captions when the parent is excluded with `@hidden`
- JSDoc extraction now includes getter accessors and constructor parameter properties, including rich inline JSDoc text such as `{@link ...}`
- Markdown escaping now treats underscore emphasis and link-like labels consistently while preserving identifier-style names such as `author_id`
- CLI TypeScript config loading now unregisters the temporary `tsx` loader when it is no longer needed

### Changed

- Mermaid layout and theme CLI options now use Commander's built-in choice validation
- Diagram model construction was moved into the model layer so Mermaid rendering remains focused on output formatting

## [0.1.1] - 2026-07-03

### Fixed

- Scalar properties with `persist: false` (MikroORM shadow properties) are no longer rendered as if they were real database columns in the ERD or the Markdown column table; `@Formula` columns (also `persist: false` internally) are unaffected and continue to render
- A self-referencing owning 1:1 relation (e.g. `Node.twin: Node`) no longer renders a redundant self-loop relation edge in addition to the existing `"self-ref"` column comment — now matches the existing self-referencing m:1 behavior

## [0.1.0] - 2026-06-30

First stable release. All alpha features are considered production-ready.

### Added

- `AGENTS.md` with project overview, source layout, development commands, and conventions for AI agent context
- Planned Features section in README (en/ko) documenting `--check` mode, `--watch` mode, and `EntitySchema` support as upcoming work

## [0.1.0-alpha.5] - 2026-06-29

### Added

- `--mermaid-layout <layout>` and `--mermaid-theme <theme>` CLI options to inject Mermaid YAML frontmatter into each `erDiagram` fence
- `mermaid` option in the programmatic API (`generateMarkdown({ mermaid: { layout, theme } })`) with the same effect
- `MermaidLayout`, `MermaidTheme`, and `MermaidRenderOptions` types exported from the public API
- When neither option is set, output is identical to previous versions — no frontmatter is emitted

## [0.1.0-alpha.4] - 2026-06-29

### Fixed

- `resolveScalarType` now preserves composite primary-key column alignment through FK-as-PK chains
- `resolveScalarType` now falls back to `integer` after depth 5 instead of leaking an entity class name
- Cross-namespace ERD filtering now treats `@describe` as a home namespace when checking `@erd` guests
- Cross-namespace ERD guest entities with no visible primary-key columns are excluded instead of rendering empty boxes

### Changed

- Markdown tables and Mermaid ERDs now render database-specific scalar types as generic, database-agnostic types

## [0.1.0-alpha.3] - 2026-06-29

### Added

- `--tsconfig <path>` CLI option to override the tsconfig used when loading a `.ts` config
- `--src <paths...>` CLI option and `src` programmatic option to read JSDoc from the original `.ts` sources when entities run from compiled JavaScript
- Actual DB table name shown under each entity heading (`*Table: \`name\`*`)
- `@Enum` allowed values listed in the column description (`One of: ...`)
- STI child discriminator value shown in the Extends note
- End-to-end smoke test running the built CLI from the repo root (plus a CI step)
- Type-omitted properties (e.g. `@Property() name: string`) are now documented: when the config picks no metadata provider and `@mikro-orm/reflection` is installed, both the CLI and the programmatic API auto-use `TsMorphMetadataProvider` to read types from your TypeScript sources
- `.ts` configs default to `preferTs: true`, so MikroORM discovers your `entitiesTs` sources without extra config
- `npm pack` smoke test (`test:pack`) that installs the built tarball into a temporary project
- Metadata discovery smoke tests for SQLite, PostgreSQL, MySQL, and MariaDB drivers

### Fixed

- Auto-applying `TsMorphMetadataProvider` no longer breaks explicit-type runtime/JavaScript entity configs when TypeScript source files are unavailable; generation falls back to MikroORM's default provider if the auto provider cannot find source files and the original config can still discover metadata
- `.ts` config loading no longer depends on the current working directory — the tsconfig beside the config file is resolved and passed to `tsx`
- Discovery failures now surface the underlying cause (missing driver, bad entities glob, …) instead of only a generic message
- Parameterized SQL types (e.g. `varchar(255)`) are preserved in the markdown table instead of being sanitized
- Non-abstract STI roots are classified correctly, no longer leaking subclass columns
- `object: true` / `array: true` embeddeds render as a single JSON column
- Non-string `@Formula` return values no longer crash rendering
- `loadJsDoc` never throws on an unreadable source file
- A warning is emitted when `@atLeastOne` cannot be matched to a relation edge
- FK columns referencing a `@hidden` entity are dropped instead of dangling
- Guarded against missing `prop.type` / `prop.fieldNames` during rendering
- Discovery failures from missing decorator metadata now explain that the CLI's `tsx` loader cannot honor `emitDecoratorMetadata`, pointing at `@mikro-orm/reflection` or explicit `type:`/`entity:` attributes
- Config default exports are validated to be a plain object (primitives and arrays are rejected with a clear message)
- Abstract STI parent entities are no longer flagged as errors when `--src` does not cover their source file; a warning is now emitted instead, explaining that `@hidden`/`@namespace` tags will not apply
- `@mikro-orm/reflection` load failures (e.g. version mismatch) now emit a warning via the `onWarn` callback instead of writing directly to `process.stderr`
- Metadata cache (`temp/`) is now always disabled during doc generation regardless of which `metadataProvider` is in use, so `temp/` is never created

### Changed

- Driver-support wording clarified around metadata-based generation and automated SQL driver smoke coverage
- `@Formula` computed columns now render as nullable
- Index and unique constraint properties in the generated document now show actual DB column names (mapped through NamingStrategy) instead of TypeScript property names
- Metadata cache is always disabled for doc generation runs; a user-supplied `metadataCache: { enabled: true }` in the MikroORM config is intentionally overridden to prevent `temp/` from being created

## [0.1.0-alpha.2] - 2026-06-15

### Fixed

- Metadata discovery no longer opens a database connection
- CLI `--src` option help text was cleaned up

### Changed

- Added tag-based npm release automation and repository contribution templates
- Migrated linting and formatting setup to Biome

## [0.1.0-alpha.1] - 2026-06-11

### Added

- CLI (`mikro-orm-markdown`) with `--config`, `--out`, `--title`, `--src` options
- Programmatic API: `generateMarkdown(options)`
- Mermaid `erDiagram` generation from MikroORM entity metadata
- MikroORM-specific concept visualization:
  - `@Embedded` value object columns (flat columns with type annotation)
  - Single Table Inheritance (STI) with discriminator column and hierarchy arrows
  - `@Formula` computed columns (SQL expression shown in Key column)
  - Actual DB column names derived from NamingStrategy
  - Index and constraint documentation
- JSDoc tag-based namespace grouping (`@namespace`, `@erd`, `@describe`, `@hidden`)
- Per-entity column tables with type, key, and description
- ESM + CJS dual package output
