# ProteoBench APB image

The [image workflow](.github/workflows/image.yml) builds a Linux ARM64 container from the public [ProteoBench integration branch](https://github.com/Proteobench/ProteoBench/tree/feat/apb2-integration). The upstream repository owns the application, [Dockerfile](https://github.com/Proteobench/ProteoBench/blob/feat/apb2-integration/docker/Dockerfile.apb), dependency pins and tests.

Run [the workflow](https://github.com/proteobench-testing/proteobench-apb-image/actions/workflows/image.yml) on `main` for an immediate build. Changes to this repository's `main` also trigger builds. The hourly check skips published upstream commits. Only the fixed upstream branch is eligible. A run resolves the full source commit once, verifies the installed revisions and runs offline scoring, submission and UI tests before logging in to GHCR.

## Pull an image

Find the registry digest and installed revision manifest in a successful run summary. The package is `ghcr.io/proteobench-testing/proteobench-apb`. Tags use `sha-<full-upstream-commit>`. Deploy by digest even when a tag has been rebuilt.

```sh
docker pull "ghcr.io/proteobench-testing/proteobench-apb@sha256:${DIGEST}"
```

Set `DIGEST` to the 64 hex digits in the summary. Verify the local image ID and the upstream revision label against the same run. The `io.proteobench.builder.revision` label identifies this repository's workflow commit.

The image contains public code and test fixtures. Provide reference data, submission storage and test credentials separately at runtime. This workflow has no results repository credentials and performs no deployment.
