# rosa-demo PostSync PipelineRun sample

ApplicationSet `postsync-pipelinerun` creates an Application for this repository.

1. Sync phase creates Namespace `rosa-demo-postsync`, ServiceAccount `rosa-demo-postsync`, and Pipeline `rosa-demo-postsync`.
2. PostSync Job `rosa-demo-postsync-run` runs `oc create` and starts a PipelineRun named `rosa-demo-postsync-<suffix>`.

Owner recorded on the Namespace: platform-team
