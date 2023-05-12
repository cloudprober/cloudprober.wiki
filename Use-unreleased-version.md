## Use unreleased docker image

You can use the "main" tag to get the docker image built from the latest source code (HEAD). See [Docker Versions](https://github.com/cloudprober/cloudprober/wiki/Docker-versions) for more details on Cloudprober docker versions.

```
docker run cloudprober/cloudprober:main
```

## Download unreleased binaries

> Note: You'll need to login to Github to be able to download unreleased binaries.

You can download the latest binaries, built from the latest source (HEAD of the repository), from project's [Actions](https://github.com/cloudprober/cloudprober/actions/workflows/go.yml?query=branch%3Amaster) page. Go to the latest workflow run; latest pre-built binaries will be under the _Artifacts_.
