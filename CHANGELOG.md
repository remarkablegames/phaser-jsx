# Changelog

## [1.1.0](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.6...v1.1.0) (2026-12-18)


### Features

* **components:** add Sky and World3D GameObjects ([#1297](https://github.com/remarkablegames/phaser-jsx/issues/1297)) ([69e5bb6](https://github.com/remarkablegames/phaser-jsx/commit/69e5bb6f4bff750427dee58390149d2fdab9fdb4))

## [1.0.6](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.5...v1.0.6) (2026-11-26)


### Bug Fixes

* **jsx-runtime:** discard automatic-runtime key argument in jsx/jsxs ([#1269](https://github.com/remarkablegames/phaser-jsx/issues/1269)) ([0011be3](https://github.com/remarkablegames/phaser-jsx/commit/0011be3eb716ae0f844c8da8bdf58b9b03464e3e))


### Performance Improvements

* **render:** avoid removing unchanged event listeners on patch ([#1272](https://github.com/remarkablegames/phaser-jsx/issues/1272)) ([ea5ee40](https://github.com/remarkablegames/phaser-jsx/commit/ea5ee40ee49245d8805f5af9af9a126685c0cec1))

## [1.0.5](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.4...v1.0.5) (2026-11-19)


### Bug Fixes

* **render:** revert changes to props `setFillStyle` and `setOrigin` ([e577536](https://github.com/remarkablegames/phaser-jsx/commit/e577536f42765de0c50089483136e3c46cd7bd5d))

## [1.0.4](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.3...v1.0.4) (2026-11-18)


### Bug Fixes

* **types:** allow useEffect callback return type to accept void ([#1265](https://github.com/remarkablegames/phaser-jsx/issues/1265)) ([1de8dd0](https://github.com/remarkablegames/phaser-jsx/commit/1de8dd0cd6c402aa16f2a6dc90f1583ef7e8e605))

## [1.0.3](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.2...v1.0.3) (2026-10-09)


### Bug Fixes

* **types:** use InputConfiguration for input prop ([#1221](https://github.com/remarkablegames/phaser-jsx/issues/1221)) ([0289bdb](https://github.com/remarkablegames/phaser-jsx/commit/0289bdb256529d9ed8cf57d7ebd79cef6e11611b))

## [1.0.2](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.1...v1.0.2) (2026-09-16)


### Bug Fixes

* **render:** correct GameObject constructor arguments ([1874a5a](https://github.com/remarkablegames/phaser-jsx/commit/1874a5a32cab93d81b8d96734fdce68aeb99e6c8))

## [1.0.1](https://github.com/remarkablegames/phaser-jsx/compare/v1.0.0...v1.0.1) (2026-09-15)


### Bug Fixes

* **jsx-runtime:** export JSX type from react ([98569e2](https://github.com/remarkablegames/phaser-jsx/commit/98569e261e404f1a0f7a380a2008c6cd1d19683b))

## [1.0.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.16.3...v1.0.0) (2026-07-04)


### ⚠ BREAKING CHANGES

* **package:** update Phaser peer dependency from 3 to 4
* Update GameObjects for Phaser 4

### Features

* upgrade Phaser 3 to 4 ([3e55c0a](https://github.com/remarkablegames/phaser-jsx/commit/3e55c0a3fda842157bce729e14db2d2a187e3476))


### Build System

* **package:** bump phaser from 3 to 4 in peerDependencies ([260fc5a](https://github.com/remarkablegames/phaser-jsx/commit/260fc5a4f7ba655e0a96324ccd89f75ffdc607c4))

## [0.16.3](https://github.com/remarkablegames/phaser-jsx/compare/v0.16.2...v0.16.3) (2026-05-31)


### Bug Fixes

* **render:** pass width, height, fillColor, fillAlpha to Rectangle; use setFillStyle in setProps ([d2e563e](https://github.com/remarkablegames/phaser-jsx/commit/d2e563ea4ee65387cb686f756454f487f58fea58))

## [0.16.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.16.1...v0.16.2) (2026-04-27)


### Bug Fixes

* **context:** restore render context before re-render to fix multiple renders bug ([b1eb865](https://github.com/remarkablegames/phaser-jsx/commit/b1eb865f9973c75fded466d88e6aa80f542dbba8))

## [0.16.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.16.0...v0.16.1) (2026-04-20)


### Bug Fixes

* **useEffect:** prevent infinite loop when state is set ([3b4166e](https://github.com/remarkablegames/phaser-jsx/commit/3b4166ea1a1a68b9fe9f24c2319bd79391cb3184))

## [0.16.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.15.4...v0.16.0) (2026-04-20)


### Features

* add useEffect hook ([2fff9b5](https://github.com/remarkablegames/phaser-jsx/commit/2fff9b598761141b1eb9099852244fbdd9cc25ab))

## [0.15.4](https://github.com/remarkablegames/phaser-jsx/compare/v0.15.3...v0.15.4) (2026-04-19)


### Bug Fixes

* **render:** remove support for implicit Fragment ([1f7902c](https://github.com/remarkablegames/phaser-jsx/commit/1f7902c72b61280507f5e8a81b447ec5fbbd3ce2))

## [0.15.3](https://github.com/remarkablegames/phaser-jsx/compare/v0.15.2...v0.15.3) (2026-04-19)


### Bug Fixes

* **render:** support empty fragments ([f995e22](https://github.com/remarkablegames/phaser-jsx/commit/f995e2275eec4b31c0e340ef71b65082a050a54d))

## [0.15.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.15.1...v0.15.2) (2026-04-19)


### Bug Fixes

* **render:** treat undefined `element.type` as `Fragment` ([3a8ece3](https://github.com/remarkablegames/phaser-jsx/commit/3a8ece3b24124e183ae5d86fc657a48386e6a9ea))

## [0.15.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.15.0...v0.15.1) (2026-04-19)


### Bug Fixes

* **element:** fix TypeError in isValidElement ([7366b8a](https://github.com/remarkablegames/phaser-jsx/commit/7366b8aeae9bb8c9a9b0a2a2dfd618b567d32a85))
* **render:** support React fragment symbols ([fa49791](https://github.com/remarkablegames/phaser-jsx/commit/fa49791816e017edb10b5c4295ee9a38a1a85714))

## [0.15.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.14.2...v0.15.0) (2026-04-19)


### Features

* **events:** add gameObject as 2nd argument to pointer events ([#1022](https://github.com/remarkablegames/phaser-jsx/issues/1022)) ([2ac1782](https://github.com/remarkablegames/phaser-jsx/commit/2ac1782ca4b5cdca09e782eb3d6990e66760241e))

## [0.14.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.14.1...v0.14.2) (2026-04-19)


### Bug Fixes

* **types:** update pointer events to match Phaser's event signatures ([#1020](https://github.com/remarkablegames/phaser-jsx/issues/1020)) ([c74c3cb](https://github.com/remarkablegames/phaser-jsx/commit/c74c3cb03909e3f42173a5178c30d4da3be9151d))

## [0.14.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.14.0...v0.14.1) (2026-04-13)


### Bug Fixes

* **package:** add react as optional peer dependency ([#1014](https://github.com/remarkablegames/phaser-jsx/issues/1014)) ([7d3ace5](https://github.com/remarkablegames/phaser-jsx/commit/7d3ace5e65eea3ef6b9b86b39e66bb9b533fc794))

## [0.14.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.9...v0.14.0) (2026-04-12)


### Features

* **hooks:** add useState hook with reconciliation ([#1009](https://github.com/remarkablegames/phaser-jsx/issues/1009)) ([7c59d00](https://github.com/remarkablegames/phaser-jsx/commit/7c59d00d86d61f5fd7dd50ae2ce271cac4ea5c4d))

## [0.13.9](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.8...v0.13.9) (2026-04-11)


### Build System

* **package:** fix prepublishOnly script ([05a01f9](https://github.com/remarkablegames/phaser-jsx/commit/05a01f9f37f35f3e569f1e24ddf0227a8045832a))

## [0.13.8](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.7...v0.13.8) (2026-04-11)


### Continuous Integration

* **github:** set up trusted publishing for npm in release-please.yml ([656c4ae](https://github.com/remarkablegames/phaser-jsx/commit/656c4ae1939927c133e5c8f9b5450f1522d16c64))

## [0.13.7](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.6...v0.13.7) (2025-08-26)

### Miscellaneous Chores

- release 0.13.7 ([6cc1cc1](https://github.com/remarkablegames/phaser-jsx/commit/6cc1cc176f3ed40689384f869d140d689bf0740e))

## [0.13.6](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.5...v0.13.6) (2025-01-13)

### Bug Fixes

- **types:** fix prop ref ([09b5f96](https://github.com/remarkablegames/phaser-jsx/commit/09b5f9633e34739444fc994d2da98d361fe7832a))

## [0.13.5](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.4...v0.13.5) (2025-01-12)

### Bug Fixes

- **gameobject:** pass props to Video ([66b3c06](https://github.com/remarkablegames/phaser-jsx/commit/66b3c0637307d577395792d53719b71cd470d5a8))
- **gameobject:** pass props to Zone ([865f4f9](https://github.com/remarkablegames/phaser-jsx/commit/865f4f9f3b0727a95f7406653cc861cdadc22a80))

## [0.13.4](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.3...v0.13.4) (2025-01-12)

### Bug Fixes

- **gameobject:** pass required props to TileSprite ([fb2ac96](https://github.com/remarkablegames/phaser-jsx/commit/fb2ac96c01ab1f5a9818ec5034c2d4bcaa506a8a))

## [0.13.3](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.2...v0.13.3) (2025-01-12)

### Bug Fixes

- **gameobject:** pass required prop to Shader ([6910276](https://github.com/remarkablegames/phaser-jsx/commit/691027648b468d533ca070a51e123fe6094ae982))

## [0.13.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.1...v0.13.2) (2025-01-12)

### Bug Fixes

- **gameobject:** pass correct props to Rope ([27f6721](https://github.com/remarkablegames/phaser-jsx/commit/27f6721d6457d2328312e424cc1c3a13b980ee57))

## [0.13.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.13.0...v0.13.1) (2025-01-12)

### Bug Fixes

- **gameobject:** pass correct props to PointLight ([78a7435](https://github.com/remarkablegames/phaser-jsx/commit/78a74352ed1ccc9ea26ef0e660b551a3f1bd4d5e))

## [0.13.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.12...v0.13.0) (2025-01-12)

### Features

- **hooks:** add useRef ([6a05c52](https://github.com/remarkablegames/phaser-jsx/commit/6a05c52921735ccbc1d27fbc1ffb5e7c6d30ff47))

## [0.12.12](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.11...v0.12.12) (2025-01-12)

### Bug Fixes

- **gameobject:** pass props to Plane ([2eebeb1](https://github.com/remarkablegames/phaser-jsx/commit/2eebeb15839f78c8f7e9e1c8073d8ad18f1e7ea4))

## [0.12.11](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.10...v0.12.11) (2025-01-11)

### Bug Fixes

- **gameobject:** pass props to PathFollower ([25b6e73](https://github.com/remarkablegames/phaser-jsx/commit/25b6e73f88ebbcab49b0312f410d9e52d21438c7))

## [0.12.10](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.9...v0.12.10) (2025-01-11)

### Bug Fixes

- **gameobject:** pass props to NineSlice ([73173fd](https://github.com/remarkablegames/phaser-jsx/commit/73173fd9d9bc22a4ec1d473c528745ac87d2f04d))

## [0.12.9](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.8...v0.12.9) (2025-01-11)

### Bug Fixes

- **gameobject:** pass props to Light ([fb784cd](https://github.com/remarkablegames/phaser-jsx/commit/fb784cd3991ebfa5d15c60a315590f0cb6072bb6))

## [0.12.8](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.7...v0.12.8) (2025-01-11)

### Bug Fixes

- **render:** correctly add game object Layer ([a9ee486](https://github.com/remarkablegames/phaser-jsx/commit/a9ee486fe3c2db7f4e34b3289bffef131244ecbe))

## [0.12.7](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.6...v0.12.7) (2025-01-11)

### Bug Fixes

- **gameobject:** pass props texture and frame to Image ([95f6a31](https://github.com/remarkablegames/phaser-jsx/commit/95f6a311e8bad67f47d021c26821019d6553e309))
- **render:** pass container when adding game object ([33b5719](https://github.com/remarkablegames/phaser-jsx/commit/33b5719133f4f9b20fc5a40bb1729764d6b2796e))

## [0.12.6](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.5...v0.12.6) (2025-01-11)

### Bug Fixes

- **render:** pass prop type to GameObject ([ac035b2](https://github.com/remarkablegames/phaser-jsx/commit/ac035b2ee7cb1ee94a4b78c1f19e5035afbc6892))

## [0.12.5](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.4...v0.12.5) (2025-01-10)

### Bug Fixes

- **gameobject:** pass props to Bob ([e43857d](https://github.com/remarkablegames/phaser-jsx/commit/e43857dcd8cf74b55a933e32622312d831c40824))

## [0.12.4](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.3...v0.12.4) (2025-01-09)

### Bug Fixes

- **render:** set prop text on game object ([a178766](https://github.com/remarkablegames/phaser-jsx/commit/a178766958c6e13133f16f7fb0ede4d94e426bfa))

## [0.12.3](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.2...v0.12.3) (2025-01-08)

### Bug Fixes

- **gameobject:** remove invalid and unused props ([67bd178](https://github.com/remarkablegames/phaser-jsx/commit/67bd17851ffc55dfedb571bdea44dc65cbc15d3b))

## [0.12.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.1...v0.12.2) (2025-01-08)

### Bug Fixes

- **gameobject:** fix BitmapText and DynamicBitmapText props ([85fad4b](https://github.com/remarkablegames/phaser-jsx/commit/85fad4be1a8153533fc6383d623f33eda74eb1c0))

## [0.12.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.12.0...v0.12.1) (2025-01-08)

### Bug Fixes

- **render:** handle array of elements ([452f678](https://github.com/remarkablegames/phaser-jsx/commit/452f6788cd088bd4d743e4177d611393f5b66ba0))

## [0.12.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.6...v0.12.0) (2025-01-07)

### Features

- **components:** don't export Container as Fragment ([bcfba76](https://github.com/remarkablegames/phaser-jsx/commit/bcfba76f7a140bc3b59e60920a24801458ef21c0))
- **render:** handle when element type is Fragment ([55a2f34](https://github.com/remarkablegames/phaser-jsx/commit/55a2f34d8b45e25249faf24d1a379c4bed20c563))

## [0.11.6](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.5...v0.11.6) (2025-01-06)

### Bug Fixes

- **gameobject:** do not omit Sprite and Text props ([5a6d9c6](https://github.com/remarkablegames/phaser-jsx/commit/5a6d9c6f8117b8d82e0d4d3c286bae7e6e2b25cd))

## [0.11.5](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.4...v0.11.5) (2025-01-06)

### Bug Fixes

- **gameobject:** fix type for Text prop style ([0aa834a](https://github.com/remarkablegames/phaser-jsx/commit/0aa834af6a79db0ede7a7de8ab132c5f08731be5))

## [0.11.4](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.3...v0.11.4) (2025-01-06)

### Bug Fixes

- **gameobject:** don't override Sprite props texture and frame ([9b254f3](https://github.com/remarkablegames/phaser-jsx/commit/9b254f39ef2dd0e06dbb96d80071eb2507fffc74))

## [0.11.3](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.2...v0.11.3) (2025-01-05)

### Bug Fixes

- **gameobject:** update Sprite props texture and frame ([1b8efde](https://github.com/remarkablegames/phaser-jsx/commit/1b8efde5ef6bb6676bc1e7af727a7d2cba2cafa1))

## [0.11.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.1...v0.11.2) (2025-01-05)

### Documentation

- **readme:** improve TypeScript instructions ([cb63d46](https://github.com/remarkablegames/phaser-jsx/commit/cb63d469d4816226183f099040fd30830d5ae2bb))

## [0.11.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.11.0...v0.11.1) (2025-01-05)

### Documentation

- **readme:** remove note and replace deprecated link ([b24fb31](https://github.com/remarkablegames/phaser-jsx/commit/b24fb31b0b8c29c3a1a1d077764b08040578fc64))

## [0.11.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.10.0...v0.11.0) (2024-12-06)

### Features

- **package:** add @types/react 19 to package.json peerDependencies ([23e2346](https://github.com/remarkablegames/phaser-jsx/commit/23e234698c32a7c3dbfe95b5316db4c4d5206722))

## [0.10.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.9.1...v0.10.0) (2024-04-20)

### Features

- **render:** set data if prop exists ([3780d86](https://github.com/remarkablegames/phaser-jsx/commit/3780d86e1d0653430dec8f2ea79303aad20e9616))

## [0.9.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.9.0...v0.9.1) (2024-04-10)

### Bug Fixes

- **render:** don't set `input` prop ([75ff8bb](https://github.com/remarkablegames/phaser-jsx/commit/75ff8bb053905097c06fee683a9331fbdb63368a))

## [0.9.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.8.0...v0.9.0) (2024-04-09)

### Features

- **render:** pass `props.input` to gameObject `setInteractive` ([4feb278](https://github.com/remarkablegames/phaser-jsx/commit/4feb2785356ec7c55e9ada05189ea3d2b84f8897))

## [0.8.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.7.2...v0.8.0) (2024-04-09)

### Features

- **render:** set props `originX` and `originY` ([216e2ab](https://github.com/remarkablegames/phaser-jsx/commit/216e2ab365ee12f7bae2c79192138f4ee4b8f726))

## [0.7.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.7.1...v0.7.2) (2024-04-07)

### Bug Fixes

- **render:** instantiate Rectangle in gameobject ([80ba8e2](https://github.com/remarkablegames/phaser-jsx/commit/80ba8e2cd221bb2e7254ee179d055160e777cd90))

## [0.7.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.7.0...v0.7.1) (2024-04-02)

### Documentation

- **readme:** fix type usage in useScene ([165de5d](https://github.com/remarkablegames/phaser-jsx/commit/165de5ddfcf2a24798b29fcdadebe97cbfabcd70))

## [0.7.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.6.0...v0.7.0) (2024-04-02)

### Features

- **hooks:** pass optional type generic to useScene ([6d0d619](https://github.com/remarkablegames/phaser-jsx/commit/6d0d619e3158429be34c86ec1f107bb9bdc964d8))

## [0.6.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.5.1...v0.6.0) (2024-04-01)

### Features

- **hooks:** add useScene ([499e64d](https://github.com/remarkablegames/phaser-jsx/commit/499e64dbcdd953b075a00b98d983983ac0c9421d))

## [0.5.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.5.0...v0.5.1) (2024-04-01)

### Bug Fixes

- **render:** differentiate between Phaser GameObject and FunctionComponent ([aa1fc4e](https://github.com/remarkablegames/phaser-jsx/commit/aa1fc4e9c99cf21263541854c968d485295701ab))

## [0.5.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.4.2...v0.5.0) (2024-03-31)

### Features

- **render:** don't create extraneous Container ([c58226d](https://github.com/remarkablegames/phaser-jsx/commit/c58226d1f06b9c51fd1bc410bc11d8b5509c10a6))

## [0.4.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.4.1...v0.4.2) (2024-03-31)

### Build System

- **package:** move @types/react to peerDependencies ([19def0a](https://github.com/remarkablegames/phaser-jsx/commit/19def0af25bc84ca712d9d84ae98986ce3f7411a))

## [0.4.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.4.0...v0.4.1) (2024-03-31)

### Documentation

- **readme:** improve grammar ([15d9d5c](https://github.com/remarkablegames/phaser-jsx/commit/15d9d5cfa279a0fc45b757930c3feee5e771eaa3))

## [0.4.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.3.2...v0.4.0) (2024-01-12)

### Features

- **components:** export additional GameObjects from version 3.70.0 ([d0bb6fb](https://github.com/remarkablegames/phaser-jsx/commit/d0bb6fb22b26270d7652516f4f653cce60810f6f))

## [0.3.2](https://github.com/remarkablegames/phaser-jsx/compare/v0.3.1...v0.3.2) (2024-01-10)

### Bug Fixes

- **render:** don't pass certain Text props to setProps ([6b13e88](https://github.com/remarkablegames/phaser-jsx/commit/6b13e884dafd2347ad1cd554a36233045a52cb10))

## [0.3.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.3.0...v0.3.1) (2024-01-10)

### Bug Fixes

- **render:** pass Text props (x, y, text, style) via instantiation ([9ea0815](https://github.com/remarkablegames/phaser-jsx/commit/9ea0815a077c716b5883992d3514722516ae23fc))

## [0.3.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.2.1...v0.3.0) (2024-01-10)

### Features

- export types GameObjectProps and Ref ([25ab9e2](https://github.com/remarkablegames/phaser-jsx/commit/25ab9e2a7844fddf43abd0ecc99330b94bad598a))
- **ref:** export createRef ([e3e3b6b](https://github.com/remarkablegames/phaser-jsx/commit/e3e3b6ba7bea0d9e6b28e44ac95416a747d65f64))

## [0.2.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.2.0...v0.2.1) (2024-01-09)

### Bug Fixes

- **types:** pass generic type to GameObjectProps ([d2040c0](https://github.com/remarkablegames/phaser-jsx/commit/d2040c06c7acb03aa7f5b4c52c311b307f5a2e02))

## [0.2.0](https://github.com/remarkablegames/phaser-jsx/compare/v0.1.1...v0.2.0) (2024-01-09)

### Features

- **element:** warn instead of error if element is invalid ([776ef79](https://github.com/remarkablegames/phaser-jsx/commit/776ef79db55b9a9971dcecd352e47c8265ebf5d3))

## [0.1.1](https://github.com/remarkablegames/phaser-jsx/compare/v0.1.0...v0.1.1) (2024-01-08)

### Bug Fixes

- **element:** ensure props.children is an array in createElement ([83ab991](https://github.com/remarkablegames/phaser-jsx/commit/83ab991102898e2ebea0918ca3a0b2c16c476231))
- **jsx-dev-runtime:** remove last 4 arguments from jsxDEV ([06fc624](https://github.com/remarkablegames/phaser-jsx/commit/06fc624a17577839a71e10f453f69d83de08408d))

## 0.1.0 (2024-01-08)

### Features

- **components:** export GameObjects ([138a597](https://github.com/remarkablegames/phaser-jsx/commit/138a597dff5cbeb3f0b54967dbfb660d875cc185))
- **constants:** add events ([fd4ac79](https://github.com/remarkablegames/phaser-jsx/commit/fd4ac79c1b0d198bea4972030e098c0bf7b81be7))
- export components ([14a2f94](https://github.com/remarkablegames/phaser-jsx/commit/14a2f949436df647d7a7241a370db47867ccd81a))
- export createElement and jsx ([787dfdb](https://github.com/remarkablegames/phaser-jsx/commit/787dfdbc65c6019e505382380f920c0b5cef1990))
- **jsx-dev-runtime:** export jsx-dev-runtime ([b226b5d](https://github.com/remarkablegames/phaser-jsx/commit/b226b5de3d24b7e276c35ded7e960b6f8ff2524c))
- **jsx-runtime:** export jsx, jsxDEV, jsxs, and Fragment ([c3c500d](https://github.com/remarkablegames/phaser-jsx/commit/c3c500d39eb55e5b9a49542f54278bc87c7aaad1))
- **package:** add phaser 3 to peerDependencies ([1801a77](https://github.com/remarkablegames/phaser-jsx/commit/1801a77aeb6bb105ed463fba124c9fffdd8d5d8a))
- **render:** export render ([22e7807](https://github.com/remarkablegames/phaser-jsx/commit/22e78075ce8404aae566fd69b216ed1900075c3b))
- **types:** export Events and Props ([0c4e041](https://github.com/remarkablegames/phaser-jsx/commit/0c4e0411f7280076aabbc4c4e81cc47798470d82))

### Bug Fixes

- **element:** correct createElement props and children ([b2cfbc1](https://github.com/remarkablegames/phaser-jsx/commit/b2cfbc1db302fcf02b80d0182542d7085ef0bcfd))
