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
      <id>jakarta-snapshots</id>
      <name>Jakarta Snapshots</name>
      <url>https://jakarta.oss.sonatype.org/content/repositories/snapshots/jakarta/ws/rs/jakarta.ws.rs-api</url>
    </repository>
  </repositories>
</project>
```