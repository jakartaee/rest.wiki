**Nightly builds** *for non-production use* can be found [here](https://repo.eclipse.org/content/repositories/snapshots):

```pom.xml
<project>
  <repositories>
    <repository>
      <releases>
        <enabled>false</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
      <id>repo.eclipse.org</id>
      <name>Codehaus Snapshots</name>
      <url>https://repo.eclipse.org/content/repositories/snapshots</url>
    </repository>
  </repositories>
</project>
```