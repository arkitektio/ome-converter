# CHANGELOG

<!-- version list -->

## v0.3.1 (2026-12-28)

### Bug Fixes

- A part without an identifier has an empty list of them
  ([`738e9f9`](https://github.com/arkitektio/ome-converter/commit/738e9f95909126ab2c724d61e904f3a7753b8d3f))


## v0.3.0 (2026-12-26)

### Build System

- Needs the mikro client 17.2, which keeps a file's header with the file
  ([`e4fe2b1`](https://github.com/arkitektio/ome-converter/commit/e4fe2b1769c6ed7c794ea2599c49445e15549716))

### Features

- A dataset says what it was recorded with and how, instead of what state the microscope was in
  ([`45b0719`](https://github.com/arkitektio/ome-converter/commit/45b07191591a875f6838387c7da58220ea1e1bdb))

- What the file says of itself is kept with the file
  ([`136cf7e`](https://github.com/arkitektio/ome-converter/commit/136cf7e7f3fdd96db58ee221f2146d86c045c4ca))


## v0.2.15 (2026-12-18)

### Bug Fixes

- A channel's light path is the state of a content-stored instrument, on arkitekt 19.9, rekuest 19.7
  and mikro 16.2
  ([`67989f0`](https://github.com/arkitektio/ome-converter/commit/67989f05a322f14a486a78a8f7285fe4e1f8ff1c))

- Runs on arkitekt 19
  ([`4402bec`](https://github.com/arkitektio/ome-converter/commit/4402bec69f5193be2311f52dd218b2dce9024ea9))


## v0.2.14 (2026-11-24)

### Bug Fixes

- Build on arkitekt 18.5.2, rekuest 18, arkitekt-spec 13 and mikro 14.2
  ([`9398b93`](https://github.com/arkitektio/ome-converter/commit/9398b932eecd39e67454b8ef94356694d2f06337))


## v0.2.13 (2026-11-16)

### Bug Fixes

- Bloks are self-contained <Blok kind context> trees
  ([`5fcc52c`](https://github.com/arkitektio/ome-converter/commit/5fcc52c687eb89643065a05fa26b411ac31b4eda))

### Build System

- Lock arkitekt 18
  ([`0759770`](https://github.com/arkitektio/ome-converter/commit/075977043b82150c853932dc6fa53a6b8d1fe9e5))


## v0.2.12 (2026-11-15)

### Bug Fixes

- **deps**: Arkitekt 17 and arkitekt-spec 11
  ([`cb4c48c`](https://github.com/arkitektio/ome-converter/commit/cb4c48cec68fcac44c5b9551505d34c9604bb8fa))


## v0.2.11 (2026-11-15)

### Bug Fixes

- Publish the release its tag push kept back
  ([`2a230ca`](https://github.com/arkitektio/ome-converter/commit/2a230ca9e8df16b09ec0d485526dd8e29d41a0f7))


## v0.2.10 (2026-11-15)

### Bug Fixes

- **deps**: Rekuest 15.0.1 and arkitekt-runtime 10.0.1
  ([`d08bf70`](https://github.com/arkitektio/ome-converter/commit/d08bf70402ce0d097dbefc523d1947ea2d9b668b))


## v0.2.9 (2026-11-15)

### Bug Fixes

- **deps**: Arkitekt 16, on agent protocol 2
  ([`e2fb75c`](https://github.com/arkitektio/ome-converter/commit/e2fb75cc8748e3f2ee89ac5927c662d506629731))


## v0.2.8 (2026-11-10)

### Bug Fixes

- **deps**: Arkitekt 14.1.0 and mikro 13, with the Open in Arkitekt badge
  ([`16e644e`](https://github.com/arkitektio/ome-converter/commit/16e644edd258d551d95b36261ee4bffaf98ec9eb))


## v0.2.7 (2026-11-03)

### Bug Fixes

- Build on arkitekt 13.1.0
  ([`62b3383`](https://github.com/arkitektio/ome-converter/commit/62b338332a14851f6db1cfec7271f9c9acb6ab74))


## v0.2.6 (2026-11-03)

### Bug Fixes

- Register a file's pixel size as INFERRED
  ([`579eab6`](https://github.com/arkitektio/ome-converter/commit/579eab6fde76b9c869b8bf3788a26ac6e62db736))

### Refactoring

- Adopt Python 3.11 typing (X | None, builtin generics, collections.abc)
  ([`8d87f50`](https://github.com/arkitektio/ome-converter/commit/8d87f508c692502b9a285ec8d26b5df14d87ce76))


## v0.2.5 (2026-11-01)

### Bug Fixes

- Release an image built on arkitekt 13.0.0
  ([`96d9ed6`](https://github.com/arkitektio/ome-converter/commit/96d9ed698d60a874e026504cb4df9cc2bdc28bd8))

### Build System

- Lock arkitekt 13.0.0
  ([`7fbd413`](https://github.com/arkitektio/ome-converter/commit/7fbd413f792c17253e5e531776a38bbd2bc47eaa))


## v0.2.4 (2026-11-01)

### Bug Fixes

- Release an image built on arkitekt 12.1.0
  ([`448e8c9`](https://github.com/arkitektio/ome-converter/commit/448e8c9528788eee5f0df51b5498d2255578c341))

### Build System

- Lock arkitekt 12.1.0
  ([`b20fc8e`](https://github.com/arkitektio/ome-converter/commit/b20fc8e36cf00631aa7a427e3e32abd6f59a6863))

### Chores

- The old builds are gone
  ([`0a57804`](https://github.com/arkitektio/ome-converter/commit/0a578047a52e15be33a0c1c3dd0e7e9c2ab42c09))


## v0.2.3 (2026-10-28)

### Bug Fixes

- Release an image built on arkitekt 10.0.2
  ([`c5ec2da`](https://github.com/arkitektio/ome-converter/commit/c5ec2da93ecdcfd22ae8ea7549dfe047ea7ed6c6))

### Build System

- Lock arkitekt 10.0.2
  ([`de58496`](https://github.com/arkitektio/ome-converter/commit/de5849680811240ccbc9d24190a8933e619a3795))


## v0.2.2 (2026-10-28)

### Bug Fixes

- The recorded manifest carries the scopes a run asks for (arkitekt 10.0.2)
  ([`86725af`](https://github.com/arkitektio/ome-converter/commit/86725afb813b49495e72f0d8920246c07beabd55))


## v0.2.1 (2026-10-28)

### Bug Fixes

- Record the scopes a run asks for (arkitekt 10.0.1)
  ([`ff6d4d5`](https://github.com/arkitektio/ome-converter/commit/ff6d4d5b3ee4fbf878922727260cd674d4aa7894))


## v0.2.0 (2026-10-28)

### Features

- Ask for the scopes the clients need, on arkitekt 10
  ([`8d88b3e`](https://github.com/arkitektio/ome-converter/commit/8d88b3e9d5ccd859d768eac6cf690cd4de3da5db))


## v0.1.0 (2026-10-28)

- Initial Release
