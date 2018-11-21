Notes for developers

## Publish on virtual machine

* `rsync -r -e ssh ~/eclipse-workspace/SPAB-webdemo/target/SPAB-[...]-dependencies.jar [USER]@[VM].cs.upb.de:/opt/SPAB-webdemo/`  
  Do not overwrite running jar.
* `ssh [USER]@[VM].cs.upb.de`
* `screen -r SPAB-webdemo`
* `java -jar ./SPAB-[...]-dependencies.jar 8080`
* `java -Xmx1024m -Xms256m -jar ./SPAB-[...]-dependencies.jar 8080`