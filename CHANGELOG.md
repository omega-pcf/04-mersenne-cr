# Changelog

## [0.7.0](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.6.1...v0.7.0) (2026-12-10)

### Features

* **deposit:** add the Figshare mirror dataplane (SPEC-006 phase 2) ([20f85b0](https://github.com/omega-pcf/04-mersenne-cr/commit/20f85b0935000a6875ce6478e363dcfd2e8801dd))
* **deposit:** source the Dataverse contact email from package.json ([e92fab7](https://github.com/omega-pcf/04-mersenne-cr/commit/e92fab719bc9d90dd571738301e318c3f30eead1))

### Bug Fixes

* **deposit:** pin the live catalog hosts in the test ([4bfae1e](https://github.com/omega-pcf/04-mersenne-cr/commit/4bfae1e7a1737d329c8164d6cbbdb6e9c0f7cb1e))
* **deposit:** point Harvard at omega-pcf and Recherche at its entrepot host ([cc4813c](https://github.com/omega-pcf/04-mersenne-cr/commit/cc4813cd5b864bfe913a35dda913fa456709998e))
* **deposit:** read the Dataverse upload response in its real shape ([8bdd4e1](https://github.com/omega-pcf/04-mersenne-cr/commit/8bdd4e12a19b515e34f953af00922995e77fe5f7))
* **deposit:** tolerate gated Dataverse endpoints instead of failing ([c5a3b17](https://github.com/omega-pcf/04-mersenne-cr/commit/c5a3b172e51bec60cbbb460874eb8b7b515c01d4))

## [0.6.1](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.6.0...v0.6.1) (2026-12-08)

### Bug Fixes

* **release:** guard the pyproject bump and relock uv.lock ([e533889](https://github.com/omega-pcf/04-mersenne-cr/commit/e533889c15d3ae0356e3eb5f2a7dba7561866ce5))

## [0.6.0](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.5.0...v0.6.0) (2026-12-08)

### Features

* **dataplane:** adopt the one-way data model (SPEC-006 phase 0) ([06e7929](https://github.com/omega-pcf/04-mersenne-cr/commit/06e7929feeb40b70ff9c19d250cabb272ada0a55))
* **release:** guard the published artifacts against the tag, locally ([0ba77e4](https://github.com/omega-pcf/04-mersenne-cr/commit/0ba77e456344e00afbcd19c775ba3c5309d1571d))

### Bug Fixes

* **figures:** pin the figure epoch so a release cannot drift the artifacts ([f45e018](https://github.com/omega-pcf/04-mersenne-cr/commit/f45e018440d619f80385c39dad350f09b4fee52f))
* **manifest:** validate the exclusion registry and name the whole family ([7274d0f](https://github.com/omega-pcf/04-mersenne-cr/commit/7274d0f1e21df0fe555095c87fa731ddd61a7d2e))
* **paper:** date the page from the first Zenodo deposit ([ab34a53](https://github.com/omega-pcf/04-mersenne-cr/commit/ab34a53c7551e44099a6829c8f14c7d6aa49f06d))
* **project:** name the pyproject after its own repository ([135127c](https://github.com/omega-pcf/04-mersenne-cr/commit/135127c2e0e976e57f69f50143a516733e3a33fa))
* **release:** run non-interactive by design and keep the config loadable ([93718db](https://github.com/omega-pcf/04-mersenne-cr/commit/93718db8a0e5fea8d2c739ce1c99b3053ced39db))
* **typography:** keep the scope note of a witness block out of the mark's colour ([c0ecf8d](https://github.com/omega-pcf/04-mersenne-cr/commit/c0ecf8dfe3d57fe90ceb802646fc331b2ee1b2fc))

## [0.5.0](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.4.0...v0.5.0) (2026-12-04)

### Features

* **build:** add pnpm run build:cleanup for on-demand artifact purging ([e143811](https://github.com/omega-pcf/04-mersenne-cr/commit/e1438112f0d399ea1cc2b588cdb88c2e8eeb48ad))
* **build:** date the document by the last change to its sources ([c3a72bf](https://github.com/omega-pcf/04-mersenne-cr/commit/c3a72bf15fe3e147eb8047feaff184baf97fe8aa))
* **build:** derive the dev identifier from the source content ([0402453](https://github.com/omega-pcf/04-mersenne-cr/commit/0402453f17bafd60aa2b75b4e70949e25d73e9f2))
* **build:** derive the epoch from the source content ([192d35f](https://github.com/omega-pcf/04-mersenne-cr/commit/192d35f609329514851954f712c47f2eefb7b589))
* **build:** extend build:cleanup to the derived release files ([daf1ad7](https://github.com/omega-pcf/04-mersenne-cr/commit/daf1ad735fc82c97f4a50b04da11acd33d977411))
* **build:** skip csl validation when no csl file exists ([2cf3d3e](https://github.com/omega-pcf/04-mersenne-cr/commit/2cf3d3e243147a6414597009aef004ba34b59f4f))
* **build:** skip the preprint notes when no csl file exists ([482cd23](https://github.com/omega-pcf/04-mersenne-cr/commit/482cd233a41519a094dc22c9a850f165a4b89ab9))
* **build:** swap the pdf atomically after a successful compile ([bd2aaef](https://github.com/omega-pcf/04-mersenne-cr/commit/bd2aaefc3c2f0409192172785bee88cbd5c7e950))
* **build:** validate the csl data against the official schema ([5d8b184](https://github.com/omega-pcf/04-mersenne-cr/commit/5d8b18473e83aad6ec86dea142d6c152f6279b40))
* **keywords:** declare the printed keyword line and gate it against main.tex ([bcb4f8b](https://github.com/omega-pcf/04-mersenne-cr/commit/bcb4f8bd3429c4faf7ece4a293b174222c7be63e))
* **release:** write the preprint version into the csl notes ([138ae34](https://github.com/omega-pcf/04-mersenne-cr/commit/138ae346a5de0267eedf3774a18a4a61e91bb208))
* **typography:** port the witnessblock form to the family ([f333aa8](https://github.com/omega-pcf/04-mersenne-cr/commit/f333aa8b770ffaeea11f812b1eb1ccaeafec0fea))

### Bug Fixes

* **build:** derive the printed date from the content epoch ([33de985](https://github.com/omega-pcf/04-mersenne-cr/commit/33de9854a296fe8b6859cbef4cb189720995cb62))
* **build:** find docker when the shell PATH has lost the system directories ([825d0d5](https://github.com/omega-pcf/04-mersenne-cr/commit/825d0d5c4067ea13b30eb73185c96b3fb78c335e))
* **build:** keep the versioned pdf when the metadata sync purges the tree ([56c964c](https://github.com/omega-pcf/04-mersenne-cr/commit/56c964c3b7bc4966b6d9c04dc95c91b6cfdfa791))
* **build:** retry a spawn-level latexmk failure and name its cause ([97b69cb](https://github.com/omega-pcf/04-mersenne-cr/commit/97b69cbc20f6aa239b8449462bd2595e1c975ca8))
* **citations:** use article for preprints per csl appendix iii ([fe9d57e](https://github.com/omega-pcf/04-mersenne-cr/commit/fe9d57e34296a594c824cecd93c982b51887a026))
* **frontmatter:** drop the verification clause from the title ([33b49dd](https://github.com/omega-pcf/04-mersenne-cr/commit/33b49dd2581848969c27a3e82fa59ff5072f0649))
* **frontmatter:** state the certified derivations and the recomputed numerics ([6250eef](https://github.com/omega-pcf/04-mersenne-cr/commit/6250eef1a7a803ee6e1f5311d1985eeda640dfb8))
* **paper:** state the certification instead of proving in lean ([17fd7e0](https://github.com/omega-pcf/04-mersenne-cr/commit/17fd7e0dcc94b259e6612d542e19a5d9a49ff694))
* **release:** date the release artifact by the release commit ([a0d614b](https://github.com/omega-pcf/04-mersenne-cr/commit/a0d614b09a8926ff3006f69674ac8b5dc2c17990))
* **release:** point the preprint notes at the canonical citation keys ([536fd9b](https://github.com/omega-pcf/04-mersenne-cr/commit/536fd9bc971eca0d9385a0b5f9fb87141ee057c8))
* **witness:** execute beta option A ([23cd761](https://github.com/omega-pcf/04-mersenne-cr/commit/23cd761eecb3eb9450d2b52f85291e6503f5f01e))

## [0.4.0](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.20...v0.4.0) (2026-11-28)

### Features

* **build:** add the shared-file manifest gate ([0d2c022](https://github.com/omega-pcf/04-mersenne-cr/commit/0d2c022290902c2108ca5b43291667b7b0c4596d))
* **build:** generate the counts the living documents state ([e1e8f19](https://github.com/omega-pcf/04-mersenne-cr/commit/e1e8f1957fec365ceef72f34ec302dc6a19fa8cc))
* **build:** sync the count regions before the render and pin build.ts ([f093f9f](https://github.com/omega-pcf/04-mersenne-cr/commit/f093f9fc1255bfd5ae057dd044f9e28b2aaad3fa))
* **citation:** port the selfcitations pipeline with the two-tier version token ([1350527](https://github.com/omega-pcf/04-mersenne-cr/commit/1350527bd92551ed17a76013b7e0827a63964d4d))
* **scripts:** generate the witness census and gate it in validate ([722a04c](https://github.com/omega-pcf/04-mersenne-cr/commit/722a04c4e0fd36ded632fc1b970dfdbdb112771a))

### Bug Fixes

* **build:** commit the clean version token and inject the dev suffix at build time ([9ee0c63](https://github.com/omega-pcf/04-mersenne-cr/commit/9ee0c635069f425945f12f7994a5844237fe8d1b))
* **build:** emit ReleaseConfig from the types generator ([bff4338](https://github.com/omega-pcf/04-mersenne-cr/commit/bff4338af4debf42ce7cf294c21a01c557017470))
* **citation:** stamp dates in the project timezone ([707f3b4](https://github.com/omega-pcf/04-mersenne-cr/commit/707f3b41c657a61b0d8f3b1227a98016eff943ec))
* **citation:** typeset the version token in monospace ([12dcc29](https://github.com/omega-pcf/04-mersenne-cr/commit/12dcc2930f0908bff41ba8d9473fc9f96e759732))
* **citation:** unify the Grisales Herrera record to the Universidad del Tolima repository original ([a79cc8a](https://github.com/omega-pcf/04-mersenne-cr/commit/a79cc8ac5de8ff32dd2d32226aa60fdb5a916a5d))
* **figures:** pass SOURCE_DATE_EPOCH into the docker pdflatex run ([44a5612](https://github.com/omega-pcf/04-mersenne-cr/commit/44a56129e8f920a9f28505c6dd5b102a96b92fac))
* **frontmatter:** print the family date line with datename in bold and the version ([53844eb](https://github.com/omega-pcf/04-mersenne-cr/commit/53844eb3bafce59989899f62f5780c83536775e8))
* **lean:** annotate the coefficient lambda in phi_isAlgebraic ([cbeef5f](https://github.com/omega-pcf/04-mersenne-cr/commit/cbeef5f50cc3a720a655c093e5722dfddefecab0))
* **lean:** port golden_mersenne to Lean/Mathlib v4.33.1 — minimal backport ([0187d4d](https://github.com/omega-pcf/04-mersenne-cr/commit/0187d4d389f40972e7c265da44b914d853accdbd))
* **lean:** use Polynomial.natDegree_X_pow_sub_X in the Kogut-Susskind split ([9bbefea](https://github.com/omega-pcf/04-mersenne-cr/commit/9bbefea57242178ab141cd6da6b1c42b55903b0a))
* **metadata:** cite the Zenodo concept DOI 10.5281/zenodo.21681394 ([a0454a6](https://github.com/omega-pcf/04-mersenne-cr/commit/a0454a6405d3b238c373996d88d48cc55eac4234))
* **paper:** read the argument of \code as an arbitrary string ([24cc737](https://github.com/omega-pcf/04-mersenne-cr/commit/24cc737df1dca74e8dda6692a241a3a4f05cd698))
* **pipeline:** fail build on latexmk non-zero exit or empty biber .bbl (prevents silent success with stale PDF) ([931f2ed](https://github.com/omega-pcf/04-mersenne-cr/commit/931f2edcf181c6b06ed2d6121a6a6bf9af85d752))
* **pipeline:** rename generated bibliography keys by position ([baa9d1c](https://github.com/omega-pcf/04-mersenne-cr/commit/baa9d1c3d60ab7fd6083da91dc9d53d7489afae2))
* **preamble:** define the canonical code macro ([f79a65c](https://github.com/omega-pcf/04-mersenne-cr/commit/f79a65c95e4d16e70323afd3f8bf52641e723e52))
* **preamble:** make the alternate preamble's macros providecommand ([dc3afa4](https://github.com/omega-pcf/04-mersenne-cr/commit/dc3afa42d22372b6a8405b810cad77b4470cb88f))

## [0.3.20](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.19...v0.3.20) (2026-08-25)

### Documentation

* translate Spanish comments and docstrings to English ([a5583fe](https://github.com/omega-pcf/04-mersenne-cr/commit/a5583fe14e2b041de24f3d005c6b11f9074c99ec))

## [0.3.19](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.18...v0.3.19) (2026-08-24)

### Bug Fixes

* **metadata:** sync CITATION.cff title from package.json on build ([391540d](https://github.com/omega-pcf/04-mersenne-cr/commit/391540d36986165bd733417733e77a4a1ef0557a))
* **metadata:** update DOI to all-versions (10.5281/zenodo.21731878) ([fa971ab](https://github.com/omega-pcf/04-mersenne-cr/commit/fa971ab339c6076d497ea802b49e1cebcffd7a1e))

## [0.3.18](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.17...v0.3.18) (2026-08-01)

### Styles

* refine citation name and section pagination ([91fca93](https://github.com/omega-pcf/04-mersenne-cr/commit/91fca936161ccc24b48183bd46e7798eaabca843))

### Chores

* remove obsolete bug docs ([d278103](https://github.com/omega-pcf/04-mersenne-cr/commit/d278103df61a3cf1d679f920258634b46198359b))

## [0.3.17](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.16...v0.3.17) (2026-07-31)

### Bug Fixes

* **07-formal-verification:** unescape mersenne_prime and repair Status cells ([a4fc094](https://github.com/omega-pcf/04-mersenne-cr/commit/a4fc0947ea9156193a7f18ea960a1bc0f3f49935))

### Documentation

* document biblatex format fix and build flakiness resolution ([b87d967](https://github.com/omega-pcf/04-mersenne-cr/commit/b87d967b14c5a6b68a6658c7cbf83ac39b58a894))

## [0.3.16](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.15...v0.3.16) (2026-07-31)

### Bug Fixes

* **bib:** clean GIMPS CSL entry and enable xurl for breakable URLs ([33edfa9](https://github.com/omega-pcf/04-mersenne-cr/commit/33edfa9ae36d9f169933e07a51231cb8aae4e72b))
* **build:** use biblatex format, clean stale artifacts, surface latex errors ([fe87825](https://github.com/omega-pcf/04-mersenne-cr/commit/fe878255723c59d4a9de4f66c11ffe103d000fc4))

### Documentation

* investigate citation-js howpublished synthesis and URL overflow in [14] GIMPS ([90af646](https://github.com/omega-pcf/04-mersenne-cr/commit/90af646dc9ecc9bd72b04c0db5d1423ace1cd5b9))

### Chores

* regenerate metadata and PDF after biblatex format fix ([12eb30d](https://github.com/omega-pcf/04-mersenne-cr/commit/12eb30dd85d8241ee07948f94dd062dd8e3412f6))
* update .gitignore, remove .cursorignore, add CC-BY 4.0 LICENSE ([cdb3f46](https://github.com/omega-pcf/04-mersenne-cr/commit/cdb3f46a83e0624a1b80a5a4f5de95e6a316bdb8))

## [0.3.15](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.14...v0.3.15) (2026-07-30)

### Bug Fixes

* **tex:** prevent stretched spacing around introduction figure ([367de3f](https://github.com/omega-pcf/04-mersenne-cr/commit/367de3fff5f6039f8f8062d054145c677f415008))

### Documentation

* acknowledge MiniMax, Z.ai, and Xiaomi Research in formal verification ([ce1c3fc](https://github.com/omega-pcf/04-mersenne-cr/commit/ce1c3fcb546c934a3e18bd82605135fed91a8341))

## [0.3.14](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.13...v0.3.14) (2026-07-30)

### Documentation

* add standardized build pipeline docs ([fee815e](https://github.com/omega-pcf/04-mersenne-cr/commit/fee815e12e61e1ce1b8983de68d7ef34c68273ee))
* remove obsolete Docker investigation notes ([d6509c7](https://github.com/omega-pcf/04-mersenne-cr/commit/d6509c7626057b8883c42e7b27458c49dd643f34))

## [0.3.13](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.12...v0.3.13) (2026-07-30)

### Bug Fixes

* **build:** remove --user flag, add TEXMF isolation, biber version check ([d4e202e](https://github.com/omega-pcf/04-mersenne-cr/commit/d4e202e2265a588eb34b6625d25979f393649c31))
* **build:** resolve Docker bind-mount write vanishing with spawnSync + shell script ([5fdbe1c](https://github.com/omega-pcf/04-mersenne-cr/commit/5fdbe1c722879f4660f193efc23537bc8022f5bb))
* **build:** single-container LaTeX pipeline to mitigate bind-mount race ([0c29975](https://github.com/omega-pcf/04-mersenne-cr/commit/0c299750908ee4165f8a4fc0eb793b9cdc99c643))
* **build:** use latexmk instead of manual pdflatex/biber — industry standard ([1b12a9c](https://github.com/omega-pcf/04-mersenne-cr/commit/1b12a9ce62cca99bd288284d7c93b4975c01227a))
* **tex:** reflow title line breaks and fix \allowbreak inside \lean{} commands ([b0b2f54](https://github.com/omega-pcf/04-mersenne-cr/commit/b0b2f54c77101a34f9e4c47f8ea079188f19405a))
* **tex:** reflow title line breaks and fix \allowbreak inside \lean{} commands ([3636cd8](https://github.com/omega-pcf/04-mersenne-cr/commit/3636cd86dbe076ab0308e3411e70402526e6761b))
* **tex:** reflow title line breaks for consistent formatting ([5f67726](https://github.com/omega-pcf/04-mersenne-cr/commit/5f67726b8f343387b7b0b3834c41748389624fd2))

## [0.3.12](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.11...v0.3.12) (2026-07-29)

### Bug Fixes

* **tex:** restore short title 'and Euler's identity' in header ([f7c542e](https://github.com/omega-pcf/04-mersenne-cr/commit/f7c542effdda12bd789813d4fb8a7d7378d8fcff))

## [0.3.11](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.10...v0.3.11) (2026-07-29)

### Bug Fixes

* **citation:** complete Acevedo Agudelo 2021 entry with journal metadata ([24cf02f](https://github.com/omega-pcf/04-mersenne-cr/commit/24cf02f76a9a1f42deb90039f66ae6b24ddcfa04))
* **citation:** update Grisales Herrera entry with verified Zenodo metadata ([4f5cb60](https://github.com/omega-pcf/04-mersenne-cr/commit/4f5cb6071a6f714aac0d0deab8cbd1c53c63e7f2))

### Documentation

* add Zenodo All Versions DOI to first page ([0e93f50](https://github.com/omega-pcf/04-mersenne-cr/commit/0e93f5010e963c3e7122cfe5e6e27bead0554c1a))

### Chores

* rebuild metadata after citation updates ([9fa642e](https://github.com/omega-pcf/04-mersenne-cr/commit/9fa642e7e17f8353fddb5a3656d003dfb6744aff))

## [0.3.10](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.9...v0.3.10) (2026-07-29)

### Bug Fixes

* **citation:** add doi to package.json, propagate via pipeline ([294a540](https://github.com/omega-pcf/04-mersenne-cr/commit/294a540073d26952f3f8d489b32f08366535f4c1))
* **citation:** remove self-citation Corr entry from citation.csl.json ([4c29cca](https://github.com/omega-pcf/04-mersenne-cr/commit/4c29cca121699259f044420df6de5629b3751e2c))
* **citation:** set Zenodo upload_type to publication/preprint, add DOI 10.5281/zenodo.21681395 ([031bc4d](https://github.com/omega-pcf/04-mersenne-cr/commit/031bc4d2fda172987d90f7def18c4cb3ff0fce46))

## [0.3.9](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.8...v0.3.9) (2026-07-29)

### Bug Fixes

* **ci:** add edit before newversion, show delete HTTP status ([885a6ba](https://github.com/omega-pcf/04-mersenne-cr/commit/885a6ba095e1280ed64357540233d8dac1374df5))

## [0.3.8](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.7...v0.3.8) (2026-07-29)

### Bug Fixes

* **ci:** create deposition automatically — no manual setup needed ([d2d2c4d](https://github.com/omega-pcf/04-mersenne-cr/commit/d2d2c4d923e497398d03c61ac96bc7d0cb3dd4f0))

## [0.3.7](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.6...v0.3.7) (2026-07-29)

## [0.3.6](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.5...v0.3.6) (2026-07-29)

### Bug Fixes

* update running title to include Euler's identity ([266bc2f](https://github.com/omega-pcf/04-mersenne-cr/commit/266bc2f5b65ceb761838304b192c3fe3cd7a042c))

### Documentation

* add README matching sibling repo style ([a0758d4](https://github.com/omega-pcf/04-mersenne-cr/commit/a0758d40f90a83cfab951949ab39e0fb230a40b2))
* document Zenodo file upload issue and related GitHub issue ([5c8fe7e](https://github.com/omega-pcf/04-mersenne-cr/commit/5c8fe7e0cb7a8e6dc56f070bc53349a0cdb1b652))

## [0.3.5](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.4...v0.3.5) (2026-07-29)

### Bug Fixes

* **ci:** use gh release download --archive zip for source zipball ([d5f93ca](https://github.com/omega-pcf/04-mersenne-cr/commit/d5f93cae1dd274187f2ceab86a4a1161297051dc))

## [0.3.4](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.3...v0.3.4) (2026-07-29)

### Bug Fixes

* **ci:** fix zenodo upload — use POST multipart + download zipball from API ([f3fa9e5](https://github.com/omega-pcf/04-mersenne-cr/commit/f3fa9e50372761fe360c6b45c1b16c9595546484))

## [0.3.3](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.2...v0.3.3) (2026-07-29)

## [0.3.2](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.1...v0.3.2) (2026-07-29)

## [0.3.1](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.3.0...v0.3.1) (2026-07-29)

## [0.3.0](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.2.2...v0.3.0) (2026-07-29)

### Features

* **ci:** add Zenodo upload workflow via REST API ([f92cad8](https://github.com/omega-pcf/04-mersenne-cr/commit/f92cad888d6915e8d7efb6df408bc72dc1212bcb))

### Bug Fixes

* **citation:** replace invalid resource_type 'publication-technicalreport' with 'publication' ([583ab2b](https://github.com/omega-pcf/04-mersenne-cr/commit/583ab2be73e83728cf3fae27afc3a93d3f332e54))

## [0.2.2](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.2.1...v0.2.2) (2026-07-29)

### Bug Fixes

* **citation:** remove invalid publication_type from .zenodo.json ([94c0258](https://github.com/omega-pcf/04-mersenne-cr/commit/94c0258ab784dab4b0254094360dea4dcf02107e))
* **citation:** replace invalid 'manuscript' type with 'article' in CSL ([1a732c5](https://github.com/omega-pcf/04-mersenne-cr/commit/1a732c5860ac41e4ead894baafc110699edcb1d0))
* **citation:** revert ORCID to URL format (schema requires it) ([a48edeb](https://github.com/omega-pcf/04-mersenne-cr/commit/a48edebc74dda21c6174dbd7bd74b3ae5e1bb182))

## [0.2.1](https://github.com/omega-pcf/04-mersenne-cr/compare/v0.2.0...v0.2.1) (2026-07-29)

### Bug Fixes

* **citation:** set upload_type to software for Zenodo ([6aa9ac9](https://github.com/omega-pcf/04-mersenne-cr/commit/6aa9ac9dfd783bfb4a12a110d6ba34df48182f94))

## 0.2.0 (2026-07-29)

### Features

* **figures:** add commutative diagram and build pipeline ([e57d05d](https://github.com/omega-pcf/04-mersenne-cr/commit/e57d05d60fca7ac643d4605fd826cc096e6150aa))
* initial commit — Mersenne CR note and golden Lean proof ([6ac9a95](https://github.com/omega-pcf/04-mersenne-cr/commit/6ac9a954887326a25da78e1ef20d999978a65446))
* **lean:** initialize Lean 4 project with Mathlib v4.29.0 ([6cfaa44](https://github.com/omega-pcf/04-mersenne-cr/commit/6cfaa4438d85611c011a64dbe4e9608f4b037893))
* scaffold build infrastructure and segment manuscript ([b1296e9](https://github.com/omega-pcf/04-mersenne-cr/commit/b1296e9917b360e09fe5112d953295d73ed8ba7d))

### Bug Fixes

* **citation:** repair CSL→Zenodo pipeline bugs ([337f4e8](https://github.com/omega-pcf/04-mersenne-cr/commit/337f4e84a27a7779ba152335ae9ca10e7884a0bf))
* **citations:** add confirmed DOIs via Hound MCP ([2f71909](https://github.com/omega-pcf/04-mersenne-cr/commit/2f719096c23bd21fcfbbcaf32418d1573723c59c))
* **citations:** add Corr entry and correct metadata ([4c51bc0](https://github.com/omega-pcf/04-mersenne-cr/commit/4c51bc0cb864cd193c311f3080f14be5c1f15ed9))
* **citations:** remove stale verification artifact ([4027208](https://github.com/omega-pcf/04-mersenne-cr/commit/4027208cd14ce48cddcab702f6a45e23c45f9eeb))
* **figures:** update commutative diagram layout and spacing ([2d80209](https://github.com/omega-pcf/04-mersenne-cr/commit/2d802097039981478b391ba9d44ae2e463825636))
* **lean:** resolve all linter warnings ([d8fe80d](https://github.com/omega-pcf/04-mersenne-cr/commit/d8fe80ddaadc2930322a11c06a72125eb8c8324b))

### Styles

* standardize LaTeX preamble to match 01/02 target state ([4a8c732](https://github.com/omega-pcf/04-mersenne-cr/commit/4a8c732d61f255fb6a04fb112abd9207486939cb))
* use muted red for linkcolor across all repos ([49dd4ca](https://github.com/omega-pcf/04-mersenne-cr/commit/49dd4ca03834db8e53c3ae3f39a0e246c2afb0d3))

### Chores

* exclude lean/.lake from git, update build artifacts ([7cc07e7](https://github.com/omega-pcf/04-mersenne-cr/commit/7cc07e7a09ce5f622501fac6f238b1097c83f3b2))
* **lean:** remove journal name from file header ([3657f03](https://github.com/omega-pcf/04-mersenne-cr/commit/3657f03a3768ae8ca1ddc277c40205f376c9a5f3))
* remove deprecated files ([ce08989](https://github.com/omega-pcf/04-mersenne-cr/commit/ce089893e64feee4f4052c494c1c7009f6ca5250))
