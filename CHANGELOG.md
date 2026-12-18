# CHANGELOG

<!-- version list -->

## v2.1.14 (2026-12-18)

### Bug Fixes

- Derived outputs carry a key, merged tables derive from their tables, lenses carry no name, on
  arkitekt 19.9, rekuest 19.7 and mikro 16.2
  ([`d22a4c1`](https://github.com/jhnnsrs/basiks/commit/d22a4c1bd5de024a5f8d611919ff1adce3fe6877))


## v2.1.13 (2026-11-25)

### Bug Fixes

- Runs on arkitekt 19
  ([`dfac117`](https://github.com/jhnnsrs/basiks/commit/dfac117d15d64ec35e8dfd2ac3a56864744c32e3))


## v2.1.12 (2026-11-24)

### Bug Fixes

- Build on arkitekt 18.5.2, rekuest 18, arkitekt-spec 13 and mikro 14.2
  ([`fbb0d41`](https://github.com/jhnnsrs/basiks/commit/fbb0d41eefff4847a5150633f6f3b56ba49742f1))


## v2.1.11 (2026-11-16)

### Bug Fixes

- Bloks are self-contained <Blok kind context> trees
  ([`6b2ca72`](https://github.com/jhnnsrs/basiks/commit/6b2ca723bd1fb75a7bca5a428686363a769ba074))

### Build System

- Lock arkitekt 18
  ([`4853d68`](https://github.com/jhnnsrs/basiks/commit/4853d680cafeaedf7771c48880b59f320cc7aa09))


## v2.1.10 (2026-11-15)

### Bug Fixes

- **deps**: Arkitekt 17 and arkitekt-spec 11
  ([`7012887`](https://github.com/jhnnsrs/basiks/commit/701288747825d1ccdd65ececa6b3534c503fca2c))


## v2.1.9 (2026-11-15)

### Bug Fixes

- **deps**: Rekuest 15.0.1 and arkitekt-runtime 10.0.1
  ([`677b23e`](https://github.com/jhnnsrs/basiks/commit/677b23e2324cacd1d33d54a7798ce071ddab0abc))


## v2.1.8 (2026-11-15)

### Bug Fixes

- **deps**: Arkitekt 16, on agent protocol 2
  ([`3f44007`](https://github.com/jhnnsrs/basiks/commit/3f44007fecdad78878a31dcc3d9e0b86b7659e86))


## v2.1.7 (2026-11-10)

### Bug Fixes

- **deps**: Arkitekt 14.1.0 and mikro 13, with the Open in Arkitekt badge
  ([`2124124`](https://github.com/jhnnsrs/basiks/commit/2124124081a1b078fc0d24706c32a0db553d56ba))


## v2.1.6 (2026-11-03)

### Bug Fixes

- Build on arkitekt 13.1.0
  ([`0a58443`](https://github.com/jhnnsrs/basiks/commit/0a584438eef16a5346bfc9e70986f113813b9f30))


## v2.1.5 (2026-11-01)

### Bug Fixes

- Release an image built on arkitekt 13.0.0
  ([`5917c05`](https://github.com/jhnnsrs/basiks/commit/5917c051b396f31a3f383d5b2e955806afa96e90))

### Build System

- Lock arkitekt 13.0.0
  ([`f4a6f61`](https://github.com/jhnnsrs/basiks/commit/f4a6f61738115a68787a1be1605fb15a538cbb9c))


## v2.1.4 (2026-11-01)

### Bug Fixes

- Release an image built on arkitekt 12.1.0
  ([`3895d6e`](https://github.com/jhnnsrs/basiks/commit/3895d6eeae6f3c5c6c71560205b7220a4512dd85))

### Build System

- Lock arkitekt 12.1.0
  ([`9ca3962`](https://github.com/jhnnsrs/basiks/commit/9ca3962ec16edf792f260f4da02083457714acbd))


## v2.1.3 (2026-10-28)

### Bug Fixes

- Release an image built on arkitekt 10.0.2
  ([`1bacc2a`](https://github.com/jhnnsrs/basiks/commit/1bacc2a969c937a8d94d7889d7714d35e019f8d0))

### Build System

- Lock arkitekt 10.0.2
  ([`f858e97`](https://github.com/jhnnsrs/basiks/commit/f858e97bdd3d82ee1303be69051a70e9bb94c4f2))


## v2.1.2 (2026-10-28)

### Bug Fixes

- The recorded manifest carries the scopes a run asks for (arkitekt 10.0.2)
  ([`1c3862b`](https://github.com/jhnnsrs/basiks/commit/1c3862bf1348370de242c9bef06b4aa4073197eb))


## v2.1.1 (2026-10-28)

### Bug Fixes

- Record the scopes a run asks for (arkitekt 10.0.1)
  ([`b94b6d5`](https://github.com/jhnnsrs/basiks/commit/b94b6d56ce4fea5147a618e80503592b29a42d92))


## v2.1.0 (2026-10-28)

### Features

- Ask for the scopes the clients need, on arkitekt 10
  ([`44a529f`](https://github.com/jhnnsrs/basiks/commit/44a529fad14d19b4bda1eb83c42bf315a8fcc6fd))


## v2.0.1 (2026-10-28)

### Bug Fixes

- Bake only the samples the app offers, retrying a rate limit
  ([`50410e8`](https://github.com/jhnnsrs/basiks/commit/50410e8f568c529900a6640c9065f3b71d6505dc))


## v2.0.0 (2026-10-28)

### Features

- On arkitekt 9 (blok v2, the organization-identifier servers)
  ([`40e3329`](https://github.com/jhnnsrs/basiks/commit/40e33296ab64a3d90666610a22742922b3df17ad))

### Breaking Changes

- Needs a hub with the servers of that wave (rekuest 11, mikro 12, ...).


## v1.1.2 (2026-10-23)

### Bug Fixes

- **deps**: Arkitekt 8, mikro 10.1
  ([`d799cfd`](https://github.com/jhnnsrs/basiks/commit/d799cfd68814a6d0f78006e9571d8c56e9553608))


## v1.1.1 (2026-10-15)

### Bug Fixes

- The ignore files list the agent's journal, so a release finds the tree clean
  ([`0b741f8`](https://github.com/jhnnsrs/basiks/commit/0b741f86ec43b8844423670f1db5578d115edecc))


## v1.1.0 (2026-10-15)

### Build System

- **deps**: Arkitekt 6.7.0 and its CI action
  ([`2b12c55`](https://github.com/jhnnsrs/basiks/commit/2b12c552252750aafe59a2678ce778bfc29cdc51))

### Features

- An app logo, and a logo for every action
  ([`5dd4fcb`](https://github.com/jhnnsrs/basiks/commit/5dd4fcb76b44cade78214227f60155e528e6e62f))


## v1.0.0 (2026-10-14)

- Initial Release
