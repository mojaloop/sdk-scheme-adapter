# Changelog: [mojaloop/sdk-scheme-adapter](https://github.com/mojaloop/sdk-scheme-adapter)
### [24.20.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.20.1...v24.20.2) (2026-12-01)


### Bug Fixes

* return 202 instead of 200 from GET /quotes/{ID} ([#3389](https://github.com/mojaloop/sdk-scheme-adapter/issues/3389)) ([#689](https://github.com/mojaloop/sdk-scheme-adapter/issues/689)) ([9d2c44f](https://github.com/mojaloop/sdk-scheme-adapter/commit/9d2c44ff44210326e04a5c50631335913a42ea79))

### [24.20.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.20.0...v24.20.1) (2026-11-24)


### Bug Fixes

* **security:** patch 1 vulnerability + update deps, orb, docker ([#685](https://github.com/mojaloop/sdk-scheme-adapter/issues/685)) ([98483f0](https://github.com/mojaloop/sdk-scheme-adapter/commit/98483f0ba364718557e056c3b73c4b9cbe18e419))

## [24.20.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.8...v24.20.0) (2026-09-17)


### Features

* add inbound callback, backend call, and connection-pool metrics ([#684](https://github.com/mojaloop/sdk-scheme-adapter/issues/684)) ([e2a9aff](https://github.com/mojaloop/sdk-scheme-adapter/commit/e2a9aff9dababd057782e159258be6de429eeb6b))

### [24.19.8](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.7...v24.19.8) (2026-08-08)


### Bug Fixes

* migrate monorepo from NX to Yarn 4 workspaces ([#681](https://github.com/mojaloop/sdk-scheme-adapter/issues/681)) ([e6827b3](https://github.com/mojaloop/sdk-scheme-adapter/commit/e6827b390342e4e8a4ed6ced71d0dbe7c10bc323))
* patch security vulnerabilities and update dependencies ([#683](https://github.com/mojaloop/sdk-scheme-adapter/issues/683)) ([3cb0d36](https://github.com/mojaloop/sdk-scheme-adapter/commit/3cb0d36510e737db2e04cbb8041773e63f2a91ab))

### [24.19.7](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.6...v24.19.7) (2026-07-24)


### Bug Fixes

* iso transfers missing mandatory field ([#680](https://github.com/mojaloop/sdk-scheme-adapter/issues/680)) ([65f1be4](https://github.com/mojaloop/sdk-scheme-adapter/commit/65f1be431921ceb529ca382d4a099c42f54cfb96))

### [24.19.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.5...v24.19.6) (2026-06-03)


### Bug Fixes

* make maxsocket configurable so it doesnt use infinite number of sockets [#4480](https://github.com/mojaloop/sdk-scheme-adapter/issues/4480) ([#676](https://github.com/mojaloop/sdk-scheme-adapter/issues/676)) ([c60ed65](https://github.com/mojaloop/sdk-scheme-adapter/commit/c60ed653b0f6a1c46ca428c28a889b1d9c536e4d))

### [24.19.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.4...v24.19.5) (2026-04-22)


### Chore

* **deps:** bump deps ([#675](https://github.com/mojaloop/sdk-scheme-adapter/issues/675)) ([ddd2599](https://github.com/mojaloop/sdk-scheme-adapter/commit/ddd2599893e060e7702df04af172848fc7ef9540))

### [24.19.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.3...v24.19.4) (2026-02-27)


### Chore

* **ci:** update CircleCI orb to 1.1.16 ([#670](https://github.com/mojaloop/sdk-scheme-adapter/issues/670)) ([64ddd41](https://github.com/mojaloop/sdk-scheme-adapter/commit/64ddd418593b493d984def89ed3d1a475d92874d))

### [24.19.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.2...v24.19.3) (2026-02-05)


### Chore

* bump dep ([#661](https://github.com/mojaloop/sdk-scheme-adapter/issues/661)) ([2033a84](https://github.com/mojaloop/sdk-scheme-adapter/commit/2033a844fd1823878bc198d2547cc171987b5f7b))

### [24.19.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.1...v24.19.2) (2026-02-03)


### Chore

* bump dep ([#660](https://github.com/mojaloop/sdk-scheme-adapter/issues/660)) ([fbc95ed](https://github.com/mojaloop/sdk-scheme-adapter/commit/fbc95ed29ec37dca793b70f769b2288efade34b0))

### [24.19.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.19.0...v24.19.1) (2026-01-29)


### Chore

* update dependencies and audit ([#659](https://github.com/mojaloop/sdk-scheme-adapter/issues/659)) ([981c5f1](https://github.com/mojaloop/sdk-scheme-adapter/commit/981c5f10a4f79fd072f7390526e6bcbc82321ac2))

## [24.19.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.5...v24.19.0) (2026-01-20)


### Features

* add granular expiry for outbound transfers ([#652](https://github.com/mojaloop/sdk-scheme-adapter/issues/652)) ([faa1444](https://github.com/mojaloop/sdk-scheme-adapter/commit/faa1444f10dfad455ddb4caa99bc2a4638aaf4bd))

### [24.18.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.4...v24.18.5) (2026-01-16)


### Chore

* update vuls ([#651](https://github.com/mojaloop/sdk-scheme-adapter/issues/651)) ([be7bb70](https://github.com/mojaloop/sdk-scheme-adapter/commit/be7bb705874d13f667c6ee5728e0b05c45ad40fa))

### [24.18.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.3...v24.18.4) (2026-01-16)


### Chore

* **ci:** update CircleCI orb to 1.1.10 ([#650](https://github.com/mojaloop/sdk-scheme-adapter/issues/650)) ([12cc202](https://github.com/mojaloop/sdk-scheme-adapter/commit/12cc202bcff1b82e7581015139656ec5fc10504e))
* **sbom:** update sbom [skip ci] ([41c660b](https://github.com/mojaloop/sdk-scheme-adapter/commit/41c660b63b75b5f9cc77e68abed09a2958ab657d))

### [24.18.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.2...v24.18.3) (2026-01-07)


### Chore

* **sbom:** update sbom [skip ci] ([bb7e6af](https://github.com/mojaloop/sdk-scheme-adapter/commit/bb7e6af6ac005eef9ad12a107470c1753721cbb1))
* update deps ([#648](https://github.com/mojaloop/sdk-scheme-adapter/issues/648)) ([3de8167](https://github.com/mojaloop/sdk-scheme-adapter/commit/3de8167cc4025099d526585e2e574e84a1ab2184))

### [24.18.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.1...v24.18.2) (2026-01-04)


### Bug Fixes

* handle subtype mapping ([#644](https://github.com/mojaloop/sdk-scheme-adapter/issues/644)) ([d92c0d9](https://github.com/mojaloop/sdk-scheme-adapter/commit/d92c0d9eb61b8f6546415b64840e2b11ea1d1644))


### Chore

* **sbom:** update sbom [skip ci] ([c94fffe](https://github.com/mojaloop/sdk-scheme-adapter/commit/c94fffe9b264e33a15f36901b2f948493b0210e0))

### [24.18.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.18.0...v24.18.1) (2025-12-22)


### Bug Fixes

* **ml-4303:** updated getTransfer to preserve existing transfer state in cache ([#643](https://github.com/mojaloop/sdk-scheme-adapter/issues/643)) ([cadb8bd](https://github.com/mojaloop/sdk-scheme-adapter/commit/cadb8bd6f3046d9950452b2e35c83a74abb0b001))


### Chore

* **sbom:** update sbom [skip ci] ([e97261e](https://github.com/mojaloop/sdk-scheme-adapter/commit/e97261e47497c13dd8c445c76fd9c3cc63fa63b7))

## [24.18.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.17.0...v24.18.0) (2025-12-19)


### Features

* subid check disable ([#642](https://github.com/mojaloop/sdk-scheme-adapter/issues/642)) ([4b2d94b](https://github.com/mojaloop/sdk-scheme-adapter/commit/4b2d94b638ee9ab245716859ec2ac487425c21f3))


### Chore

* **sbom:** update sbom [skip ci] ([87cb86a](https://github.com/mojaloop/sdk-scheme-adapter/commit/87cb86a02224becffae7134a92be63918656256b))

## [24.17.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.16.0...v24.17.0) (2025-12-17)


### Features

* preserve traceid and baggage for outbound transfers ([#638](https://github.com/mojaloop/sdk-scheme-adapter/issues/638)) ([3197aa4](https://github.com/mojaloop/sdk-scheme-adapter/commit/3197aa43eb4690ff96bc2504b797bc5d2a940554))


### Bug Fixes

* update dependencies ([#641](https://github.com/mojaloop/sdk-scheme-adapter/issues/641)) ([bc9d105](https://github.com/mojaloop/sdk-scheme-adapter/commit/bc9d1054164d52fc9e12aa8095f414d097af4773))


### Chore

* **sbom:** update sbom [skip ci] ([d5cdf50](https://github.com/mojaloop/sdk-scheme-adapter/commit/d5cdf50dc0e7477bafca4c23fbb0d52ddc7a226b))

## [24.16.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.15.3...v24.16.0) (2025-12-02)


### Features

* add metrics for fx steps in model ([#635](https://github.com/mojaloop/sdk-scheme-adapter/issues/635)) ([f4e4082](https://github.com/mojaloop/sdk-scheme-adapter/commit/f4e40824f40b652ff16786c8c5c522d2107cdcb3))


### Chore

* **sbom:** update sbom [skip ci] ([426600b](https://github.com/mojaloop/sdk-scheme-adapter/commit/426600bdf4a557ca034ec2f3492a4e00704b5605))

### [24.15.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.15.2...v24.15.3) (2025-11-11)


### Chore

* **sbom:** update sbom [skip ci] ([b87dfbd](https://github.com/mojaloop/sdk-scheme-adapter/commit/b87dfbd1098208de521e4dc522bb5105387b2a88))


### Tests

* re-enable code coverage pi29 ([#627](https://github.com/mojaloop/sdk-scheme-adapter/issues/627)) ([5c69d9a](https://github.com/mojaloop/sdk-scheme-adapter/commit/5c69d9a08dc5d2e2bd30a458de4a98dbcef8886f))

### [24.15.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.15.1...v24.15.2) (2025-10-17)


### Chore

* adjust retry logic ([#621](https://github.com/mojaloop/sdk-scheme-adapter/issues/621)) ([ce2b72d](https://github.com/mojaloop/sdk-scheme-adapter/commit/ce2b72d33fff72e3b3566390c150fdfbe3b8d24b))
* **sbom:** update sbom [skip ci] ([e50b0d1](https://github.com/mojaloop/sdk-scheme-adapter/commit/e50b0d1c16a7e84e36691ad2fe3949e555fb2f14))

### [24.15.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.15.0...v24.15.1) (2025-10-08)


### Chore

* created a separate file for SdkServer ([#619](https://github.com/mojaloop/sdk-scheme-adapter/issues/619)) ([063087e](https://github.com/mojaloop/sdk-scheme-adapter/commit/063087eefcf63dd293d29d6fb45020490f887daf))
* **sbom:** update sbom [skip ci] ([b2cf810](https://github.com/mojaloop/sdk-scheme-adapter/commit/b2cf8101be59023e3be7a5da5510eff26c0b7648))

## [24.15.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.14.0...v24.15.0) (2025-10-08)


### Features

* added trace_flags param ([#620](https://github.com/mojaloop/sdk-scheme-adapter/issues/620)) ([f19d92f](https://github.com/mojaloop/sdk-scheme-adapter/commit/f19d92f9b56b7a0f90120c3dc519218927bec0e2))


### Chore

* **sbom:** update sbom [skip ci] ([7f5f7a5](https://github.com/mojaloop/sdk-scheme-adapter/commit/7f5f7a568085edcf04a5d9ca6103b1e949ba52cf))

## [24.14.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.13.0...v24.14.0) (2025-10-08)


### Features

* **csi-1864:** improve certificate syncing ([#617](https://github.com/mojaloop/sdk-scheme-adapter/issues/617)) ([58040c9](https://github.com/mojaloop/sdk-scheme-adapter/commit/58040c9a6166a3079782f5f02b0fa6869c4581cc)), closes [#618](https://github.com/mojaloop/sdk-scheme-adapter/issues/618)


### Chore

* **sbom:** update sbom [skip ci] ([baeee8d](https://github.com/mojaloop/sdk-scheme-adapter/commit/baeee8d44e5267381b79845adc5b15e74e7e2aba))

## [24.13.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.12.0...v24.13.0) (2025-10-06)


### Features

* **csi-1665:** improved logging ([#616](https://github.com/mojaloop/sdk-scheme-adapter/issues/616)) ([b8cae73](https://github.com/mojaloop/sdk-scheme-adapter/commit/b8cae734c71f5e94fef53cd0da1953042750bf54))


### Chore

* **sbom:** update sbom [skip ci] ([4cc79d0](https://github.com/mojaloop/sdk-scheme-adapter/commit/4cc79d0093732849ab25ba6d9357ce079347ab95))

## [24.12.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.11.0...v24.12.0) (2025-09-22)


### Bug Fixes

* http agent recreation ([#615](https://github.com/mojaloop/sdk-scheme-adapter/issues/615)) ([dc1b9d7](https://github.com/mojaloop/sdk-scheme-adapter/commit/dc1b9d7c0f67d6d42116c128822c65f96d9fef97))


### Chore

* **sbom:** update sbom [skip ci] ([35b52c9](https://github.com/mojaloop/sdk-scheme-adapter/commit/35b52c92872c4aee37dc274263ddb9a9e9486cac))

## [24.11.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.11...v24.11.0) (2025-09-18)


### Features

* **csi-1807:** improve transfer status delivery effort ([#614](https://github.com/mojaloop/sdk-scheme-adapter/issues/614)) ([65c9d1a](https://github.com/mojaloop/sdk-scheme-adapter/commit/65c9d1a5835af0e35b1c0bbe06990f7e26bc4b35))


### Chore

* **sbom:** update sbom [skip ci] ([bdb946f](https://github.com/mojaloop/sdk-scheme-adapter/commit/bdb946f94d330b8f1d0f7f2a13b8962c4b410b11))

### [24.10.11](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.10...v24.10.11) (2025-09-15)


### Bug Fixes

* ilp decimal calculation ([#612](https://github.com/mojaloop/sdk-scheme-adapter/issues/612)) ([77cdd19](https://github.com/mojaloop/sdk-scheme-adapter/commit/77cdd19dc2543f9bd115da4da55e1d3266d21e67))


### Chore

* grype exception ([#613](https://github.com/mojaloop/sdk-scheme-adapter/issues/613)) ([464f4fd](https://github.com/mojaloop/sdk-scheme-adapter/commit/464f4fd95feec2953106839c134296d2f51f05b3))
* **sbom:** update sbom [skip ci] ([051986c](https://github.com/mojaloop/sdk-scheme-adapter/commit/051986ccc8bb51b616200239cb1727598fd29f74))

### [24.10.10](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.9...v24.10.10) (2025-08-27)


### Bug Fixes

* **csi-1708:** updated deps ([#607](https://github.com/mojaloop/sdk-scheme-adapter/issues/607)) ([42f7baf](https://github.com/mojaloop/sdk-scheme-adapter/commit/42f7baf2e828e4eea2eb4edc41cd847d4e15651c))


### Chore

* **sbom:** update sbom [skip ci] ([c05eac1](https://github.com/mojaloop/sdk-scheme-adapter/commit/c05eac19196b19b1b3ff3c6cafc0744207e4b43d))

### [24.10.9](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.8...v24.10.9) (2025-08-18)


### Bug Fixes

* **csi-1680:** changed PATCH transfers/fxTransfers logic of sending notifications ([#605](https://github.com/mojaloop/sdk-scheme-adapter/issues/605)) ([749d84a](https://github.com/mojaloop/sdk-scheme-adapter/commit/749d84a785a571b7f401b2e98f2852bc2ae175d8))


### Chore

* **sbom:** update sbom [skip ci] ([071b19e](https://github.com/mojaloop/sdk-scheme-adapter/commit/071b19e185aff5e3f5e17681c4032d85b8bc35e8))

### [24.10.8](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.7...v24.10.8) (2025-08-11)


### Bug Fixes

* concurrency issues ([#601](https://github.com/mojaloop/sdk-scheme-adapter/issues/601)) ([b693e2f](https://github.com/mojaloop/sdk-scheme-adapter/commit/b693e2fe618f256e4511fe9fad256f48d814ca01))


### Chore

* **sbom:** update sbom [skip ci] ([63b0609](https://github.com/mojaloop/sdk-scheme-adapter/commit/63b06090017264a5d375d48bb9800ca9ae183ddd))

### [24.10.7](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.6...v24.10.7) (2025-08-08)


### Bug Fixes

* revert dockerfile change ([#604](https://github.com/mojaloop/sdk-scheme-adapter/issues/604)) ([8ae897c](https://github.com/mojaloop/sdk-scheme-adapter/commit/8ae897cd4e566aed3469528f829ca201686dfeee))


### Chore

* **sbom:** update sbom [skip ci] ([e831089](https://github.com/mojaloop/sdk-scheme-adapter/commit/e831089e0a8df20a8c002b1fccda92de89631eac))

### [24.10.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.5...v24.10.6) (2025-08-07)


### Bug Fixes

* issue EROFS from Yarn + Node 22 ([#603](https://github.com/mojaloop/sdk-scheme-adapter/issues/603)) ([503fe96](https://github.com/mojaloop/sdk-scheme-adapter/commit/503fe96d09e633b151132acd3695b518f0dd9057))


### Chore

* **sbom:** update sbom [skip ci] ([b361f4f](https://github.com/mojaloop/sdk-scheme-adapter/commit/b361f4f4f6a09b7e9e19d9e267e4e875ea76b668))

### [24.10.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.4...v24.10.5) (2025-08-01)


### Chore

* fix vuls and update deps ([#599](https://github.com/mojaloop/sdk-scheme-adapter/issues/599)) ([f40131a](https://github.com/mojaloop/sdk-scheme-adapter/commit/f40131a9f65b888dce3cea5eb0149c1044e5a062))
* **sbom:** update sbom [skip ci] ([f42ef94](https://github.com/mojaloop/sdk-scheme-adapter/commit/f42ef94e6708d0fc8483d0da50c820a9838182e0))

### [24.10.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.3...v24.10.4) (2025-07-31)


### Bug Fixes

* functional tests ([#598](https://github.com/mojaloop/sdk-scheme-adapter/issues/598)) ([cc3f56d](https://github.com/mojaloop/sdk-scheme-adapter/commit/cc3f56d4acfbd2224503779ead7a3ea8801d5229))


### Chore

* add initial sbom ([#595](https://github.com/mojaloop/sdk-scheme-adapter/issues/595)) ([8f89c4c](https://github.com/mojaloop/sdk-scheme-adapter/commit/8f89c4c5486afbda382ba97c1c2a6cefb10783d2))

### [24.10.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.2...v24.10.3) (2025-06-26)


### Bug Fixes

* add logic to transform iso to fspiop for payee notif ([#569](https://github.com/mojaloop/sdk-scheme-adapter/issues/569)) ([019a652](https://github.com/mojaloop/sdk-scheme-adapter/commit/019a652390569fc8d3ce6bd9237c27bd4fa2e81f))

### [24.10.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.1...v24.10.2) (2025-06-17)


### Chore

* bump deps for rdkafka ([#590](https://github.com/mojaloop/sdk-scheme-adapter/issues/590)) ([41efe48](https://github.com/mojaloop/sdk-scheme-adapter/commit/41efe48781421f3e05d35b533ba9bdcbca7c2ae0))

### [24.10.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.10.0...v24.10.1) (2025-06-09)


### Chore

* **csi-1494:** more restarting logic ([#587](https://github.com/mojaloop/sdk-scheme-adapter/issues/587)) ([fcaa375](https://github.com/mojaloop/sdk-scheme-adapter/commit/fcaa3753ccb974669f1814d2cd7ca031305b8e8f))

## [24.10.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.7...v24.10.0) (2025-06-05)


### Features

* bump up the node version to v22.15.1 ([#586](https://github.com/mojaloop/sdk-scheme-adapter/issues/586)) ([2c09d28](https://github.com/mojaloop/sdk-scheme-adapter/commit/2c09d28363d065c826899b5613c148dc8d0dd0b4))

### [24.9.7](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.6...v24.9.7) (2025-06-02)


### Chore

* **deps:** bump undici from 6.21.1 to 6.21.3 ([#583](https://github.com/mojaloop/sdk-scheme-adapter/issues/583)) ([b2d51ad](https://github.com/mojaloop/sdk-scheme-adapter/commit/b2d51adaa37b1c01b4433c3e028ef17c33ec0347))

### [24.9.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.5...v24.9.6) (2025-06-01)


### Chore

* fix faulty jws replacement logic  [@kleyow](https://github.com/kleyow) ([#585](https://github.com/mojaloop/sdk-scheme-adapter/issues/585)) ([efa7ce1](https://github.com/mojaloop/sdk-scheme-adapter/commit/efa7ce19f869a601f868f57ea569202110c9d7f9))

### [24.9.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.4...v24.9.5) (2025-05-30)


### Chore

* hot mutate peerJwsKeys instead of restart ([#584](https://github.com/mojaloop/sdk-scheme-adapter/issues/584)) ([08983fc](https://github.com/mojaloop/sdk-scheme-adapter/commit/08983fcc5ab7cde0042cb3e17545d581accb9d3a))

### [24.9.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.3...v24.9.4) (2025-05-30)


### Chore

* restart inbound on diff peerJwsKeys ([#582](https://github.com/mojaloop/sdk-scheme-adapter/issues/582)) ([c388481](https://github.com/mojaloop/sdk-scheme-adapter/commit/c388481185ff7aab08c6e6151825adc849bf6124))

### [24.9.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.2...v24.9.3) (2025-05-27)


### Chore

* updated sdk-s-c ([#580](https://github.com/mojaloop/sdk-scheme-adapter/issues/580)) ([46b4fd4](https://github.com/mojaloop/sdk-scheme-adapter/commit/46b4fd4e46a830071073583bbe6e2e777fe04c7a))

### [24.9.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.1...v24.9.2) (2025-05-22)


### Chore

* ignore peer_jws notify messages instead of broadcasting error ([#579](https://github.com/mojaloop/sdk-scheme-adapter/issues/579)) ([ff15316](https://github.com/mojaloop/sdk-scheme-adapter/commit/ff15316b1e86bf1d89829e36a41cd36e5009698b))

### [24.9.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.9.0...v24.9.1) (2025-05-20)


### Chore

* remove gateway headers when returning ping request ([#578](https://github.com/mojaloop/sdk-scheme-adapter/issues/578)) ([a4b0aae](https://github.com/mojaloop/sdk-scheme-adapter/commit/a4b0aaeccf271d62e192275cdd44686e5faee98b))

## [24.9.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.8.0...v24.9.0) (2025-04-22)


### Features

* **csi-1408:** added InboundPingModel ([#574](https://github.com/mojaloop/sdk-scheme-adapter/issues/574)) ([ef84eee](https://github.com/mojaloop/sdk-scheme-adapter/commit/ef84eee0d4ca0fe3c6c84fb72cca196b4ffd707b)), closes [#573](https://github.com/mojaloop/sdk-scheme-adapter/issues/573)

## [24.8.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.7.0...v24.8.0) (2025-04-15)


### Features

* **csi-1348:** use updated AxiosHttpRequester ([#572](https://github.com/mojaloop/sdk-scheme-adapter/issues/572)) ([93cf0e1](https://github.com/mojaloop/sdk-scheme-adapter/commit/93cf0e1f888afe1cdcbcf4bd22e66dc967283d05))

## [24.7.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.6.3...v24.7.0) (2025-04-05)


### Features

* move heartbeat before client attempts connection ([#570](https://github.com/mojaloop/sdk-scheme-adapter/issues/570)) ([5a7c36a](https://github.com/mojaloop/sdk-scheme-adapter/commit/5a7c36a0a16fc9dfb63b6bb827ed8b10aca1c619))

### [24.6.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.6.2...v24.6.3) (2025-03-27)


### Chore

* **csi-1321:** update deps ([#567](https://github.com/mojaloop/sdk-scheme-adapter/issues/567)) ([b547e61](https://github.com/mojaloop/sdk-scheme-adapter/commit/b547e6129f01dc2a2b9465a004ab5a5d0e358923))

### [24.6.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.6.1...v24.6.2) (2025-03-24)


### Chore

* remove misleading currency response ([#568](https://github.com/mojaloop/sdk-scheme-adapter/issues/568)) ([3792454](https://github.com/mojaloop/sdk-scheme-adapter/commit/3792454ba6334870f0f284bf58ddf94f18c1f337))

### [24.6.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.6.0...v24.6.1) (2025-03-24)


### Bug Fixes

* datetime property ([#566](https://github.com/mojaloop/sdk-scheme-adapter/issues/566)) ([6c400df](https://github.com/mojaloop/sdk-scheme-adapter/commit/6c400dfd593cf14642d7931f856d4a8b75a53617))

## [24.6.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.5.0...v24.6.0) (2025-03-24)


### Features

* add ajv-formats package and integrate with OpenAPI backend validation ([#565](https://github.com/mojaloop/sdk-scheme-adapter/issues/565)) ([2de111c](https://github.com/mojaloop/sdk-scheme-adapter/commit/2de111c18cce717e8cb55fd50594d4a8b31b5ad3))

## [24.5.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.4.1...v24.5.0) (2025-03-23)


### Features

* update accounts to handle non currency tied participants ([#564](https://github.com/mojaloop/sdk-scheme-adapter/issues/564)) ([9e2c1da](https://github.com/mojaloop/sdk-scheme-adapter/commit/9e2c1da42042b461be813a30ab0a083a85f8e4e4))

### [24.4.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.4.0...v24.4.1) (2025-03-20)


### Bug Fixes

* **csi-1328:** add sdk 2.1 spec files for ttksims ([#563](https://github.com/mojaloop/sdk-scheme-adapter/issues/563)) ([b5e498e](https://github.com/mojaloop/sdk-scheme-adapter/commit/b5e498ee7bf22fd48c6c2d2c4d53347b72ee70cc))

## [24.4.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.3.2...v24.4.0) (2025-03-19)


### Features

* **csi-1244:** delete account endpoint ([#553](https://github.com/mojaloop/sdk-scheme-adapter/issues/553)) ([29efe6e](https://github.com/mojaloop/sdk-scheme-adapter/commit/29efe6eac8ec0b8664ef1e42e132976a6fdd5470))

### [24.3.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.3.1...v24.3.2) (2025-03-10)


### Chore

* fix axios high vulnerability ([#561](https://github.com/mojaloop/sdk-scheme-adapter/issues/561)) ([f118cc4](https://github.com/mojaloop/sdk-scheme-adapter/commit/f118cc48fda089e4f21fdd26a190eea0df1f5318))

### [24.3.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.3.0...v24.3.1) (2025-03-10)


### Chore

* fix vulnerabilities ([#560](https://github.com/mojaloop/sdk-scheme-adapter/issues/560)) ([72314be](https://github.com/mojaloop/sdk-scheme-adapter/commit/72314bed24053b210b691aaad1621b7070e540df))

## [24.3.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.2.0...v24.3.0) (2025-03-10)


### Features

* **csi-1253:** switched to use ContextLogger ([#558](https://github.com/mojaloop/sdk-scheme-adapter/issues/558)) ([5861cf6](https://github.com/mojaloop/sdk-scheme-adapter/commit/5861cf686a7e4de900d77f453f0e17b293471ef0))

## [24.2.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.1.3...v24.2.0) (2025-03-05)


### Features

* add code to restart sdk on broken control client connection ([#555](https://github.com/mojaloop/sdk-scheme-adapter/issues/555)) ([4ce10e8](https://github.com/mojaloop/sdk-scheme-adapter/commit/4ce10e8c1385471e1cf33fc0abe923210167a099))
* **csi-1210:** added OTel header to Outbound/Inbound TransfersModel ([#552](https://github.com/mojaloop/sdk-scheme-adapter/issues/552)) ([cbbd0b7](https://github.com/mojaloop/sdk-scheme-adapter/commit/cbbd0b7e0e26eb85d04178a1e8cdb2120b9f4f6f))


### Chore

* add better service checks to docker compose ([#556](https://github.com/mojaloop/sdk-scheme-adapter/issues/556)) ([ba0d7f0](https://github.com/mojaloop/sdk-scheme-adapter/commit/ba0d7f04ba7a138363c85edad5ba0bef0b7e5302))
* add heartbeat to test server ([#557](https://github.com/mojaloop/sdk-scheme-adapter/issues/557)) ([5d7b628](https://github.com/mojaloop/sdk-scheme-adapter/commit/5d7b6284e93c081359089f6865c726f05d2f44b9))

### [24.1.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.1.2...v24.1.3) (2025-02-25)


### Chore

* update src code headers pi26 ([#548](https://github.com/mojaloop/sdk-scheme-adapter/issues/548)) ([631a1ff](https://github.com/mojaloop/sdk-scheme-adapter/commit/631a1ffe4b62a3998bbb7e2c7c9dd7c61428fe49))

### [24.1.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.1.1...v24.1.2) (2025-02-25)


### Chore

* fixed logLevel ([#547](https://github.com/mojaloop/sdk-scheme-adapter/issues/547)) ([f88a464](https://github.com/mojaloop/sdk-scheme-adapter/commit/f88a4642cad323dca80bbfd57a590b8c8bae9d87))

### [24.1.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.1.0...v24.1.1) (2025-02-25)


### Chore

* **csi-1237:** improved logging ([#546](https://github.com/mojaloop/sdk-scheme-adapter/issues/546)) ([41af8db](https://github.com/mojaloop/sdk-scheme-adapter/commit/41af8dbc23412514a241c635888920ff27edfa6e))

## [24.1.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.8...v24.1.0) (2025-02-21)


### Features

* pass kyc data to transfers ([#545](https://github.com/mojaloop/sdk-scheme-adapter/issues/545)) ([298de0d](https://github.com/mojaloop/sdk-scheme-adapter/commit/298de0d89bceb287501d6efcc5794a0bd2cc466f))

### [24.0.8](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.7...v24.0.8) (2025-02-12)


### Bug Fixes

* **csi-1170:** fix fxQuote with RECEIVE amountType ([#542](https://github.com/mojaloop/sdk-scheme-adapter/issues/542)) ([b9b1c8e](https://github.com/mojaloop/sdk-scheme-adapter/commit/b9b1c8e8c4d1decbd624cbd20534f069b4f25952))

### [24.0.7](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.6...v24.0.7) (2025-02-10)


### Bug Fixes

* **csi-1191:** log server restarts more accurately ([#543](https://github.com/mojaloop/sdk-scheme-adapter/issues/543)) ([c325ed0](https://github.com/mojaloop/sdk-scheme-adapter/commit/c325ed0d8a0902831f3f1b2dc5868d76025faa33))

### [24.0.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.5...v24.0.6) (2025-02-04)


### Chore

* update build orb version to 1.0.50 ([#541](https://github.com/mojaloop/sdk-scheme-adapter/issues/541)) ([78a78c9](https://github.com/mojaloop/sdk-scheme-adapter/commit/78a78c98e392ba0dd932ab192c4b4a4f0e9fc1ae))

### [24.0.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.4...v24.0.5) (2025-02-03)


### Bug Fixes

* **csi-1159:** post /quoterequest payload's extensionlist internal form fix ([#539](https://github.com/mojaloop/sdk-scheme-adapter/issues/539)) ([4877f9f](https://github.com/mojaloop/sdk-scheme-adapter/commit/4877f9fbbf4d263525a78f5fc7262126e7fb5c37))


### Chore

* **release:** 25.0.0 [skip ci] ([4b79333](https://github.com/mojaloop/sdk-scheme-adapter/commit/4b793337c01fc1ae8afd8c34c57c1a227fa12b66))
* revert version ([#540](https://github.com/mojaloop/sdk-scheme-adapter/issues/540)) ([99da6b4](https://github.com/mojaloop/sdk-scheme-adapter/commit/99da6b495673c9ef9e00c4befc532a716c25ed1c))

## [25.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.4...v25.0.0) (2025-02-03)


### Bug Fixes

* **csi-1159:** post /quoterequest payload's extensionlist internal form fix ([#539](https://github.com/mojaloop/sdk-scheme-adapter/issues/539)) ([4877f9f](https://github.com/mojaloop/sdk-scheme-adapter/commit/4877f9fbbf4d263525a78f5fc7262126e7fb5c37))

### [24.0.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.3...v24.0.4) (2025-01-30)


### Bug Fixes

* make the npm option in package json public ([#537](https://github.com/mojaloop/sdk-scheme-adapter/issues/537)) ([3562070](https://github.com/mojaloop/sdk-scheme-adapter/commit/3562070712bb28c60eecb52aa450e5fd590a87a6))

### [24.0.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.2...v24.0.3) (2025-01-29)


### Chore

* maintenance updates pi26 ([#536](https://github.com/mojaloop/sdk-scheme-adapter/issues/536)) ([e69f239](https://github.com/mojaloop/sdk-scheme-adapter/commit/e69f239e206fc674588521accff62e316da3471a))

### [24.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.1...v24.0.2) (2025-01-28)


### Bug Fixes

* **csi-1130:** quote request extensions ([#535](https://github.com/mojaloop/sdk-scheme-adapter/issues/535)) ([b301893](https://github.com/mojaloop/sdk-scheme-adapter/commit/b301893af9666eab0d91ef69942714ae5751c1d2))

### [24.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v24.0.0...v24.0.1) (2025-01-27)


### Chore

* audit fix ([#533](https://github.com/mojaloop/sdk-scheme-adapter/issues/533)) ([2c29417](https://github.com/mojaloop/sdk-scheme-adapter/commit/2c29417f04ff44524c729958eb6d72d8dd7eee7e))
* update licenses and deps ([#532](https://github.com/mojaloop/sdk-scheme-adapter/issues/532)) ([ee9c68f](https://github.com/mojaloop/sdk-scheme-adapter/commit/ee9c68f53fd240c4fcb55eef917f386ba92aff9d))

## [24.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.5.1...v24.0.0) (2025-01-27)


### ⚠ BREAKING CHANGES

* add iso 20022 compatibility (#527)

### Features

* add iso 20022 compatibility ([#527](https://github.com/mojaloop/sdk-scheme-adapter/issues/527)) ([3665d58](https://github.com/mojaloop/sdk-scheme-adapter/commit/3665d5841a3f6a67ca95d3bc43f2e673133f7261)), closes [#458](https://github.com/mojaloop/sdk-scheme-adapter/issues/458)


### Chore

* **deps:** bump @babel/traverse from 7.20.1 to 7.24.1 ([#475](https://github.com/mojaloop/sdk-scheme-adapter/issues/475)) ([35b17c8](https://github.com/mojaloop/sdk-scheme-adapter/commit/35b17c8f825411c3f70b7fe5282cd9fae40feb93))
* **deps:** bump ip from 2.0.0 to 2.0.1 ([#478](https://github.com/mojaloop/sdk-scheme-adapter/issues/478)) ([bcffbb9](https://github.com/mojaloop/sdk-scheme-adapter/commit/bcffbb946bd7651a58a8f4b13689abce8a7df8f9))
* **deps:** bump tar from 6.1.12 to 6.2.1 ([#479](https://github.com/mojaloop/sdk-scheme-adapter/issues/479)) ([5540e2b](https://github.com/mojaloop/sdk-scheme-adapter/commit/5540e2beb6cb0b6d0260a2bf9e8f28dfab4a02bc))
* **deps:** bump undici from 5.28.3 to 5.28.4 ([#474](https://github.com/mojaloop/sdk-scheme-adapter/issues/474)) ([631ca31](https://github.com/mojaloop/sdk-scheme-adapter/commit/631ca311bc25faf3d26e2f590bcc83abeb444faf))
* **moja-tools-bot:** update license md file ([#501](https://github.com/mojaloop/sdk-scheme-adapter/issues/501)) ([82e4ecb](https://github.com/mojaloop/sdk-scheme-adapter/commit/82e4ecb4eda82be8c0a435914577c1d1ad33d497))

### [23.5.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.5.0...v23.5.1) (2024-03-19)


### Chore

* **mojaloop/#3815:** fix logger on restart  ([#473](https://github.com/mojaloop/sdk-scheme-adapter/issues/473)) ([5c41284](https://github.com/mojaloop/sdk-scheme-adapter/commit/5c41284692991dac9b12cc36503171aef00f9096))

## [23.5.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.4.1...v23.5.0) (2024-03-19)


### Features

* **infitx/iprod-93:** used https.Agent for WSO2 requests in api-svc ([#457](https://github.com/mojaloop/sdk-scheme-adapter/issues/457)) ([150547a](https://github.com/mojaloop/sdk-scheme-adapter/commit/150547a9fdf1a0673c64324960b45ce794ea7382))

### [23.4.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.4.0...v23.4.1) (2024-03-13)


### Bug Fixes

* **mojaloop/#3750:** add timer for party lookup in cache ([#471](https://github.com/mojaloop/sdk-scheme-adapter/issues/471)) ([bfd076f](https://github.com/mojaloop/sdk-scheme-adapter/commit/bfd076f97c6b95a6d77509af2591480a6110be82)), closes [mojaloop/#3750](https://github.com/mojaloop/project/issues/3750)

## [23.4.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.3.1...v23.4.0) (2024-02-21)


### Features

* **mojaloop/#3750:** add log level enabled checking ([#468](https://github.com/mojaloop/sdk-scheme-adapter/issues/468)) ([345d9fc](https://github.com/mojaloop/sdk-scheme-adapter/commit/345d9fc808f457bd528fdbc1dff65b3c1a2b37ca)), closes [mojaloop/#3750](https://github.com/mojaloop/project/issues/3750)

### [23.3.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.3.0...v23.3.1) (2024-02-19)


### Chore

* **mojaloop/#3750:** optimize logging ([#467](https://github.com/mojaloop/sdk-scheme-adapter/issues/467)) ([abd88aa](https://github.com/mojaloop/sdk-scheme-adapter/commit/abd88aa537041771997ebb92f050ed7351865932)), closes [mojaloop/#3750](https://github.com/mojaloop/project/issues/3750)

## [23.3.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.1.1...v23.3.0) (2024-02-13)


### Features

* **mojaloop/#3670:** add standard components lib update for k6 validation  ([#465](https://github.com/mojaloop/sdk-scheme-adapter/issues/465)) ([9578241](https://github.com/mojaloop/sdk-scheme-adapter/commit/9578241c128f592019df29bcb4b2b8eb46fe311f)), closes [mojaloop/#3670](https://github.com/mojaloop/project/issues/3670)

### [23.1.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.1.0...v23.1.1) (2023-07-10)


### Bug Fixes

* protobuff vuln issue ([#455](https://github.com/mojaloop/sdk-scheme-adapter/issues/455)) ([fa600ad](https://github.com/mojaloop/sdk-scheme-adapter/commit/fa600ad0d84b5586cc1d1b2747fc6eca51ac8050)), closes [#3386](https://github.com/mojaloop/sdk-scheme-adapter/issues/3386)


### Chore

* fix to snapshot version ([#456](https://github.com/mojaloop/sdk-scheme-adapter/issues/456)) ([e5c47c9](https://github.com/mojaloop/sdk-scheme-adapter/commit/e5c47c9cb47fd618dfc2274a057108fb561432f6))
* **mojaloop/#3386:** sdk nodejs maintenance upgrade ([#453](https://github.com/mojaloop/sdk-scheme-adapter/issues/453)) ([9ac931a](https://github.com/mojaloop/sdk-scheme-adapter/commit/9ac931ae17f7f30c3ef9e25e57f0830d57349e34)), closes [mojaloop/#3386](https://github.com/mojaloop/project/issues/3386)

## [23.1.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.0.2...v23.1.0) (2023-07-07)


### Features

* **mojaloop/#3264:** tls cert reload issue ([#454](https://github.com/mojaloop/sdk-scheme-adapter/issues/454)) ([d5fa071](https://github.com/mojaloop/sdk-scheme-adapter/commit/d5fa071013580ae951a0c81968400b0131828322)), closes [mojaloop/#3264](https://github.com/mojaloop/project/issues/3264)

### [23.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.0.1...v23.0.2) (2023-06-15)

### [23.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v23.0.0...v23.0.1) (2023-06-15)


### Bug Fixes

* **mojaloop/#3382:** sdk-scheme-adapter config.trxReqEndpoint is not being set ([#451](https://github.com/mojaloop/sdk-scheme-adapter/issues/451)) ([c29a81d](https://github.com/mojaloop/sdk-scheme-adapter/commit/c29a81db5cdb673c21a96c0185eade9cb4b36e3c)), closes [mojaloop/#3382](https://github.com/mojaloop/project/issues/3382)


### Documentation

* update CHANGELOG.md [skip ci] ([#450](https://github.com/mojaloop/sdk-scheme-adapter/issues/450)) ([3b302be](https://github.com/mojaloop/sdk-scheme-adapter/commit/3b302bef13cecf16659f77ffa5aaf60eed8ee623))

## [23.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v22.0.2...v23.0.0) (2023-06-06)


### ⚠ BREAKING CHANGES

* **mojaloop/3344:** Changes to the RequestToPay and RequestToPayTransfer operations to ensure alignment with the FSPIOP v1.1 specifications, see [SDK Backend API](https://github.com/mojaloop/api-snippets/compare/v17.1.0...v17.2.0#diff-10028ebe8e69dc8dabdda64ce187e7e7aa953456b9f925a41bf7fdc91d0d8695), [SDK Outbound API](https://github.com/mojaloop/api-snippets/compare/v17.1.0...v17.2.0#diff-18017d197f177e339457590d33522aad3ebb5181d6ea64c17325de039904bd8c), and [Design Documentation](https://github.com/mojaloop/documentation/pull/413) for more information.

### Features

* **mojaloop/3344:** enhance SDK Scheme Adaptor to support the request to Pay use case ([#446](https://github.com/mojaloop/sdk-scheme-adapter/issues/446)) ([388f1df](https://github.com/mojaloop/sdk-scheme-adapter/commit/388f1dfb2db963a262cf26744d16b44434120536)), closes [mojaloop/#3344](https://github.com/mojaloop/project/issues/3344)

### Maintenance
* fix: updates for nx v16 changes ([#449](https://github.com/mojaloop/sdk-scheme-adapter/pull/449))

### [22.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v22.0.1...v22.0.2) (2023-04-27)


### Bug Fixes

* **mojaloop/3285:** request to pay scenario field format ([#442](https://github.com/mojaloop/sdk-scheme-adapter/issues/442)) ([7121e12](https://github.com/mojaloop/sdk-scheme-adapter/commit/7121e1257db9aac7f2d5fbdd1c9f49cda5c7002e))

### [22.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v22.0.0...v22.0.1) (2023-02-28)


### Bug Fixes

* **mojaloop/3137:** bulk transactions sdk crash ([#440](https://github.com/mojaloop/sdk-scheme-adapter/issues/440)) ([acb7a01](https://github.com/mojaloop/sdk-scheme-adapter/commit/acb7a0172a3a43d0cc20350622ae68162f4b9252))

## [22.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.6.1...v22.0.0) (2023-02-17)


### Bug Fixes

* **mojaloop/3132:** wso2 auth fix fspiop handler ([#437](https://github.com/mojaloop/sdk-scheme-adapter/issues/437)) ([4260361](https://github.com/mojaloop/sdk-scheme-adapter/commit/4260361f537606de15d114da3aa897e6124e1a34))

### [21.6.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.6.0...v21.6.1) (2023-02-14)


### Bug Fixes

* **mojaloop/2891:** fix outbound fspiop headers ([#436](https://github.com/mojaloop/sdk-scheme-adapter/issues/436)) ([bfce0b0](https://github.com/mojaloop/sdk-scheme-adapter/commit/bfce0b097d40d565da47b5c56a0e7a84ff47fb1d))

## [21.6.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.5.2...v21.6.0) (2023-01-19)


### Features

* **mojaloop/#3053:** add support for subscenarios to backend, outboud and ilp ([#430](https://github.com/mojaloop/sdk-scheme-adapter/issues/430)) ([f6c739a](https://github.com/mojaloop/sdk-scheme-adapter/commit/f6c739a93ab6e64a0bd824ed31fc45e1ec56c948)), closes [mojaloop/#3053](https://github.com/mojaloop/project/issues/3053)

### [21.5.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.5.1...v21.5.2) (2022-12-16)


### Chore

* **mojaloop/#3074:** sync DFSP backend api with api-snippets ([#428](https://github.com/mojaloop/sdk-scheme-adapter/issues/428)) ([edf601e](https://github.com/mojaloop/sdk-scheme-adapter/commit/edf601ea407c5d8624c3cc2d8ff96e012805a71e)), closes [mojaloop/#3074](https://github.com/mojaloop/project/issues/3074)

### [21.5.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.5.0...v21.5.1) (2022-12-14)


### Chore

* sort SDK backend api and upgrade dependencies ([#429](https://github.com/mojaloop/sdk-scheme-adapter/issues/429)) ([75bb92a](https://github.com/mojaloop/sdk-scheme-adapter/commit/75bb92a99512e7879003ddd5bbc11b7ba5206814))

## [21.5.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.4.0...v21.5.0) (2022-11-24)


### Features

* **mojaloop/3023:** align ttk func tests from ttk testcases repo ([#425](https://github.com/mojaloop/sdk-scheme-adapter/issues/425)) ([973faa7](https://github.com/mojaloop/sdk-scheme-adapter/commit/973faa7bd09e69608b324fb754c20d2a0719da85))


### Chore

* **mojaloop/#3018:** update documentation for transferId refactor [skip ci] ([#424](https://github.com/mojaloop/sdk-scheme-adapter/issues/424)) ([9680e32](https://github.com/mojaloop/sdk-scheme-adapter/commit/9680e325830f557fa778d31e1610a86901361af1)), closes [mojaloop/#3018](https://github.com/mojaloop/project/issues/3018)

## [21.4.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.5...v21.4.0) (2022-11-12)


### Features

* **mojaloop/3018:** [SDK-Scheme-Adapter] TransactionId is being used instead of TransferId ([#422](https://github.com/mojaloop/sdk-scheme-adapter/issues/422)) ([5d349fe](https://github.com/mojaloop/sdk-scheme-adapter/commit/5d349fe066f26629298e3e53dec3cd2bc6b57126))

### [21.3.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.4...v21.3.5) (2022-11-11)


### Bug Fixes

* fix logic to prune acceptParty false quote response ([#423](https://github.com/mojaloop/sdk-scheme-adapter/issues/423)) ([6360c6c](https://github.com/mojaloop/sdk-scheme-adapter/commit/6360c6c12390f9507cb4549fb7e6ab0eaadeb151))

### [21.3.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.3...v21.3.4) (2022-11-11)


### Bug Fixes

* fix quote last error missing on batch failure response ([#421](https://github.com/mojaloop/sdk-scheme-adapter/issues/421)) ([bf65415](https://github.com/mojaloop/sdk-scheme-adapter/commit/bf65415aa82e895f0181748ec0fd14ed09f56134))

### [21.3.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.2...v21.3.3) (2022-11-10)


### Bug Fixes

* **mojaloop/3017:** callbacks count comparison logic ([#419](https://github.com/mojaloop/sdk-scheme-adapter/issues/419)) ([56e1db0](https://github.com/mojaloop/sdk-scheme-adapter/commit/56e1db02a7c741dbedac05e320b4208cc06d02ea))

### [21.3.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.1...v21.3.2) (2022-11-09)


### Bug Fixes

* fix party lasterror logic ([a232def](https://github.com/mojaloop/sdk-scheme-adapter/commit/a232def8e7e972369ffd0aff9012ddc7bc4fb9e2))

### [21.3.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.3.0...v21.3.1) (2022-11-09)


### Bug Fixes

* fix missing party error ([#418](https://github.com/mojaloop/sdk-scheme-adapter/issues/418)) ([54d858c](https://github.com/mojaloop/sdk-scheme-adapter/commit/54d858c39ec40109e88816a8465fd24010ebd469))

## [21.3.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.2.0...v21.3.0) (2022-11-09)


### Features

* **mojaloop/3000:** higher capacity bulk tests for load charact... ([cd14508](https://github.com/mojaloop/sdk-scheme-adapter/commit/cd145081007d4a47888fac3e6eaaa33e1eb95634))

## [21.2.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.1.1...v21.2.0) (2022-11-08)


### Features

* added two payee sdks and ttk as hub in func tests ([#413](https://github.com/mojaloop/sdk-scheme-adapter/issues/413)) ([42a9d4a](https://github.com/mojaloop/sdk-scheme-adapter/commit/42a9d4a1c0625f33dda7a5f26e3ca29de00a4a28))


### Bug Fixes

* remove transactionId from required from sdk api spec ([#417](https://github.com/mojaloop/sdk-scheme-adapter/issues/417)) ([c391a21](https://github.com/mojaloop/sdk-scheme-adapter/commit/c391a217e88bf03e6a8959233fb8a46ca85dd798))

### [21.1.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.1.0...v21.1.1) (2022-11-07)


### Bug Fixes

* update party callback handling ([#416](https://github.com/mojaloop/sdk-scheme-adapter/issues/416)) ([e51aa79](https://github.com/mojaloop/sdk-scheme-adapter/commit/e51aa7946e295d0f37dca43f326665c392f48532))


### Chore

* dep update ([d43c618](https://github.com/mojaloop/sdk-scheme-adapter/commit/d43c61827aab23eb3930e6f47590ab24376473ed))

## [21.1.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.0.1...v21.1.0) (2022-11-04)


### Features

* **mojaloop/2949:** [sdk-scheme-adapter][private-shared-lib] Update private-shared-lib to use v0.2 ([#414](https://github.com/mojaloop/sdk-scheme-adapter/issues/414)) ([b313a72](https://github.com/mojaloop/sdk-scheme-adapter/commit/b313a7298a3050dd3c47314abaffb2b4eeb122c6))


### Chore

* bump deps ([#415](https://github.com/mojaloop/sdk-scheme-adapter/issues/415)) ([d4eb87d](https://github.com/mojaloop/sdk-scheme-adapter/commit/d4eb87ded2b293a1caa57dcf30dc1accb758404f))
* remove max items from put bulkTransactions ([#412](https://github.com/mojaloop/sdk-scheme-adapter/issues/412)) ([443bd92](https://github.com/mojaloop/sdk-scheme-adapter/commit/443bd92e13e3b9e7971c7f791cb090207fbf2d17))

### [21.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v21.0.0...v21.0.1) (2022-11-03)


### Bug Fixes

* correct internal/external bulk quote convert function ([#411](https://github.com/mojaloop/sdk-scheme-adapter/issues/411)) ([76184be](https://github.com/mojaloop/sdk-scheme-adapter/commit/76184beb57bcf781472f64566ed9133ec395f442))

## [21.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v20.0.0...v21.0.0) (2022-11-02)


### ⚠ BREAKING CHANGES

* **mojaloop/2998:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]
* **mojaloop/2998:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]
* **mojaloop/2998:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]

### Features

* **mojaloop/2998:** change ttk apis to async ([#409](https://github.com/mojaloop/sdk-scheme-adapter/issues/409)) ([8cdc08b](https://github.com/mojaloop/sdk-scheme-adapter/commit/8cdc08b4e80a8d01b2cf86c7ef46106076397a2b)), closes [#323](https://github.com/mojaloop/sdk-scheme-adapter/issues/323) [#326](https://github.com/mojaloop/sdk-scheme-adapter/issues/326) [#337](https://github.com/mojaloop/sdk-scheme-adapter/issues/337) [#327](https://github.com/mojaloop/sdk-scheme-adapter/issues/327) [#328](https://github.com/mojaloop/sdk-scheme-adapter/issues/328) [#329](https://github.com/mojaloop/sdk-scheme-adapter/issues/329) [mojaloop/#2811](https://github.com/mojaloop/project/issues/2811)


### Chore

* fix version rc [skip ci] ([c13b4b1](https://github.com/mojaloop/sdk-scheme-adapter/commit/c13b4b13859d5085406209919a1315a13bea7ea6))
* upgraded dependencies for v21 release ([#410](https://github.com/mojaloop/sdk-scheme-adapter/issues/410)) ([a088ece](https://github.com/mojaloop/sdk-scheme-adapter/commit/a088ece31761b35851cdf36e23ec5a72b7f699cc))

## [20.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v19.0.1...v20.0.0) (2022-10-31)


### ⚠ BREAKING CHANGES

* **mojaloop/#2990:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]
* **mojaloop/#2990:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]
* **mojaloop/#2990:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

* fix: updated dependencies

* chore(release): 18.0.0 [skip ci]

### Features

* **mojaloop/#2990:** add bulk transfers MVP functionality ([#407](https://github.com/mojaloop/sdk-scheme-adapter/issues/407)) ([42a6e12](https://github.com/mojaloop/sdk-scheme-adapter/commit/42a6e128a460e8ee9f0f7d8aa3f6969938ecae8c)), closes [mojaloop/#2990](https://github.com/mojaloop/project/issues/2990)

### [19.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v19.0.0...v19.0.1) (2022-08-24)


### Bug Fixes

* **mojaloop/2886:** fix bulk-quotes and bulk-transfers functionality ([#344](https://github.com/mojaloop/sdk-scheme-adapter/issues/344)) ([85f308b](https://github.com/mojaloop/sdk-scheme-adapter/commit/85f308be589b41f0c7281c65163d791b8052accf))

## [19.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v18.0.2...v19.0.0) (2022-07-28)


### ⚠ BREAKING CHANGES

* use updated outbound OpenAPI specification from api-snippets (#340)

### Features

* use updated outbound OpenAPI specification from api-snippets ([#340](https://github.com/mojaloop/sdk-scheme-adapter/issues/340)) ([92eb491](https://github.com/mojaloop/sdk-scheme-adapter/commit/92eb4918fcbebc4532ebd1434aa7c565822e15bd))

### [18.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v18.0.1...v18.0.2) (2022-07-27)


### Bug Fixes

* ws-connection-issue ([#339](https://github.com/mojaloop/sdk-scheme-adapter/issues/339)) ([e29e158](https://github.com/mojaloop/sdk-scheme-adapter/commit/e29e158807d1c758e18418752339b8b10d42377b))


### Chore

* updates to readme for header badges [skip ci] ([#334](https://github.com/mojaloop/sdk-scheme-adapter/issues/334)) ([415bb33](https://github.com/mojaloop/sdk-scheme-adapter/commit/415bb3380a17cfd35841095bb9b2f399e969f5c6))

### [18.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v18.0.0...v18.0.1) (2022-07-12)


### Chore

* added .npmignore so that the test folder is not included when publishing packages ([#332](https://github.com/mojaloop/sdk-scheme-adapter/issues/332)) ([602b3ab](https://github.com/mojaloop/sdk-scheme-adapter/commit/602b3abfe861123623768e2a1c3497063ce4b909))
* uodated deps ([#333](https://github.com/mojaloop/sdk-scheme-adapter/issues/333)) ([7f9e027](https://github.com/mojaloop/sdk-scheme-adapter/commit/7f9e0277ff760ad22ab29dc3abee20322030d7dc))

## [18.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v17.0.1...v18.0.0) (2022-07-11)


### ⚠ BREAKING CHANGES

* **mojaloop/#2811:** docker image now uses `/opt/app` instead of the root folder which will impact config mounts, and the secrets folder is no longer included in the docker image which aligns with best practices. Both these changes should NOT be a breaking change but I have marked them as such to make this change more obvious.

### Bug Fixes

* **mojaloop/#2811:** sdk-scheme-adapter sending incorrect transferState on a PUT transfers Callback ([#331](https://github.com/mojaloop/sdk-scheme-adapter/issues/331)) ([f7e450c](https://github.com/mojaloop/sdk-scheme-adapter/commit/f7e450cc2568f70f6c9abbb39d9c2186787c31b7)), closes [mojaloop/#2811](https://github.com/mojaloop/project/issues/2811)
* updated dependencies ([6500476](https://github.com/mojaloop/sdk-scheme-adapter/commit/650047699ce7679d21a08daa1fb3cf2956b0e514))

### [17.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v17.0.0...v17.0.1) (2022-07-04)


### Bug Fixes

* creating inbound server ([#329](https://github.com/mojaloop/sdk-scheme-adapter/issues/329)) ([962420f](https://github.com/mojaloop/sdk-scheme-adapter/commit/962420f6fed02722c5a9aeee6c108b6fbc9f021d))

## [17.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v15.0.1...v17.0.0) (2022-07-04)


### ⚠ BREAKING CHANGES

* add dummy pr to major version bump due to unsquashed title (#327)

### Features

* suppress health check logs ([#328](https://github.com/mojaloop/sdk-scheme-adapter/issues/328)) ([64fadde](https://github.com/mojaloop/sdk-scheme-adapter/commit/64faddea8307aa0c19d56466d0afe8f8208c4d66))


### Chore

* add dummy pr to major version bump due to unsquashed title ([#327](https://github.com/mojaloop/sdk-scheme-adapter/issues/327)) ([ff0f29b](https://github.com/mojaloop/sdk-scheme-adapter/commit/ff0f29b7ce560565ee21cf6ae84118e1b391b5b5))
* **release:** 16.0.0 [skip ci] ([0071c65](https://github.com/mojaloop/sdk-scheme-adapter/commit/0071c65c3665239d0a482e76498f9eec5c288043))

## [16.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v15.0.1...v16.0.0) (2022-07-01)


### ⚠ BREAKING CHANGES

* add dummy pr to major version bump due to unsquashed title (#327)

### Chore

* add dummy pr to major version bump due to unsquashed title ([#327](https://github.com/mojaloop/sdk-scheme-adapter/issues/327)) ([ff0f29b](https://github.com/mojaloop/sdk-scheme-adapter/commit/ff0f29b7ce560565ee21cf6ae84118e1b391b5b5))

### [15.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v15.0.0...v15.0.1) (2022-07-01)

## [15.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v14.0.0...v15.0.0) (2022-06-17)


### ⚠ BREAKING CHANGES

* added outbound bulk api (#320)

### Features

* added outbound bulk api ([#320](https://github.com/mojaloop/sdk-scheme-adapter/issues/320)) ([e2e83e9](https://github.com/mojaloop/sdk-scheme-adapter/commit/e2e83e99048a755b49123e91faa3acc03dded029))

## [14.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v13.0.4...v14.0.0) (2022-05-19)


### ⚠ BREAKING CHANGES

* bump nodejs version and update central services (#319)

### Features

* bump nodejs version and update central services ([#319](https://github.com/mojaloop/sdk-scheme-adapter/issues/319)) ([ee5a6da](https://github.com/mojaloop/sdk-scheme-adapter/commit/ee5a6da0650aa186114755c88889c441da6dfe8a))

### [13.0.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v13.0.3...v13.0.4) (2022-05-13)


### Bug Fixes

* reformat error information response ([#318](https://github.com/mojaloop/sdk-scheme-adapter/issues/318)) ([ed844b1](https://github.com/mojaloop/sdk-scheme-adapter/commit/ed844b1d2da6c58d3c61622c07c326bda3ca3b86))

### [13.0.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v13.0.2...v13.0.3) (2022-05-12)


### Bug Fixes

* correct party outbound response ([#317](https://github.com/mojaloop/sdk-scheme-adapter/issues/317)) ([752e8b4](https://github.com/mojaloop/sdk-scheme-adapter/commit/752e8b4d315a6e9c3b8ad4ff1b65761c41e3d721))

### [13.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v13.0.1...v13.0.2) (2022-05-12)


### Bug Fixes

* update outbound interface and response oa3 defs ([#316](https://github.com/mojaloop/sdk-scheme-adapter/issues/316)) ([50d23d8](https://github.com/mojaloop/sdk-scheme-adapter/commit/50d23d8562afdeeeef2203d6196473c7b0e484a5))

### [13.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v13.0.0...v13.0.1) (2022-05-11)


### Bug Fixes

* update package.json with main and type correct path ([#315](https://github.com/mojaloop/sdk-scheme-adapter/issues/315)) ([6d0f9b5](https://github.com/mojaloop/sdk-scheme-adapter/commit/6d0f9b541f79fa50cb6c89a3ac47cf97155f60ae))

## [13.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.3.0...v13.0.0) (2022-05-10)


### ⚠ BREAKING CHANGES

* merge in mojaloop-connector differences (#314)

### Refactors

* merge in mojaloop-connector differences ([#314](https://github.com/mojaloop/sdk-scheme-adapter/issues/314)) ([e2626f9](https://github.com/mojaloop/sdk-scheme-adapter/commit/e2626f97cd13da7dc3d6d5aaf1d8cadd82fcffcc))

## [12.3.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.2.3...v12.3.0) (2022-05-04)


### Features

* port over prom client metrics ([#312](https://github.com/mojaloop/sdk-scheme-adapter/issues/312)) ([8de66d5](https://github.com/mojaloop/sdk-scheme-adapter/commit/8de66d505b94cddb5e3b8e857ae491f85058d395))
* pull in live reconfiguration logic ([#313](https://github.com/mojaloop/sdk-scheme-adapter/issues/313)) ([ae5648a](https://github.com/mojaloop/sdk-scheme-adapter/commit/ae5648a500eaab80804db0298facc1e352482fb9))

### [12.2.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.2.2...v12.2.3) (2022-04-26)


### Refactors

* change config structure and remove unused code ([#311](https://github.com/mojaloop/sdk-scheme-adapter/issues/311)) ([c2e69e7](https://github.com/mojaloop/sdk-scheme-adapter/commit/c2e69e751daf7ad74ae213e8987946fdb84dd427))

### [12.2.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.2.1...v12.2.2) (2022-04-22)


### Bug Fixes

* make management url config option optional ([#310](https://github.com/mojaloop/sdk-scheme-adapter/issues/310)) ([93c4048](https://github.com/mojaloop/sdk-scheme-adapter/commit/93c4048d5a604be81ce90365ff3f9cd42b531fef))

### [12.2.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.2.0...v12.2.1) (2022-04-21)


### Chore

* **deps:** bump validator from 13.6.0 to 13.7.0 ([#309](https://github.com/mojaloop/sdk-scheme-adapter/issues/309)) ([3800820](https://github.com/mojaloop/sdk-scheme-adapter/commit/3800820b095fa86147189e836817c49b380b6814))

## [12.2.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.1.0...v12.2.0) (2022-04-21)


### Features

* port use payee FSPID as GET /parties destination header if provided ([#301](https://github.com/mojaloop/sdk-scheme-adapter/issues/301)) ([3ad0ba5](https://github.com/mojaloop/sdk-scheme-adapter/commit/3ad0ba5f745b459ff6d9484c83ac3f384faf34b2))

## [12.1.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.0.2...v12.1.0) (2022-04-21)


### Features

* port control client and service from ml connector ([#308](https://github.com/mojaloop/sdk-scheme-adapter/issues/308)) ([e6c963c](https://github.com/mojaloop/sdk-scheme-adapter/commit/e6c963c5e5faa17f6a39e0b70f34c3e3717ba090))


### Chore

* **deps:** bump async from 2.6.3 to 2.6.4 ([#305](https://github.com/mojaloop/sdk-scheme-adapter/issues/305)) ([a20d7fd](https://github.com/mojaloop/sdk-scheme-adapter/commit/a20d7fd0c324fcac948b30e5521fd798e387c6d3))
* **deps:** bump minimist from 1.2.5 to 1.2.6 ([#307](https://github.com/mojaloop/sdk-scheme-adapter/issues/307)) ([cf33fdc](https://github.com/mojaloop/sdk-scheme-adapter/commit/cf33fdc7691d29f07e36ea2460c2686333e5f449))
* **deps:** bump trim-off-newlines from 1.0.1 to 1.0.3 ([#306](https://github.com/mojaloop/sdk-scheme-adapter/issues/306)) ([086bee6](https://github.com/mojaloop/sdk-scheme-adapter/commit/086bee692f6c5ab12c7e3bcdd6ff8688d26ff69d))
* **deps:** bump urijs from 1.19.10 to 1.19.11 ([#304](https://github.com/mojaloop/sdk-scheme-adapter/issues/304)) ([17aebdc](https://github.com/mojaloop/sdk-scheme-adapter/commit/17aebdcae89169540a32d3ae61f7dadab24868c1))

### [12.0.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.0.1...v12.0.2) (2022-04-19)


### Chore

* move files out of src/ ([#300](https://github.com/mojaloop/sdk-scheme-adapter/issues/300)) ([b80f943](https://github.com/mojaloop/sdk-scheme-adapter/commit/b80f943760a2bfc09415c64fd31faf84782a523e))

### [12.0.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v12.0.0...v12.0.1) (2022-04-19)


### Bug Fixes

* remove outdated koa2-oauth-server and bump to node 16 ([#302](https://github.com/mojaloop/sdk-scheme-adapter/issues/302)) ([9c1ae18](https://github.com/mojaloop/sdk-scheme-adapter/commit/9c1ae18375f033fe59c219fa7cc970bd4d0c72f2))

## [12.0.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.12...v12.0.0) (2022-03-18)


### ⚠ BREAKING CHANGES

* update typescript interfaces using latest api-snippets (#297)

### Refactors

* update typescript interfaces using latest api-snippets ([#297](https://github.com/mojaloop/sdk-scheme-adapter/issues/297)) ([9a72083](https://github.com/mojaloop/sdk-scheme-adapter/commit/9a7208372976297a307a57478fb339b4ebbdc790))

### [11.18.12](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.11...v11.18.12) (2022-02-15)


### Chore

* add config option for mismatch id's ([#291](https://github.com/mojaloop/sdk-scheme-adapter/issues/291)) ([8e9717a](https://github.com/mojaloop/sdk-scheme-adapter/commit/8e9717a02c6d19f93b78f5b293917050be0ade84))

### [11.18.11](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.9...v11.18.11) (2021-11-25)

### [11.18.9](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.8...v11.18.9) (2021-10-20)

### [11.18.8](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.7...v11.18.8) (2021-09-16)


### Bug Fixes

* **mojaloop/#2478:** sdk-scheme-adapter does not publish ws notifications when cache is restarted ([0a301c5](https://github.com/mojaloop/sdk-scheme-adapter/commit/0a301c59f3a17adc3e32d1965353b776c568ecae)), closes [mojaloop/#2478](https://github.com/mojaloop/project/issues/2478)


### Chore

* maintenance updates ([ebe5ce5](https://github.com/mojaloop/sdk-scheme-adapter/commit/ebe5ce56c93ae564c4e1055c65ba130f11b623f2))

### [11.18.7](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.6...v11.18.7) (2021-08-27)


### Bug Fixes

* **mojaloop/#2436:** sdk-sch-adapter inb-API responds incorrectly for 'Unknown uri' error scenario ([132f941](https://github.com/mojaloop/sdk-scheme-adapter/commit/132f941a365bfa60b456d21b4a5d301fb3af9695)), closes [mojaloop/#2436](https://github.com/mojaloop/project/issues/2436)

### [11.18.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.5...v11.18.6) (2021-08-26)


### Bug Fixes

* **mojaloop/#2433:** sdk-scheme-adapter-v11.18.5-release-failing-on-startup ([39cc8e2](https://github.com/mojaloop/sdk-scheme-adapter/commit/39cc8e2df09676798e0e6062d13f3de903544adf)), closes [mojaloop/#2433](https://github.com/mojaloop/project/issues/2433)

### [11.18.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.4...v11.18.5) (2021-08-25)


### Chore

* regenerate openapi3 definitions ([#281](https://github.com/mojaloop/sdk-scheme-adapter/issues/281)) ([3db7a0a](https://github.com/mojaloop/sdk-scheme-adapter/commit/3db7a0a9b2a4459e0c817bfe31738104d23e6543))

### [11.18.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.3...v11.18.4) (2021-08-06)

### [11.18.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.18.0...v11.18.2) (2021-07-28)

## [11.18.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.17.1...v11.18.0) (2021-06-21)


### Features

* **#2264:** add more robust header validation for inbound server ([#278](https://github.com/mojaloop/sdk-scheme-adapter/issues/278)) ([9ea24d7](https://github.com/mojaloop/sdk-scheme-adapter/commit/9ea24d748ccd58fdfb30c77e98b021aa6a607b4f)), closes [#2264](https://github.com/mojaloop/sdk-scheme-adapter/issues/2264)

### [11.17.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.17.0...v11.17.1) (2021-06-11)


### Bug Fixes

* **2151:** helm-release-v12.1.0 ([c1b7f01](https://github.com/mojaloop/sdk-scheme-adapter/commit/c1b7f0192d1bb2de8cc660f3835543a518c084f3))

## [11.17.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.16.2...v11.17.0) (2021-06-09)


### Features

* **2151:** helm-release-v12.1.0 ([391dacc](https://github.com/mojaloop/sdk-scheme-adapter/commit/391dacc88558acb75277c197c64f0ee8aa5ada17))

### [11.16.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.16.1...v11.16.2) (2021-04-21)


### Bug Fixes

* correct transfers response structure as per API def ([#271](https://github.com/mojaloop/sdk-scheme-adapter/issues/271)) ([b143281](https://github.com/mojaloop/sdk-scheme-adapter/commit/b143281f6252bf5d228c94223959c6d7805a9efb))

### [11.16.1](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.16.0...v11.16.1) (2021-04-14)


### Bug Fixes

* **api-outbound:** proper response schema for post /authorization sync response ([#270](https://github.com/mojaloop/sdk-scheme-adapter/issues/270)) ([6535c1d](https://github.com/mojaloop/sdk-scheme-adapter/commit/6535c1de145ff58db48bc5be61dae9b0133786d8))

## [11.16.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.15.0...v11.16.0) (2021-03-26)


### Features

* add extensionList to quote request/response ([#269](https://github.com/mojaloop/sdk-scheme-adapter/issues/269)) ([9cbed66](https://github.com/mojaloop/sdk-scheme-adapter/commit/9cbed66f0db4190f2f34cd7ba3d531a8bbb95d79))

## [11.15.0](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.9...v11.15.0) (2021-03-18)


### Features

* add authorization definition for Outbound typescript ([#268](https://github.com/mojaloop/sdk-scheme-adapter/issues/268)) ([78402ba](https://github.com/mojaloop/sdk-scheme-adapter/commit/78402bab71f98ff6f5cd29c07313b4f8e129c808))

### [11.14.9](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.8...v11.14.9) (2021-03-08)


### Documentation

* add overview of automated releases in readme ([#266](https://github.com/mojaloop/sdk-scheme-adapter/issues/266)) ([e0a0eaa](https://github.com/mojaloop/sdk-scheme-adapter/commit/e0a0eaa077663f4fddeb35159d5a7aec6eb40f3e))

### [11.14.8](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.6...v11.14.8) (2021-03-01)


### Chore

* update deps ([#267](https://github.com/mojaloop/sdk-scheme-adapter/issues/267)) ([3ab14c8](https://github.com/mojaloop/sdk-scheme-adapter/commit/3ab14c85501592f5593700a965cda004bfc92a07))

### [11.14.6](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.5...v11.14.6) (2021-02-24)


### Chore

* fix hidden commit types not being included in changelog ([#265](https://github.com/mojaloop/sdk-scheme-adapter/issues/265)) ([c0e7f08](https://github.com/mojaloop/sdk-scheme-adapter/commit/c0e7f082bcd5de0440a708f12bbd4e5235081140))

### [11.14.5](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.4...v11.14.5) (2021-02-24)

### [11.14.4](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.3...v11.14.4) (2021-02-24)

### [11.14.3](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.1...v11.14.3) (2021-02-24)

### [11.14.2](https://github.com/mojaloop/sdk-scheme-adapter/compare/v11.14.1...v11.14.2) (2021-02-24)
