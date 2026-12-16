# k8s-deploy

폐기했다. 앱 배포는 Argo CD가 [gitops](https://github.com/cheezeproject/gitops) 리포의 매니페스트로 하고, 앱 CI는
common-infra `update-image.yml`로 이미지만 바꾼다([gitops apps/README.md](https://github.com/cheezeproject/gitops/blob/main/apps/README.md)).
