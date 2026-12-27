### 2.7.1 (Next)

* [#96](https://github.com/mongoid/mongoid-grid_fs/pull/96): Allow minitest 6 and upgrade SimpleCov to 1.3 in development - [@dblock](https://github.com/dblock).
* [#97](https://github.com/mongoid/mongoid-grid_fs/pull/97): Upgrade actions/checkout to v7 in the test workflow - [@dblock](https://github.com/dblock).
* [#98](https://github.com/mongoid/mongoid-grid_fs/pull/98): Test against MongoDB 9.0 - [@dblock](https://github.com/dblock).
* [#100](https://github.com/mongoid/mongoid-grid_fs/pull/100): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#100](https://github.com/mongoid/mongoid-grid_fs/pull/100): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#100](https://github.com/mongoid/mongoid-grid_fs/pull/100): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 2.7.0 (2026/11/24)

* [#45](https://github.com/mongoid/mongoid-grid_fs/pull/45): Encode stored file bytes rather than the model description in Base64 and data URIs - [@yudho](https://github.com/yudho), [@dblock](https://github.com/dblock).
* [#48](https://github.com/mongoid/mongoid-grid_fs/pull/48): Check for the specific legacy BSON classes instead of the Moped namespace - [@jeremy6d](https://github.com/jeremy6d), [@dblock](https://github.com/dblock).
* [#77](https://github.com/mongoid/mongoid-grid_fs/issues/77): Expose chainable `where` queries on the default GridFS API; document custom namespaces and storage configuration - [@dblock](https://github.com/dblock).
* [#86](https://github.com/mongoid/mongoid-grid_fs/pull/86): Expand persisted GridFS coverage for streaming, upload failures, namespaces, attributes, queries, historical records without `updateDate`, and Rails responses - [@dblock](https://github.com/dblock).
* [#85](https://github.com/mongoid/mongoid-grid_fs/pull/85): Report test coverage to Coveralls and update CI badges - [@dblock](https://github.com/dblock).
* [#84](https://github.com/mongoid/mongoid-grid_fs/pull/84): Migrate Danger to danger-pr-comment workflows - [@dblock](https://github.com/dblock).
* [#84](https://github.com/mongoid/mongoid-grid_fs/pull/84): Modernize CI through Ruby 4.0 and MongoDB 8 with Mongoid 9, use Bundler 2 for modern Rails, and explicitly load Logger for Rails 6 - [@dblock](https://github.com/dblock).
* [#90](https://github.com/mongoid/mongoid-grid_fs/pull/90): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#91](https://github.com/mongoid/mongoid-grid_fs/pull/91): Run CI pushes only on the default branch, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).
* [#92](https://github.com/mongoid/mongoid-grid_fs/pull/92): Release with ruby-gem-release from a manually dispatched GitHub Actions workflow using RubyGems Trusted Publishing, with dry runs - [@dblock](https://github.com/dblock).
* [#94](https://github.com/mongoid/mongoid-grid_fs/pull/94): Upgrade danger-pr-comment to 0.3.0 from the `danger` organization and skip empty Danger report comments - [@dblock](https://github.com/dblock).

### 2.6.0 (2024/11/19)

* [#83](https://github.com/mongoid/mongoid-grid_fs/pull/83): Added support for Mongoid 9 - [@asgerb](https://github.com/asgerb).

### 2.5.0 (2023/01/19)

* [#81](https://github.com/mongoid/mongoid-grid_fs/pull/81): Mongoid 8 support - [@dblock](https://github.com/dblock), [@rmm5t](https://github.com/rmm5t).
* [#81](https://github.com/mongoid/mongoid-grid_fs/pull/81): Dropped support for Mongoid 3 - [@dblock](https://github.com/dblock), [@rmm5t](https://github.com/rmm5t).

### 2.4.0 (2018/07/11)

* [#76](https://github.com/mongoid/mongoid-grid_fs/pull/76): Mongoid 7 support - [@dblock](https://github.com/dblock).
* [#61](https://github.com/mongoid/mongoid-grid_fs/pull/61): Mongoid 6 support - [@laCour](https://github.com/laCour).
* [#65](https://github.com/mongoid/mongoid-grid_fs/pull/65): Added Danger, PR linter - [@dblock](https://github.com/dblock).
* [#64](https://github.com/mongoid/mongoid-grid_fs/pull/64): Added RuboCop, ruby style linter - [@dblock](https://github.com/dblock).

### 2.2.2 (2016/06/13)

* [#56](https://github.com/mongoid/mongoid-grid_fs/pull/56): Mongoid 5 support - [@rmm5t](https://github.com/rmm5t).

### 1.8.0 (2013/04/07)

* [#17](https://github.com/mongoid/mongoid-grid_fs/pull/17): Rethrow error upon chunks cleanup in GridFS.put - [@ngty](https://github.com/ngty).
* [#9](https://github.com/mongoid/mongoid-grid_fs/pull/9): Cleanup chunks only when rescuing from an error - [@rmm5t](https://github.com/rmm5t).

### 1.6.0 (2012/11/10)

* [#5](https://github.com/mongoid/mongoid-grid_fs/pull/5): Add slice operation to GridFS - [@fredjean](https://github.com/fredjean).

### 1.4.0 (2012/11/05)

* Initial public release - [@ahoward](https://github.com/ahoward).
