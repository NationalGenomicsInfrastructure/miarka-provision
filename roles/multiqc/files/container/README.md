# MultiQC_NGI container

`environment.yml` and `pixi.toml` list the same pinned packages: MultiQC, the
MultiQC_NGI plugin and `scp`. `pixi.lock` locks them for `linux-64`.
Build a Singularity image from the lock file:

```
singularity build --fakeroot multiqc_ngi.sif multiqc_ngi.def
```

After changing a version, update both `environment.yml` and `pixi.toml`, then
run `pixi lock`.

Singularity mounts `$HOME`, so the image finds `~/.ngi_config/statusdb.yaml`
and the SSH keys in `~/.ssh` used to save reports to a server.
